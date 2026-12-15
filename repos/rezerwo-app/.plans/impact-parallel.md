# REZ-101: mapa wpływu (analiza równoległa)

Źródło: `.plans/REZ-101-with-lsp.md`. Trzech podagentów (tylko odczyt) przeanalizowało równolegle po jednym projekcie: `rezerwo-app`, `rezerwo-e2e`, `rezerwo-reports`. Bez LSP i bez Dockera. Wcześniejszej analizy (`REZ-101-impact.md`) nie użyto. Uwaga: jedno wyszukiwanie grep agenta `rezerwo-app` zwróciło wiersze z tego pliku; agent ich nie wykorzystał i zawęził kolejne wyszukiwania do `api/` i `web/`.
Stan CI zweryfikowany ręcznie w `.github/workflows/rooms-ci.yml`.

Zmiana: `GET /rooms` dostaje pole int `<pole>` (`bookings_in_week` lub `weekly_booking_count`) – liczbę potwierdzonych rezerwacji ze `starts_at_utc` w tygodniu biura (pon 06:00 lokalnie włącznie → następny pon 06:00 wyłącznie).

## 1. Mapa zależności

```
rezerwo-app/api  RoomsController.List ──► Room (RoomModels.cs) ──► JSON GET /rooms
                 │  (+TimeProvider, +offices.time_zone, +COUNT bookings)
                 │
                 ├──► rezerwo-app/web  api-client: ApiRoom/mapRoom (ignoruje nowe pola)
                 │                     → AdminPage.tsx, BookingPage.tsx
                 ├──► rezerwo-e2e      tests/api-rooms.spec.ts (dokładny zestaw kluczy)
                 └ ─ ► rezerwo-reports brak zależności w kodzie (czyta SQLite bezpośrednio);
                                       zależność semantyczna: definicja tygodnia + nazwa pola
```

| Projekt | Zależność | Rodzaj | Pewność |
|---|---|---|---|
| app/api | `Room` tworzony tylko w `RoomsController.cs:35`; `RoomRow` (`:78`) tylko w `List` | kod | pewne |
| app/api | `FinanceWeek` używany tylko w `Availability` (`RoomsController.cs:61-62`); `OccupancyWindow` tylko w testach | kod | pewne |
| app/api | `TimeProvider` zarejestrowany w `Program.cs:10`; seed (`Program.cs:34`, `SqliteExtensions.cs`) liczy daty od zegara | kod/test | pewne |
| app/api | Brak `PropertyNamingPolicy` → domyślny camelCase; nazwa pola w rekordzie musi być dokładnie w snake_case (jak istniejące) | serializacja | prawie pewne |
| app/web | `web/packages/api-client/src/index.ts:48-52` (`ApiRoom`, `mapRoom`) przepisuje tylko znane pola | kod | pewne |
| app/docs | `README.md:107-111` (`GET /rooms` – „Anyone”), `context/foundation/zlote-reguly.md:11` (reguła 9), `:14` (UTC, ISO 8601) | dokumentacja | pewne |
| e2e | `tests/api-rooms.spec.ts:4-6` (`X-User-Id: 1`), `:14-22` (7 kluczy, posortowane) – jedyny konsument `GET /rooms` | test kontraktu | pewne |
| e2e | Fixture'y z tygodniem o północy/UTC: `fixtures/occupancy-response.ts`, `admin-kpi.json`, `dashboard-calendar.ts`, `support/booking-summary.ts` (`ledgerBucket`) – **nigdzie nieimportowane** | martwy kod | pewne |
| reports | `raport_tygodniowy.py` czyta `rooms`/`offices`/`bookings` z SQLite; pole `bookings_in_week` (`:72`) | semantyka | pewne |
| reports | `definicje.md:5-23` – tydzień od pon 00:00, strefa biura, `confirmed`, chwila startu, nazwa `bookings_in_week` | definicja | pewne |
| reports | `sql/manager_digest.sql`, `sql/room_history.sql`, `sql/office_utilization.sql`, `exports/finance_partition.py` – tydzień po dacie lokalnej/UTC, bez 06:00 | semantyka | pewne |

## 2. Miejsca wymagające zmian

### W zakresie REZ-101

| Plik | Zmiana | W planie? |
|---|---|---|
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs:11` | konstruktor `+ TimeProvider time` (DI bez zmian) | tak |
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs:19-43` | strefy biur, liczniki, przekazanie do `new Room(...)` | tak |
| `api/src/Rezerwo.Api/Rooms/RoomModels.cs:3-11` | `int <pole>` na końcu rekordu (nazwa w snake_case) | tak |
| `api/src/Rezerwo.Api/Rooms/OfficeWeek.cs` (nowy, opcjonalny) | obliczenie granic tygodnia | tak |
| `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs` (nowy) | testy HTTP + jednostkowe | tak |
| `../rezerwo-e2e/tests/api-rooms.spec.ts:14-22` | dopisać klucz: `bookings_in_week` **przed** `capacity` albo `weekly_booking_count` **po** `office_id` | tak |
| `README.md:107-111` | opisać nowe pole / decyzję o dostępie | **nie** |
| Decyzja: obsługa błędnej `offices.time_zone` | dziś `List` nie używa stref; `FindSystemTimeZoneById` może rzucić → 500 dla całej listy | **nie** |

### Poza zakresem – zgłosić / rozważyć

- `rezerwo-reports/definicje.md:7,11`, `raport_tygodniowy.py:20-25`, testy `tests/test_raport.py:43-54,65-75` – granica 00:00 zamiast 06:00. Do decyzji właściciela reguły (wymaga tego już plan).
- `rezerwo-reports/sql/manager_digest.sql`, `sql/room_history.sql` – liczą po dniu lokalnym, nie wyrażą 06:00 bez godziny startu.
- `rezerwo-reports/exports/finance_partition.py` – nazwa sugeruje tydzień finansowy, ale nie ma ani strefy, ani 06:00 (zapytać właściciela).
- `rezerwo-app/api/.../OccupancyWindow.cs:7-10` i `web/apps/admin/components/occupancy-caption.ts:7-12` – tydzień o północy; rozjedzie się z REZ-101, gdy REZ-100 zacznie łączyć te dane w UI.
- `web/packages/api-client/src/index.ts:48` (`ApiRoom`) – nowe pole przyda się w REZ-100 (UI), w REZ-101 niewymagane.
- `context/foundation/zlote-reguly.md` – brak reguły tygodnia 06:00; dopisać, gdy pojawi się drugi konsument.
- `rezerwo-reports`: tabele `room_occupancy_day`, `booking_fact`, `room_source` nie istnieją w `rezerwo-app` (źródło nieznane); `office_utilization.sql` ma składnię PostgreSQL, sprzeczną z `rezerwo-reports/AGENTS.md:3`.

## 3. Luki w testach

### Krytyczne – CI nie uruchomi testów zmiany

`rooms-ci.yml` (sprawdzone) ma tylko dwa joby:
- `unit` – `vitest` dla `web` (`:26`); **testy .NET nie są uruchamiane**, więc `WeeklyRoomCountTests` i `HttpSmokeTests` nie pobiegną w CI.
- `e2e` – `npm test` w `rezerwo-e2e` bez `REZERWO_API_URL` i bez startu API (`:48`); projekt `api` w `playwright.config.ts:23-25` jest wtedy pomijany, więc **`api-rooms.spec.ts` nie pobiegnie w CI**.

Skutek: zielone Rooms CI nie potwierdzi REZ-101. Trzeba lokalnie uruchomić `./check.sh api` i `REZERWO_API_URL=... npm test -- --project api` w `rezerwo-e2e` (oraz opisać to w PR).

### rezerwo-app (testy .NET)

- Błędna lub nieznana `time_zone` – brak testu i decyzji (500 vs pominięcie biura).
- `?officeId=` nieistniejącego biura – brak testu, że wynik to `200 []`.
- Okno pon 00:00–06:00 lokalnie (rezerwacja należy do poprzedniego tygodnia) – brak testu HTTP; jest tylko scenariusz `05:30Z`.
- Tydzień zmiany czasu (25.10.2026, 169 h) – tylko test jednostkowy, bez HTTP.
- Rezerwacja utworzona przez `POST /bookings` (`BookingService`, handler `DateTimeOffset` w `Db.cs:125-128`) – plan wstawia dane tylko ścieżką seeda; brak potwierdzenia, że obie ścieżki dają ten sam format tekstowy daty.
- Kształt odpowiedzi – `HttpSmokeTests.cs:16` sprawdza tylko kod 200; w C# brak testu kluczy.
- Reguła 9 (role) – brak testów, decyzja otwarta.

### rezerwo-e2e

- Po zmianie test sprawdza tylko obecność klucza, nie typ ani wartość. W e2e brak kontroli zegara i danych, więc najwyżej `Number.isInteger(x) && x >= 0`; dokładne wartości tylko w testach .NET.
- Brak testów `officeId` / `equipment` dla `GET /rooms`.
- Tylko użytkownik `employee` – jeśli pole zostanie ukryte dla części ról, test kluczy trzeba rozgałęzić.

### rezerwo-reports

- `tests/test_raport.py` utrwala granicę o północy; brak przypadku 06:00 i biura w Lizbonie.
- Testy używają własnego uproszczonego schematu (`test_raport.py:11-16`) – nie wykryją zmian schematu aplikacji.
- **Brak jakiegokolwiek testu zgodności licznika API z raportem** w trzech projektach. Propozycja (po zrównaniu reguł): ta sama baza i zegar, porównanie `raport_tygodniowy.py --json` z `GET /rooms`, przypadki pon 00:00–06:00 dla obu stref.

## 4. Ryzyka i decyzje

| # | Ryzyko | Pewność | Rekomendacja |
|---|---|---|---|
| 1 | Nazwa pola: `bookings_in_week` obiecuje zgodność z raportem, który liczy od 00:00 – liczby będą się różnić dla rezerwacji pon 00:00–06:00 | pewne | Albo `bookings_in_week` + zgłoszenie rozbieżności przed merge, albo `weekly_booking_count`, dopóki właściciel reguły nie rozstrzygnie. Agent `rezerwo-reports` skłania się ku drugiej opcji; plan – ku pierwszej. Decyzja uczestnika. |
| 2 | Reguła 9: `GET /rooms` publiczne (`README.md:109`, brak `[Authorize]`), licznik będzie widoczny dla wszystkich | pewne | Decyzja przed implementacją (otwarta w planie). |
| 3 | Trzy definicje tygodnia (06:00 w REZ-101; północ w `OccupancyWindow`/`occupancy-caption.ts`; północ w reports) | pewne | Odnotować w PR; zgłosić właścicielowi reguły. |
| 4 | CI nie pokrywa ani .NET, ani e2e API | pewne | Uruchomić lokalnie, opisać w PR. |
| 5 | Format tekstowy `starts_at_utc` (możliwa spacja zamiast `T`) | niepewne | Wstawiać dane testowe tą samą ścieżką co seed; dodać test z `POST /bookings`. |
| 6 | Błędna strefa biura psuje całe `GET /rooms` | pewne (zachowanie `FindSystemTimeZoneById`) | Zdecydować o obsłudze i dodać test. |
| 7 | Wydajność: 1 + N zapytań (N = liczba biur, dziś 2); indeks `ix_bookings_room_time` pasuje | pewne | Ryzyko niskie. |
| 8 | Frontend i inne testy e2e | pewne co do kodu | `mapRoom` ignoruje nowe pola; `booking`/`admin` e2e działają na danych przykładowych – nie złamią się. |
