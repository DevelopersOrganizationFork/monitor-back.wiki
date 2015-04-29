##GET /hosts/{hostId}/measurements/{measurementsId}##

Powrót do: [REST API](https://github.com/DevelopersOrganizationFork/monitor-back/wiki/REST-API)

Zwracane są informacje o wybranym pomiarze złożonym.

**Informacje o zasobie:**

Format JSON, wymagana autentykacja/autoryzacja.

**Przykładowy rezultat:**
```
Request Method:POST
Status Code:200 OK
Location:/hosts/{hostId}/measurements/{measurementsId}

{
  "id" : 1,
  "timeRange" : "16",
  "interval" : "2",
  "unitType" : "MINUTE"
}
```
