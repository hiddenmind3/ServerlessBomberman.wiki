## Auftrag
Echtzeit-Spiele auf Basis «serverloser» ArchitekturenSkalierbare Software-Anwendungen und -dienste werden zunehmend auf Basis feingranularer Cloud-Dienste erstellt. In den letzten Jahren haben dabei vor allem die «serverlosen» Dienste wie programmiersprachenspezifische Function-as-a-Service (FaaS) und daran angelehnte programmiersprachenunabhängige Container-Ausführungen (CaaS) weite Verbreitung gefunden. Diese werden oft mit optimierten Backends (BaaS) verknüpft, um eine ganzheitliche Grundlage für Softwareentwickler zu bieten.

Trotz vieler Fortschritte in diesen Technologien und weit geöffneter Anwendungsfelder bleibt es eine Herausforderung, sie als allgemeine Basis für beliebige Anwendungen zu betrachten. Dies wirdam Beispiel von Echtzeitanwendungen verdeutlicht, deren Anforderungen an Performanz, Latenzen,Zustandssynchronisation und kontrollierbares Ausführungsverhalten oftmals nicht erfüllt werden. Somit sind Entwickler von Spielen, Videokonferenzen oder Fahrzeugsteuerungen bislang eher kritisch gegenüber den Technologien eingestellt, wobei unklar bleibt, was genau möglich ist und was noch nicht.

In dieser Projektarbeit soll deshalb ein prototypisches Echtzeit-Spiel entwickelt werden, welches mehrere dieser Anforderungen enthält und auf Basis von FaaS/CaaS/BaaS umgesetzt wird. Anhand beispielhaft provozierter Spielabläufe (z.B. plötzlich auftretender Bedarf nach mehr Rechenleistung,Synchronisation einer Karte zwischen Spielern o.ä.) soll aufgezeigt werden, wo die Grenze der Technologien liegt und welche technologischen Einschränkungen bei der Softwarekonzeption berücksichtigt werden müssen.

Für diese PA ist eine Zweitbetreuung durch Jesse Donklervliet vorgesehen, der bereits Minecraft-Spiele auf serverlosen Architekturen untersucht hat und dadurch wertvolle Hinweise geben kann. https://atlarge-research.com/opencraft

## Funktion

### Grundidee
Der Auftrag gibt vor das es ein Echtzeitspiel sein soll und wir haben uns dazu entschieden ein 2 Spieler Game zu machen. Wir haben uns vorgenommen eine Art von Bomberman zu erstellen. Als erster Schritt jedoch soll nur einmal die möglichkeit bestehen das 2 Spieler zusammen sich auf der Map bewegen können.

### Spielablauf
Die Spieler sind in einem labyrinthartigem Spielfeld mit vielen Wänden. Jeder Spieler kann sich in 4 Richtungen bewegen und Bomben legen. Bomben explodieren nach gewisser Zeit. Wände im Explosionsumkreis werden zerstört und Spieler werden geschadet. Das Spiel ist vorbei sobald nur noch ein Spieler am leben ist.  
Ein grosser Fokus dieser Arbeit ist die Latenz des Spiels zu verringern. Genäuere Informationen dazu finden sie im folgenden Abschnitt 'Optimisierung'.
  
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