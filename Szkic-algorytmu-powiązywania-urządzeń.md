Wstępne info
--
* **Co mamy:** bazę wszystkich dokumentów (BWD) -> z niej wyciągamy *devId* i *topicDist* (jeśli są tam przechowywane, jeśli nie -> wyciągamy je na podstawie *devId* z *TopicModelu*)
* **Co potrzebne:** baza grup powiązanych urządzeń (BGU), w której każdy wpis do zbiór *devId* powiązanych urządzeń (dla przyspieszenia dostępu do danych można te wpisy indeksować pierwszym *devId* z tej grupy, wtedy baza wygląda np. tak:
[ 1: {1,5,7}, 2: {2,3,4}, 6: {6,8} ])
* **opcjonalnie:** cache *ŁĄCZY* (patrz: kroki algorytmu); cache rozkładów tematów *topicDist* dla wybranych dokumentów

**Kroki algorytmu (wariant z użyciem cache *ŁĄCZY*):**
--
1. Weź dokument z BWD o *devID = d*
2. Iteruj po BGU aż znajdziesz grupę urządzeń, w której znajduje się devId = d, wtedy: *gr := id, ŁĄCZY := [elementy_znalezionej_grupy]*, w przeciwnym przypadku: *gr := d, ŁĄCZY := [d]*
3. Dla każdego dokumentu z BWD o *devId = d_next > d* i *devId != wszystkie_elementy(ŁĄCZY)*:
  1. Oblicz *div = divJS(d,d_next)*
  2. Jeśli *div > ustalony_próg* to idź do (1)
  3. Dodaj *d_next* do *ŁĄCZY*
4. Zapisz *ŁĄCZY* do BGU i idź do (1)

Złożoność
--
Złożoność obliczeniowa: O(N^2)

Zajętość dysku: O(N) + O(N) (BWD + BGU)

Złożoność pamięciowa: O(N) + O(k) (cache *ŁĄCZY* + cache na różne *topicDist* (T-elementowe tablice wartości double); k - pojemność, |topicDist| = T*8 bajtów, T - liczba modelowanych tematów wyszukiwania)