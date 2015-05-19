##POST /hosts/{hostId}/measurements##

Powrót do: [REST API](https://github.com/DevelopersOrganizationFork/monitor-back/wiki/REST-API)

Tworzy nowy pomiar złożony. Zwraca Id utworzonego pomiaru.

**Informacje o zasobie:**

Format JSON, wymagana autentykacja/autoryzacja.

**Parametry:**

* measurementType (wymagany) [CPU, MEMORY, NETWORK] - typ pomiaru
* userId (wymaganny)
* timeRange (wymagany) - zakres czasu
* interval (wymagany) - interwał czasowy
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
  "measurementType" : "CPU"
}
```

**Przykładowa odpowiedź:**

```
Request Method:GET
Status Code:200 OK
Location:/hosts/{hostId}/measurements/{measurementId}

{
  "id" : {measurementId}, //nazwa pomiaru
  "href" : hosts/{hostid}/measurements/{measurementId}
  "message" : "Created successfully!"
}
```
