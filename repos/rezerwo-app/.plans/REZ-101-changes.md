# REZ-101: Lista zmian w plikach

Ścieżki są podane względem katalogu głównego klonu warsztatowego.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomsController.cs`

Wstrzyknij `TimeProvider` do `RoomsController`. Pobierz strefę czasową biura przez projekcję `RoomRow` (join z `offices.time_zone`). Dla każdego biura wyznacz tydzień według reguły z OpenWiki (`openwiki/week-policy.md`, sekcja `finance-week`): od poniedziałku 06:00 czasu lokalnego włącznie do następnego poniedziałku 06:00 wyłącznie. Granice przelicz z czasu lokalnego na UTC przez `TimeZoneInfo.ConvertTimeToUtc` i porównaj z `starts_at_utc` (`>= start`, `< end`, `status='confirmed'`). Nie zakładaj, że `FinanceWeek.LocalDay` zwraca chwilę UTC - to niepotwierdzone (sprawdzić przez LSP). Zaktualizuj istniejący typ odpowiedzi `Room` zwracany przez `List`. Dostęp do pola (REZ-100, reguła 9) - do decyzji, patrz `.plans/REZ-101.md`.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomModels.cs`

Dodaj `weekly_booking_count` do `Room` (nazwa do decyzji: `rezerwo-reports/definicje.md` wymaga `bookings_in_week`). Nie zmieniaj typów używanych przez pozostałe trasy.

## Dodaj `repos/rezerwo-app/api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`

Użyj stałego zegara dla Warszawy i Lizbony. Sprawdź obie granice tygodnia (poniedziałek 06:00 czasu lokalnego, np. Warszawa `2026-11-23T05:00:00Z`, Lizbona `2026-11-23T06:00:00Z`), anulowane rezerwacje, liczniki zerowe i oba filtry sal. Rezerwacje na granicach wstaw bezpośrednio do SQLite, bo wypadają poza godzinami pracy biura.
