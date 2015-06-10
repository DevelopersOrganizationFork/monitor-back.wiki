Wymagania:
 - Java w wersji co najmniej jre 1.8 update 25
 - Ant w wersji co najmniej 1.8.2
 - Dostęp do Internetu

Instalacja:
 - Na docelowym środowisku należy przygotować pakiet instalacyjny. Do tego potrzebne są zbudowane (mavenem) plik źródłowe projektu. 
 - Monitor zawiera plik install.properties zawierający informacje o miejscu instalacji czy też wersji jre oraz port na którym zostanie wystawiona aplikacja.
 - Sensor również zawiera plik install.properties, a także plik client.properties w którym podany jest adres do kolejki JMS
 - Pakiet należy zbudować poleceniem ant install w folderze installer (monitor i sensor)
 - Pakiet instalacyjny powinien zawierać dwa foldery: sensor i server.
 - Folder server zawiera plik uruchamiający instancję Monitora start.bat (bazowa aplikacja integrująca działające sensory z bazą danych, odbierając dane z kolejki JMS) zawiera także plik uruchamiający activeMQstart.bat (kolejka JMS ActiveMQ)
 - Folder sensor zawiera plik start.bat, który uruchamia sensor (program pobierający dane pomiarowe z komputera na którym został uruchomiony, wysyła dane do kolejki JMS)
