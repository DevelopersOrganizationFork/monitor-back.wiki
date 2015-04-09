
##POST /hosts/{hostId}/measurements/{measurementId}##

Powrót do: [REST API](https://github.com/DevelopersOrganizationFork/monitor-back/wiki/REST-API)

Edytuje pomiar złożony o danym {measurementId}.

**Informacje o zasobie:**

Format JSON, wymagana autentykacja/autoryzacja.

**Parametry:**

* timeRange (wymagany) - zwraca kolekcję hostów, których nazwa zawiera wartość nameContains
* interval (wymagany) - zwraca kolekcję hostów, których nazwa zawiera wartość nameContains
* unitType (opcjonalny) [SECOND, MINUTE, HOUR] - typ jednostki, domyślnie: SECOND

**Przykładowa wiadomość POST:**
```
{
  "timeRange" : "24",
  "unitType" : "HOUR"
}
```

**Przykładowy rezultat:**
```
{
  "id" : 132,
  "message" : "Updated successfully!"
}
```
