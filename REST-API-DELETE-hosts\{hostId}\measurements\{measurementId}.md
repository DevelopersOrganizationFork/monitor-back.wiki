##DELETE /hosts/{hostId}/measurements/{measurementId}##

Powrót do: [REST API](https://github.com/DevelopersOrganizationFork/monitor-back/wiki/REST-API)

Usuwa pomiar złożony o danym {measurementId}. Pomiar złożony może usunąć jedynie użytkownik, który go stworzył.

**Informacje o zasobie:**

Wymagana autentykacja/autoryzacja. 


**Przykładowy rezultat:**
```
DELETE  
Host: /hosts/{hostId}/measurements/{measurementId}
HTTP/1.1 204 No Content
```