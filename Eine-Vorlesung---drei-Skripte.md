**Bleiben wir beim Beispiel der Vorlesung "Wissenschaftliche Methodik - Quantitative Datenanaylse":**

# Welche Skriptfassungen gibt es?

Die Vorlesungsskripte gibt es in den Versionen 
* **DozentenSkript** - enthält Übungsaufgaben inkl. der Lösungen, 
* **StudierendenSkript** - enthält Übungsaufgaben ohne Lösungen, sowie 
* **LösungsSkript** - enthält lediglich die Lösungen der Übungsaufgaben.

# Wie erstelle ich alles auf einmal?

Der einfachste Weg alle drei Skriptfassungen auf einmal zu erstellen ist über die `makerender.bat` oder `makerender.sh` Datei. 

Diese rufen `makerender.R` mit den angegebenen Parametern auf und führen diese aus. Alternativ kann diese Datei auch direkt verwendet werden, indem die Parameter hier angepasst werden und die Datei über den `source`-Button oder den Befehl `source("makerender.R") ausgeführt wird.

## Benutzung der .bat oder .sh Datei
* In der .bat Datei muss in Zeile 8 `set RSCRIPTEXE="%ProgramFiles%\R\R-4.2.1\bin\x64\Rscript.exe"` zunächst sichergestellt sein, dass der Pfad zur lokal installierten R-Installation führt. Liegt diese standardmäßig im Ordner "C:\Program Files" kann der Pfad so bestehen bleiben und es muss lediglich geprüft werden, ob die R-Versionsnummer stimmt (z.B. `R-4.2.2`) und ggf. angepasst werden.
Falls R unter einem anderen Speicherort installiert sein sollte, muss der Pfad `%ProgramFiles%` (z.B. `C:\Benutzer\Programme` o.ä.) ebenfalls entsprechend gesetzt werden.
* Falls das Terminal direkt in RStudio verwendet wird und dieses auf Git Bash eingestellt sein sollte (an der farbigen Pfaddarstellung zu erkennen), muss zunächst zur Eingabeaufforderung umgeschaltet werden. Hierzu kann man im Terminal `> cmd` eingeben und abschicken.
* Ist der Pfad zur R-Installation korrekt gesetzt, kann man sich im Terminal mit dem Befehl `makerender --help` die Parameter anzeigen lassen, mit denen verschiedene Optionen für die Erstellung der Unterlagen angegeben werden können. 
* Mit dem Befehl `> makerender.bat WissMethoden-QuantitativeDatenanalyse` wird zunächst mit den bereits vorhandenen Voreinstellungen das Skript zur Vorlesung in allen drei Fassungen (Dozi, Studi und Lösungen) erstellt. Der Name der Vorlesung entspricht dem Namen der zugehörigen Rmd-Datei.

Folgende Parameter können für die Ausführung mit angegeben werden:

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

Wenn Sie nun die drei Skriptversionen für WMQD erstellen wollen, inklusive einer privaten Vorstellung für das Semester 2023 und den Studienort Essen, können Sie dies über folgenden Befehl in der Kommandozeile anfordern:

```
makerender.bat -s "SoSe 2023" -o "Essen" WissMethoden-QuantitativeDatenanalyse
```

oder analog:

```
makerender.bat --semester="SoSe 2023" -studienort="Essen" WissMethoden-QuantitativeDatenanalyse
```

Die Parameter zur Personalisierung werden, bei Bedarf, zuvor in der `makerender.R` Datei auf `TRUE` gesetzt (private Vorstellung: `ShowPrivate` -- Zeile 27 -- oder Zeitplan der Vorlesung einbauen: `showVorlesungsplan` -- Zeile 34).