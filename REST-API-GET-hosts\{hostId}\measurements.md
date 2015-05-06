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
Request Method:GET
Status Code:200 OK
Location:/hosts/{hostId}/measurements

{
  "measurements" : [
    {
      "id" : "{measurementId}",
      "href" : "hosts/{hostId}/measurements/{measurementId}/CPU",
      "name" : "CPU",
      "owner" : "SYSTEM"
    },
   ...
  ]
}
```
