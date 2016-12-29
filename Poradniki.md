# Jak zrobić migrację z sqlite do mongodb by Szimi ©

### I  Wygeneruj CSV z danymi:
1. W terminalu uruchom slite3
2. Podłącz się do bazy murzyna '.open aol_devices.db'
3. Ustaw wyjście na CSV '.mode csv'
4. Ustaw wypisywanie nazw kolumn '.headers on'
5. Ustaw plik do którego wyeksportujesz '.output filename.csv'
6. Zrób query 'select DeviceId, AnonId, Query from AOL_devices;'
7. Czekaj aż sqlite wpisze do pliku

### II Stwórz lokalny serwer mongodb
1. Pobierz mongo dla swojego systemu - na linuxie mint 17.3 nie działa mi mongo dla niego dedykowane z repo, dlatego pobrałem go stad: https://www.mongodb.com/download-center#community  w wesji 3.4.1 dla ubuntu 14.04
2. Rozpakuj
3. W swoim katalogu root utwórz katalog "data/db"
4. Uruchom z terminala binarkę "mongod" w trybie admina
5. Serwer oczekuje na połączenia

### III Przenieś dane
1. Pobierz mongo chefa http://3t.io/mongochef/
2. Uruchom
3. Połącz się z localhostem na porcie 27017
4. Wybierz Import, dalej CSV. Następnie podaj plik, nazwę bazy danych (ja mam po prostu "database") i nazwę kolekcji ("DeviceQuery")
5. Tu coś się psuje, musisz wybrać delimiter jako cokolwiek innego i z powrotem wybrać przecinek. Podgląd na dole musi się zgadzać z formatem danych. Nie zapomnij że nagłówek kolumn powinien pokazywać ich nazwy 
6. Dalej to nie jest ważne
7. Na końcu naciśnij Start Import i bądź bardzo cierpliwy - u mnie zajęło 1h 10min

--