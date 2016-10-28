# Projet SAG + WEDT


##  Cross-device na podstawie fraz z wyszukiwarki

Cześć tekstowa: Analiza fraz wyszukiwania

Część agentowa: rozproszona architektura dla wielu strumieni danych

**słowa kluczowe:** *probabilistic device matching, predictive modelling, record linkage, cross-device search*

### Harmonogram:

- 10.11 - uzgodnienie zakresu i wstępnej koncepcji realizacji
- 9.12 - zakończone projektowanie i wybrana platforma implementacji
- 25.01 - krótka (5min) prezentacja wyników podczas wykładu
- 27.01 - oddanie projektu, złożenie sprawozdań


## Nasz zbiór danych:

AOL query log: http://jeffhuang.com/search_query_logs.html
-	dane prawdziwych zapytań z okresu 1 marca 2006 – 31 maja 2006 (3 miesiące)
-	dane posortowane po ID użytkowników
-	każda linia odnosi się do zapytania prowadzącego lub nie do kliknięcia w link (i przekierowanie do zadanego adresu URL)
-	657 426 unikalnych ID użytkowników
-	36 389 567 linii danych
-	21 011 340 zapytań
-	7 887 022 próśb o wyświetlenie kolejnej strony wyników wyszukiwań
-	19 442 629 zapytań prowadzących do kliknięcia w link
-	16 946 938 zapytań nieprowadzących do kliknięcia w link

**Format:** {AnonID, Query, QueryTime, ItemRank, ClickURL}
* AnonID – anonimowy ID użytkownika
* Query – zapytanie użytkownika (oczyszczone z większości interpunkcji, tylko małe litery)
* QueryTime – czas (data) wysłania zapytania
* ItemRank – liczba kliknięć w link wyniku danego zapytania (???) <- **A nie przypadkiem pozycja wybranego linka z wyyniku zapytania(Łukasz)**
* ClickURL – adres URL domeny kliniętego wyniku zapytania

**Założenia / obserwacje:**

1. Użytkownik w danym czasie korzysta tylko z 1 urządzenia
2. Zapytania tego samego użytkownika zbliżone czasowo prawdopodobnie pochodzą z tego samego urządzenia
3. Wyekstrahowane słowa kluczowe z linków można wykorzystać do określenia dziedziny poszukiwań danego użytkownika
4. Dane, z których nasza aplikacja będzie korzystała będą formatu: {DeviceID, Query, QueryTime, ItemRank, ClickURL} --> AnonID będzie służyć do testowania poprawności aplikacji

Rodzaje urządzeń z jakich mogłyby być wysyłane zapytania (rok 2016):
- Komputer PC / laptop (~55%)
- Telefon komórkowy (~40%)
- Tablet (~5%)
- Urządzenie ‘wearable’ (smartwatch)
- Telewizor SmartTV
- Konsole do gier
- Inne

**Jak podejść do dołożenia atrybutu DeviceID:**

1. ustalić typy urządzeń i maksymalną liczbę urządzeń na użytkownika (np. {desktop/laptop, telefon, tablet}, maks urządzeń na użytkownika: 3)
2. ustalić rozkład prawdopodobieństw dla wykorzystywanych urządzeń (np. desktop/laptop – 60%, telefon – 35%, tablet – 5%)
3. dla każdego użytkownika wylosować liczbę urządzeń jakimi dysponuje (zakres <1, 3>) - N
4. podzielić zapytania każdego użytkownika na N grup (grupy zapytań względem typu urządzenia danego użytkownika) wg zasad:
  1. zapytania związane z tym samym hasłem i/lub linkiem wysłane w małych odstępach czasu (1-3 minuty) należą do tej samej grupy
  2. najbardziej prawdopodobne jest występowanie większej liczby zapytań w grupie desktop/laptop


**Przydatne statystyki:**

1. Liczba zapytań na użytkownika
2. Liczba urządzeń na użytkownika
3. Liczba wszystkich różnych urządzeń
4. Liczba wszystkich różnych użytkowników
5. Liczba zapytań bez kliknięcia w link
6. Liczba zapytań z kliknięciem w link
7. Liczba różnych linków/URLi w zapytaniach.
8. Liczba różnych dni (dat), w których użytkownik wysyłał jakiekolwiek zapytania.


## Baza wiedzy:
**Research papers:**
* Characterizing and Supporting Cross-Device Search Tasks: 
http://research.microsoft.com/en-us/um/people/ryenw/papers/wangwsdm2013.pdf
* Cross-device search:
http://research.microsoft.com/en-us/um/people/ryenw/papers/MontanezCIKM2014.pdf
* Cross-Device Tracking: Matching Devices and Cookies:
https://arxiv.org/pdf/1510.01175.pdf
* Predicting the connection between mobile devices and cookies:
http://www.few.vu.nl/nl/Images/werkstuk-nap_tcm243-790677.pdf
* An Analysis of Cross-Device Search:
https://www.ml.cmu.edu/research/dap-papers/dap_montanez.pdf
* Cookieless Cross-Device Matching System:
https://wiki.eecs.yorku.ca/course_archive/2014-15/F/4412/_media/02_-_cookieless_cross-device_matching_system.pdf

**Inne:**
* Cross-device - terminologia:
http://assets.tapad.com/tapad-terminology/Tapad-Data-Terminology.pdf
* Demystifying Cross-Device:
https://www.iabuk.net/sites/default/files/white-paper-docs/Adbrain-Demystifying-Cross-Device.pdf

**Metryki (do oceny działania modelu predykcji cross-device):**
* Accuracy, precision, recall:
https://www.crosswise.com/cross-device-learning-center/device-map-accuracy-precision-and-recall/
* https://www.quora.com/How-did-Nielsen-calculate-accuracy-of-Tapad-and-Drawbridge-algorithms
* precyzja, wrażliwość (poprawne wykrycie powiązań):
*precision = true positives / (true positives + false positives)*
* specyficzność (poprawne wykrycie braków powiązań):
*specificity = true negatives / (true negatives + false positives)*
* dokładność (poprawne wykrycie powiązań i braków powiązań):
*accuracy = (true positives + true negatives) / (true positives + true negatives + false positives + false negatives)*
* zasięg, skala: *recall = true positives / (true positives + false negatives)*
* najbardziej reprezentatywnymi z powyższych są: precision, specificity i recall

False positive – incorrect prediction that connection exists between two devices

True posistive – correct prediction that connection exists

False negative - incorrect prediction that connection doesn’t exist

True negative - correct prediction that connection doesn’t exist


**Do części tekstowej projektu:**
* https://pdfs.semanticscholar.org/30fd/857fc874e587f0c653d5b1853d7fa0d4b490.pdf
* https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/HassanEMNLP2013.pdf
* http://sifaka.cs.uiuc.edu/czhai/pub/sigir05-if.pdf
* https://en.wikipedia.org/wiki/Web_query_classification
* http://www.aclweb.org/anthology/W10-3901
* https://people.cs.umass.edu/~yanlei/publications/vldb00.pdf
* https://arxiv.org/ftp/arxiv/papers/1505/1505.05187.pdf
* http://it4bi.univ-tours.fr/it4bi/medias/pdfs/Query-Understanding.pdf

**Platformy, technologie:**

- Java, Scala, Python
- systemy agentowe: [Java/Scala] Akka, JADEX, [Python] SPADE, Pykka
- uczenie maszynowe, NLP: [Java/Scala] MLlib, Java-ML, OpenNLP, ScalaNLP, [Python] numpy, scipy, scikit-learn, NLTK, [Java/Scala/Python] xgboost
- różne: GraphX, mongodb, sqlite

## Problemy, wyzwania, rzeczy do ustalenia...

1. Jaki konkretnie mamy cel do zrealizowania? Jak dany aplikacja ma się przysłużyć użytkownikowi? Ma tylko pokazać prawdopodobne powiązania między określonymi urządzeniami/użytkownikami (w sensie, że to jest z określonym prawdopodobieństwem ten sam użytkownik) czy też oferować coś więcej? Jeśli tak, to co?
2. Jak użyć wartości atrybutu *ItemRank*? Może w czymś pomóc?
3. Z jaką minimalną liczbą zapytań bierzemy użytkowników pod lupę?
4. Jak zorganizować wygenerowanie dodatkowego atrybutu **DeviceID**?
  1. W jakiś szybki (czyli pewnie zautomatyzowany sposób) trzeba to zrobić – jaki?
  2. Dane po tym powinny mieć jakiś sens (np. nie powinniśmy dopuścić do sytuacji, że kolejne zapytania tego samego użytkownika w odstępie pojedynczych sekund są wysyłane z różnych urządzeń, etc.) – jak to utrzymać?
  3. Ile maksymalnie dopuszczamy dla każdego użytkownika urządzeń?
  4. Jak w prosty sposób urozmaicić przyporządkowywanie urządzeń do użytkowników (w sensie, żeby różni użytkownicy mieli różną liczbę urządzeń, jednocześnie utrzymując jakiś ustalony rozkład proporcji desktop/mobile…)?
5. Jak ma przebiegać analiza fraz wyszukiwania? Co należy zrobić, czego potrzebujemy? Budowanie ontologii, bazy wiedzy na podstawie sparsowanych term? Zaprzęgnąć tutaj jakieś uczenie maszynowe / grupowanie / statystyki?
6. Jak wyodrębnić z dostępnych danych odpowiednie cechy, na których wybrany model predykcyjny mógłby trenować?


## TODO:

1. Przygotowanie i analiza zbioru danych:
  1. usunięcie użytkowników z małą ilością zapytań
  2. statystyki
  3. dołożenie atrybutu *DeviceID* w sensowny sposób
  4. wydzielenie zbiorów danych treningowych i testowych
2. Ustalić zakres projektu oraz podstawową funkcjonalność i architekturę:
  1. interfejs użytkownika
  2. wczytywanie danych i ich przetwarzanie (SQL vs NoSQL; dostęp bezpośredni vs ORM)
  3. część agentowa (czym są wspomniane strumienie danych? jakie funkcje mają mieć poszczególni agenci? ile tych agentów ma być?)
  4. część analizy fraz wyszukiwania (na czym konkretnie ma to polegać?)
  5. część wyszukująca relacje między urządzeniami (model predykcyjny - jaki? jakie algorytmy? jak i jakie cechy wyszczególnić z danych, które by posłużyły temu modelowi?)
  6. wymagania co do ilości przetworzonych danych i wydajności/szybkości działania całego rozwiązania?
3. Wybór technologii, platform i bibliotek.
4. ...