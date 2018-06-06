# Fazit
## Allgemein
Das Projekt hat sehr gut gestartet. Ich konnte viele schnelle Erfolge verzeichnen. Einfache Mousclicks simulieren, oder das Auslesen eines auf die SW bezogenen Maushandlers klappten nahezu auf Anhieb. Leider habe ich durch diese Anfangseuphorie den restlichen Aufwand etwas unterschätzt und bin zum Schluss noch in Zeitnot geraten. Für ein nächstes mal habe ich gelernt, dass auch nach einem guten Start nicht einfach knapper geplant werden darf!

## Informationen
Die Suche nach Informationen zu globalen Mousevents hat sich als extrem schwierig herausgestellt. Dies könnte daran liegen, dass mit globalen Mausevents und Keyevents sehr einfach das ganze Verhalten des Benutzers aufgezeichnet werden kann, hier ist zu erwähnen das in diesem PoC-Projekt keine Daten gespeichert werden.

## Globale Mousevents
Ausser Windows, welches den LowLevel-Zugriff zu den Mausevents über einen ziemlich einfach Hook erlaubt, muss bei den anderer Systemen direkt via InputDevice File gearbeitet werden. Dadurch wurde das Coden aufwändiger als erwartet.
Evtl. würde es hier Sinn machen auf ein Framework wie Qt zurückzugreifen, aber auch hier müsste Abgeklärt werden, ob dies wirklich auf allen Systemen globale Mausevents erlaubt, ohne Fenster.

## Gewählter Lösungsansatz
Ich würde wohl schon wieder einiges anders gestallten am Aufbau dieser SW.
Es wäre sicher ine optimalere Abtrennung von OS spezifischem Code und von reusable Code machbar.
Bei einem nächsten solchen PRojekt würde ich jetzt auch von beginn an sauber mit Klassen arbeiten. Der "quick and dirty" Code in meinem Lokalen repository war zwar praktisch für schnelles "Try and Error", doch leider hat es mich am Schluss nochmals extrem viel Zeit gekostet, denn Code in suabere Klassen zu porten.

## Aussicht - Bachelorarbeit
Auf Aussicht auf die Bachelorarbeit für die Multimaus/Multimouse bin ich sehr optimistisch.
Vom tehcnischen Standpunkt her, wie auch von meinen Möglichkeiten, sollte sich dieses Projekt gut umsetzten lassen (Ausser einigen Workarounds beim Maus "verstecken"). Ich glaube es würde Sinn machen beim Maus "verstecken" die Variante zu wählen in welcher der original Cursor am unteren rechten Bildschirmrand versteckt wird, bis er eine Aktion ättigen muss.
Ich mache mir ein wenig Sorgen, das ganze Projekt gleich für alle OSs zu realisieren. Evtl würde sich eine erste saubere Implementaion nur für Windows oder Linuxclients besser eignen um nicht den Rahmen der Arbeit zu sprengen.

[zurück](https://github.com/i3luefirech/mmP2bachr2/wiki)