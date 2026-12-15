# REZ-101: mapa wpływu zmiany początku tygodnia

Data: 2026-12-15. Analiza statyczna kodu (bez uruchamiania testów i bez LSP). Kod nie był zmieniany.
Źródła: `.plans/REZ-101.md`, `.plans/REZ-101-changes.md`, `.plans/REZ-101-with-lsp.md`, `.plans/REZ-101-without-lsp.md`, kod w `rezerwo-app`, `../rezerwo-e2e`, `../rezerwo-reports`, `.github/workflows/rooms-ci.yml`.

## Jaka zmiana

| | Dotychczasowa konwencja w kodzie i raportach | Reguła przyjęta dla REZ-101 (OpenWiki, `finance-week`) |
|---|---|---|
| Początek tygodnia | poniedziałek 00:00 czasu lokalnego biura | poniedziałek 06:00 czasu lokalnego biura |
| Koniec (wyłącznie) | następny poniedziałek 00:00 | następny poniedziałek 06:00 |

Obie reguły wyznaczają ten sam tydzień kalendarzowy z dokładnością do **jednego okna: poniedziałek 00:00-06:00 czasu lokalnego**. Różnica ma dwa skutki:

1. **Wybór bieżącego tygodnia.** W poniedziałek między 00:00 a 06:00 lokalnie reguła 06:00 wskazuje jeszcze poprzedni tydzień, reguła 00:00 - już nowy.
2. **Przypisanie rezerwacji.** Rezerwacja zaczynająca się w poniedziałek 00:00-06:00 należy według reguły 06:00 do poprzedniego tygodnia, według reguły 00:00 - do nowego.

Skutek 2 może dotyczyć tylko danych zapisanych z pominięciem walidacji API: `BookingService` (`api/src/Rezerwo.Api/Bookings/BookingService.cs:41-42`, `:119-120`) odrzuca rezerwacje spoza `opens_at`-`closes_at`, a seed ustawia 08:00-20:00 (złota reguła 3).

## Graf zależności (skrót)

```text
OpenWiki finance-week (pon 06:00) ──► REZ-101: RoomsController.List + Room (nowe pole)   [planowane]
                                          │
                                          ├──► rezerwo-e2e/tests/api-rooms.spec.ts (dokładny zestaw kluczy)
                                          ├──► web api-client mapRoom (ignoruje nieznane pola)
                                          └─╳─ rezerwo-reports/raport_tygodniowy.py + definicje.md (pon 00:00)
                                                 └─ REZ-100 Story 1 „zgodność z raportem” wymaga tej samej liczby

Pon 00:00 (bez zmian, nie mogą być użyte przez licznik):
  rezerwo-app: OccupancyWindow.ForOffice, OccupancyCacheKey, BookingExportKey, web occupancyCaption
  rezerwo-e2e: fixtures occupancy-response, admin-kpi, finance-csv, support/ledgerBucket
  rezerwo-reports: raport_tygodniowy._week_bounds, sql/*, exports/finance_partition
```

---

## 1. `rezerwo-app`

### Ustalenia (potwierdzone w kodzie)

| Plik | Symbol | Skutek zmiany początku tygodnia |
|---|---|---|
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs` | `RoomsController.List`, `RoomRow` | **Jedyne miejsce, w którym zmiana działa.** Dziś `List` nie liczy tygodnia ani nie ma `TimeProvider` (konstruktor `RoomsController(Db db)`). Licznik z REZ-101 będzie pierwszym konsumentem reguły 06:00 w API. W poniedziałek 00:00-06:00 lokalnie zwróci liczby z poprzedniego tygodnia. |
| `api/src/Rezerwo.Api/Rooms/RoomModels.cs` | `Room` | Nowe pole (nazwa do decyzji: `weekly_booking_count` / `bookings_in_week`). `new Room(` jest tylko w `RoomsController.List`, więc inne trasy się nie zmienią. |
| `api/src/Rezerwo.Api/Rooms/OccupancyWindow.cs` | `OccupancyWindow.ForOffice` | Liczy tydzień od poniedziałku 00:00 (`ConvertTime(now, zone).Date`, cofnięcie do poniedziałku). Poza testem nikt go nie wywołuje (grep po `api/`). Jeśli licznik go użyje, wyniki będą błędne w oknie pon 00:00-06:00. Bez zmian nadal przechodzi. |
| `api/tests/Rezerwo.Api.Tests/OccupancyWindowTests.cs` | `Office_local_midnight_rotates_the_bucket` | Sprawdza rotację o północy lokalnej (`2026-12-13T23:00:00Z`). Przejdzie, jeśli `OccupancyWindow` zostanie bez zmian. Gdyby ktoś „ujednolicił” go do 06:00, test przestanie przechodzić. |
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs` | `RoomsController.Availability` (`FinanceWeek.LocalDay`, `FinanceWeek.FollowingMidnightUtc`) | Operuje na dobie lokalnej (północ-północ), nie na tygodniu. Zmiana początku tygodnia go nie dotyczy. |
| `api/lib/Rezerwo.Finance.Weeks.dll` | `FinanceWeek.Bounds(DateOnly, TimeZoneInfo)` | Wg `REZ-101-without-lsp.md` (wywołanie przez refleksję) zwraca pon 06:00 - pon 06:00 jako czas lokalny `Unspecified`, a dla poniedziałku przed 06:00 daje tydzień zaczynający się tego dnia. Dziś nieużywane. Przy użyciu w liczniku wymaga korekty dla poniedziałku przed 06:00 i konwersji do UTC. |
| `api/src/Rezerwo.Api/Maintenance/OccupancyCacheKey.cs` | `OccupancyCacheKey.ForOffice` | Kubełek tygodniowy od poniedziałku (epoka `2025-01-06`), na poziomie daty, bez godziny. Brak wywołań w `api/`. Dziś bez wpływu. |
| `api/src/Rezerwo.Api/Billing/BookingExportKey.cs` | `BookingExportKey.Build` | Tydzień ISO (pon 00:00 lokalnie) dla klucza `{office}/{rok}/P{tydzień}`. Brak wywołań w `api/`. Dziś bez wpływu. Rezerwacja z pon 00:00-06:00 dostałaby klucz nowego tygodnia, a licznik liczyłby ją w poprzednim. |
| `api/src/Rezerwo.Api/Bookings/RecurrenceSlot.cs` | `RecurrenceSlot.NextWeeklyOccurrence` | Dodaje 7 dni do daty. Nie zależy od początku tygodnia. |
| `api/src/Rezerwo.Api/Maintenance/MaintenanceService.cs`, `AuditRetention.cs` | `Anonymize`, `AuditRetention` | Okna kroczące (12 miesięcy, 28 dni). „Tygodniowa anonimizacja” (złota reguła 10) jest wywoływana ręcznie (`POST /maintenance/anonymize`). Bez wpływu. |
| `api/src/Rezerwo.Api/Infrastructure/SqliteExtensions.cs` | `SeedAsync` / `InsertBooking` | Wszystkie rezerwacje seeda zaczynają się 09:00-15:00 UTC, czyli nigdy w oknie pon 00:00-06:00 lokalnie (Warszawa, Lizbona). Na danych seeda obie reguły dają te same przypisania rezerwacji. Różnić się może tylko wybór bieżącego tygodnia (gdy `now` wypada w pon 00:00-06:00). |
| `api/tests/Rezerwo.Api.Tests/HttpSmokeTests.cs` | testy `/rooms`, `availability` | Czytają odpowiedź jako `JsonElement` i sprawdzają wybrane pola (`name`, `id`). Nowe pole ich nie psuje. Nie zależą od reguły tygodnia. |
| `web/packages/api-client/src/index.ts` | `ApiRoom`, `mapRoom`, `getRooms` | `mapRoom` buduje `Room` z wybranych pól, więc nowe pole z `GET /rooms` jest ignorowane. Panel nie pokazuje licznika (poza zakresem REZ-101). |
| `web/apps/admin/components/occupancy-caption.ts` | `occupancyCaption` | Podpis zakresu „pon-niedz” liczony z daty biura. Brak importów w `web/`. Dziś bez wpływu. |
| `tickets/REZ-100.md` | Story 1, reguły 6 i 9 | „Później w tym story”: licznik i raport tygodniowy mają pokazywać tę samą liczbę. Przy różnych regułach tygodnia ten wymóg nie będzie spełniony w oknie pon 00:00-06:00 (szczegóły w sekcji 3). |

### Przypuszczenia (niezweryfikowane)

- `OccupancyCacheKey`, `BookingExportKey`, `AuditRetention` i `occupancyCaption` są przygotowane pod przyszłe funkcje (cache obłożenia, eksport, panel). Gdy zostaną podłączone obok licznika, będą liczyć tydzień od północy i pokazywać inne zakresy niż licznik. Brak wywołań stwierdziłem tylko grepem; wywołań przez refleksję lub z zewnętrznych narzędzi nie sprawdzałem.
- `occupancyCaption` użyty kiedyś jako podpis licznika („Rezerwacje w tym tygodniu, 14-20 gru”) w poniedziałek 00:00-06:00 pokaże nowy tydzień, a licznik - stary.
- Zachowanie `FinanceWeek.Bounds` znam tylko z opisu w `REZ-101-without-lsp.md`. LSP (`REZ-101-with-lsp.md`) pokazał samą sygnaturę. Sam tego nie sprawdzałem.
- Dane produkcyjne (`IsProductionSeed`, import, `DbAdmin`) mogą zawierać rezerwacje zaczynające się w pon 00:00-06:00, np. sprzed wprowadzenia walidacji godzin. Nie sprawdzałem tego (zakaz czytania baz).

---

## 2. `rezerwo-e2e`

### Ustalenia (potwierdzone w kodzie)

| Plik | Symbol | Skutek zmiany początku tygodnia |
|---|---|---|
| `tests/api-rooms.spec.ts` | test „GET /rooms zwraca uzgodniony zestaw pól sali” | Sprawdza dokładny, posortowany zestaw 7 kluczy sali. **Nowe pole licznika złamie test** (niezależnie od reguły tygodnia), chyba że pole zostanie ukryte dla `X-User-Id: 1` (`employee`). Projekt `api` jest włączany w `playwright.config.ts` tylko przy ustawionym `REZERWO_API_URL`. |
| `tests/fixtures/occupancy-response.ts` | `occupancyAt`, `occupancyResponse` | Dane opisują regułę północy: dla `occupancyAt = 2026-12-13T23:00:00Z` (pon 14.12 00:00 Warszawa) oczekują `bookings_in_week: 1`, czyli liczona jest tylko rezerwacja `23:00:00Z`. Według reguły 06:00 bieżący jest tydzień `2026-12-07T05:00Z`-`2026-12-14T05:00Z` i obie rezerwacje (`22:59:59Z`, `23:00:00Z`) do niego należą, co daje **2**. Fixture nie pasuje do licznika REZ-101. Żaden spec go nie importuje (grep po `tests/*.ts`), więc dziś żaden test nie spada. Fixture używa nazwy `bookings_in_week`. |
| `tests/fixtures/admin-kpi.json` | `nextGroup`, `nextGroupAt` | Przejście do `2027-P01` o `2027-01-04T00:00:00+01:00` (pon 00:00). Według reguły 06:00 przejście byłoby o 06:00. Format `RRRR-Pnn` odpowiada `BookingExportKey`. Plik nieimportowany przez żaden spec. |
| `tests/fixtures/finance-csv.ts` | `financeCsv` | Wiersze na poziomie daty (`2026-12-07` = poniedziałek, `requestedDate` 10.12 → kubełek 07.12). Nie zależą od godziny. Nieimportowany. |
| `tests/support/booking-summary.ts` | `ledgerBucket` | Poniedziałek tygodnia dla daty biura, bez godziny. Nieimportowany. |
| `tests/fixtures/dashboard-calendar.ts` | `dashboardCalendar.firstDayOfWeek: 1` | Kalendarz zaczyna się od poniedziałku (dzień, nie godzina). Bez wpływu. Nieimportowany. |
| `tests/fixtures/recurring-booking.ts` | `weeklySeries` | Powtarzanie co 7 dni. Bez wpływu. Nieimportowany. |
| `tests/booking.spec.ts`, `tests/admin-rooms.spec.ts` | testy UI | Nie odwołują się do tygodnia ani do nowego pola. Bez wpływu. |

### Przypuszczenia (niezweryfikowane)

- Fixtures `occupancy-response`, `admin-kpi`, `finance-csv` i `ledgerBucket` są przygotowane pod przyszłe testy obłożenia, KPI i eksportu. Jeśli zostaną użyte do sprawdzania licznika z REZ-101 lub jego wersji w UI, `occupancy-response` i `admin-kpi` będą wymagały zmiany oczekiwań (granica 06:00).
- Jeśli w decyzji o dostępie (REZ-100, reguła 9) pole zostanie ukryte dla pracownika, `api-rooms.spec.ts` przejdzie bez zmian. Wynika to z kodu testu, ale nie było uruchamiane.

---

## 3. `rezerwo-reports`

### Ustalenia (potwierdzone w kodzie)

| Plik | Symbol | Skutek zmiany początku tygodnia |
|---|---|---|
| `definicje.md` | sekcje „Week”, „Bookings in a week”, „Field name in other systems” | Definicja: tydzień od pon 00:00 do końca niedzieli w strefie biura. „Other systems that show these same figures should give the same results.” Licznik według reguły 06:00 jest z nią sprzeczny. Wymagana nazwa pola: `bookings_in_week`. |
| `raport_tygodniowy.py` | `_week_bounds` | Granice `datetime.combine(monday, time.min, tzinfo=zone)`, czyli pon 00:00 lokalnie. |
| `raport_tygodniowy.py` | `rows_for_report` | Bieżący tydzień = `now_utc.astimezone(zone).date()`, więc o pon 00:00 lokalnie raport przechodzi na nowy tydzień. **Rozbieżność z licznikiem (wyliczona):** dla danych z `test_report_shows_new_week_at_0030_on_monday_office_time` (rezerwacje `2026-12-11T09:00Z`, `2026-12-14T09:00Z`, `2026-12-15T09:00Z`) i `now = 2026-12-13T23:30Z` (pon 00:30 Warszawa) raport daje **2** (tydzień 14-20.12), a licznik według reguły 06:00 - **1** (tydzień `2026-12-07T05:00Z`-`2026-12-14T05:00Z`). Od pon 06:00 do końca niedzieli oba wskazują ten sam tydzień i przy danych z API dają tę samą liczbę. |
| `raport_tygodniowy.py` | `rows_as_json` | Klucz JSON `bookings_in_week`, czyli kontrakt nazwy pola dla API. |
| `tests/test_raport.py` | `test_report_shows_new_week_at_0030_on_monday_office_time` | Utrwala przejście o pon 00:00 (00:30 to już nowy tydzień). Przechodzi, dopóki raport zostaje przy północy. Przy przejściu raportu na 06:00 **spadnie** (druga asercja dałaby 1 zamiast 2). |
| `tests/test_raport.py` | `test_boundary_and_dst_week_end_are_local_boundaries` | Utrwala granicę pon 00:00 (`2026-12-13T23:00:00Z` poza tygodniem 7.12, `2026-03-29T22:00:00Z` poza tygodniem 23.03). Przy regule 06:00 obie rezerwacje byłyby w tygodniu, więc oba `== 1` zmieniłyby się na 2 i **test spadnie**. |
| `tests/test_raport.py` | pozostałe testy (`cancelled...`, `uses_starts_not_created_at`, `without_active_rooms`, `json_export...`) | Rezerwacje o 09:00 UTC w środku tygodnia albo w poniedziałek po 06:00 lokalnie. Wynik nie zależy od reguły. |
| `sql/manager_digest.sql` | CTE `cutoff`, `date_from` | Poniedziałek tygodnia z `:local_today` na poziomie daty (`booking_day_local`). Nie da się przesunąć granicy na 06:00 bez zmiany źródła (agregat dzienny). Tabela `room_occupancy_day` nie istnieje w migracjach `rezerwo-app`. |
| `sql/room_history.sql` | `strftime('%Y-P%W', booking_day_local)` | Okres według numeru tygodnia SQLite `%W` (tydzień od poniedziałku), na poziomie dnia. Ta sama tabela, której brak w schemacie. |
| `sql/office_utilization.sql` | `date_trunc('week', starts_at_utc AT TIME ZONE office_time_zone)` | Obcina do pon 00:00 lokalnie. Składnia PostgreSQL (`date_trunc`, `::date`), tabela `booking_fact` spoza schematu SQLite aplikacji. |
| `sql/data_freshness.sql` | `seen_last_week` | Okno kroczące 7 dni, bez początku tygodnia. Bez wpływu. |
| `exports/finance_partition.py` | `partition_key`, `_EPOCH = 2025-01-06` | Okres 7-dniowy od poniedziałku, na poziomie daty. `tests/test_export_contract.py` utrwala rotację w poniedziałek (12.01 → `0000`, 13.01 → `0001`). Reguła 06:00 tego nie zmienia, dopóki wywołujący podaje datę. |
| `exports/rolling_activity.py` | `last_week_activity` | Okno kroczące 7 dni. Bez wpływu. |

### Przypuszczenia (niezweryfikowane)

- Pliki `sql/*.sql` nie mają wywołań w żadnym z trzech repozytoriów (grep). Zakładam, że to definicje dla zewnętrznego narzędzia BI albo hurtowni. Jeśli zasilają raporty managera, każdy z nich pokaże tydzień od pon 00:00 i będzie się różnił od licznika tak samo jak `raport_tygodniowy.py`.
- `manager_digest.sql` i `room_history.sql` agregują po dniu lokalnym (`booking_day_local`). Przejście na regułę 06:00 wymagałoby agregatu godzinowego lub dzielenia poniedziałku, a nie tylko zmiany zapytania.
- Jeśli właściciel reguły zdecyduje o ujednoliceniu na 06:00, zmiany w `rezerwo-reports` obejmą co najmniej `definicje.md`, `_week_bounds`, `rows_for_report` (wybór tygodnia dla `now`) i dwa testy wymienione wyżej. Opcja `--tydzien RRRR-MM-DD` (dzień, nie chwila) pozostanie jednoznaczna.

---

## 4. Wyniki testów i CI

### Ustalenia

- `rooms-ci.yml` (Rooms CI) uruchamia tylko `vitest` w `rezerwo-app/web` i `npm test` w `rezerwo-e2e`, bez `REZERWO_API_URL`. Dlatego:
  - `api-rooms.spec.ts` **nie jest uruchamiany w Rooms CI**. Złamany kontrakt kluczy wyjdzie dopiero przy lokalnym uruchomieniu z `REZERWO_API_URL`.
  - Testy .NET (`OccupancyWindowTests`, przyszłe `WeeklyRoomCountTests`) i `pytest` w `rezerwo-reports` **nie są uruchamiane w Rooms CI**. Trzeba je uruchomić lokalnie (`./check.sh api`, `pytest`).
- Testy `vitest` w `web` nie odwołują się do tygodnia ani do nowego pola. Zmiana nie powinna wpłynąć na ich wynik (wniosek z kodu, nie uruchamiane).

### Podsumowanie wpływu na testy przy realizacji REZ-101 zgodnie z planem (reguła 06:00 tylko w liczniku API)

| Test | Wynik bez dodatkowych zmian | Przyczyna |
|---|---|---|
| `rezerwo-e2e/tests/api-rooms.spec.ts` | spadnie (lokalnie z `REZERWO_API_URL`) | nowe pole, nie reguła tygodnia |
| `rezerwo-app/.../OccupancyWindowTests` | przejdzie | `OccupancyWindow` bez zmian |
| `rezerwo-app/.../HttpSmokeTests` | przejdzie | brak zależności od tygodnia i od zestawu pól |
| `rezerwo-reports/tests/test_raport.py` | przejdzie | raport zostaje przy pon 00:00 |
| `rezerwo-reports/tests/test_export_contract.py` | przejdzie | granica na poziomie daty |
| nowy `WeeklyRoomCountTests` | musi pokryć okno pon 00:00-06:00 | przykład z planu: `2026-11-30T05:30:00Z` (Warszawa w nowym tygodniu, Lizbona w starym) |

## 5. Ryzyka i pytania do właściciela reguły

1. **Licznik ≠ raport** w każdy poniedziałek 00:00-06:00 lokalnie (6 h na biuro na tydzień) i dla rezerwacji zapisanych w tym oknie z pominięciem API. Blokuje to późniejszą część REZ-100 Story 1. Trzeba zgłosić przed story „zgodność z raportem tygodniowym” (zgodnie z decyzją uczestnika z 2026-12-15).
2. **Nazwa pola:** `definicje.md`, `rows_as_json` i fixture e2e używają `bookings_in_week`. Plan używa `weekly_booking_count`.
3. **Kontrakt e2e** (`api-rooms.spec.ts`) zależy od decyzji o dostępie (REZ-100, reguła 9).
4. **Nie używać w liczniku** `OccupancyWindow.ForOffice` ani gołego `FinanceWeek.Bounds(LocalDay(now))`. Pierwszy liczy od północy, drugi źle obsługuje poniedziałek przed 06:00.
