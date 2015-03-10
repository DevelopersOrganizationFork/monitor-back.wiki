GitBash jest zalecanym narzędziem do pracy z repozytoriami (wersja konsolowa).

Pobieranie projektu:
`git clone %adres_repozytorium`

Przydatne:
`git status` - komenda pokazuje jakie zmiany zrobiliśmy, które dodane są do scommitowania, ewentualnie informuje o tym czy zaszły jakieś konflikty, etc.

Utworzenie nowego brancha:
`git checkout -b %NAZWA_BRANCHA`

Przejście na istniejącego brancha:
`git checkout %NAZWA_BRANCHA`

Ściągnięcie zmian (update brancha):
`git pull`

Jeśli wprowadziliście już swoje zmiany i git nie chce zrobić pull'a to należy wykonać następującą czynność:
`git stash` - zapisanie obecnych zmian i odłożenie na stos (nie będą teraz widoczne w projekcie)
`git pull` - teraz powinno zadziałać
`git stash apply` - wstawienie zapisanych ostatnio zmian za pomocą komendy git stash

Dodawanie plików, które mają zostać przeznaczone do commita:
`git add %lista_sciezek_do_plikow_oddzielone_spacjami`
np: `git add AnyClass.java Direcotory/SubDir/Other.java`
albo: `git add .` (dodanie wszystkich utworzonych modyfikowanych plików)

warto po tym sprawdzić komendą `git status` które pliki zostały dodane.

Commit:
`git commit -m "nie zapomnij dodać jakiegoś komentarza o commicie"`

Starajmy się nie pracować na masterze (domyślnej gałęzi) tylko do każdej nowej, tworzonej przez nas funkcjonalności utworzyć oddzielny branch. 
Przykład działania:
Wersja z pull requestem:
```
git checkout -b MONITOR_INTEGRATION
(praca na nowym branchu)
git add .
git commit -m 'Integracja z monitorem za pomocą JMS'
git push origin MONITOR_INTEGRATION
(w githubie wybierz projekt do którego chcesz wcommitować zmiany, wybierz zakładkę boczną pull request i utwórz nowy, następnie wybierz brancha którego wypushowałeś i wskaż do jakiej gałęzi ma zostać zmergowany (zazwyczaj będzie to master))
wtedy pull request będzie widoczny w git hubie i przed zmergowaniem do mastera będzie można przejrzeć zmiany jakie mają zostać wprowadzone i ewentualnie dodać komentarze na ten temat.
```

Można też wykonać merge z linii komend GitBasha:
np. jesteśmy na branchu master i chcemy domergować nowy branch MONITOR_INTEGRATION
`git merge MONITOR_INTEGRATION`