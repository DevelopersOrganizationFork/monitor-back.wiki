##GET /hosts/{hostId}/measurements/{measurementsId}##

Powrót do: [REST API](https://github.com/DevelopersOrganizationFork/monitor-back/wiki/REST-API)

Zwracana jest lista obliczonych pomiarów złożonych dla wybranego hosta.

**Informacje o zasobie:**

Format JSON, wymagana autentykacja/autoryzacja.

**Parametry:**

* lastCount (opcjonalny) - zwraca {lastCount} ostatnich wyników
* fromDate (opcjonalny) - zwraca listę pomiarów, które zostały wykonane po dacie {fromDate}
* toDate (opcjonalny) - zwraca listę pomiarów, które zostały wykonane do daty {toDate}


**Przykładowy rezultat:**
```
{
  "complexMeasurements" : [
    {
      "id" : "1",
      ...
    },
    {
      "id" : "2",
      ...
    }
    {
      "id" : "3",
      ...
    }
  ]
}
```
