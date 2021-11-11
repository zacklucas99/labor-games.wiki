# Wache dreht sich, wenn Spieler nahe ist

Die Wache dreht sich nun in Richtung des Spielers, wenn er ihr nahe kommt (sich zum Beispiel von hinten anschleicht).
![grafik](https://user-images.githubusercontent.com/40867286/140396601-04418c6c-4cb7-41f2-be1b-a8627b9a1cab.png)

# Starten mit Überwachungskameras
## Modell
Die Überwachugnskamera wurde modelliert und für Unity richtig ausgerichtet.
![grafik](https://user-images.githubusercontent.com/40867286/140397184-c3022a85-d1c8-401c-b1e7-a4aae059e2ca.png)

## Verhalten
Es wurde ein einfaches Verhalten für die Kamera mittels Behaviour Trees definiert. Die Kamera kann eine bestimmte Abfolge von Positionen einnehmen und dort kurz warten. Für das Verhalten wurde folgende Lernressource von Unity verwendet und ein wenig abgeändert:https://docs.unity3d.com/ScriptReference/Vector3.RotateTowards.html

![grafik](https://user-images.githubusercontent.com/40867286/140397465-395200fc-a73e-4054-8274-269fd77f5e42.png)

## Werfen einer Münze
Der Spieler kann nun mit Linksklick eine Münze werfen.
