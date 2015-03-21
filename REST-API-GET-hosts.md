##GET /hosts##

Powrót do: [REST API](https://github.com/DevelopersOrganizationFork/monitor-back/wiki/REST-API)

Zwracana jest kolekcja hostów spełniających zadane kryteria.
Domyślnie zwracana jest lista wszystkich hostów istniejących w systemie.


URL zasobu:


**Informacje o zasobie:**

Format JSON, wymagana autentykacja/autoryzacja.

**Parametry:**

* nameContains (opcjonalny) - zwraca kolekcję hostów, których nazwa zawiera wartość nameContains.


**Przykładowy rezultat:**
```
{
  "hosts" : [
    {
      "id" : 1,
      "name" : "nazwa hosta 1"
    },
    {
      "id" : 2,
      "name" : "nazwa hosta 2"
    },
    {
      "id" : 3,
      "name" : "nazwa hosta 3"
    }
  ]
}
```
