# Projet SAG + WEDT


##  Cross-device na podstawie fraz z wyszukiwarki

Cześć tekstowa: Analiza fraz wyszukiwania

Część agentowa: rozproszona architektura dla wielu strumieni danych

**słowa kluczowe:** *probabilistic device matching, predictive modelling, record linkage, cross-device search, query classification, topic modelling, query clustering, query expansion, LDA - Latent Dirichlet Allocation, SLA - Search Log Analysis*

### Harmonogram:

- ~~10.11 - uzgodnienie zakresu i wstępnej koncepcji realizacji~~
- 9.12 - zakończone projektowanie i wybrana platforma implementacji
- 25.01 - krótka (5min) prezentacja wyników podczas wykładu
- 27.01 - oddanie projektu, złożenie sprawozdań


## Wykorzystywany zbiór danych:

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

**False positive (FP)** – incorrect prediction that connection exists between two devices

**True posistive (TP)** – correct prediction that connection exists

**False negative (FN)** - incorrect prediction that connection doesn’t exist

**True negative (TN)** - correct prediction that connection doesn’t exist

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

1. Jak dogadywać się z bazą semantyczną WordNet?
2. Jak użyć wartości atrybutu *ItemRank*? Może nam w czymś pomóc?
3. Jak ogarniać nazwy własne, skrótowce, etc.?
4. Jak ogarniać literówki i błędy ortograficzne?
5. Jak wydobywać właściwe termy i nazwy z *ClickURL*? Będziemy to robić w ogóle?
6. Ile różnych typów agentów? Jaka hierarchia systemu agentowego? Jakie zasady komunikacji i wymiany informacji między nimi?
7. Ile baz danych potrzebujemy? W jakich postaciach/formach? Jakie dane przechowujemy i gdzie?
8. Jak wydajnie liczyć metryki na bieżąco? Jak sprawdzać dotychczasowe wyniki działania systemu z danymi ewaluacyjnymi? W jakiej bazie i jak będziemy trzymać te dane ewaluacyjne?


## TODO:

1. Przygotowanie i analiza zbioru danych:
  1. usunięcie użytkowników z małą ilością zapytań **[zrobione]**
  2. statystyki **[zrobione]**
  3. dołożenie atrybutu *DeviceID* w sensowny sposób **[zrobione]**
  4. wydzielenie zbiorów danych treningowych i testowych
2. Ustalić zakres projektu oraz podstawową funkcjonalność i architekturę:
  1. interfejs użytkownika **[po części zrobione]**
  2. wczytywanie danych i ich przetwarzanie (SQL vs NoSQL; dostęp bezpośredni vs ORM)
  3. część agentowa (czym są wspomniane strumienie danych? jakie funkcje mają mieć poszczególni agenci? ile tych agentów ma być?)
  4. część analizy fraz wyszukiwania (na czym konkretnie ma to polegać?)
  5. część wyszukująca relacje między urządzeniami (model predykcyjny - jaki? jakie algorytmy? jak i jakie cechy wyszczególnić z danych, które by posłużyły temu modelowi?)
  6. wymagania co do ilości przetworzonych danych i wydajności/szybkości działania całego rozwiązania?
3. Wybór technologii, platform i bibliotek.
4. ...