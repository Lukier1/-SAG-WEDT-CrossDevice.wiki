# Logowanie do terminala/pliku - co i jak? by Dawid ©

### Co do logów pochodzących bezpośrednio z używanych bibliotek
1. **MALLET:**
  * korzysta z Javowego interfejsu logowania - java.util.logging
  * żeby ujarzmić jego wpisy stworzyłem plik konfiguracyjny, z którego domyślnie będzie ten logger korzystał: `resources/cc.mallet.util.resources/logging.properties` wzięty prosto z githuba MALLETa i zedytowany w ostatniej linijce
  * ostatni wpis w tym pliku: `cc.mallet.topics.ParallelTopicModel.level = OFF` oznacza wyłączenie logowania pochodzące z klasy `ParallelTopicModel`, które jest naszym modelem LDA
  * jeśli chcemy włączyć logowanie z tej klasy zamiast *OFF* ustawiamy inny poziom logowania (*ALL > SEVERE > WARNING > INFO > CONFIG > FINE > FINER > FINEST > OFF*)
2. **MongoDB i Akka:**
  * mongo i Akka korzystają z API *SLF4J*, który może mieć różne backendy logowania -> u nas jest *log4j 1.2*
  * sterowanie poziomami logowania i miejscami docelowymi logów odbywa się za pośrednictwem pliku konfiguracyjnego `resources/log4j.properties`, w którym skonfigurowany jest `rootLogger`, który jest głównym i domyślnym loggerem log4j
  * appender `STDOUT` to konsolowe wyjście `rootLogger`a
  * appender `FILE` to plikowe (określone podaną ścieżką zapisu) wyjście `rootLogger`a 
  * `rootLogger` jest wspólny dla Mongo i Akki!
3. **Stanford NLP**:
  * co prawda Stanford NLP korzysta z *Redwood loggera*, tak w przypadku wpisów do terminala pochodzących z POS taggera i klasyfikatora NER nie są wpisami loggera tylko printami klasy Timing -> pozbycie się tego wymagałoby zmiany kodu źródłowego i rekompilacji biblioteki...

## DevMatchLogger
* klasa z małym API do wypluwania loggerów **log4j** do pliku i/lub stdout w `utils/DevMatchLogger`
* na tę chwilę loggery zostały umieszczone w kluczowych miejscach: `DeviceMatcherApp`, `IDServeActor`, `NLPProxyActor`, `NLPWorkerActor`
* poziomy logowania log4j: `ALL > DEBUG > INFO > WARN > ERROR > FATAL > OFF`
* **polecany sposób użycia:** zadeklarować i zainicjować logger z określonymi parametrami za pośrednictwem pierwszej metody `getLogger()` bezpośrednio w klasie, której działanie chcemy logować, np.:

```
class TwojaKlasa {
  val TO_FILE = true     // flaga zapisu logów do pliku
  val TO_STDOUT = true   // flaga zapisu logów do terminala
  val logger = DevMatchLogger.getLogger("Na przyklad nazwa klasy", log4j.Level.DEBUG, TO_FILE, "nazwa_pliku.log", TO_STDOUT)

  def func(): Unit = {
    logger.debug("debug msg")
    logger.info("normal/info msg")
    logger.warn("warning msg")
    logger.fatal("fatal error msg")
    logger.error("error msg")
  }
```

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

#Tworzenie kolekcji AnonDevice by Szimi ©

###1. Przy włączonym mongod odpalamy w intellishellu mongo skrypt:


`db.DeviceQuery.aggregate(`
	`{`
	  	`$project: {_id: 1, AnonId:1, DeviceId:1 }`
	`},`
	`{`
	  	`$group: { _id: "$DeviceId", AnonId: { $first : "$AnonId" }}`
	`},`
	`{`
	  	`$out: "AnonDevice"`
	`}`
`);`

Stworzy on dodatkową kolekcję o nazwie AnonDevice, z kolumnami: _id i AnonId, odpowiadającymi kolumnom DeviceId i AnonId z kolekcji DeviceQuery.