## Animation des Spielers
Idle, Laufen und Springen des Spielers wurde mithilfe des ThirdPersonAnimatorController der Standard Assets animiert. Die Übergänge in die verschiedenen Animationszustände wurden dabei im eigenen Script umgesetzt.

## Interaktion mit Gemälden
Zunächst wurden einfache Quader eingefügt, welche Gemälde darstellen sollen. Wenn man nun die Kamera auf diese Objekte richtet, werden diese umrandet, um zu symbolisieren, dass man mit diesen interagieren kann. Drückt man nun 'E' wird dieses Objekt rot verfärbt.

Die Umrandung wurde anhand von Shadern umgesetzt, wobei sich hieran orientiert wurde: https://www.youtube.com/watch?v=SlTkBe4YNbo

![Interaktion mit Gemälden](https://cdn.discordapp.com/attachments/700733752346935407/899954577732947998/unknown.png)

## Behaviour Trees
Behaviour Trees bieten eine Möglichkeit, komplexe AI-Aktionen in einem Projekt zu managen. Aufgrund dessen, dass die Aktionen des Wächters teilweise sehr komplex werden können, haben wir uns auf Hinweis von Herrn Reichert dazu entschlossen, Behaviour Trees in unserem Projekt umzusetzen. Für die Grundlegende Implementierung wurden die Tutorials _Behaviour Tree Editor with UI Builder - Part1 [AI #12] (https://www.youtube.com/watch?v=nKpM98I7PeM) und Behaviour Tree Editor with UI Builder - Part2 [AI #12] (https://www.youtube.com/watch?v=jhB_GFgS6S0)_ verwendet.

Zusätzlich wurden einige benutzerdefinierte Nodes(Behaviou Tree/Custom Nodes) für die Umsetzung des Wächter-Verhaltens, sowie ein paar Änderungen am UI-Verhalten vorgenommen.

Anahand des Editors aus dem Tutorial kann nun ein Baum wie folgt aufgebaut werden:
![grafik](https://user-images.githubusercontent.com/40867286/137918098-4c2722e9-10d3-417d-a9b6-fbba87dfe515.png)

## Verhalten der Wachen
Die Officer-Komponenten wurde an den nodebasierten Entwicklungsstil des Behaviour Trees angepasst. 
Außerdem wurde das Verhalten des Wächters wie folgt verändert:
* Wächter dreht sich an Stopppunken seiner Route erst zurück, in die Richtung von der er kam und anschließend in die Richtung, in die er sich bewegen möchte
* Wenn der Wächter den Spieler verfolgt, geht er nicht mehr sofort zurück zu seiner Route, sobald er den Spieler aus dem Blick verliert, sondern bewegt sich zum letzten Punk, an dem Er den Spieler gesehen hat, wartet dann und geht anschließend zurück auf seine Route