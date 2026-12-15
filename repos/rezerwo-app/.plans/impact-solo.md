# REZ-101: analiza wpływu (solo, jeden wątek)

Podstawa: `.plans/REZ-101-with-lsp.md` (reguła tygodnia: poniedziałek 06:00 → poniedziałek 06:00 w strefie biura, liczy się `starts_at_utc`, tylko `status='confirmed'`).
Zakres przeglądu: `rezerwo-app` (API + web), `rezerwo-e2e`, `rezerwo-reports`, `.github/workflows/rooms-ci.yml`. Bez podagentów, bez LSP, bez czytania baz.
Nazwa pola nadal otwarta - w tekście `<pole>` (rekomendacja planu: `bookings_in_week`).

## 1. Podsumowanie

| Projekt | Wpływ | Zmiana wymagana w REZ-101 |
|---|---|---|
| `rezerwo-app/api` | Bezpośredni: kontrakt `GET /rooms`, nowe zapytanie, `TimeProvider` w kontrolerze | Tak |
| `rezerwo-app/web` | Pośredni: `mapRoom` odrzuca nieznane pola | Nie (panel to osobne zadanie) |
| `rezerwo-e2e` | `api-rooms.spec.ts` sprawdza dokładny zestaw kluczy | Tak (1 plik) |
| `rezerwo-reports` | Semantyczny: inna granica tygodnia niż `definicje.md` | Nie w kodzie; zgłoszenie rozbieżności |
| Rooms CI | Nie uruchamia testów .NET ani projektu `api` w Playwright | Nie zmieniać (poza zakresem), ale to główna luka |

## 2. Mapa zależności

```
GET /rooms ─► RoomsController.List(Db, +TimeProvider)
              ├─ rooms (is_active, office_id, equipment JSON)        [bez zmian]
              ├─ offices.time_zone ─► TimeZoneInfo.FindSystemTimeZoneById   [nowe]
              ├─ bookings(room_id, starts_at_utc TEXT, status)       [nowe zapytanie]
              │    └─ indeks ix_bookings_room_time(room_id, starts_at_utc, ends_at_utc)
              └─ Room (RoomModels.cs) ─► JSON ─┬─ web/packages/api-client mapRoom (ignoruje nowe pole)
                                               ├─ rezerwo-e2e/tests/api-rooms.spec.ts (dokładne klucze!)
                                               └─ HttpSmokeTests (status 200, Tejo po nazwie)
Program.cs: TimeProvider.System (singleton) ─ testy: ApiFactory.Clock (FakeTimeProvider)
Seed: SqliteExtensions.SeedAsync(time) - dane zależne od zegara w chwili startu hosta
Reguła tygodnia ─► OpenWiki finance-week (06:00)  ≠  rezerwo-reports/definicje.md (00:00)
```

Ustalenia z kodu:

- `Room` powstaje tylko w `RoomsController.List`; `AdminRoomsController` zwraca `new { id }`. Dodanie pola nie zmienia innych tras.
- Nazwy właściwości rekordu są w snake_case i domyślna polityka camelCase ASP.NET ich nie zmienia (zmienia tylko pierwszą literę). Pole w rekordzie trzeba nazwać dokładnie `<pole>` w snake_case, inaczej kontrakt rozjedzie się z resztą obiektu.
- `RoomsController` już importuje `Rezerwo.Finance.Weeks` (używa go `Availability`). Nie usuwać `using` przy refaktorze; licznik ma nie korzystać z `FinanceWeek` (plan, wiersz 3).
- `OccupancyWindow` i `Maintenance/OccupancyCacheKey` nie są używane w `src` (tylko `OccupancyWindowTests`). Oba liczą tydzień od północy / od epoki 2025-01-06 - nie nadają się do licznika i nie trzeba ich zmieniać. Nie podpinać cache: wymaganie 4 REZ-100 (stan nie starszy niż minuta) spełnia liczenie przy każdym żądaniu.
- Zapisy dat: seed (`InsertBooking`), `BookingService.Create/Update` i `Availability` przekazują do Dappera `DateTime` UTC (`.UtcDateTime`). Wszystkie ścieżki zapisu są więc spójne, a porównanie tekstowe `starts_at_utc >= @start` działa, jeśli granice też pójdą jako `DateTime` UTC. Format zapisu Microsoft.Data.Sqlite (z tego, co wiem, `yyyy-MM-dd HH:mm:ss.FFFFFFF`) nie był sprawdzany w bazie - przyjmuję go z pamięci, warto potwierdzić testem przez `POST /bookings` (pkt 5.4).
- Statusy w kodzie: tylko `confirmed` i `cancelled`. Story 2 epiku zapowiada rezerwacje „czekające na akceptację” - filtr `status='confirmed'` (a nie `status<>'cancelled'`) jest bezpieczniejszy na przyszłość, bo nowy status nie wpadnie do licznika bez decyzji.
- Reguła 3 (godziny 08:00-20:00 lokalnie) jest egzekwowana tylko w `BookingService`. Rezerwacje testowe o 05:00-06:00 lokalnie trzeba wstawiać bezpośrednio do SQLite (zgodnie z planem).

## 3. Miejsca wymagające zmian

### rezerwo-app/api (wymagane)

| Plik | Zmiana | Uwagi |
|---|---|---|
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs` | konstruktor `(Db db, TimeProvider time)`; pobranie stref biur; zliczenie rezerwacji per biuro; dołączenie licznika (domyślnie 0) | DI bez zmian (`Program.cs:10`). Puste `officeId` dla nieistniejącego biura → pusta lista, bez wyjątku. |
| `api/src/Rezerwo.Api/Rooms/RoomModels.cs` | `int <pole>` na końcu `Room` | Jedyny konstruktor `Room` to `List`. |
| `api/src/Rezerwo.Api/Rooms/OfficeWeek.cs` (nowy, opcjonalny) | czysta funkcja `(now, zone) → (startUtc, endUtc)` | Umożliwia test jednostkowy jak `OccupancyWindowTests`. |
| `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs` (nowy) | testy HTTP + jednostkowe | Szczegóły w sekcji 5. |

Bez zmian: migracje (schemat wystarcza, indeks `ix_bookings_room_time` pokrywa `room_id + starts_at_utc`), `Billing`, `AdminRoomsController`, `availability`, seed.

### rezerwo-app/web (bez zmian w REZ-101)

- `web/packages/api-client/src/index.ts`: `ApiRoom`/`mapRoom` przepisują wybrane pola, nowe pole zostanie odrzucone. Nic się nie zepsuje (`index.test.ts` porównuje zmapowany obiekt). Zadanie „panel managera” musi dodać pole do `ApiRoom`, `Room`, `mapRoom` i `sampleRooms`.
- `AdminPage.tsx` - kolumny tabeli sprawdza `admin-rooms.spec.ts`; zmiana kolumn dopiero w zadaniu panelu.

### rezerwo-e2e (wymagane)

- `tests/api-rooms.spec.ts`: dopisać `<pole>` do posortowanej listy kluczy. `bookings_in_week` trafi na **pierwszą** pozycję (przed `"capacity"`), `weekly_booking_count` na ostatnią.
- `tests/fixtures/occupancy-response.ts`: nie jest importowany przez żaden test (martwy fixture). Opisuje inną odpowiedź (occupancy) z granicą o północy. Nie zmieniać w REZ-101; odnotować w PR jako niespójny z regułą 06:00.
- `booking.spec.ts`, `admin-rooms.spec.ts`: działają na trybie UI; nowe pole ich nie dotyczy.

### rezerwo-reports (bez zmian w kodzie)

- `raport_tygodniowy.py::_week_bounds` liczy od poniedziałku 00:00; `definicje.md` mówi to samo i wymaga, by „inne systemy” dawały te same wyniki i używały nazwy `bookings_in_week`.
- `sql/*.sql` i `exports/*` nie czytają API ani tabeli `bookings` w sposób zależny od REZ-101 (operują na innych źródłach: `room_occupancy_day`, `booking_fact`, `room_source`). Bez wpływu.
- Do zrobienia poza kodem: zgłosić właścicielowi reguły rozbieżność 00:00 vs 06:00 przed story „zgodność z raportem tygodniowym”.

## 4. Gdzie API i raport faktycznie się rozjadą

Przy regule 3 (rezerwacje tylko 08:00-20:00) żadna poprawna rezerwacja nie zaczyna się między poniedziałkiem 00:00 a 06:00, więc **dla tego samego tygodnia liczby będą zgodne**. Różnica jest w tym, **który tydzień jest „bieżący”**:

- W poniedziałek między 00:00 a 06:00 czasu biura API pokazuje jeszcze poprzedni tydzień, raport (bez `--tydzien`) już nowy.
- Rozbieżność wystąpi też dla danych wstawionych z pominięciem `BookingService` (import, ręczne poprawki, `prod.db` seed - seed używa 09:00-15:00 UTC, więc go to nie dotyczy).

To warto wpisać w PR i w zgłoszeniu do właściciela reguły - to konkretny, obserwowalny skutek, a nie tylko różnica w dokumentacji.

## 5. Luki w testach

### 5.1 CI nie sprawdza zmiany (najważniejsze)

`.github/workflows/rooms-ci.yml` uruchamia tylko `vitest` w `web` i `npm test` w `rezerwo-e2e`. Nie uruchamia `dotnet test`, a projekt Playwright `api` istnieje tylko przy ustawionym `REZERWO_API_URL` (`playwright.config.ts`), którego CI nie ustawia. Skutek:

- zielone **Checks** na PR nie mówią nic o REZ-101 - ani testy C#, ani `api-rooms.spec.ts` się tam nie wykonają;
- jeśli zapomnimy o `api-rooms.spec.ts`, CI tego nie wyłapie.

Zalecenie: przed oddaniem uruchomić lokalnie `./check.sh api` oraz `api-rooms.spec.ts` z `REZERWO_API_URL` wskazującym działające API; w opisie PR zaznaczyć, że CI tego nie pokrywa. Zmiany workflow są poza zakresem (zasada: zmieniać wyłącznie kod aplikacji).

### 5.2 Kontrakt e2e sprawdza tylko klucze

`api-rooms.spec.ts` nie sprawdza typu ani wartości. Warto dopisać: `<pole>` jest liczbą całkowitą `>= 0` dla każdej sali.

### 5.3 Test zmiany czasu w planie wskazuje zły tydzień

Plan proponuje „tydzień zmiany czasu (np. 26.10.2026)”. Zmiana czasu w UE w 2026 jest w niedzielę 25.10, więc tydzień zaczynający się 26.10 ma stały offset. Tydzień, w którym offset się zmienia, to **19.10 06:00 - 26.10 06:00**:

- Warszawa: start `2026-10-19T04:00:00Z` (UTC+2), koniec `2026-10-26T05:00:00Z` (UTC+1) - tydzień ma 169 h.
- Lizbona: start `2026-10-19T05:00:00Z` (UTC+1), koniec `2026-10-26T06:00:00Z` (UTC+0).
- Wiosną: tydzień 23.03 06:00 - 30.03 06:00 (zmiana 29.03.2026), 167 h.

Test jednostkowy powinien sprawdzić te granice, a także że `previous.End == current.Start` przy rotacji (wzorzec z `OccupancyWindowTests`).

### 5.4 Wszystkie przypadki brzegowe przez bezpośredni zapis

Plan wstawia wszystkie rezerwacje testowe przez Dapper. To konieczne dla granic 05:00/06:00Z, ale nie sprawdza prawdziwej ścieżki zapisu. Dodać przynajmniej:

- rezerwację przez `POST /bookings` (w godzinach pracy) → licznik sali +1;
- jej anulowanie przez API → licznik wraca. To pokrywa spójność formatu daty bez czytania bazy.

### 5.5 Tani test na domyślnym seedzie

Przy domyślnym zegarze `2026-12-01T09:00:00Z` (wtorek) bieżący tydzień Warszawy to `2026-11-30T05:00Z` - `2026-12-07T05:00Z`. Seed wstawia 20 rezerwacji 2-6.12 (po 4 na sale 1-5), historyczne są z 1-14.11, Bzura 17-20.11. Oczekiwane: sale 1-5 → 4, sale 7-9 → 0, sala 6 nieobecna. Test bez `AdjustTime` i bez dodatkowych insertów - szybki dowód, że licznik działa end-to-end. (Wartości wyliczone z kodu seeda, nie uruchomione.)

### 5.6 Brakujące przypadki filtrów

- `?officeId=999` (nieistniejące biuro) → `200` i pusta lista, bez wyjątku przy rozwiązywaniu stref.
- `?equipment=nieistnieje` → pusta lista.
- `?officeId=1&equipment=tablica` - kombinacja filtrów z licznikami.

### 5.7 Dostęp (reguła 9 REZ-100) - brak testów, bo brak decyzji

Dziś `GET /rooms` jest bez `[Authorize]`, smoke i e2e wołają go jako pracownik (`X-User-Id: 1`). Reguła 9 mówi, że pracownik nie widzi liczników także przez API. Jeśli REZ-101 wyjdzie bez kontroli dostępu, PR musi to jawnie odnotować. Jeśli z kontrolą - test macierzy: pracownik, manager innego biura, manager biura sali, admin (wzorzec `AdminRoomsController.AllowedOffice`), oraz sprawdzenie, że `api-rooms.spec.ts` (pracownik) nadal ma sensowne oczekiwania.

### 5.8 Kolejność seeda i zegara

Potwierdzam ryzyko z planu (wiersz 9): seed uruchamia się przy pierwszym `CreateClient()` z bieżącym czasem `Clock`. Każdy test cofający zegar musi najpierw utworzyć klienta. Warto mieć w klasie testowej helper, który to wymusza, zamiast polegać na kolejności w każdym teście.

### 5.9 Regresje do potwierdzenia

- `HttpSmokeTests` (obie metody) - tylko status 200 i wyszukanie Tejo po nazwie; powinny przejść bez zmian.
- `OccupancyWindowTests` - bez zmian.
- `web` vitest (`index.test.ts`, `booking.test.tsx`) - bez zmian, bo `mapRoom` odrzuca pole.

## 6. Ryzyka

| Ryzyko | Prawdopodobieństwo | Skutek | Ograniczenie |
|---|---|---|---|
| Zapomniana aktualizacja `api-rooms.spec.ts` | średnie | e2e API czerwone przy pierwszym uruchomieniu z `REZERWO_API_URL`; CI nie ostrzeże | zmiana w tym samym PR, uruchomienie lokalne |
| Granice tygodnia ze stałym offsetem zamiast `ConvertTimeToUtc` | średnie | błąd o 1 h w tygodniach zmiany czasu | test 5.3 |
| Literały ISO z `T`/`Z` w testach | średnie | złe wyniki porównania tekstowego na granicach | parametry `DateTime` UTC, test 5.4 |
| Nazwa pola niezgodna z `definicje.md` | zależy od decyzji | koszt zmiany kontraktu przy story „zgodność z raportem” | decyzja przed implementacją |
| Brak kontroli dostępu wbrew regule 9 | wysokie, jeśli odłożone | wyciek statystyk do pracowników przez API | decyzja + wpis w PR lub testy 5.7 |
| Rozbieżność „bieżącego tygodnia” w poniedziałek 00:00-06:00 | pewne przy obecnych definicjach | API i raport pokazują różne tygodnie | zgłoszenie właścicielowi reguły (sekcja 4) |

## 7. Decyzje potrzebne przed implementacją

1. Nazwa pola (`bookings_in_week` vs `weekly_booking_count`) - wpływa też na pozycję w `api-rooms.spec.ts`.
2. Reguła 9: kontrola dostępu w REZ-101 czy świadome odłożenie z wpisem w PR.
3. Czy dodajemy testy z 5.4-5.6 ponad zakres planu (rekomendacja: tak, są tanie).
