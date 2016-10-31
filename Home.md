# Projet SAG + WEDT


##  Cross-device na podstawie fraz z wyszukiwarki

Cześć tekstowa: Analiza fraz wyszukiwania

Część agentowa: rozproszona architektura dla wielu strumieni danych

**słowa kluczowe:** *probabilistic device matching, predictive modelling, record linkage, cross-device search, query classification, topic modelling, query clustering, query expansion, LDA - Latent Dirichlet Allocation, SLA - Search Log Analysis*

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
* ItemRank – pozycja wybranego linka w liście wyników wyszukiwania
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
**Cross-device: research papers:**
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
* **Cookieless Cross-Device Matching System:**
https://wiki.eecs.yorku.ca/course_archive/2014-15/F/4412/_media/02_-_cookieless_cross-device_matching_system.pdf

**Cross-device: pozostale:**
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

**False positive** – incorrect prediction that connection exists between two devices

**True posistive** – correct prediction that connection exists

**False negative** - incorrect prediction that connection doesn’t exist

**True negative** - correct prediction that connection doesn’t exist

**Część tekstowa: research papers:**
* Behavior-driven Clustering of Queries into Topics:
http://www.lajello.com/papers/cikm11.pdf
* **Similarity Measures for Categorical Data: A Comparative Evaluation:**
http://www-users.cs.umn.edu/~sboriah/PDFs/BoriahBCK2008.pdf
* **Mining Search Topics from a Code Search Engine Usage Log:**
http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.449.5647&rep=rep1&type=pdf
* **Extracting user interests from search query logs: A clustering approach (podejście testowane na zbiorze AOL):**
http://liris.cnrs.fr/Documents/Liris-4685.pdf
* **Techniques for Deep Query Understanding:**
https://arxiv.org/ftp/arxiv/papers/1505/1505.05187.pdf
* **Automatic Classification of Web Queries Using Very Large Unlabeled Query Logs:**
http://ir.cs.georgetown.edu/publications/downloads/a9-beitzel.pdf
* Beyond Click Graph: Topic Modeling for Search Engine Query Log Analysis:
http://www.cs.ust.hk/faculty/wilfred/paper/dasfaa13b.pdf

**Część tekstowa: pozostałe:**
* https://en.wikipedia.org/wiki/Web_query_classification

**Platformy, technologie:**

- Java, Scala, Python
- systemy agentowe: [Java/Scala] Akka, JADEX, JADE, [Python] SPADE, Pykka, Pulsar
- uczenie maszynowe, NLP: [Java/Scala] MLlib, Java-ML, OpenNLP, ScalaNLP, [Python] numpy, scipy, scikit-learn, NLTK, [Java/Scala/Python] xgboost
- różne: GraphX, mongodb, sqlite, MySQL

analiza semantyczna tekstu - biblioteki:
- http://www.nzdl.org/Kea/index.html
- https://github.com/aneesha/RAKE
- https://github.com/ziqizhang/jate

LDA modelling - libraries:
- https://rstudio-pubs-static.s3.amazonaws.com/79360_850b2a69980c4488b1db95987a24867a.html
- http://spark.apache.org/docs/latest/mllib-clustering.html#latent-dirichlet-allocation-lda
- http://www-nlp.stanford.edu/software/tmt/tmt-0.4/
- http://lintool.github.io/Mr.LDA/
- https://databricks.com/blog/2015/03/25/topic-modeling-with-lda-mllib-meets-graphx.html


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