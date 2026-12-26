# P jak… PWA

Polska gra imprezowa instalowana z Safari na iPhone. Wersja statyczna, bez backendu i bez instalacji narzędzi.

## Publikacja przez GitHub Pages
1. Utwórz publiczne repozytorium na GitHub.
2. Wybierz Add file → Upload files i wgraj **zawartość** tego folderu (nie sam ZIP).
3. Kliknij Commit changes.
4. Wejdź w Settings → Pages.
5. W sekcji Build and deployment wybierz Deploy from a branch, branch `main`, folder `/ (root)`, Save.
6. Po chwili strona będzie dostępna pod adresem `https://TWOJ_LOGIN.github.io/NAZWA_REPO/`.

## Instalacja na iPhonie
Otwórz adres w Safari → Udostępnij → Dodaj do ekranu początkowego.

## Dane
Domyślna talia: `words.json` (903 hasła, żadne nie zaczyna się na P). Zmiany użytkownika są przechowywane w localStorage na danym urządzeniu. PWA buforuje pliki do pracy offline po pierwszym uruchomieniu online.

## Uwaga
To statyczna PWA. Nie ma synchronizacji danych między urządzeniami. Dźwięki i wznowienie rozgrywki po zamknięciu aplikacji nie są częścią tej wersji.
