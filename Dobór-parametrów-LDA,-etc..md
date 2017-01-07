KOLEJNOŚĆ SPRAWDZANIA PARAMETRÓW
--
Sprawdzenie dla pierwszych 1000 urzadzen z bazy:

1. alfa i beta (iteracje=500, tematow=200)
2. liczba iteracji (tematow=200, alfa i beta wyznaczone z (1))
3. liczba tematow (???)
4. dodanie slow ze zbioru 'pozostale'
5. uzupelnienie o hiperonimy i synonimy
6. inne...

LICZBA TEMATOW
--
- uzytkownikow: 87,313
- urzadzen: 223,396

**proponowane liczebnosci: 50, 100, 200, 500, 1000, 2000, 5000**

ALFA I BETA
--
"In practice, a high alpha-value will lead to documents being more similar in terms of what topics they contain. A high beta-value will similarly lead to topics being more similar in terms of what words they contain." (stackoverflow)

ogolnie:
- alfa z zakresu: <10^-6, 10^2>
- beta z zakresu: <10^-4, 10^2>

**dla nas do obadania:**
- niskie alfy
- niskie lub wysokie bety

"Typical value of alpha which is used in practice is 50/T where T is number of topics and value of beta is 0.1 or 200/W , where W is number of words in vocabulary." (stackoverflow)

Griffiths and Steyvers (2004) suggest a value of 50/k (where k is number of topics) for α and 0.1 for δ. (They use δ rather than beta to refer to the other hyperparameter).
[Griffiths TL, Steyvers M (2004). “Finding Scientific Topics.” Proceedings of the National Academy of Sciences of the United States of America, 101, 5228–5235.]

- srednia liczba zapytan na urzadzenie: 100.38
- zapytan: 22,423,897
- srednia liczba urzadzen na uzytkownika: 2.56 (min: 1, max: 3)
- uzytkownikow: 87,313
- urzadzen: 223,396

zalozenia:
- przecietne zapytanie sklada sie z 2-3 slow
- 1 uzytkownik interesuje sie 1-4 roznymi tematami
- na 1 temat sklada sie srednio 10 roznych slow
- pewna czesc slow jest wspoldzielona pomiedzy rozne tematy
- liczebnosc tematow z zakresu: <50,5000>

wielkosc_slownika = <200,100000>

**wtedy:**
- alfa = 50/liczba_tematow = {1, 0.5, 0.25, 0.1, 0.05, 0.025, 0.01}
- beta = 200/wielkosc_slownika = <0.002, 1>

**wybrane konfiguracje do testow:**

- alfa = {0.01, 0.05, 0.1, 0.2} (testowane dla b=0.1)
- beta = {0.002, 0.01, 0.1, 1} (testowane dla a=0.05)

1. alfa = 0.01, beta = 0.1
2. alfa = 0.05, beta = 0.1
3. alfa = 0.1, beta = 0.1
4. alfa = 0.2, beta = 0.1
5. alfa = 0.05, beta = 0.002
6. alfa = 0.05, beta = 0.01
7. alfa = 0.05, beta = 1

### wynik kmin:
- **najlepsze alfa = 0.05 (ew. 0.1)**
- **najlepsze beta = {0.01, 0.002, 0.1, 1.0}**

LICZBA ITERACJI
--
* dla gensima (pythonowa implementacja lda) wartosc domyslna rowna jest 50
* na stronie malleta poleca sie 1000-2000 iteracji

**proponowane wartosci: 50, 500, 1000, 1500, 2000**

### wynik kmin:
zdaje się że wartościowa liczba iteracji dla naszego podejścia to **<50,500>**