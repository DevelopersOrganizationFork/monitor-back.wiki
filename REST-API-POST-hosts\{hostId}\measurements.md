##POST /hosts/{hostId}/measurements##

Powrót do: [REST API](https://github.com/DevelopersOrganizationFork/monitor-back/wiki/REST-API)

Tworzy nowy pomiar złożony. Zwraca Id utworzonego pomiaru.

**Informacje o zasobie:**

Format JSON, wymagana autentykacja/autoryzacja.

**Parametry:**

* timeRange (wymagany) - zwraca kolekcję hostów, których nazwa zawiera wartość nameContains
* interval (wymagany) - zwraca kolekcję hostów, których nazwa zawiera wartość nameContains
* unitType (opcjonalny) [SECOND, MINUTE, HOUR] - typ jednostki, domyślnie: SECOND

**Przykładowa wiadomość POST:**
```
Request URL:/hosts/{hostId}/measurements
Request Method:POST
Status Code:303 See Other
Location:/hosts/{hostId}/measurements/{measurementId}

{
  "timeRange" : "16",
  "interval" : "2",
  "unitType" : "MINUTE"
}
```

**Przykładowa odpowiedź:**

```
Request Method:GET
Status Code:200 OK
Location:/hosts/{hostId}/measurements/{measurementId}

{
  "id" : {measurementId},
  "message" : "Created successfully!"
}
```
