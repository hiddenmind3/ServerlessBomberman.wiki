# Projektarbeit ServerlessGame

## Auftrag
Echtzeit-Spiele auf Basis «serverloser» ArchitekturenSkalierbare Software-Anwendungen und -dienste werden zunehmend auf Basis feingranularer Cloud-Dienste erstellt. In den letzten Jahren haben dabei vor allem die «serverlosen» Dienste wie programmiersprachenspezifische Function-as-a-Service (FaaS) und daran angelehnte programmiersprachenunabhängige Container-Ausführungen (CaaS) weite Verbreitung gefunden. Diese werden oft mit optimierten Backends (BaaS) verknüpft, um eine ganzheitliche Grundlage für Softwareentwickler zu bieten.

Trotz vieler Fortschritte in diesen Technologien und weit geöffneter Anwendungsfelder bleibt es eine Herausforderung, sie als allgemeine Basis für beliebige Anwendungen zu betrachten. Dies wirdam Beispiel von Echtzeitanwendungen verdeutlicht, deren Anforderungen an Performanz, Latenzen,Zustandssynchronisation und kontrollierbares Ausführungsverhalten oftmals nicht erfüllt werden. Somit sind Entwickler von Spielen, Videokonferenzen oder Fahrzeugsteuerungen bislang eher kritisch gegenüber den Technologien eingestellt, wobei unklar bleibt, was genau möglich ist und was noch nicht.

In dieser Projektarbeit soll deshalb ein prototypisches Echtzeit-Spiel entwickelt werden, welches mehrere dieser Anforderungen enthält und auf Basis von FaaS/CaaS/BaaS umgesetzt wird. Anhand beispielhaft provozierter Spielabläufe (z.B. plötzlich auftretender Bedarf nach mehr Rechenleistung,Synchronisation einer Karte zwischen Spielern o.ä.) soll aufgezeigt werden, wo die Grenze der Technologien liegt und welche technologischen Einschränkungen bei der Softwarekonzeption berücksichtigt werden müssen.

Für diese PA ist eine Zweitbetreuung durch Jesse Donklervliet vorgesehen, der bereits Minecraft-Spiele auf serverlosen Architekturen untersucht hat und dadurch wertvolle Hinweise geben kann. https://atlarge-research.com/opencraft

## Idee
### Art des Spiels
Der Auftrag gibt vor das es ein Echtzeitspiel sein soll und wir haben uns dazu entschieden ein 2 Spieler Game zu machen. Wir haben uns vorgenommen eine Art von Bomberman zu erstellen. Als erster Schritt jedoch soll nur einmal die möglichkeit bestehen das 2 Spieler zusammen sich auf der Map bewegen können.
### Technologien
Wir haben uns dazu entschieden Java Version  Java SE 17 (LTS) als Sprache zu nehmen. Und als Platform haben wir die Gratis Version von Azure gewählt. Das Spiel soll als BaaS angeboten werden da wir in der Lage sein müssen den Zustand des Spiels zu speichern. Am Anfang nutzen wir noch Http doch in einem späteren Schritt werden wir auf mqtt (eventhub) umsteigen.
### Optimisierung
Statt jederzeit die ganze Map zu Übertragen kann auch nur ein ausschnitt Übertragen werden.

![](https://github.zhaw.ch/hirsceva/ServerlessGame/blob/main/Optimisierung.png)

Zudem soll auch nicht alles sofort in und aus der DB geschrieben werden da dies eine sehr teure operation ist. Es soll alles in der Funktion gespeichert werden und erst wenn diese keine Daten mehr hat soll auf die DB zugegriffen werden.

## Plänne
### 28.09.2021
Bis zum nächsten Meeting werden wir messen wie lange eine Funktion erhalten bleibt. Desweiteren werden wir messen wie gut die Funktionen parallel laufen (3 mal in kurzen Abständen starten). Zudem wird ein Wiki zur Dokumentation erstellt. Und erste Überlegungen zur Optimierung eines Programs aufgeschrieben.

### 12.10.2021

### 19.10.2021

### 26.10.2021

### 02.11.2021

### ...
Kosten pro Spiel / Spieler ausrechnen

## Anderes
Meetings alle 2 Wochen vor Ort














