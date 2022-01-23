# "Splatoon-Fähigkeit" angefangen
Es wurde mit der Splatoon-Fähigkeit angefangen. Hält man Shift gedrückt, während man sich bewegt, so "taucht man in den Boden ein". In diesem Modus kann man sich schneller bewegen und sollte nicht von den Wachen gesehen werden. Aktuell wird die Position des Spielers in diesem Modus durch einen einfachen Ball dargestellt. 

Zusätzlich gibt es eine Cooldown-Leiste für diese Fähigkeit im UI. Diese Leiste nimmt während der Nutzung des Modus ab und lädt sich wieder auf, wenn man nicht in diesem Modus ist.
Man geht aus dem "Splatoon"-Modus wieder raus, indem man entweder Shift loslässt, man sich nicht mehr bewegt oder die Cooldown-Leiste bei 0 angekommen ist. 

# Spieler
Bugfix. Der Spieler macht jetzt keine Geräusche mehr im Schrank. Dadurch bewegt sich die Wache nicht mehr dorthin.

#Wächter
Die Szene wird nun neu gestartet, sobald der Spieler eine Wache berührt. 

# Hund
Start mit Verhalten des Hundes. Der Hund bewegt sich auf seiner Route, ohne sich dabei, wie die Wächter an den Eckpunkten umzudrehen. Sobald der Hund den Spieler sieht, verfolgt er diesen und gibt dabei ein Alarm-Signal aus, welches die Koordinaten des Spielers verrät. Die Wachen, die im Alarm-Umkreis des Hundes sind, erhalten diesen Alarm und laufen anschließend zu der Position des Spielers. Der Hund kann die Szene, im Gegensatz zu den Wächtern nicht auotmatisch neu starten.

Für den Hund wurde ein erstes Modell in Blender erstellt:

![grafik](https://user-images.githubusercontent.com/40867286/150684058-0ebd0955-4577-4edd-822f-2ca1286a8ec6.png)