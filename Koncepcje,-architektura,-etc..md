##Przyporządkowanie kategorii zapytań do urządzeń:

<img src="https://github.com/Lukier1/-SAG-WEDT-CrossDevice/blob/master/koncepcje/ekstrakcja_kategorii_ogolnie.png" width="600">

* można by użyć sytuacji kliknięcia w link (wtedy istnieje *ClickURL*) oraz wartość *ItemRank* do ustalenia wag dla poszczególnych odkrytych kategorii zapytań - tylko jak to dokładnie zrobić?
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