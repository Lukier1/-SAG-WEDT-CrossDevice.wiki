# **Tu wklejamy propozycje rozwiązań poszczególnych problemów**

## 1. Jak zorganizować wygenerowanie dodatkowego atrybutu DeviceID?

**Kmina Dawida:**

1. ustalić typy urządzeń i maksymalną liczbę urządzeń na użytkownika (np. {desktop/laptop, telefon, tablet}, maks urządzeń na użytkownika: 3)
2. ustalić rozkład prawdopodobieństw dla wykorzystywanych urządzeń (np. desktop/laptop – 60%, telefon – 35%, tablet – 5%)
3. dla każdego użytkownika wylosować liczbę urządzeń jakimi dysponuje (zakres <1, 3>) - N
4. podzielić zapytania każdego użytkownika na N grup (grupy zapytań względem typu urządzenia danego użytkownika) wg zasad:
  1. zapytania związane z tym samym hasłem i/lub linkiem wysłane w małych odstępach czasu (1-3 minuty) należą do tej samej grupy
  2. najbardziej prawdopodobne jest występowanie większej liczby zapytań w grupie desktop/laptop

**Rozwiązanie wg Szimiego:**

Po pierwsze skoro wybieramy userów z wiecej niż 100 wpisami, to załóżmy, że muszą oni mieć conajmniej dwa urządzenia.  
Liczbę urządzeń proponuję uzależnić od liczby wpisów użytkownika.

4.1 Rozwiązania możliwe z poziomu języka SQL:  
    4.1.1 Wpisy dotyczące przechodzenia na inne strony z poziomu listy wyszukanych stron przez przeglądarkę:  
            - Te samo **Query**  
            - Ten sam **timestamp**  
            - W przypadku przejścia na następną stronę: przy takim samym **Query** następny **Timestamp** w kolejności  
    4.1.2 **Czas** - wpisy z tego samego urządzenia powinny być skupione w jednym okresie czasu: 
            - Jeśli odstęp pomiedzy kolejnymi wpisami różni się o X (np. 3,5 h) to można sądzić że pochodzą one z jednego urządzenia  
    4.2.1 **Czas** - wpisy z urządzeń mobilnych najprawdopobniej pojawią się w:  
            - godzinach nocnych (23-3)  
            - godzinach porannych w drodze do pracy (6:30-8:00)  
            - popoludniowych przy powrocie z pracy  
            
4.2 Rozwiązania wymagające przetwarzania danych przez program:  
    4.2.1 (4.1.2) **Czas** - wpisy z tego samego urządzenia powinny być skupione w jednym okresie czasu:  
            - obliczać skupienie wpisów w danym okresie czasu (1 h) i na podstawie tego stwierdzać: jeśli dużo (względnie) w ciągu jednej godziny, mało (względnie) w ciągu następnych (conajmniej jednej), lecz w kolejnej znowu dużo - to może to oznaczać zmianę urządzenia  
    4.2.2 Powiązanie słów z **Query** różnych wierszy:  
            - Jeśli wyraz z **Query** pierwszego wiersza wystąpił w **Query** następnego (w sensie kolejnego **timestamp**) to można sądzić że to te samo urządzenie  
            
4.3 Rozwiązania wymagajace analizy semantycznej  
    4.3.1 (Tylko propozycja, luźne podejście) Są pewne **frazy** typowe dla urządzeń, przykładowo:  
            - {linux, debian, ubuntu} - zapewne z linuxa  
            - w dzisiejszych czasach jeśli url zaczyna się od "www.m." to jest to strona dla urządzeń mobilnych  
         Wtedy można badać czy w danym okresie czasu wystąpiła fraza klucz i jeśli tak to wpisy z tego okresu należą do odpowiedniego urządzenia  
            
A na sam koniec: (Tylko propozycja, luźne podejście) może lepiej podzielić losowo, albo co któryś wiersz, to wtedy lepiej nam wyjdzie w analizie  
