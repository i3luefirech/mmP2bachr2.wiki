# Fazit
## Informationen
Die Suche nach Informationen zu globalen Mousevents hat sich als extrem schwierig herausgestellt. Dies könnte daran liegen, dass mit globalen Mausevents und Keyevents sehr einfach das ganze Verhalten des Benutzers aufgezeichnet werden kann, hier ist zu erwähnen das in diesem PoC-Projekt keine Daten gespeichert werden.

## Globale Mousevents
Ausser Windows, welches den LowLevel-Zugriff zu den Mausevents über einen ziemlich einfach Hook erlaubt, muss bei den anderer Systemen direkt via InputDevice File gearbeitet werden. Dadurch wurde das Coden aufwändiger als erwartet.
Evtl. würde es hier Sinn machen auf ein Framework wie Qt zurückzugreifen, aber auch hier müsste Abgeklärt werden, ob dies wirklich auf allen Systemen globale Mausevents erlaubt, ohne Fenster.

## Gewählter Lösungsansatz
TODO

## Aussicht - Bachelorarbeit
Auf Aussicht auf die Bachelorarbeit für die Multimaus/Multimouse bin ich sehr optimistisch.
Vom tehcnischen Standpunkt her, wie auch von meinen Möglichkeiten, sollte sich dieses Projekt gut umsetzten lassen.
Ich mache mir ein wenig Sorgen, das ganze Projekt gleich für alle OSs zu realisieren. Evtl würde sich eine erste saubere Implementaion nur für Windows oder Linuxclients besser eignen um nicht den Rahmen der Arbeit zu sprengen.

[zurück](https://github.com/i3luefirech/mmP2bachr2/wiki)