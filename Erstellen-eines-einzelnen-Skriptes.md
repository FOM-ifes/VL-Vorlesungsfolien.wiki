**Das Vorgehen anhand des Beispiels "Wissenschaftliche Methodik - Quantitative Datenanalyse":**

# Ausgangssituation
... Schnell noch eine Änderung hier, ein paar Zeilen dort ... und dann ... Wie erstelle ich *schnell* ein PDF-Dokument aus den R Markdown Dateien?

Um eine aktuelle Fassung des Skriptes "Wissenschaftliche Methodik - Quantitative Datenanaylse" zu erstellen, öffne ich die zugehörige Rmd-Datei: 

> `WissMethoden-QuantitativeDatenanalyse.Rmd`

# Wo muss / kann ich etwas anpassen?

### Kontrollieren Sie die Prüfungsleistungen!
Diese sind in der Datei `Inhalte/xxx-Organisatorisches.Rmd`, wobei `xxx` für die jeweilige Vorlesung (*WMQD, WM, QMEval, DES, QFM*) steht.

### Einstellungen in der Rmd-Datei
Zur Personalisierung der Folien mit dem eigenen **_Namen_**, **_Semester_** sowie **_Studienort_** auf der Titelseite und in den Fußzeilen, können diese in Zeile 44 entsprechend eingetragen werden:

```
44  createPrivateYaml("Dozent*in", "SoSe 2023", "FOM") 
```

In den Optionen im Rmd-Dokument, in Zeile 33 und 34 können die Parameter für das Einbinden einer privaten Vorstellung ( `privateVorstellung` ) und / oder eines Vorlesungsplans ( `showVorlesungsplan` ) gesetzt werden. Sollen personalisierte Fassungen der Folien erstellt werden, hier bitte den entsprechenden Parameter auf `TRUE` setzen und die Dateien `private.R` und / oder `xxx-default.Rmd` wie unten beschrieben anpassen:

```
33  privateVorstellung <- TRUE  # Zeige die Private Vorstellung
34  showVorlesungsplan <- TRUE  # Zeige die Vorlesungstermine -> In der Datei WMQD-default.Rmd
```

In Zeile 47 kann nun noch spezifiziert werden, ob das "DozentenSkript", "StudierendenSkript" oder "LösungsSkript" erzeugt werden soll. Voreingestellt ist die Dozierendenversion:

```
47  makeSkriptOfType("DozentenSkript")
``` 


### Eine eigene Vorstellung einbauen

Wenn der Parameter `privateVorstellung` auf `TRUE` gesetzt wurde, werden die Informationen aus den Dateien `Inhalte/private/private.R` sowie  `Inhalte/private/private-Vorstellung.Rmd` eingelesen und deren Inhalt verwendet. Diese müssen entsprechend mit den eigenen Daten zuvor angepasst werden.

In der Datei `private.R` den Titel, Vor- und Nachnamen eintragen und nach Belieben weitere Informationen wie die eigene E-Mail-Adresse, Web-URL o.a.:

```
7   # DozentInnen Information
8   DozInfo <- list(
9     PreTitel = "",      # "Prof. Dr.", "Dr.", ""
10    PostTitel           # "(MBA), "(LL.B)", "(M.Sc)"
11    Vorname = "",            
12    Nachname = "" ,        
13    Geschlecht = "",    # "m" männlich, "w" weiblich und "d" divers
14    Email = "", 
15    WebURL = "",
16    Avatar = NULL,
17    Telegram = "",
18    WhatsApp = "",
19    Skype = "",
20    ORCID = ""
21  )
```

Anschließend in der Datei `private-Vorstellung.Rmd` die Zeilen 20 bis 34 nach eigenem Ermessen anpassen oder ggf. entfernen: 

```
20  [Akademische Ausbildung:]{.cstrong}
21  
22  - hat studiert
23  - und ggfs. auch promoviert
24  - vielleicht sogar habiliert
25      
26  [Beruflicher Werdegang:]{.cstrong}
27  
28  - xxxx bis xxx: Spannender Job 1
29  - xxxx bis xxx: Spannender Job 2
30  - Seit yyyy: Neue Herausforderung an der FOM
31  
32  [Forschungsinteressen:]{.cstrong}
33  - General Abstract Nonsense 1
34  - General Abstract Nonsense 2
```

### Einen Vorlesungsplan einbauen

Durch ändern von `showVorlesungsplan` auf `TRUE` wird die Datei `Vorlesungsterime/WMQD-default.Rmd` mit den dort eingetragenen Daten und Themen in die Folien integriert. Diese Datei muss dann ebenfalls vor Verwendung mit den eigenen Daten - **_Wochentage_**, **_Datum_** und **_Inhalt_** der jeweiligen Veranstaltungen - angepasst werden: 

```
1   | Tag | Datum      | Inhalte                                         |
2   |:---:|:----------:|:------------------------------------------------|
3   | Di  | 14.03.2023 | Organisatorisches, Wissenschaftliche Grundlagen |
4   | Di  | 21.03.2023 | Grundlagen Quantitative Datenanalyse            |
5   | Mo  | 27.03.2023 | Einführung in R                                 |
6   | Mo  | 03.04.2023 | Explorative Datenanalyse                        |
7   | Di  | 28.04.2023 | Explorative Datenanalyse (Forts.)               |
8   | Mi  | 05.04.2023 | Explorative Datenanalyse (Forts.)               |
9   | Mo  | 10.04.2023 | Normalverteilung 	                         |
10  | Mi  | 19.04.2023 | Lineare Regression                              |
11  | Mi  | 26.04.2023 | Lineare Regression (Forts.)                     |
12  | Di  | 09.05.2023 | Lineare Regression (Forts.)                     |
13  | Mo  | 22.05.2023 | Inferenz                                        |
14  | Mo  | 12.06.2023 | Inferenz (Forts.)                               |
15  | Mo  | 26.06.2023 | Inferenz (Forts.)                               |
16  | Mo  | 03.07.2023 | Fallstudien                                     |
17  | Mo  | 17.07.2023 | Wiederholung                                    |
```

Für jede Vorlesung gibt es hierfür eine eigene Datei. `WMQD` steht in diesem Fall für die "Wissenschaftliche Methodik - Quantitative Datenanalyse". 
Die Abkürzungen sind entweder bekannt oder in der Haupt-Rmd-Datei in Zeile 16 als Prefix für die jeweilige Vorlesung definiert zu finden:

```
15  initPrelude(
16      "WMQD-",       # Prefix für Terminlisten etc.
17      TRUE           # Soll geprüft werden ob alle Pakete installiert sind?
18  )
```

## **Wichtig** 
*Es kann immer nur **EINE** Skriptfassung erstellt werden! (Entweder das "DozentenSkript" **oder** das "StudierendenSkript" **oder** das "LösungsSkript")* 

*Für die Erstellung mehrerer Skriptfassungen auf einmal siehe Abschnitt "Eine Vorlesung - drei Skripte".*

**STAND: 10. Jan. 2023**