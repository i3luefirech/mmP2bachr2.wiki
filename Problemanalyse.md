# Problemanalyse
## Betreibsysteme
Grundsätzlich gehe ich von drei Gruppen von Betriebsystemen aus, welche sich beim Einsatz von c++ über Precompiler #ifdef Commands unterscheiden lassen, dabei handelt es sich um folgende Gruppen:

- Windows
- Linux
- OSX

Es geht darum herauszufinden, ob die gewünschten Informationen und Funktionen der Maus über eine OS-Schnittstelle angesteuert werden können. Ich werde versuchen den ganzen Ablauf zu abstrahieren, so dass sich der Code so weit als möglich für alle Systeme brauchen lässt. Unterliegend wird der spezifische Code via #ifdef Commands unterteilt.

### Windows
Windows ist ein geschlossenes Betriebsystem, hat aber inzwischen sehr starke und vorallem gut Dokumentierte Schnittstellen und APIs. Hier wird vermutlich die schwierigkeit darin liegen, alle globalen Events zu erhalten, da sich normale Moushandler eigentlich nur auf ein Fenster beziehen

### Linux
Linux ist ein offenes Betriebssystem. das hat den Vorteil, das sich viel Code einsehen lässt. Das Problem mit Linux ist, das nicht jede Distribution den selben Fenstermanager verwendet und die meisten verwendeten Fenstermanager sind sehr restriktiv was die Datenweitergabe angeht, dass heisst, es muss wohl eine Stufe tiefer auf die Mousevents, etc. zugegriffen werden

### OSX
OSX ist ein geschlossenes System und mehrheitlich darauf ausgelegt, dass es mit den von Apple gepushten Programmiersprachen verwendet wird, für c++ werden keine mächtigen APIs angeboten, oder ich konnte die nicht ausfindig machen. Die grösste Herausforderung hier wird es sein zu schauen, wie weit sich der Linuxteil auf OSX portieren lässt und ob alle nötigen Libraries sich binden lassen. Notfalls wird der OSX Teil fallen gelassen

## Wichtige Mausevents

## Ausblenden der Maus

## Rendern mehrerer Mäuse


[zurück](https://github.com/i3luefirech/mmP2bachr2/wiki)