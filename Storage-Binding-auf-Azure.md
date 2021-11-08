### Optionen
- Statische Klassen  
    +Sehr schnell (w/o Warm-up: 8ms, w/ Warm-up: 5ms)  
    -Verschiedene Instanzen einer Funktion können nicht auf denselben Storage zugreifen  
  
- Cosmos DB  
    -Eher langsam (w/o Warm-up: 287ms, w/ Warm-up: 268ms)  
    -Lost Updates:  
    * Da CosmosDB keine 'update' Funktion anbietet, nur 'read' und 'write', kann bei mehreren parallelen Schreibzugriffen auf ein Dokument ein Lost Update passieren. Wenn zwei Transaktionen dieselbe Information verändern, dann können die Änderungen der ersten sofort durch die Änderungen der zweiten überschrieben werden.  
    
- Durable Entities  
    +Sehr schnell (w/o Warm-up: 25ms, w/ Warm-up: 18ms)  
    +Einfach zu programmieren (Das State-Management wird im Hintergrund erledigt)  
    -Man kann nicht in derselben Funktion das Spielfeld aktualisieren & zurückgeben  
    * Ein Aktualisierungs-Aufruf ist ein einseitiger Aufruf (d.h. Wir erhalten keine Rückmeldung wenn der Aufruf fertig berechnet wurde). Wenn wir direkt nach dem Aktualisierungs-Aufruf nach dem aktualen Spielstand fragen, erhalten wir das alte Spielfeld, da noch nicht genug Zeit vergangen ist um den Aktualisierungs-Aufruf zu berechnen.  
  
- Durable Entities with Orchestration  
    +Das Spielfeld aktualisieren & zurückgeben ist in der gleichen Funktion möglich  
    -Sehr langsam (w/o Warm-up: 777ms, w/ Warm-up: 652ms)  
    -Benutzt mehrere Funktionsaufrufe pro Anfrage des Users (Funktion mit Http-Trigger & Funktion mit Orchestration-Trigger)  
   
#### Storage Binding Vergleich
<img src="https://github.com/hiddenmind3/ServerlessGame/blob/main/StorageBindingTime.png" alt="Storage Binding Graph Alt Text" width="500"/>

### Resultat
- Durable Entities  
    - Da wir mit durable Entities nicht in derselben Funktion das Spielfeld aktualisieren & zurückgeben können, werden diese in zwei verschiendene Funktionen aufgeteilt. Die Aktualisierungs-Funktion wird bei jedem Spieler-Input aufgerufen (z.B 1 Mal pro Sekunde). Die Spielstatus-Funktion wird mehrmals in der Sekunde aufgerufen (z.B 10 Mal pro Sekunde). Damit erhalten die Spieler die Updates ihrer Gegenspieler schneller, da nicht nur bei jedem Spieler-Input nach dem Spielstand gefragt wird, sondern mehrmals in der Sekunde.