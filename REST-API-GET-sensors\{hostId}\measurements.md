##GET /sensors/{hostId}/measurements##

Powrót do: [REST API](https://github.com/DevelopersOrganizationFork/monitor-back/wiki/REST-API)

Zwracana jest lista pomiarów dla wybranego hosta.
Domyślnie zwracana jest lista 10 ostatnich pomiarów prostych.


**Informacje o zasobie:**

Format JSON, wymagana autentykacja/autoryzacja.

**Parametry:**

* lastCount (opcjonalny) - zwraca {lastCount} ostatnich wyników
* measurementType (opcjonalny) [DEFAULT, COMPLEX] - zwraca listę pomiarów typu {measurementType}
* fromDate (opcjonalny) - zwraca listę pomiarów, które zostały wykonane po dacie {fromDate}
* toDate (opcjonalny) - zwraca listę pomiarów, które zostały wykonane do daty {toDate}


**Przykładowy rezultat:**
```
{
  "measurements" : [
    {
      "id" : "1",
      "type" : "DEFAULT",
      "date" : "22/03/2015 10:53:22",
      "cpu" : "14",
      "memory" : "56",
      "network" : 22
    },
    {
      "id" : "2",
      "type" : "DEFAULT",
      "date" : "22/03/2015 10:48:23",
      "cpu" : "18",
      "memory" : "58",
      "network" : 45
    }
    {
      "id" : "3",
      "type" : "DEFAULT",
      "date" : "22/03/2015 10:43:25",
      "cpu" : "35",
      "memory" : "76",
      "network" : 52
    }
  ]
}
```
