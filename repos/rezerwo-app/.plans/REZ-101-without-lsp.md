# REZ-101: Tygodniowa liczba rezerwacji sal - plan zweryfikowany bez LSP

Status: wersja poprawiona na podstawie kodu (2026-12-15). Oryginał: `.plans/REZ-101.md` i `.plans/REZ-101-changes.md` (niezmienione).
Weryfikacja bez LSP: czytanie źródeł, odczyt metadanych `api/lib/Rezerwo.Finance.Weeks.dll` przez refleksję i uruchomienie jej metod na przykładowych datach, dokumentacja XML pakietu `Microsoft.Extensions.TimeProvider.Testing` 9.10.0 z lokalnego cache NuGet.

Reguła tygodnia (poniedziałek 06:00 → poniedziałek 06:00 czasu lokalnego biura, decyzja uczestnika z 2026-12-15) oraz otwarte pytania o nazwę pola i dostęp zostały przeniesione z oryginału bez zmian merytorycznych. Nie weryfikowałem ponownie treści OpenWiki.

## Podsumowanie weryfikacji

| # | Twierdzenie / krok z oryginału | Wynik | Dowód w kodzie |
|---|---|---|---|
| 1 | `Room` jest używany tylko przez `GET /rooms` | ✅ potwierdzone | `new Room(` występuje tylko w `RoomsController.List`; `AdminRoomsController` zwraca `new { id }` / `NoContent()` |
| 2 | Pobierz czas z `TimeProvider` | ✅, ale wymaga zmiany konstruktora | `RoomsController(Db db)` nie ma dziś `TimeProvider`; rejestracja singletona jest w `Program.cs` |
| 3 | `FinanceWeek.LocalDay` zwraca chwilę UTC - „niepotwierdzone” | ❌ hipoteza obalona | Sygnatura: `DateOnly LocalDay(DateTimeOffset instant, TimeZoneInfo zone)` - zwraca **dzień lokalny** |
| 4 | Brak informacji o innych metodach `FinanceWeek` | ⚠️ luka w planie | Istnieje `(DateTime, DateTime) Bounds(DateOnly date, TimeZoneInfo zone)` - opis niżej |
| 5 | `OccupancyWindow.ForOffice` liczy od północy - nie używać | ✅ potwierdzone | `TimeZoneInfo.ConvertTime(now, zone).Date` → poniedziałek 00:00 |
| 6 | Filtr biura i wyposażenia (bez wielkości liter) | ✅ już istnieje | `@officeId IS NULL OR office_id=@officeId`, `StringComparer.OrdinalIgnoreCase` - nie ruszać |
| 7 | Tylko aktywne sale | ✅ już istnieje | `AND is_active=1` w zapytaniu `List` |
| 8 | `Clock.AdjustTime` na chwilę wcześniejszą niż domyślna | ✅ działa | XML docs: `AdjustTime` „Sets the date and time” bez wyjątku przy cofaniu; `SetUtcNow` rzuca `ArgumentOutOfRangeException` przy cofaniu - **nie używać** |
| 9 | Domyślna data w `ApiFactory` `2026-12-01T09:00:00Z` | ✅ potwierdzone | `ApiFactory.Clock` |
| 10 | Granice dla `2026-11-25T12:00:00Z` (Warszawa 05:00Z, Lizbona 06:00Z) | ✅ poprawne | Sprawdzone wywołaniem `FinanceWeek.Bounds` + konwersją do UTC |
| 11 | Przykład `2026-11-30T05:30:00Z` (Warszawa nowy tydzień, Lizbona stary) | ✅ poprawny, ale **liczniki zależą od seeda** | Seed z zegarem domyślnym tworzy 20 rezerwacji 2-6.12 dla sal 1-5 → patrz „Pułapki w testach” |
| 12 | Rezerwacje o 06:00 poza godzinami pracy (reguła 3) → wstawiać do SQLite | ✅ poprawne | `zlote-reguly.md` reguła 3; biura mają `opens_at='08:00'` |
| 13 | REZ-100, reguła 9 - dostęp | ✅ cytat poprawny | `tickets/REZ-100.md`, reguła 9; `RoomsController` nie ma `[Authorize]` |
| 14 | „Tylko `GET /rooms` zwraca nowe pole” | ⚠️ pominięty skutek | Test E2E `../rezerwo-e2e/tests/api-rooms.spec.ts` sprawdza **dokładny** zestaw kluczy sali → przestanie przechodzić |
| 15 | Format porównania `starts_at_utc` | ⚠️ pominięte w planie | Kolumna `TEXT`; Microsoft.Data.Sqlite zapisuje `DateTime` jako `yyyy-MM-dd HH:mm:ss...` (spacja, nie `T`) |

## Ustalenia o `Rezerwo.Finance.Weeks.FinanceWeek` (biblioteka binarna `api/lib/`)

Publiczne metody statyczne (odczyt metadanych):

```text
DateOnly        LocalDay(DateTimeOffset instant, TimeZoneInfo zone)
DateTimeOffset  FollowingMidnightUtc(DateOnly day, TimeZoneInfo zone)
(DateTime, DateTime) Bounds(DateOnly date, TimeZoneInfo zone)
```

Zachowanie zaobserwowane po wywołaniu:

- `LocalDay` - data lokalna chwili, np. `2026-11-29T23:30Z` → Warszawa `2026-11-30`, Lizbona `2026-11-29`.
- `FollowingMidnightUtc(day, zone)` - północ lokalna **po** danym dniu, w UTC (np. Warszawa `2026-11-25` → `2026-11-25T23:00Z`).
- `Bounds(date, zone)` - tydzień finansowy zawierający dany **dzień**: `(poniedziałek 06:00, następny poniedziałek 06:00)` jako **czas lokalny** z `DateTimeKind.Unspecified` - **nie UTC**. Wynik był identyczny dla Warszawy i Lizbony (to godziny ścienne).
  - Wtorek-niedziela → poniedziałek tego tygodnia. Poniedziałek → tydzień od **tego** poniedziałku 06:00, także gdy w rzeczywistości jest poniedziałek 05:30 (wtedy bieżący jest jeszcze poprzedni tydzień).
  - Sprawdzone także na tygodniach ze zmianą czasu (29.03, 25.10) - granice pozostają na 06:00 lokalnie.

Wnioski:

- `Bounds` realizuje regułę tygodnia, ale (a) przyjmuje dzień, a nie chwilę, więc nie obsługuje poniedziałku przed 06:00, (b) zwraca czas lokalny, który trzeba samodzielnie przeliczyć do UTC.
- Bezpieczny sposób użycia:
  ```csharp
  var local = TimeZoneInfo.ConvertTime(now, zone);           // DateTimeOffset w strefie biura
  var day = DateOnly.FromDateTime(local.DateTime);
  var (startLocal, endLocal) = FinanceWeek.Bounds(day, zone);
  if (local.DateTime < startLocal)                             // poniedziałek przed 06:00
      (startLocal, endLocal) = FinanceWeek.Bounds(day.AddDays(-1), zone);
  var startUtc = TimeZoneInfo.ConvertTimeToUtc(startLocal, zone);
  var endUtc = TimeZoneInfo.ConvertTimeToUtc(endLocal, zone);
  ```
- Równoważna alternatywa bez biblioteki: wyliczyć ręcznie (krok 2 oryginału). Wybór do decyzji implementującego; użycie `Bounds` zachowuje jedno źródło reguły w kodzie, ale z korektą dla poniedziałku. W obu przypadkach `DateTime` przekazywany do `ConvertTimeToUtc` musi mieć `Kind = Unspecified` (inaczej `ArgumentException` dla strefy innej niż lokalna/UTC). `Bounds` i `DateTimeOffset.DateTime` zwracają `Unspecified`.
- Uboczne spostrzeżenie (poza zakresem, nie naprawiać w REZ-101): `Availability` buduje `localStart` jako północ lokalną w UTC, a potem `LocalDay` + `FollowingMidnightUtc` - działa poprawnie, bo `LocalDay` zwraca dzień lokalny. Hipoteza z oryginału o „chwili UTC” wynikała z nieznajomości sygnatury.

## Sprzeczności do rozstrzygnięcia (bez zmian względem oryginału + jedna nowa)

1. **Granica tygodnia.** Rozstrzygnięte 2026-12-15: reguła z OpenWiki. Rozbieżność z `../rezerwo-reports/definicje.md` (poniedziałek 00:00) zgłosić właścicielowi reguły przed story „zgodność z raportem tygodniowym”.
2. **Nazwa pola.** `weekly_booking_count` (plan) vs `bookings_in_week` (`../rezerwo-reports/definicje.md`, „Field name in other systems”). Do decyzji.
   Uwaga techniczna: serializacja System.Text.Json z domyślną polityką camelCase zostawia nazwy `snake_case` bez zmian (por. `office_id`, `hourly_rate_minor`), więc nazwa właściwości rekordu = nazwa w JSON.
3. **Dostęp.** REZ-100, reguła 9 vs brak `[Authorize]` na `GET /rooms`. Do decyzji: ukrywać pole dla innych ról, przenieść licznik na trasę chronioną, czy świadomie odłożyć.
4. **NOWE: kontrakt E2E.** `../rezerwo-e2e/tests/api-rooms.spec.ts` wymaga, by każda sala z `GET /rooms` (wywołanie z `X-User-Id: 1`, rola `employee`) miała dokładnie 7 kluczy. Dodanie pola dla wszystkich psuje ten test.
   - Jeśli w pkt 3 wybierzemy ukrywanie pola dla pracownika (np. `JsonIgnore(Condition = WhenWritingNull)` + `int?` ustawiane tylko dla managera biura sali / admina), test E2E przejdzie bez zmian i reguła 9 będzie spełniona.
   - Jeśli pole ma być widoczne dla wszystkich, trzeba zaktualizować test E2E (projekt `rezerwo-e2e`) - wymaga zgody, bo instrukcje warsztatu ograniczają zmiany do kodu aplikacji.

## Kroki implementacji (poprawione)

1. Rozszerz konstruktor: `RoomsController(Db db, TimeProvider time)`. `TimeProvider` jest już singletonem w DI (`Program.cs`), testy podmieniają go na `ApiFactory.Clock`.
2. Pobierz `now = time.GetUtcNow()` raz na żądanie.
3. Rozszerz zapytanie `List` o strefę biura: `SELECT r.id, r.office_id, ..., o.time_zone FROM rooms r JOIN offices o ON o.id=r.office_id WHERE (@officeId IS NULL OR r.office_id=@officeId) AND r.is_active=1` i dodaj `time_zone` do `file sealed record RoomRow`. Kwalifikuj kolumny aliasem `r.` (po JOIN-ie `id` i `name` są niejednoznaczne).
4. Dla każdego występującego `time_zone` (w praktyce każdego biura): `TimeZoneInfo.FindSystemTimeZoneById(zoneId)` (jak w `Availability`), potem granice tygodnia wg sekcji „Ustalenia o `FinanceWeek`” (z korektą dla poniedziałku przed 06:00) i `TimeZoneInfo.ConvertTimeToUtc` - bez stałego offsetu.
5. Zlicz potwierdzone rezerwacje osobno dla każdego biura, np.:
   ```sql
   SELECT b.room_id, COUNT(*) FROM bookings b JOIN rooms r ON r.id=b.room_id
   WHERE r.office_id=@officeId AND b.status='confirmed'
     AND b.starts_at_utc >= @start AND b.starts_at_utc < @end
   GROUP BY b.room_id
   ```
   Parametry `@start`/`@end` przekazuj jako `DateTime` z `Kind=Utc` (np. `startUtc` z `ConvertTimeToUtc` albo `DateTimeOffset.UtcDateTime`, jak w `Availability`). Wtedy Microsoft.Data.Sqlite zapisze je w tym samym formacie tekstowym co `starts_at_utc` i porównanie tekstowe jest poprawne.
   Liczenie po `starts_at_utc` (a nie przecięciu przedziałów) jest celowe: rezerwacja zaczęta przed tygodniem nie wchodzi do licznika.
   Indeks `ix_bookings_room_time(room_id, starts_at_utc, ends_at_utc)` wspiera to zapytanie.
6. Złóż wynik w słownik `room_id → count`; sale bez wpisu dostają `0` (`GetValueOrDefault`). Zliczanie po stronie C# po filtrze wyposażenia nie jest wymagane - filtr wyposażenia zostaje w pamięci jak dziś.
7. Dodaj pole do `Room` w `RoomModels.cs` jako **ostatni** parametr rekordu (nazwa i typ `int` / `int?` zależą od decyzji 2-4) i ustaw je w `RoomsController.List`. Nie zmieniaj `Office`, `RoomRequest` ani `Availability`.
8. Uruchom `./check.sh api` (SDK .NET 10 jest dostępny lokalnie; zwróć uwagę, że restore z prywatnego feedu NuGet może nie działać offline - wtedy zgłosić, a nie obchodzić).

## Kryteria akceptacji / testy (poprawione)

Plik: `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`, NUnit, `ApiFactory` (osobna baza SQLite w `%TEMP%` dla każdej instancji).

- Odpowiedź HTTP czytaj jako `JsonElement[]` (`GetFromJsonAsync<JsonElement[]>`, jak w `HttpSmokeTests`) - bez nowego typu C#.
- Zegar: `app.Clock.AdjustTime(...)`. **Nie** `SetUtcNow` (rzuca przy cofaniu czasu).
- Bezpośredni dostęp do bazy w teście: `new SqliteConnection(...)` do pliku fabryki nie jest dziś wystawiony - najprościej `app.Services.GetRequiredService<Db>().Open()` (`Db` jest publiczny i zarejestrowany jako singleton). Po teście fabryka czyści pule połączeń i usuwa plik.
- Wstawiaj rezerwacje przez Dapper z parametrami `DateTime` (`DateTimeKind.Utc`), **nie** jako literały `'2026-11-23T05:00:00Z'` - format z `T` nie porówna się poprawnie tekstowo z wartościami zapisanymi przez aplikację (`yyyy-MM-dd HH:mm:ss`). Wymagane kolumny `NOT NULL`: `room_id, organizer_id, cost_center_id, title, attendees_count, starts_at_utc, ends_at_utc, status, cost_minor, created_at_utc`. Istniejące FK: użytkownicy 1-12, centra kosztów 1-4. Statusy w danych: `confirmed`, `cancelled`.

### Pułapki w testach wynikające z seeda (`SqliteExtensions.SeedAsync`)

- Seed uruchamia się przy pierwszym `CreateClient()` / dostępie do `Services` i używa **bieżącego** czasu zegara. Kolejność `AdjustTime` vs `CreateClient` zmienia dane seeda.
- Przy domyślnym zegarze (`2026-12-01T09:00Z`) seed tworzy:
  - historię 1-14.11.2026 (sale 1-4, co 10. anulowana) i 4 rezerwacje sali 6 (nieaktywna) 17-20.11;
  - 20 nadchodzących rezerwacji `confirmed` 2-6.12.2026, 09:00-15:00 UTC, po **4 dla każdej z sal 1-5** (Warszawa).
- Scenariusz `2026-11-25T12:00Z` (seed z domyślnym zegarem, potem `AdjustTime`): w tygodniach 23-30.11 (obie strefy) seed nie ma rezerwacji → oczekiwane liczniki = tylko dane z testu. ✅
- Scenariusz `2026-11-30T05:30Z`: tydzień Warszawy `2026-11-30T05:00Z`-`2026-12-07T05:00Z` obejmuje wszystkie 20 nadchodzących rezerwacji seeda → sale 1-5 mają co najmniej 4. Gdyby `AdjustTime` wywołać przed seedem, nadchodzące rezerwacje przesuną się na 1-5.12, ale nadal trafią do tego tygodnia. Rozwiązanie: w teście `DELETE FROM bookings` przed wstawieniem własnych danych **albo** jawnie uwzględnić 4 z seeda w oczekiwanych licznikach. Rekomendacja: `DELETE FROM bookings` (dokładne liczniki niezależne od seeda).

### Przypadki

- Granice dla `2026-11-25T12:00:00Z` (listopad: Warszawa UTC+1, Lizbona UTC+0):
  - Warszawa: `2026-11-23T05:00:00Z` (włącznie) - `2026-11-30T05:00:00Z` (wyłącznie).
  - Lizbona: `2026-11-23T06:00:00Z` (włącznie) - `2026-11-30T06:00:00Z` (wyłącznie).
- Rezerwacja `confirmed` dokładnie na początku tygodnia - liczona; dokładnie na końcu - nieliczona (dla obu biur). Wstawiane bezpośrednio do SQLite (06:00 lokalnie jest poza godzinami 08:00-20:00, reguła 3).
- Rezerwacja zaczęta przed tygodniem i kończąca się w nim - nieliczona.
- Rezerwacja `cancelled` w tygodniu - nieliczona.
- Aktywna sala bez rezerwacji w tygodniu - na liście z `0`. Sala nieaktywna (6, Bzura) - nadal nieobecna.
- `2026-11-30T05:30:00Z`: Warszawa (06:30 lokalnie) w tygodniu od `2026-11-30T05:00:00Z`, Lizbona (05:30 lokalnie) jeszcze w tygodniu od `2026-11-23T06:00:00Z`. To jednocześnie test korekty „poniedziałek przed 06:00” - przy naiwnym `Bounds(LocalDay(now))` Lizbona dostałaby tydzień od 30.11 i test musi to wykryć (np. rezerwacja Lizbony w niedzielę 29.11 liczona = 1).
- Filtry: `?officeId=2` zwraca tylko sale 7, 8, 9 z licznikami; `?equipment=TABLICA` (inna wielkość liter) zwraca sale 1, 2, 3, 8 z licznikami.
- Sprawdzaj dokładne zbiory `id` sal i liczniki per `id`.
- „Tylko `GET /rooms` zwraca nowe pole”: `Room` nie jest używany gdzie indziej (potwierdzone), więc wystarczy brak zmian w innych trasach; opcjonalnie asercja, że `GET /rooms/{id}/availability` nie zawiera pola.
- Jeśli w decyzji 3 pole ma być ukrywane: dodatkowo test dla `X-User-Id: 1` (employee) - brak pola; `7` (manager Warszawy) - pole tylko dla sal biura 1; `9` (admin) - pole dla wszystkich.

## Lista zmian w plikach (poprawiona)

Ścieżki względem katalogu głównego klonu warsztatowego.

### Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomsController.cs`

- Konstruktor `RoomsController(Db db, TimeProvider time)`.
- `List`: JOIN z `offices` po `time_zone`, kolumny z aliasem `r.`; `RoomRow` + `time_zone`.
- Granice tygodnia per biuro: `FinanceWeek.Bounds` z korektą dla poniedziałku przed 06:00 **albo** obliczenie ręczne; zawsze `TimeZoneInfo.ConvertTimeToUtc` z `Kind=Unspecified`. Nie używać `OccupancyWindow.ForOffice`. `FinanceWeek.LocalDay` zwraca `DateOnly` (potwierdzone) - nie traktować go jako chwili UTC.
- Zapytanie zliczające per biuro (`status='confirmed'`, `starts_at_utc >= @start AND < @end`), parametry jako `DateTime` UTC; brak wyniku → `0`.
- `Availability` bez zmian.

### Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomModels.cs`

- Dodaj pole licznika jako ostatni parametr `Room` (nazwa: decyzja 2; `int` lub `int?` + `JsonIgnore(WhenWritingNull)`: decyzja 3/4). `Office` i `RoomRequest` bez zmian.

### Dodaj `repos/rezerwo-app/api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`

- Przypadki z sekcji „Kryteria akceptacji / testy”; `AdjustTime`, `Db` z `app.Services`, `DELETE FROM bookings` przed danymi testowymi, wstawianie przez Dapper z `DateTime` UTC.

### Do decyzji: `repos/rezerwo-e2e/tests/api-rooms.spec.ts`

- Bez zmian, jeśli pole jest ukrywane dla pracownika. W przeciwnym razie dopisać klucz licznika do oczekiwanej listy - wymaga zgody (zmiana poza kodem aplikacji).
