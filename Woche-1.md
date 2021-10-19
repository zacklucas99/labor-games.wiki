# Woche 1 (07.10.2021-13.10.2021)
## Charaktere erstellt
In der ersten Woche wurden schon einmal Charaktere (ein Wächter, ein Dieb) modelliert. Das Design dieser kann sich aber noch verändern. Die Charaktere sind auch schon gerigged und können die Animationen eines Humanoiden Avatars verwenden.

![Officer](https://user-images.githubusercontent.com/40867286/136832255-297b8235-ce2b-4c2c-a8ae-11988475a30d.png)
![thief](https://user-images.githubusercontent.com/40867286/136832357-ad50111a-7088-4f64-93ec-c921cd6eeab9.png)

## Routen
Mithilfe von Gizmos wurde ein kleines Skript geschrieben, welches Routen, die ein Charakter benutzen kann visualisiert und damit die Bearbeitung von Routen vereinfacht.
![Routes](https://user-images.githubusercontent.com/40867286/136831929-11bbf9dd-4a0e-4e77-85f6-f4ea2dbb0ad3.png)

Außerdem kann der Wächter-Charakter die Punkte ablaufen nach der durch die Linien visualisierte Reihenfolge ablaufen.

## Sichtkegel der Wachen
Auf Basis des Tutorials(Field of view visualisation (E02)/https://www.youtube.com/watch?v=73Dc5JTCmKI) von Sebastian Lague wurde ein Sichtkegel erstellt. Dieser wird durch Objekte beeinflusst und falls sich der Spieler im Sichtkegel befindet wird ein Event aufgerufen.

![field of view](https://user-images.githubusercontent.com/40867286/136832844-7b242815-88e1-45a2-81ed-937fb83cfa09.png)

## Reaktion der Wachen auf den Spieler
Wenn sich der Spieler im Sichtbereich einer Wache befindet, wird der Sichtkegel umgefärbt und die Wache verfolgt den Spieler, bis sie ihn aus der Sicht verliert. Sobald die Wache den Spieler verliert, geht sie weiter zu dem Routenpunkt, den sie als nächstes ablaufen wollte.

![grafik](https://user-images.githubusercontent.com/40867286/136833384-7758f99c-0c08-44fa-81f3-20d2ab40cb73.png)

## Animation der Wachen

Die Wachen wurden grundlegend anhand des Tutorials Unity NavMesh Tutorial - Animated Character (https://www.youtube.com/watch?v=blPglabGueM) mithilfe des ThirdPersonControllers und Animationen aus den Unity Standard Assets animiert.

## Third Person Controller
Der Third Person Controller mit Cinemachine baut auf folgendes Tutorial auf: https://www.youtube.com/watch?v=4HpC--2iowE
Der Spieler dreht sich bei Betätigung der Steuerungstasten dabei immer in Blickrichtung der Kamera.
Des Weiteren wurde noch das Springen und Fallen des Players implementiert. 
(Hierbei wurde sich daran orientiert: https://www.youtube.com/watch?v=qITXjT9s9do)
