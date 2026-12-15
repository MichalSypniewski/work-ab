# REZ-101: Tygodniowa liczba rezerwacji sal (plan zweryfikowany z kodem i LSP)

Status: szkic po weryfikacji z kodem. Reguła tygodnia ustalona (OpenWiki, decyzja uczestnika z 2026-12-15). Otwarte: nazwa pola i dostęp (sekcja „Do rozstrzygnięcia”).
Źródła: `.plans/REZ-101.md`, `.plans/REZ-101-changes.md`, kod w `api/` i `../rezerwo-e2e`. Symbole C# sprawdzone poleceniem `csharp-definition` (LSP w kontenerze `dotnet`).

## Zakres

- `GET /rooms` (`RoomsController.List`) zwraca dla każdej aktywnej sali liczbę całkowitą: potwierdzone rezerwacje, których `starts_at_utc` wypada w bieżącym tygodniu biura sali.
- Sala bez pasujących rezerwacji ma 0.
- Filtry `officeId` i `equipment` (bez rozróżniania wielkości liter) działają jak dotąd.
- Inne trasy, odpowiedzi administracyjne i `availability` bez zmian. UI, wykresy i eksport poza zakresem.

## Reguła tygodnia (bez zmian względem planu)

Źródło: OpenWiki, wiki `workshop`, `openwiki/week-policy.md`, sekcja `finance-week`.
Tydzień biura: od poniedziałku 06:00 czasu lokalnego (włącznie) do następnego poniedziałku 06:00 (wyłącznie), osobno w strefie każdego biura (`offices.time_zone`). Liczy się chwila rozpoczęcia (`starts_at_utc`).
Rozbieżność z `../rezerwo-reports/definicje.md` (poniedziałek 00:00) trzeba zgłosić właścicielowi reguły przed story „zgodność z raportem tygodniowym”.

## Wyniki weryfikacji

| # | Założenie w planie | Stan w kodzie | Skutek |
|---|---|---|---|
| 1 | `FinanceWeek.LocalDay` - typ niepotwierdzony | LSP: `public static DateOnly LocalDay(DateTimeOffset instant, TimeZoneInfo zone)`. Zwraca dzień lokalny, nie chwilę UTC. | Potwierdza ostrożność planu. Nie daje początku tygodnia. |
| 2 | - | LSP: `public static DateTimeOffset FollowingMidnightUtc(DateOnly day, TimeZoneInfo zone)`. | Granica o północy, nie o 06:00. Nie pasuje do reguły. |
| 3 | - | LSP (metody klasy): jest też `public static (DateTime start, DateTime endExclusive) Bounds(DateOnly date, TimeZoneInfo zone)`. | Nazwa sugeruje granice, ale LSP pokazuje tylko deklarację: nie wiadomo, czy to doba czy tydzień, ani jaki jest `DateTimeKind`. Biblioteka to zamknięty `api/lib/Rezerwo.Finance.Weeks.dll` bez dokumentacji. **Nie używać `FinanceWeek` w liczniku.** |
| 4 | `OccupancyWindow.ForOffice` liczy od północy | Potwierdzone: `TimeZoneInfo.ConvertTime(now, zone).Date`, poniedziałek 00:00 → +7 dni. | Nie używać (zgodnie z planem). Wzorzec obliczeń (`ConvertTime` → poniedziałek → `ConvertTimeToUtc`) można powtórzyć z przesunięciem o 06:00. |
| 5 | Wstrzyknąć `TimeProvider` | `Program.cs:10` rejestruje `TimeProvider.System`; `RoomsController(Db db)` go dziś nie ma. Wzorzec: `BookingService(Db db, PricingService pricing, TimeProvider time)`. | Dodać parametr konstruktora `TimeProvider time`. Bez zmian w DI. |
| 6 | `Room` używany tylko przez `GET /rooms` | `Room` (`RoomModels.cs`) tworzony jedynie w `RoomsController.List`. `AdminRoomsController` zwraca `new { id }` / inne obiekty, nie `Room`. | Dodanie pola do `Room` nie zmienia innych tras. OK. |
| 7 | Strefa przez projekcję `RoomRow` | `RoomRow` to `file sealed record` z konstruktorem pozycyjnym, mapowany przez Dapper po nazwach kolumn. | Możliwe, ale wymaga `JOIN offices` i dodania `time_zone` do rekordu i do `SELECT`. Prostsza alternatywa niżej (krok 2). |
| 8 | `ApiFactory.Clock`, `Clock.AdjustTime` | LSP: `ApiFactory.Clock` to `FakeTimeProvider`; metody: `SetUtcNow`, `Advance`, `AdjustTime(DateTimeOffset)`. Domyślnie `2026-12-01T09:00:00Z`. | OK. Cofnięcie zegara: `AdjustTime` (nie `SetUtcNow`). |
| 9 | Dane testowe „odizolowane” | `ApiFactory` tworzy osobny plik SQLite na instancję, ale **seed (`SqliteExtensions.SeedAsync`) uruchamia się przy starcie hosta z bieżącym czasem zegara**: 56 rezerwacji historycznych od 1. dnia poprzedniego miesiąca (14 dni, pokoje 1-4, co 10. anulowana), 4 w nieaktywnej sali Bzura, 20 „nadchodzących” od `now+1 dzień` (pokoje 1-5, 09:00-15:00 UTC). | Kolejność ma znaczenie. Jeśli zegar zostanie cofnięty na `2026-11-25` **przed** pierwszym `CreateClient()`, seed wstawi rezerwacje 26-30.11 do testowanego tygodnia i liczniki będą zaburzone. Najpierw `CreateClient()` (seed dla `2026-12-01`: rezerwacje 1-14.11, 17-20.11 w Bzurze i 2-6.12), potem `AdjustTime`. Wtedy w tygodniu 23-30.11 nie ma żadnych rezerwacji z seeda. |
| 10 | Porównanie `starts_at_utc >= @start` | `starts_at_utc` to `TEXT`. Seed zapisuje przez Dapper parametry `DateTime` (UTC); `Db` rejestruje handler `DateTimeOffset` → `parameter.Value = value.UtcDateTime`. `Availability` przekazuje `.UtcDateTime`. | Porównanie jest tekstowe. Parametry granic przekazywać jako `DateTime` UTC (tak jak `Availability`), a rezerwacje testowe wstawiać przez Dapper z parametrami `DateTime`, tak jak `InsertBooking`. **Nie wstawiać literałów ISO typu `'2026-11-23T05:00:00Z'`**: jeśli format w bazie różni się od literału (np. spacja zamiast `T`), porównanie tekstowe da złe wyniki na granicach. Dokładnego formatu zapisu nie sprawdzałem w bazie (zasady projektu zabraniają czytania lokalnych baz); spójność zapewnia ta sama ścieżka zapisu. |
| 11 | Granice z planu | 23.11.2026 i 30.11.2026 to poniedziałki, 25.11 to środa. Zmiana czasu w UE: 25.10.2026, więc w listopadzie Warszawa UTC+1, Lizbona UTC+0. | Granice z planu są poprawne (Warszawa `05:00Z`, Lizbona `06:00Z`), przykład `2026-11-30T05:30:00Z` też. |
| 12 | Rezerwacje o 06:00 poza godzinami pracy | Złota reguła 3: 08:00-20:00 w strefie biura; seed ustawia `opens_at='08:00'` dla obu biur. | Bezpośredni zapis do SQLite (zgodnie z planem) jest konieczny. |
| 13 | **Brak w planie** | `../rezerwo-e2e/tests/api-rooms.spec.ts` sprawdza **dokładny, posortowany zestaw kluczy** obiektu sali z `GET /rooms` (7 pól). | Nowe pole złamie ten test. Trzeba go zaktualizować w tej samej zmianie (zasada projektu: zmiany widoczne dla odbiorcy wymagają sprawdzenia `../rezerwo-e2e`). |
| 14 | **Brak w planie** | `../rezerwo-e2e/tests/fixtures/occupancy-response.ts` używa pola `bookings_in_week` i granicy o lokalnej północy (`2026-12-13T23:00:00Z`). | Dodatkowy argument w sprawie nazwy pola. Fixture dotyczy innej odpowiedzi (occupancy) - nie zmieniać w REZ-101; odnotować przy rozbieżności reguły tygodnia. |
| 15 | Dostęp (reguła 9 REZ-100) | `RoomsController` bez `[Authorize]`. `DevAuthenticationHandler` daje claimy `Role` i `office_id`; wzorzec sprawdzenia biura: `AdminRoomsController.AllowedOffice`. Test smoke i e2e wołają `GET /rooms` jako użytkownik 1 (`employee`). | Bez zmian - decyzja nadal otwarta. Jeśli pole ma być ukrywane, `AllowedOffice` to gotowy wzorzec, a testy muszą sprawdzić pracownika, managera innego biura, managera biura sali i admina. |

## Do rozstrzygnięcia (przed implementacją)

1. **Nazwa pola.** `weekly_booking_count` (plan) czy `bookings_in_week` (`../rezerwo-reports/definicje.md`, „Field name in other systems”; tak samo fixture e2e). Rekomendacja: `bookings_in_week`, bo licznik ma później zgadzać się z raportem. W dalszej części: `<pole>`.
2. **Dostęp (reguła 9).** Ukrywać/zerować pole dla innych ról, przenieść licznik na trasę chronioną, czy świadomie odłożyć z wpisem w PR.

## Kroki implementacji

1. `RoomsController(Db db, TimeProvider time)`; `var now = time.GetUtcNow();`.
2. Pobierz strefy biur jednym zapytaniem: `SELECT id, time_zone FROM offices` (z filtrem `@officeId`, jeśli podany). Rozwiąż `TimeZoneInfo.FindSystemTimeZoneById` jak w `Availability`. (Alternatywa: `JOIN offices` w `RoomRow` - patrz wiersz 7.)
3. Dla każdego biura: `local = TimeZoneInfo.ConvertTime(now, zone)`; `monday = local.Date` cofnięty do poniedziałku; `startLocal = monday.AddHours(6)`; jeśli `local.DateTime < startLocal`, cofnij o 7 dni; `endLocal = startLocal.AddDays(7)`. Granice UTC: `TimeZoneInfo.ConvertTimeToUtc(startLocal, zone)` i `ConvertTimeToUtc(endLocal, zone)` (`DateTime` z `Kind=Unspecified`, jak w `OccupancyWindow`). Bez stałego offsetu i bez `FinanceWeek`. Warto wydzielić to do statycznej metody (np. `OfficeWeek.ForOffice(DateTimeOffset now, TimeZoneInfo zone)`) obok `OccupancyWindow`, żeby przetestować ją jednostkowo.
4. Zlicz rezerwacje dla biura: `SELECT b.room_id, COUNT(*) FROM bookings b JOIN rooms r ON r.id=b.room_id WHERE r.office_id=@office AND b.status='confirmed' AND b.starts_at_utc >= @start AND b.starts_at_utc < @end GROUP BY b.room_id`, parametry `start`/`end` jako `DateTime` UTC.
5. W `List` dołącz licznik do sali ze słownika `room_id → count`, domyślnie 0. Istniejące filtrowanie (`is_active=1`, `officeId`, `equipment` z `OrdinalIgnoreCase`) bez zmian.
6. Dodaj `int <pole>` na końcu rekordu `Room` (`RoomModels.cs`) i przekaż go w `new Room(...)`.

## Pliki

- Zmień `api/src/Rezerwo.Api/Rooms/RoomsController.cs` - kroki 1-5.
- Zmień `api/src/Rezerwo.Api/Rooms/RoomModels.cs` - krok 6.
- Opcjonalnie dodaj `api/src/Rezerwo.Api/Rooms/OfficeWeek.cs` - krok 3 (nazwa robocza).
- Dodaj `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`.
- Zmień `../rezerwo-e2e/tests/api-rooms.spec.ts` - dopisz `<pole>` do oczekiwanej listy kluczy (posortowanej alfabetycznie).

## Kryteria akceptacji / testy

Testy HTTP (`ApiFactory`, odpowiedź czytana jako `JsonElement`, bez nowego typu C#):

- Najpierw `CreateClient()` (seed z domyślnym zegarem `2026-12-01T09:00:00Z`), potem `app.Clock.AdjustTime(DateTimeOffset.Parse("2026-11-25T12:00:00Z"))`.
- Rezerwacje testowe wstaw przez Dapper do pliku bazy tej instancji (connection string z `Db` w `app.Services`), z parametrami `DateTime` UTC - tym samym sposobem co `InsertBooking` w seedzie. Wymagane kolumny: `room_id, organizer_id, cost_center_id, title, attendees_count, starts_at_utc, ends_at_utc, status, cost_minor, created_at_utc`.
- Granice dla `2026-11-25T12:00:00Z`:
  - Warszawa: `2026-11-23T05:00:00Z` (włącznie) - `2026-11-30T05:00:00Z` (wyłącznie).
  - Lizbona: `2026-11-23T06:00:00Z` (włącznie) - `2026-11-30T06:00:00Z` (wyłącznie).
- Rezerwacja potwierdzona dokładnie na początku tygodnia jest liczona; dokładnie na końcu - nie; o 1 s przed początkiem - nie.
- Rezerwacja zaczęta przed tygodniem i trwająca w nim - nie liczona.
- Rezerwacja anulowana w tygodniu - nie liczona.
- Aktywna sala bez rezerwacji w tygodniu - na liście z 0. Nieaktywna Bzura (id 6) - nadal poza listą.
- Rozjazd stref: dla `2026-11-30T05:30:00Z` Warszawa (06:30) liczy tydzień od `2026-11-30T05:00:00Z`, Lizbona (05:30) - jeszcze od `2026-11-23T06:00:00Z`.
- `?officeId=2` zwraca tylko sale 7-9 z licznikami; `?equipment=TABLICA` zwraca sale z tablicą (1, 2, 3, 8) z licznikami.
- Sprawdź dokładne identyfikatory sal i liczniki.
- Test jednostkowy metody z kroku 3 (jak `OccupancyWindowTests`): rotacja dokładnie w poniedziałek 06:00 lokalnie dla obu stref, także w tygodniu zmiany czasu (np. 26.10.2026).
- `HttpSmokeTests` i testy dostępności (`availability`) przechodzą bez zmian.
- `./check.sh api` przechodzi; test e2e `api-rooms.spec.ts` zaktualizowany.

## Zmiany względem `.plans/REZ-101.md` i `REZ-101-changes.md`

- Sygnatury `FinanceWeek` potwierdzone przez LSP: `LocalDay` → `DateOnly`, `FollowingMidnightUtc` → `DateTimeOffset`, `Bounds` → `(DateTime, DateTime)` o nieznanej semantyce. Decyzja: nie używać `FinanceWeek`.
- Dodano wymóg kolejności w teście: seed przed cofnięciem zegara.
- Dodano wymóg spójnego formatu dat przy wstawianiu rezerwacji testowych.
- Dodano aktualizację testu e2e `api-rooms.spec.ts` (inaczej się wyłoży).
- Dodano zalecenie testu jednostkowego obliczenia tygodnia, w tym w tygodniu zmiany czasu.
- Zaproponowano pobranie stref osobnym zapytaniem zamiast rozbudowy `RoomRow`.
- Rekomendacja nazwy pola: `bookings_in_week` (do decyzji uczestnika).
