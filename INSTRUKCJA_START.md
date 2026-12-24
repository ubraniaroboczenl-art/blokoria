# BLOKORIA 1.2 – Android + iPhone (PWA)

## Co jest w paczce
- `index.html` – dotychczasowa gra 3D z wersji 1.1, przygotowana do uruchamiania na Androidzie i iPhonie.
- `manifest.webmanifest` – nazwa, ikona i konfiguracja instalacji na ekranie głównym.
- `service-worker.js` – lokalne przechowywanie podstawowych plików po pierwszym uruchomieniu, także do późniejszej gry solo bez internetu.
- `icons/` – oryginalne ikony dla Androida i iOS.
- `POLITYKA_PRYWATNOSCI_ROBOCZA.md` – szkic informacyjny, nie gotowa polityka dla płatności i reklam.

## Gdzie uruchomić
Ta paczka musi być udostępniona jako zwykła strona WWW z **HTTPS**, żeby dało się ją prawidłowo dodać do ekranu głównego telefonu. Zwykłe otwarcie `index.html` jako pliku lub we wbudowanym podglądzie HTML NIE zapewni instalacji PWA.

### Bezpłatna publikacja przez GitHub Pages (na początek)
1. Zaloguj się do github.com i utwórz **publiczne** repozytorium o nazwie np. `blokoria-test`.
2. W zakładce Code wybierz `Add file` -> `Upload files` i prześlij pliki i foldery z wnętrza paczki, tak aby `index.html` był w katalogu głównym. Możesz przeciągnąć rozpakowane pliki z folderem `icons`.
3. Otwórz `Settings` -> `Pages` -> `Build and deployment` -> `Deploy from a branch` -> gałąź `main` -> folder `/(root)` -> `Save`.
4. Gdy publikacja się zakończy, zobaczysz adres w formacie `https://NAZWA_UZYTKOWNIKA.github.io/blokoria-test/`.
5. Otwórz dokładnie ten adres na telefonie, NIE link do pliku ZIP ani do HTML w ChatGPT.
Uwaga: repozytorium publiczne udostępnia publicznie kod tej prototypowej wersji gry. Nie dodawaj do niego haseł, kluczy API ani prywatnych danych.

### Android
Otwórz adres HTTPS w Google Chrome, menu (⋮) -> `Zainstaluj aplikację` lub `Dodaj do ekranu głównego`. Opcja zależy od przeglądarki.

### iPhone
Otwórz adres HTTPS w Safari, naciśnij `Udostępnij` -> `Dodaj do ekranu początkowego` -> włącz `Otwórz jako aplikację`, jeśli dostępne -> `Dodaj`.

## Co działa, a czego jeszcze nie ma
Działa kod wersji 1.1: budowanie, kopanie, jaskinie/teren, przeciwnicy (komputerowi), skarby, osada, sklep wyłącznie za monety gry, mapa i lokalny zapis. Dodano ikonę PWA, obsługę publikacji HTTPS i eksport/import zapisu do pliku JSON.
**NIE ma jeszcze** prawdziwych graczy online, walk PvP z ludźmi, serwera, kont użytkowników, płatności euro ani aktywnych reklam. To przyszły etap wymagający backendu i dodatkowych testów.

## Zapisy gry
Zapis jest lokalny w konkretnej przeglądarce pod konkretnym adresem. Zapis ze starego podglądu HTML (np. convika.com) NIE przenosi się sam na nowy adres. W tej wersji w menu dodaliśmy `Pobierz zapis` i `Wczytaj zapis`, aby można było przenosić postępy pomiędzy nowymi instalacjami. Nie przechowuj pliku zapisu na publicznym serwerze.

## Testowanie na Windows bez publikacji
Możesz otworzyć plik `index.html` w Chrome i zobaczyć grę (bez instalacji PWA). Aby sprawdzić PWA na komputerze lokalnie, uruchom w folderze `python -m http.server 8000`, a w Chrome wejdź na `http://localhost:8000/`. Uwaga: inne telefony nie połączą się z localhost komputera.

## Koszty
Statyczny prototyp PWA można opublikować bezpłatnie na GitHub Pages. Gra multiplayer później wymaga serwera i budżetu; do App Store będzie wymagana osobna procedura publikacji, a wersja PWA nie jest automatycznie publikowana w App Store lub Google Play.
