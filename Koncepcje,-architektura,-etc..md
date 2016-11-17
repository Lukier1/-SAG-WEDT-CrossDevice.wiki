##Przyporządkowanie kategorii zapytań do urządzeń:

<img src="https://github.com/Lukier1/-SAG-WEDT-CrossDevice/blob/master/koncepcje/ekstrakcja_kategorii_ogolnie.png" width="600">

* można by użyć sytuacji kliknięcia w link (wtedy istnieje *ClickURL*) oraz wartość *ItemRank* do ustalenia wag dla poszczególnych odkrytych kategorii zapytań - tylko jak to dokładnie zrobić? [*ItemRank* (jego wartość) i obecność *ClickURL* może podbić "wagę" danego zapytania (bo prawdopodobnie oznacza, że użytkownik znalazł to, czego szukał)]
* moża wykorzystać *ClickURL*e do wiązania / nadawania podobnych znaczeń zapytaniom, które zawierają różne, mało związane ze sobą termy
* baza *kategorie zapytań* przechowuje listę kategorii/tematów zapytań z ich wagami dla każdego urządzenia, np.:
*{DeviceID: 121, Topics: {'sport': 10%, 'travel': 70%, 'porn': 20%}}*
* co z obsługą i interpretacją nazw własnych?
* jak poprawiać literówki i pozostałe błędy?
* jak poprawnie wyekstrahować sensowne termy z *ClickURL* (najczęściej brak jest jakichkolwiek delimiterów, występują skrótowce, nazwy własne, etc.)?

**Podejścia do analizy fraz wyszukiwania:**
* dobrze byłoby przetestować kilka podejść i ewentualne ich hybrydy (mile widziane u p. Ryżki), stąd **ważne jest dobre zaprojektowanie i zakodzenie całego frameworku**
* **czysta statystyka:** liczenie dystansu (wg wybranej funkcji) między termami, długości zapytań, liczby term, liczby wszystkich/różnych znaków w zapytaniach, entropie, częstotliwości występowania określonych znaków i term, etc.
* **oparcie się na semantyce:** ekstrakcja term, stemming, interpretacja nazw własnych, badanie semantyki i budowanie słownika pojęć/tematów/kategorii zapytań dla urządzeń
* hybrydy: **wybrane statystyki + semantyka**

##Ogólny pogląd na przetwarzanie zapytań i powiązanie urządzeń:

<img src="https://github.com/Lukier1/-SAG-WEDT-CrossDevice/blob/master/koncepcje/przetwarzanie_ogolnie.png" width="600">

* na tym diagramie przedstawiłem jakby sekwencyjność/etapowość przetwarzania: najpierw jest budowanie bazy kategorii zapytań dla każdego z urządzeń, a następnie właściwe przetwarzanie i obliczanie prawdopodobieństw powiązań między urządzeniami na podstawie bazy kategorii stworzonej poprzednio
* ^ powyższe w sumie można też zrównoleglić - skomplikuje to trochę system, ale da więcej pola do popisu przy tworzeniu różnych (specjalizowanych) agentów i protokołów komunikacji między nimi (np. agent liczący powiązania między urządzeniami może wypytywać grupę agentów zajmujących w tym samym czasie się budowaniem bazy kategorii dla nich, etc.)

**Wyświetlania wyniku:**
* wartość *recall*
* wartość *precision*
* wartość *accuracy*
* wartość *specificity*
* liczba *false negatives*
* liczba *false positives*
* liczba *true negatives*
* liczba *true positives*
* lista/graf obliczonych powiązań urządzeń **[wodotrysk]**
* lista/graf prawdziwych powiązań urządzeń **[wodotrysk]**
* podgląd bazy *kategorie zapytań* **[wodotrysk?]**

**Interfejs użytkownika:**
* prosty, może być nawet konsolowy
* wyświetlenie wyniku działania (patrz: wyżej)
* wyświetlenie statusu/postępu działania systemu: cyklicznie lub na żądanie użytkownika
* jakie parametry i dane wyświetlać w statusie działania systemu?
* umożliwienie użytkownikowi ustalenia progu dla "właściwych" powiązań (1-100%) (???)
* jak system jest uruchamiany? Przycisk *Start/Znajdź powiązania* i tyle?
* czy udostępniamy użytkownikowi możliwość "nieinwazyjnego" zatrzymania działania i sprawdzenie rezultatu po zatrzymaniu?

**Bazy danych:**

1. dane ewaluacyjne
2. dane wejściowe
3. baza powiązań między urządzeniami
4. "bazy robocze" wykorzystywane do ekstrakcji i interpretacji zapytań i znajdowania powiązań między urządzeniami:
  1. tematy/kategorie zapytań per urządzenie
  2. statystyki zapytan per urządzenie
  3. etc.

**Zadanie realizowane przez aktorów/agentów:**

1. odczytywanie danych z bazy wejściowej
2. odczytywanie danych ewaluacyjnych
3. odczytywanie bazy powiązań między urządzeniami
4. zapisywanie do bazy powiązań między urządzeniami
5. parsowanie zapytania: tokenizacja, poprawianie literówek i innych błędów
6. parsowanie zapytania: liczenie statystyk zapytania
7. parsowanie zapytania: ekstrakcja i interpretacja nazw własnych
8. liczenie statystyk zapytań danego urządzenia
9. ekstrakcja/interpretacja tematów/kategorii zapytań z tokenów i nazw własnych
10. odczyt/zapis do "baz roboczych"
11. szukanie powiązań między urządzeniami: obliczanie stopnia pokrycia tematów/kategorii zapytań danej pary urządzeń
12. szukanie powiązań między urządzeniami: obliczanie i intepretacja różnic między statystykami zapytań danej pary urządzeń
13. szukanie powiązań między urządzeniami: obliczanie prawdopodobieństwa powiązania między daną parą urządzeń (na podstawie wyników z (11) i (12))
14. (ocena rezultatów: obliczenie FN, TN, FP, TP i metryk)

**Potencjalne grupy aktorów/agentów:**

(każda grupa ma swojego *nadzorcę*, cały system powołuje do życia i kontroluje **główny nadzorca**)

1. parsowanie zapytań urządzeń
2. formułowanie tematów/kategorii zapytań i ich prawdopodobieństw
3. liczenie i porównywanie statystyk dotyczących zapytań urządzeń
4. szukanie powiązań między urządzeniami
5. (liczenie metryk aktualnego rezultatu działania systemu)