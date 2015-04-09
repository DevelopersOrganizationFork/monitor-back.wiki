##GET /hosts/{hostId}##

Powrót do: [REST API](https://github.com/DevelopersOrganizationFork/monitor-back/wiki/REST-API)

Zwracane są szczegółowe dane hosta o danym {id}


**Informacje o zasobie:**

Format JSON, wymagana autentykacja/autoryzacja.

**Parametry:**


**Przykładowy rezultat:**
```
Request Method:GET
Status Code:200 OK
Location:/hosts/{hostId}

{
  "id" : 1,
  "name" : "nazwa hosta 1",
  "ipAddress" : "127.0.0.1",
  "macAddress" : "00:0A:E6:3E:FD:E1",
}
```
