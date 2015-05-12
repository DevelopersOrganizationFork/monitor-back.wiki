##GET /hosts/{hostId}/measurements/{measurementId}##

Powrót do: [REST API](https://github.com/DevelopersOrganizationFork/monitor-back/wiki/REST-API)

Zwracane są informacje o wybranym pomiarze złożonym.
{measurementId} - unikatowa nazwa pomiaru 

**Informacje o zasobie:**

Format JSON, wymagana autentykacja/autoryzacja.

**Przykładowy rezultat:**
```
Request Method:POST
Status Code:200 OK
Location:/hosts/{hostId}/measurements/{measurementId}
{
  "name" : "CPU",
  [
    {
      "date" : "12/02/2015 11:22:44", /*moze byc timestamp*/
      "value" : 32
    },
    {
      "date" : "12/02/2015 11:22:51", /*moze byc timestamp*/
      "value" : 45
    },
  ...
  ]
}

