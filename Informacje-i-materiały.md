Panowie,

Przesyłam kilka informacji i wskazówek odnośnie przygotowania
pierwszego kamienia milowego.

0)
Jako 'deliverabla' w M1 wymagam przede wszystkim projektu API. Drugą
rzeczą, która byłaby najbardziej pożądana (ale może powstać nieco
później) jest projekt GUI (są do tego całkiem sprytne narzędzia).

Ponadto proszę już zorganizować pracę zespołu - patrzcie punkt 4 poniżej.

Oczekuję, że w githubie pojawią się odpowiednie issues.

1)
Proszę zrobić dokumentację swoich API na wzór online-owej dokumentacji
REST API Twittera:
https://dev.twitter.com/rest/public

a)
Przykładowa dokumentacja operacji GET:
https://dev.twitter.com/rest/reference/get/statuses/retweets_of_me

Proszę zwrócić uwagę jak udokumentowane są różne parametry 'query'
(występujące w URI po znaku zapytania).

b)
UWAGA - to API jest bardzo dobre, ale nie w pełni REST-owe, np. uzywa
się URI oznaczające operacje. Również stosuje się przesyłanie danych
do POST-a przez URI (tak jak w GET), np.:
https://dev.twitter.com/rest/reference/post/account/settings

Proszę tak nie robić. Zamiast tego wszystkie dane POST-a powinny być
przesyłane w treści wiadomości (body).

2)
Z materiałów pomocniczych o projektowaniu API REST-owych polecam:
- różne artykuły sieciowe (poszukiwanie 'designing restful apis'
przynosi niezłe rezultaty)
- listę dyskusyjną 'rest-discuss' (na yahoo)
- książki, zwłaszcza "RESTful Web APIs" oraz "Building Hypermedia
APIs..." (moje slajdy - w załączniku). Są w nich również rozdziały o
dokumentowaniu.

3)
Ważnym elementem projektu API jest reprezentacja zasobów (zwracanych
przez GET i przesyłanych do serwera przez POST). Reprezentacje te
można projektować całkowicie od zera (np. w "gołym" JSON) albo użyć
jako podstawy istniejącego formatu "hipermedialnego", który załatwia
część problemów (np. jak formatować linki itp.). Dla istniejącego
formatu mogą istnieć gotowe do użycia biblioteki. Proponuję rozważyć
wybór:

- HAL
http://stateless.co/hal_specification.html

- Collection+JSON
http://amundsen.com/media-types/collection/

- JSON API
http://jsonapi.org/

- Siren
https://github.com/kevinswiber/siren

==> przejrzenie tych rozwiązań to już może być zadanie dla kogoś.

4)
Reszta zespołu nie musi wcale być bezrobotna do czasu zaprojektowania
API przez wybrane do tego osoby. Przeciwnie, proszę koniecznie już
teraz wymyślić zadania i je rozdzielić (z konkretnymi datami
zakończenia).

Np.:

a) projektowanie komponentów

b) przegląd technologii, np.
- coś do monitorowania przez sensory -- sugeruję przyjrzeć się bibliotece SIGAR
- jakaś biblioteka do renderowania wykresów w przeglądarce
- jakiś serwer http (sugeruję coś lekkiego)
- .....

==> wyniki poszukiwań warto od razu dokumentować na podstronie wiki.

c) próbne implementacje sprawdzające przydatność technologii ("spike
solutions"). Przykładowo, żeby porządnie wybrać konkretne rozwiązanie
do renderowania wykresów, warto praktycznie przetestować kilka
wariantów robiąc testowe implementacje.

Najważniejsze zadanie na teraz dla Was - liderów - to zaplanowanie
tych zadań. Warto temu poświęcić czas jak najwcześniej, bo to się
potem zwraca.

Pozdrawiam,

Bartosz Baliś