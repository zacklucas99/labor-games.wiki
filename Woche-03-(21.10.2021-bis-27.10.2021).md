## Officer Behaviour Erweiterung
### Sound
Der Wächter kann nun auf Geräusche reagieren und diesen folgen. Anschließend kann er die Soundquelle ausschalten (bool, ohne Animation) und anschließend wieder auf seiner normalen Route laufen.
### Spieler gefunden
Wenn der Wächter einen Spieler findet läuft er ihm hinterher. Sobald er den Spieler verliert, beginnt er die Umgebung abzusuchen, indem er fünf mal einen zufälligen Punkt über eine zuvor spezifizierte maximale Distanz bestimmt. Abschließend läuft der Wächter weiter seine Route ab

![grafik](https://user-images.githubusercontent.com/40867286/138899670-7f0647e7-08a6-4c4c-975d-101c3a178920.png)

### Rotation
Die Rotation des Wächters wurde mithilfe von Animationen und einer Erweiterung des ThirdPersonControllers von Unity so angepasst, dass der Spieler sich nicht mehr so abgehackt dreht.

## Objekte
Weitere Objekte wurden in Blender modelliert, wie Beispielsweise ein Bild, bei welchem man die Textur austauschen kann,ein Grammphon als Soundquelle und eine Münze, die der Spieler später als Ablenkung werfen können soll

![grafik](https://user-images.githubusercontent.com/40867286/138900218-f3d6a251-3aad-4089-8d47-9b566deaf902.png)
![grafik](https://user-images.githubusercontent.com/40867286/138900333-9f4adbe8-93c2-4512-af8e-a0618e951dc1.png)
![grafik](https://user-images.githubusercontent.com/40867286/138900425-82c146bc-a796-4f34-974a-3617d98a90dc.png)

## Verbesserung der Interaktion mit Objekten
Bisher wurde die Interaktion mit Objekten nur mit einem simplen RayCast von der Mitte der Kamera umgesetzt. Das hatte zur Folge, dass die Mitte der Kamera direkt auf dem Interaktionsobjekt drauf sein musste (man hatte wenig Spielraum) und man konnte auch durch Wände hindurch mit Objekten interagieren.
Diese Probleme wurden nun gelöst:
Zunächst geht ein RayCast mit bestimmter Länge von der Mitte der Kamera aus und erfasst die erste Kollision mit einer Wand oder Interaktionsobjekt. Dann wird ein OverlapSphere mit bestimmtem Radius an diese Stelle gesetzt. Sobald ein Interaktionsobjekt in dieser Sphere ist, kann mit diesem interagiert werden. 