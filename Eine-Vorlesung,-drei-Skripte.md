**Die Erstellung der Vorlesungsunterlagen am Beispiel "Wissenschaftliche Methodik - Quantitative Datenanaylse" (WMQD):**

# Welche Skriptfassungen gibt es?

Die Vorlesungsskripte gibt es in den Versionen 
* **DozentenSkript** - enthält Übungsaufgaben inkl. der Lösungen, 
* **StudierendenSkript** - enthält Übungsaufgaben ohne Lösungen, sowie 
* **LösungsSkript** - enthält lediglich die Lösungen der Übungsaufgaben.

# Wie erstelle ich alles auf einmal?

Der einfachste Weg alle drei Skriptfassungen auf einmal zu erstellen ist über die `makerender.bat` oder `makerender.sh` Datei. 

Diese rufen die Datei `makerender.R` mit den angegebenen Parametern auf und führen diese aus. Alternativ kann diese Datei auch direkt verwendet werden, indem die Parameter darin angepasst werden und die Datei über den `source`-Button oder den Befehl `source("makerender.R")` ausgeführt wird.

## Verwendung der makerender.R Datei
Wenn die `makerender.R` Datei verwendet wird, sind in Zeile 21-67 ggf. ein paar Einstellungen vorzunehmen: 

**Zu allererst:** sollten die **Prüfungsleistungen** nochmals **kontrolliert** und ggf. angepasst werden! Diese finden sich in der Datei `Inhalte/xxx-Organisatorisches.Rmd` - Zeilen 43-56, wobei `xxx` für die jeweilige Vorlesung (*WMQD, WM, QMEval, DES, QFM*) steht.

* Für das Einbinden einer privaten Vorstellung den Parameter `ShowPrivate` in Zeile 27 auf `TRUE` setzen. - _Dann muss zudem die Datei_ `Inhalte/private/private.R` _sowie_ `Inhalte/private/private-Vorstellung.Rmd` _angepasst werden. (Siehe den Wiki-Eintrag **Erstellen einer privaten Vorstellung**)_.
* Für das Einbinden eines Vorlesungszeitplans den Parameter `showVorlesungsplan` in Zeile 34 auf `TRUE` setzen. - _Dann muss zudem die Datei_ `Vorlesungstermine/xxx-default.Rmd` _angepasst werden. (Siehe den Wiki-Eintrag **Erstellen eines Vorlesungszeitplans**)_.
* Zur Angabe des aktuellen Semesters den Parameter `Semester` in Zeile 41 anpassen.
* Um den eigenen Namen anzugeben den Parameter `Dozent` in Zeile 45 anpassen.
* Die Angabe des Studienortes erfolgt über den Parameter `Studienort` in Zeile 49.
* Welche Vorlesungsunterlagen erstellt werden sollen, wird über den Parameter `defaultFilename` in Zeile 66 über Angabe des `Rmd`-Dateinamens angegeben.

```
21  # -- Standardeinstellungen definieren  -----------------------------------
22  DEBUG <- FALSE  # Debug-Meldungen ausgeben
23  DEBUG_source <- FALSE  # TRUE erzeugt eine Kommandozeile für Debug im Debugger
24  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
25  # Private Vorstellung mit einbauen? via Inhalte/private/private-Vorstellung.Rmd
26  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
27  ShowPrivate <- FALSE  # 
28  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
29  # Benutze die Informationen aus der Datei Inhalte/private/private.R?
30  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
31  UsePrivate <- TRUE  # 
32  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
33  # Erstelle Vorlesungsplan aus der Datei Vorlesungstermine/xx-default.Rmd
34  showVorlesungsplan <- FALSE
35  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
36  # Angabe des Semesters. 
37  # Sommersemester: "SoSe 20XX"
38  # Wintersemesrer: "WiSe 20XX/XX"
39  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
40  #Semester <- "WiSe 2021/22"  # Standard Semesterangabe (SoSe XXXX / WiSe XXXX/XX)
41  Semester  <- "SoSe 2023"     # Standard Semesterangabe (SoSe XXXX / WiSe XXXX/XX)
42  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
43  # Angabe der/des Lehrenden. Standard ist "FOM Dozent:in"
44  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
45  Dozent <- "FOM Dozent:in"  # Standard Dozent:innenangabe
46  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
47  # Angabe des Studienortes. Standard ist "FOM"
48  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
49  Studienort <- "FOM"  # Standard Studienort
50  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
51  # Mit welchem LaTeX Programm soll übersetzt werden?
52  # Seit Januar 2022 ist xelatex die Standardmethode! Vorher war es pdflatex
53  # Möglich sind daher: "xelatex", "lualatex" und "pdflatex"
54  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
55  latex_engine <- "xelatex"
56  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
57  # Anhängsel an den Dateinamen, falls benötigt. Hiermit sollte eigentlich#
58  # die Möglichkeit bestehen für verschiedene Standorte Skripte zu erstellen
59  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
60  midfix <- ""
61  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
62  # Angabe des Skriptes, welches übersetzt werden soll,
63  # falls keines direkt angegeben wurde.
64  # Dabei handelt es sich um den Dateinamen ohne die Endung ".Rmd".
65  #- - - - - - - - - - - - - - - - - - - - - - - - -  - - - -  - - - - - - -
66  defaultFilename <- "Wissenschaftliche-Methodik"
67  # ------------------------------------------------------------------------
```

### makerender.R Datei ausführen
Sind alle Parameter korrekt gesetzt und ggf. die Dateien zur Personalisierung angepasst, werden die Folien über den `source`-Button oder den Befehl `source("makerender.R")` erzeugt.

## Verwendung der .bat oder .sh Datei
Beim erstmaligen Verwenden der `.bat`-Datei oder ggf. nach einem Update von R:
* Öffnen Sie die .bat Datei und passen Sie in Zeile 8 den Pfad und die R Version so an, dass er auf Ihre lokal installierte R Installation verweist: 
```
set RSCRIPTEXE="%ProgramFiles%\R\R-4.2.2\bin\x64\Rscript.exe"
``` 
Falls R nicht standardmäßig unter "C:\Program Files" installiert sein sollte, müsste der Pfad `%ProgramFiles%` also entsprechend angepasst werden (z.B. `C:\Benutzer\Programme` o.ä.).

Zur Verwendung der .bat Datei wird das Terminal benutzt: 
* Falls das Terminal direkt in RStudio verwendet wird und dieses auf Git Bash eingestellt sein sollte (an der farbigen Pfaddarstellung zu erkennen), muss zunächst zur Eingabeaufforderung umgeschaltet werden. Hierzu kann man im Terminal `> cmd` eingeben und abschicken.
* Ist der Pfad zur R-Installation korrekt gesetzt, kann man sich im Terminal mit dem Befehl `> makerender --help` die Parameter anzeigen lassen, mit denen verschiedene Optionen für die Erstellung der Unterlagen angegeben werden können. Dies ist zugleich ein guter Test, ob Pfad und Versionsnummer korrekt gesetzt sind und die Installation von R gefunden wird. Andernfalls erhält man statt der Anzeige der Hilfe eine Fehlermeldung.
* Mit dem Befehl `> makerender.bat WissMethoden-QuantitativeDatenanalyse` wird zunächst mit den bereits vorhandenen Voreinstellungen das Skript zur Vorlesung in allen drei Fassungen (Dozierenden-, Studierenden und Lösungsskript) erstellt. Der Name der Vorlesung entspricht dem Namen der zugehörigen `Rmd` Datei.

Folgende Parameter aus der `> makerender --help` Ausgabe können für die Ausführung mit angegeben werden:

```
Options: 
        -h, --help 
                show this help message and exit
        -v, --verbose
                Erweiterte Ausgabe von Laufzeitinformationen
        -c, --clean
                Zu Beginn alle temporären Dateien löschen 
        -d, --dls
                Erzeugen eines DLS Skripts
        -s SEMESTER, --semester=SEMESTER
                Semesteranagabe einstellen
        -o STUDIENORT, --studienort=STUDIENORT
                Studienort einstellen
        -l LECTURER, --lecturer=LECTURER
                Vortragende:n einstellen
        -a AUTHOR, --author=AUTHOR
                Vortragende:n einstellen
        -e LATEX-ENGINE, --lates-engine=LATEX-ENGINE
                LaTeX engine [xelatex/pdflatex/lualatex]
        --layout=LAYOUT
                Layout [FOM/eufom]
        -m MIDFIX, --midfix=MIDFIX
                Wird zwischen dem Dateinamen und der Endung eingefügt
        --nostudi
                Studierendenskript nicht erstellen
        --nolsg
                Lösungsskript nicht erstellen
```

### .bat-Datei ausführen
Wenn Sie nun z.B. die drei Skriptversionen für WMQD für das Sommersemester 2023 und den Studienort Essen erstellen wollen, können Sie dies über folgenden Befehl in der Kommandozeile anfordern:

**Prüfungsleistungen korrekt?** 

Überprüfen Sie die Prüfungsleistungen in der Datei `Inhalte/xxx-Organisatorisches.Rmd` - Zeilen 43-56 - auf Korrektheit / Aktualität, wobei `xxx` für die jeweilige Vorlesung (*WMQD, WM, QMEval, DES, QFM*) steht.


**_Soll noch personalisiert werden?_**

Dann zunächst noch in der `makerender.R` Datei Zeile 27 `ShowPrivate` auf `TRUE` setzen und die Dateien `Inhalte/private/private.R` und `Inhalte/private/private-Vorstellung.Rmd` anpassen. 
<br> _Siehe auch Wiki-Eintrag: **Erstellen einer privaten Vorstellung**_

**_Soll noch ein Vorlesungszeitplan eingebaut werden?_**

Dann noch in der `makerender.R` Datei in Zeile 34 `showVorlesungsplan` auf `TRUE` setzen und die Datei`Vorlesungstermine/xxx-default.Rmd` anpassen. 
<br> _Siehe auch Wiki-Eintrag: **Erstellen eines Vorlesungszeitplans**_

**Dann:**
```
> makerender.bat -o "Essen" -s "SoSe 2023" -l "Mein Titel. Mein Name" WissMethoden-QuantitativeDatenanalyse
```

oder analog:

```
> makerender.bat --studienort="Essen" --semester="SoSe 2023" --lecturer="Mein Titel. Mein Name" WissMethoden-QuantitativeDatenanalyse
```

***
**Hinweis**: Genauso kann die `.sh`-Datei verwendet werden. Hier muss in der sh-Datei nichts weiter geändert werden. Die Angabe der Optionen erfolgt genauso wie bei der `.bat`-Datei.

