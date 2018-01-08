Als Anwender möchte ich _den zuletzt_ eingegebenen Befehl rückgängig machen, damit
ich falsch eingegebene Eingaben löschen kann. Damit soll allgemein die Usability
(Bedienbarkeit) des Tools verbessert werden.

Details:
</br>
Das Rückgängigmachen von Befehlen soll durch den Befehl undo erfolgen. In dieser
Version des Prio-Tools soll das Eintragen von User Stories sowie von Akteuren
rückgängig gemacht werden.

Zusammenhängendes Beispiel:

```
> addElement – actor Student
Der Akteur Student wurde im System registriert!

> actors
Student
Professor

> undo

> actors
Professor

> undo
nothing to undo!
```