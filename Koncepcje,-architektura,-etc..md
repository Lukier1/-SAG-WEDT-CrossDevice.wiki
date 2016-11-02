##Przyporządkowanie kategorii zapytań do urządzeń:

<img src="https://github.com/Lukier1/-SAG-WEDT-CrossDevice/blob/master/koncepcje/ekstrakcja_kategorii_ogolnie.png" width="600">

* można by użyć sytuacji kliknięcia w link (wtedy istnieje *ClickURL*) oraz wartość *ItemRank* do ustalenia wag dla poszczególnych odkrytych kategorii zapytań - tylko jak to dokładnie zrobić?
* baza *kategorie zapytań* przechowuje listę kategorii/tematów zapytań z ich wagami dla każdego urządzenia, np.:
*{DeviceID: 121, Topics: {'sport': 10%, 'travel': 70%, 'porn': 20%}}*
* co z obsługą i interpretacją nazw własnych?
* jak poprawiać literówki i pozostałe błędy?
* jak poprawnie wyekstrahować sensowne termy z *ClickURL* (najczęściej brak jest jakichkolwiek delimiterów, występują skrótowce, nazwy własne, etc.)?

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
* lista/graf obliczonych powiązań urządzeń (???)
* lista/graf prawdziwych powiązań urządzeń (???)
* podgląd bazy *kategorie zapytań* (???)

**GUI:**
* proste, czytelne
* interfejs webowy czy okienkowy?
* umożliwienie użytkownikowi ustalenia progu dla "właściwych" powiązań (1-100%)
* przycisk *Start/Znajdź powiązania*
* wyświetlenie statusu/postępu działania systemu (???)
* wyświetlenie wyniku działania (patrz: wyżej)