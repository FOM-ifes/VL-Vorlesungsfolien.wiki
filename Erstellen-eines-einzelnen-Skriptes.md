Schnell noch eine Änderung hier, ein paar Zeilen dort und dann ... Wie erstelle ich *schnell* ein PDF-Dokument aus den R Markdown Dateien?

### Hier das Vorgehen anhand eines Beispieles:

## Ausgangssituation

Nach ein paar dringenden Änderungen möchte ich schnell eine aktuelle Fassung des Skriptes "Wissenschaftliche Methodik - Quantitative Datenanylse" erstellen. 

Dazu öffne ich die entsprechende Rmd-Datei: `WissMethoden-QuantitativeDatenanalyse.Rmd`

## Wo kann ich was, wie ändern?

In den Optionen Zeile 33 und 34 können die Parameter für das Einbinden einer privaten Vorstellung (`privateVorstellung`) und / oder eines Vorlesungsplans (`showVorlesungsplan`) gesetzt werden. Sollen personalisierte Fassungen erstellt werden, den entsprechenden Parameter auf `TRUE` setzen:

privateVorstellung <- TRUE  # Zeige die Private Vorstellung
showVorlesungsplan <- TRUE  # Zeige den Vorlesungsplan

Zur Personalisierung der Folien mit dem eigenen Namen, Semester sowie Studienort, kann Zeile 44 entsprechend angepasst werden:

createPrivateYaml("Dipl.-Math. Norman Markgraf", "SoSe 2019", "Düsseldorf / Münster")

In Zeile 47 kann nun noch spezifiziert werden, ob das "DozentenSkript", "StudierendenSkript" oder "LösungsSkript" erzeugt werden soll. Voreingestellt ist die Dozierendenversion:
 
`makeSkriptOfType("DozentenSkript")`


## Eigene Vorstellung / Vorlesungsplan

Wenn der Parameter `privateVorstellung` auf TRUE gesetzt wurde, wird die Datei `Inhalte/private/private-Vorstellung.Rmd` eingelesen und deren Inhalt verwendet. Diese muss entsprechend mit den eigenen Daten zuvor angepasst werden.

Durch ändern von `showVorlesungsplan` auf `TRUE` wird die Datei `Vorlesungsterime/WMQD-default.Rmd` mit den dort eingetragenen Daten und Themen in die Folien integriert. Diese Datei muss dann ebenfalls vor Verwendung mit den eigenen Daten angepasst werden. Für jede Vorlesung gibt es hier eine eigene Datei. WMQD steht hier für die Wissenschaftliche Methodik - Quantitative Datenanalyse. Die Abkürzungen sind entweder bekannt oder in der Haupt-Rmd-Datei in Zeile 16 als Prefix für die jeweilige Vorlesung definiert zu finden.


### **Wichtig:** 
*Es kann aber immer nur **EINE** Skriptfassung erstellt werden!* 

**STAND: 10. Jan. 2023**