# Statystyki z wiki wraz z zapytaniami i wynikami

## 1.     Liczba zapytań na użytkownika  
[Query](https://github.com/Lukier1/-SAG-WEDT-CrossDevice/blob/master/stats/sql_queries/stat1.sql)  
[Wynik](https://github.com/Lukier1/-SAG-WEDT-CrossDevice/blob/master/stats/stats_results/stat1result.csv)  
## 2.     Liczba urządzeń na użytkownika  
## 3.     Liczba wszystkich różnych urządzeń  
## 4.     Liczba wszystkich różnych użytkowników  
Wynik: 657'426
## 5.     Liczba zapytań bez kliknięcia w link  
Query:  
`select count(*)  
from SAG_WEDT  
where ClickURL is null or ClickURL = ''`  
Wynik: 16'946'938
## 6.     Liczba zapytań z kliknięciem w link  
Query:  
`select count(*)  
from SAG_WEDT  
where ClickURL is not null and ClickURL <> ''`  
Wynik: 19'442'629
## 7.     Liczba różnych linków/URLi w zapytaniach.  
[Query](https://github.com/Lukier1/-SAG-WEDT-CrossDevice/blob/master/stats/sql_queries/stat7.sql)  
Wynik: 1'632'789
## 8.     Liczba różnych dni (dat), w których użytkownik wysyłał jakiekolwiek zapytania.   
[Query w godzinach](https://github.com/Lukier1/-SAG-WEDT-CrossDevice/blob/master/stats/sql_queries/stat9_hours.sql)
## 9.     Liczba różnych linków/URLi w zapytaniach dla każdego użytkownika.  