# Projet SAG + WEDT


##  Cross-device na podstawie fraz z wyszukiwarki


Cześć tekstowa: Analiza fraz wyszukiwania
Część agentowa: rozproszona architektura dla wielu strumieni danych


### Harmonogram:
10.11 - uzgodnienie zakresu i wstępnej koncepcji realizacji
9.12 - zakończone projektowanie i wybrana platforma implementacji
25.01 - krótka (5min) prezentacja wyników podczas wykładu
27.01 - oddanie projektu, złożenie sprawozdań


## Nasz zbiór danych:
AOL query log: http://jeffhuang.com/search_query_logs.html


## Dane, materiały, wiedza:
Research papers na temat cross-device:
* Characterizing and Supporting Cross-Device Search Tasks: 
http://research.microsoft.com/en-us/um/people/ryenw/papers/wangwsdm2013.pdf
* Cross-device search:
http://research.microsoft.com/en-us/um/people/ryenw/papers/MontanezCIKM2014.pdf
* Cross-Device Tracking: Matching Devices and Cookies:
https://arxiv.org/pdf/1510.01175.pdf
* Supporting Cross-Device Web Search with Social Navigation-Based Mobile Touch Interactions:
http://www2.pitt.edu/~shh69/resources/umap2015-128.pdf
* Predicting the connection between mobile devices and cookies:
http://www.few.vu.nl/nl/Images/werkstuk-nap_tcm243-790677.pdf
* > Cross-device: co to jest, terminologia, etc.:
https://www.crosswise.com/cross-device-learning-center/what-is-a-probabilistic-device-map/
http://assets.tapad.com/tapad-terminology/Tapad-Data-Terminology.pdf


## TODO:
1. ogarnąć jakiś dobry zbiór danych (historia przeglądarki wielu użytkowników z różnych urządzeń/węzłów sieci lub coś podobnego):
pobrać te “najlepsze” z neta
zobaczyć co w tych zbiorach siedzi -> warunkiem “dobrej jakości” zbioru jest zawartość czegoś, co można by wykorzystać jako “frazy wyszukiwania” oraz istnienie danych identyfikujących w jakiś sposób użytkowników/urządzenia (w końcu na jakichś kryteriach ma ten cross-device działać, si?)
2. przeanalizować wybrany zbiór danych:
jakie dane mamy do dyspozycji?
co z nich możemy wywnioskować, jakie relacje z nich skonstruować?
posiadamy frazy/kategorie na których możemy oprzeć mechanizm wyszukiwania?
jak są identyfikowani użytkownicy?
3. ustalić zakres projektu i podstawową funkcjonalność:
jak dany system/aplikacja ma się przysłużyć użytkownikowi? ma tylko pokazać prawdopodobne powiązania między określonymi urządzeniami/użytkownikami (w sensie, że to jest z określonym prawdopodobieństwem ten sam użytkownik) czy też oferować coś więcej? jeśli tak, to co?
na czym konkretnie ma polegać analiza fraz wyszukiwania? budowanie ontologii? generowanie statystyk i powiązań między wyrazami/symbolami? budowanie “wiedzy” z punktu widzenia poszczególnych użytkowników/urządzeń i dokonania analizy porównawczej?
czym są wspomniane strumienie danych? pojedynczymi połączeniami ze źródłem danych (baza nosql, np. dokumentowa, baza relacyjna, ...)? mamy stworzyć jakieś proste API dla źródła danych, którym będzie posługiwał się system agentowy w przetwarzaniu danych?
jakie warunki wydajnościowe/szybkościowe mamy spełnić?
mamy opracować jakieś GUI?
dajemy użytkownikowi systemu/aplikacji możliwość sterowania przepływem (i ilością) danych, ich analizą i pożądanym stopniem (prawdopodobieństwem) powiązania między użytkownikami/urządzeniami?
4. obgadać z Ryżką dotychczasowe kminy, uzupełnić braki, etc.
5. mając już zarys tego, co trzeba zrobić oraz zbiór danych:
ogarnąć framework/bibliotekę dostępu do danych odpowiednią dla naszego zbioru (jego typu/formatu: JSON, XML, HTML, MySQL, ...)
na podstawie założeń wybrać odpowiedni framework dla systemu agentowego i przetwarzania równoległego/rozproszonego
być może też będzie trzeba wykorzystać jakieś biblioteki/frameworki do uczenia maszynowego i pochodnych (klasyfikacja, grupowanie, sieci neuronowe) -> tutaj wiedzie prym Python z całą rzeszą bibliotek takich jak numpy, scipy, scikit-learn i inne bardziej hardkorowe jak theano, caffe, tensorflow, etc.
wybranie powyższych prawdopodobnie będzie determinować język w jakim będziemy kodzić -> pewnie coś z JVMowych technologii (Scala, Java) lub Python; nie sądzę, żeby tutaj C++ był jakoś super pomysłem…
6. z wybranymi platformami i konkretnym już projektem systemu/aplikacji idziemy do Ryżki obgadać temat
7. ustalić konkretny plan działania, zrobić jakiś podział obowiązków, postawić repo
8. kodzić, testować, znowu kodzić, aż się coś urodzi
9. płakać ze szczęścia, że już koniec
10. opijamy

