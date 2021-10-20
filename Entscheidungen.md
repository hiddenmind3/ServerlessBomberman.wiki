
# Idee
## Art des Spiels
Der Auftrag gibt vor das es ein Echtzeitspiel sein soll und wir haben uns dazu entschieden ein 2 Spieler Game zu machen. Wir haben uns vorgenommen eine Art von Bomberman zu erstellen. Als erster Schritt jedoch soll nur einmal die möglichkeit bestehen das 2 Spieler zusammen sich auf der Map bewegen können.
## Technologien
Wir haben uns dazu entschieden Java Version  Java SE 17 (LTS) als Sprache zu nehmen. Und als Platform haben wir die Gratis Version von Azure gewählt. Das Spiel soll als BaaS angeboten werden da wir in der Lage sein müssen den Zustand des Spiels zu speichern. Am Anfang nutzen wir noch Http doch in einem späteren Schritt werden wir auf mqtt (eventhub) umsteigen.
## Optimisierung
### Menge an Daten übertragen
Statt jederzeit die ganze Map zu Übertragen kann auch nur ein ausschnitt Übertragen werden.

![](https://github.com/hiddenmind3/ServerlessGame/blob/main/Optimisierung.png)

### Caching
Zudem soll auch nicht alles sofort in und aus der DB geschrieben werden da dies eine sehr teure operation ist. Es soll alles in der Funktion gespeichert werden und erst wenn diese keine Daten mehr hat soll auf die DB zugegriffen werden.

### Lokale veränderungen
Statt jede Aktion direkt zu dem Server zu schicken kann man auch Aktionen zusammenfassen so lange sie nicht den/die Mitspieler beeinflussen.

### Gamestate mit Request schicken
Um die Anzahl der Datenbank zugriffe zu senken kann man den aktuellen Zustand des Boards zu schicken und dann mit den Informationen des/der anderen Mitspieler zusammenzuführen.

