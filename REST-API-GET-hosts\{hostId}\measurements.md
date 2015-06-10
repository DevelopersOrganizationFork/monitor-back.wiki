##GET /hosts/{hostId}/measurements##

Powrót do: [REST API](https://github.com/DevelopersOrganizationFork/monitor-back/wiki/REST-API)

Zwracana jest lista dostępnych pomiarów dla wybranego hosta.


**Informacje o zasobie:**

Format JSON, wymagana autentykacja/autoryzacja.

**Parametry:**
**Przykładowy rezultat:**
```
Request Method:GET
Status Code:200 OK
Location:/hosts/{hostId}/measurements

{
  "measurements" : [
    {
      "name" : "CPU",
      "type" : "CPU"
    },
    {
      "name" : "CPU5min_complex",
      "type" : "CPU"
    },
   ...
  ]
}
```
