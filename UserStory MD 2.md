Als Anwender möchte ich Bezeichnungen für Akteure in das Prio-Tool registrieren, um
die Qualitätsanalyse bei einer User Story zu optimieren.

Detail: Zur Eintragung von Bezeichnungen für Akteure soll der Befehl addElement
dienen. Ein Akteur kann mit dem zusätzlichen Parameter – actor registriert werden.

Zusammenhängendes Beispiel (in Zusammenhang mit dem obigen Beispiel):

```
> analyze 3 – details – hints
Die User Story mit der ID 3 hat folgende Qualität:
 50 % (ausreichend)

Details:
 Kein schriftlicher Mehrwert zu erkennen (- 30%)
 Akteur („Student“) ist nicht bekannt (- 20%)

Hints:
 Fügen sie einen schriftlichen Mehrwert hinzu!
 Registrieren sie einen neuen Akteur!
```

```
> addElement – actor Student
Der Akteur Student wurde im System registriert!
```

```
> analyze 3 – details
Die User Story mit der ID 3 hat folgende Qualität:
 30 % (befriedigend)

Details:
 Kein schriftlicher Mehrwert zu erkennen (- 30%)
```

Die aktuell registrierten Akteure können mit dem Befehl actors ausgeben werden.
Beispiel:

```
> actors
Student
Professor
```