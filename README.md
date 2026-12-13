# elektroXsystem Manager 1.2 TEST
Przed aktualizacją eksportuj JSON. Podmień index.html, sw.js, manifest.json i README.md w głównym katalogu repozytorium. Zachowaj ikony. Nie publikuj kopii danych.

Testy: logowanie z zapamiętaniem, ponowne otwarcie, praca offline, automatyczny zapis po STOP i powrocie sieci, konflikt dwóch sesji (ręczny wybór 1/2), usunięcie testowego zlecenia (ręczna synchronizacja i potwierdzenie), ponowny odczyt w czystej sesji. Nie używaj jeszcze danych klientów.

Nie wymaga zmiany schematu przy istniejącej polityce RLS ALL dla właściciela. Sprawdź uprawnienia DELETE i izolację kont. Sesja i dane są przechowywane lokalnie bez dodatkowego szyfrowania; tylko zaufane urządzenie. Nie otwieraj kilku kart tego samego profilu jednocześnie. Synchronizacja nie jest transakcją wielozleceniową; częściowy zapis może wymagać ponowienia i rozstrzygnięcia konfliktu. Usunięcie jest trwałe, zachowaj kopię. Brak synchronizacji w tle po zamknięciu aplikacji. Test składni JS wykonany; testy integracyjne na rzeczywistej bazie pozostają do wykonania.
