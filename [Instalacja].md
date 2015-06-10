Wymagania:
 - Java w wersji co najmniej jre 1.8 update 25
 - Dostęp do Internetu

Instalacja:
 - Pakiet instalacyjny powinien zawierać dwa foldery: sensor i server.
 - Folder server zawiera plik uruchamiający instancję Monitora start.bat (bazowa aplikacja integrująca działające sensory z bazą danych, odbierając dane z kolejki JMS) zawiera także plik uruchamiający activeMQstart.bat (kolejka JMS ActiveMQ)
 - Folder sensor zawiera plik start.bat, który uruchamia sensor (program pobierający dane pomiarowe z komputera na którym został uruchomiony, wysyła dane do kolejki JMS)