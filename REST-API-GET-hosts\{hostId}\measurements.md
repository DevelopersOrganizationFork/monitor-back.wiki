##GET /hosts/{hostId}/measurements##

Powrót do: [REST API](https://github.com/DevelopersOrganizationFork/monitor-back/wiki/REST-API)

Zwracana jest lista pomiarów dla wybranego hosta.
Domyślnie zwracana jest lista 10 ostatnich pomiarów prostych.


**Informacje o zasobie:**

Format JSON, wymagana autentykacja/autoryzacja.

**Parametry:**

* lastCount (opcjonalny) - zwraca {lastCount} ostatnich wyników
* measurementType (opcjonalny) [ALL, CPU, MEMORY, NETWORK] - zwraca pomiary wybranego typu {measurementType}, domyślny typ: ALL.
* fromDate (opcjonalny) - zwraca listę pomiarów, które zostały wykonane po dacie {fromDate}
* toDate (opcjonalny) - zwraca listę pomiarów, które zostały wykonane do daty {toDate}


**Przykładowy rezultat:**
```
Request Method:POST
Status Code:200 OK
Location:/hosts/{hostId}/measurements

{
  "measurements" : [
    {
      "id" : "1",
      "date" : "22/03/2015 10:53:22",
      "cpu" : "14",
      "memory" : "56",
      "network" : 22
    },
    {
      "id" : "2",
      "date" : "22/03/2015 10:48:23",
      "cpu" : "18",
      "memory" : "58",
      "network" : 45
    }
    {
      "id" : "3",
      "date" : "22/03/2015 10:43:25",
      "cpu" : "35",
      "memory" : "76",
      "network" : 52
    }
  ]
}
```
