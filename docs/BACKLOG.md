# Backlog — DigitalSorter

Zgłoszenia BL-001–BL-006 zostały zrealizowane, a od BL-007 czekają na realizację. Lista zachowuje historię zadań produktowych; wyniki weryfikacji zrealizowanych zgłoszeń zawiera [raport z 18.10.2026](VALIDATION-2026-10-18.md), a bieżące zachowanie opisują [wymagania](PRODUCT_REQUIREMENTS.md).

## BL-001 — Pokazywanie postępu odczytywania metadanych
**Status: Zrealizowane.** Widoczne wyszukiwanie, licznik odczytu, anulowanie i zakończenie; aktualizacje interfejsu ograniczone do 10/s.

## BL-002 — Szerszy panel wyboru folderów na komputerze
**Status: Zrealizowane.** Szerszy panel desktopowy; na TV przycisk „Źródła” udostępnia panel bez przewijania strony.

## BL-003 — Odtwarzanie części filmów MP4
**Status: Zrealizowane.** Naprawione zakresy danych ukrywane przez CORS Google; wskazany film działa na Web i Philipsie ARM32, również po przewinięciu. Rozróżniono błędy dostępu, sieci i dekodowania.

## BL-004 — Liczba miniatur dopasowana do szerokości paska
**Status: Zrealizowane.** Liczba podglądów reaguje na dostępną szerokość oraz koniec kolekcji.

## BL-005 — Konfiguracja Google Cloud przy łączeniu konta
**Status: Zrealizowane.** Dokumentacja rozróżnia konfigurację administratora, listę testerów i zgodę użytkownika oraz opisuje docelową domenę HTTPS.

## BL-006 — Przyspieszenie wczytywania zdjęć
**Status: Zrealizowane.** Odczyt nagłówków JPEG i trzy równoległe zadania metadanych; podglądy dopasowane do ekranu i przygotowanie następnego zdjęcia w RAM. Pomiary i weryfikacja: [raport](VALIDATION-2026-10-18.md).

## Publikacja na Raspberry Pi za Cloudflare Tunnel

BL-007–BL-010 przygotowują publikację na Raspberry Pi 5 (`arm64`), współdzielonym z innymi usługami, bez otwierania portów routera. Próba z 24.12.2026: obraz zbudował się na urządzeniu bez zmian w kodzie, a dwie niezależne kopie działały za symulowanym tunelem. Nie sprawdzono prawdziwego tunelu, logowania Google, galerii ani TV.

## BL-007 — Konfiguracja Compose dla tunelu
**Status: Do zrobienia.** HTTPS zapewnia tunel, więc wariant dla Raspberry Pi nie używa Caddy ani portów 80/443.

- Usunąć Caddy z tego wariantu. Za tunelem i Caddy wszyscy odwiedzający mieli w próbie wspólny limit parowania; przy bezpośrednim połączeniu z tunelem limity działały osobno.
- Ustawić `Broker__KnownProxies__0` na stały adres kontenera tunelu, spoza puli adresów przydzielanych automatycznie (`ip_range`).
- Usunąć stałą podsieć `172.30.50.0/24`, która uniemożliwia uruchomienie drugiej kopii na tym samym serwerze.
- Trzymać dane w folderze `data/` obok `compose.yaml` zamiast w wolumenie. Kontener musi wtedy działać jako właściciel tego folderu.
- Dodać limit pamięci, system plików tylko do odczytu, ograniczenie uprawnień i `healthcheck`. Obraz nie zawiera `curl` ani `wget`, a `/health` wymaga nagłówka `Host` zgodnego z `AllowedHosts`.

**Gotowe, gdy** za prawdziwym tunelem działają: logowanie Google, zdjęcie, film, parowanie TV, osobne limity dwóch odwiedzających oraz sesja po restarcie.

## BL-008 — Środowiska prod i dev
**Status: Do zrobienia.** Dokumentacja opisuje dziś tylko jeden adres produkcyjny.

| Środowisko | Adres | Folder na serwerze |
|---|---|---|
| prod | `digitalsorter.<domena>` | `/srv/digitalsorter` |
| dev | `digitalsorter-dev.<domena>` | `/srv/digitalsorter-dev` |

- Używać jednego poziomu subdomen. Darmowy certyfikat Cloudflare nie obejmuje adresów takich jak `dev.digitalsorter.<domena>`.
- Każde środowisko ma własny `.env`, klucz szyfrowania, dane i klienta OAuth, najlepiej w osobnym projekcie Google Cloud.
- Ustalić adresy przed pierwszymi użytkownikami. Zmiana wymaga aktualizacji callbacku w Google i ponownego parowania TV.
- Nie zasłaniać dev ekranem logowania Cloudflare Access, jeśli ma działać na TV: aplikacja TV blokuje przejście na inny adres.
- Opisać oba środowiska w [instrukcji wdrożenia](DEPLOYMENT.md).

Zależy od BL-007 i wyboru domeny.

## BL-009 — Wdrażanie na serwer ARM bez otwartych portów
**Status: Do zrobienia.** Workflow `Deploy` buduje obraz `amd64`, który nie uruchomi się na Raspberry Pi, i łączy się z serwerem przez SSH, niedostępne z Internetu.

- Budować na urządzeniu z zatwierdzonego commita; w próbie pierwsze budowanie trwało 2,5 minuty.
- Usunąć lub dostosować `deploy.yml`, żeby nie opisywał niedziałającej drogi.
- Opisać aktualizację, powrót do poprzedniej wersji i kopię danych.

## BL-010 — Aktualizacja bibliotek .NET
**Status: Do zrobienia, przed publikacją.** Budowanie zgłasza ostrzeżenia NU1903 o lukach wysokiej ważności:

| Pakiet | Wersja | Zgłoszenie | Poprawka |
|---|---|---|---|
| `Microsoft.AspNetCore.Components.WebAssembly.Server` | 10.0.13 | [GHSA-g27p-qf6j-c96c](https://github.com/advisories/GHSA-g27p-qf6j-c96c) | od 10.0.14 |
| `Microsoft.Extensions.Validation` | 10.0.13 | [GHSA-rqwp-67g9-2w53](https://github.com/advisories/GHSA-rqwp-67g9-2w53) | od 10.0.16 |
| `Microsoft.Bcl.Cryptography` | 10.0.2 | [GHSA-jhxf-6qff-p2jg](https://github.com/advisories/GHSA-jhxf-6qff-p2jg) | do sprawdzenia |

- Zaktualizować razem pakiety, pliki `packages.lock.json`, `global.json` i obrazy w `Dockerfile`.

**Gotowe, gdy** budowanie nie zgłasza NU1903, a testy z [dokumentacji testowania](TESTING.md) przechodzą.
