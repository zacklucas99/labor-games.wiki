# Kamera
Die Kamera folgt nun dem Spieler, falls er sich im Sichtfeld befindet. Außerdem gibt die Kamera allen Wächtern im Radius ein Alarm-Signal. Zudem kann mithilfe von Render-Textures beispielsweise die aktuelle Sicht der Kamera auf Objekten, wie beispielsweise einem Computer-Monitor angezeigt werden.

Tutorial für RenderTextures:https://www.youtube.com/watch?v=Goqe5IorfN0

![grafik](https://user-images.githubusercontent.com/40867286/143394574-2eb95507-3aee-4436-a270-06e213383403.png)
![grafik](https://user-images.githubusercontent.com/40867286/143394641-2bd6d48c-9ae5-4052-b01a-bc4d98db457e.png)

# Officer
Bei einem Alarm-Signal läuft der Officer zu dem Punkt, an dem die Kamera den Spieler zuletzt gesehen hat. Anschließend schaut er sich an dieser STelle um

# Wurflinie der Münze
Hält man Rechtsklick gedrückt, sieht man nun die vorkalkulierte Fluglinie der Münze. Am Ende der Fluglinie wird dann der Bereich, in dem die Münze aufkommt anhand eines Kreises markiert. Wenn man dann Linksklick drückt (während man Rechtsklick hält), wirft man die Münze an der Fluglinie entlang. Dazu wurde das Werfverhalten verbessert.
Für die Fluglinie wurde sich hieran orientiert: https://www.youtube.com/watch?v=6mJMmF5sLxk

![grafik](https://cdn.discordapp.com/attachments/700733752346935407/933751332253364224/unknown.png)