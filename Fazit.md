# Fazit
Die Suche nach Informationen zu globalen Mousevents hat sich als extrem schwierig herausgestellt. Dies könnte daran liegen, dass mit globalen Mausevents und Keyevents sehr einfach das ganze Verhalten des Benutzers aufgezeichnet werden kann, hier ist zu erwähnen das in diesem PoC-Projekt keine Daten gespeichert werden.
Ausser Windows, welches den LowLevel-Zugriff zu den Mausevents über einen ziemlich einfach Hook erlaubt, muss bei den anderer Systemen direkt via InputDevice File gearbeitet werden. Dadurch wurde das Coden aufwändiger als erwartet.
Evtl. würde es hier Sinn machen auf ein Framework wie Qt zurückzugreifen, aber auch hier müsste Abgeklärt werden, ob dies wirklich auf allen Systemen globale Mausevents erlaubt, ohne Fenster.

TODO

[zurück](https://github.com/i3luefirech/mmP2bachr2/wiki)