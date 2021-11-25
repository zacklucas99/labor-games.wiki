### Sound
Es wurde eine vereifnachte Soundsimulation erstellt. Die Lautstärke nimmt mit der Distanz von der Soundquelle linear ab. Falls eine Wand zwischen dem Wächster und der Soundquelle ist, wird ein konstanter Wert abgezogen. Der Officer hat einen Threshold bis zu welcher Lautstärke er ein Geräusch hört. Es wurde das Script SoundObject als emitter erstellt und das Script SoundReceiver als Receiver. Die Verbreitung des Soudns sieht aus wie folgt:
![grafik](https://user-images.githubusercontent.com/40867286/143394253-2a3330e5-ecbe-4060-b726-c55afe113e1f.png)

Der Spieler gibt beim Laufen ein Geräusch von sich, welches der Wächter hören kann und nach der Quelle sucht, falls es gehört wird. Außerdem machen münzen, die geworfen werden ein kurzes Geräusch.
Bei Sound Objekten kann vom Wächter entschieden werden, was er macht. Wenn er das Objekt aufheben kann (Münze), hebt er das Objekt auf. Wenn er das Objekt ausschalten kann (Grammofon), schaltet er es aus

# Kamera
Es wurde ein Objekt CAmeraManager erstellt, welches es erlaubt, die Kamera auszustellen. Die Kamera hat jetzt ein Verhalten implementiert, was die Logik zum Ausschalten darstellt.
![grafik](https://user-images.githubusercontent.com/40867286/143394931-2d114af7-2002-4464-976d-ad9b33a4e1ff.png)

# Werfen von Objekten verbessert
Wenn man zielt, zoomt die Kamera und verschiebt sich etwas nach rechts, damit man besser zielen kann.
Es gibt nun eine maximale Werfweite.
Ein Cooldown nach dem Werfen wurde eingebaut, damit spammen nicht möglich ist.

# Spielerinventar
Es wurde mit der Umsetzung des Inventars angefangen. Man kann nun Münzen als Spieler aufsammeln, wodurch ein Zähler für Münzen im Inventar hochzählt. Man kann dann auch nur diese Anzahl an Münzen werfen und nicht mehr unendlich viele.
Zudem wurde eine Vase als Werfobjekt hinzugefügt, die man auch aufsammeln und werfen kann. Standardmäßig wirft man Münzen, drückt man 2 wechselt man zur Vase und drückt man dann 1, wechselt man dann wieder zurück zu Münzen.