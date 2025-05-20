Bela 
Tag 1:
meeting
Änderungen mit isASCII + strLen mit SIMDe verworfen alte Version von git gezogen 
Die neuen Funktionen gebenchmarkt mit dem Ergebnis, dass sie nicht wesentlich schneller sind.
Neue eigenständige strLength Funktion geschrieben/gedebuggt und Getestet die SIMDe benutzt 


Tag2: 
- Benchmarks für Neues ProgrammInklusive Stringlength Funktion , altes Programm und mzml_danger  für 4 Files Rücksprache mit Bielow per Webex
- Erstellen eines Bashsckripts um eine Statistik zu erstellen, wie oft in der to Native_ Funktion appendAScii aufgerufen wird 
- testen jedes Inputfiles 
- Dokumentation geschrieben
- StringView nochmal getestet einmal mit einer Großen Datei einmal mit einer etwas kleineren
-Anpassungen Vorgenommen und nochmal gebenchmarkt

Tag3 
- Habe strLen Funktion nach Bug untersucht und nachdem ich den bug gefunden habe den bug ausgebessert , sodass er nun alle tests passed
- gesamten Code den Conventions angepasst und kommentiert. 
- Pull Request an Bielows Repository gestellt. 

Tag4: 
- Technische Probleme mit der Remote Verbindung von VSCode mit Nero gehabt. Versucht dies zu fixen. 
- Test geschrieben für Case der alten Code zum Fallen gebracht hat und die neue Implementierung passed. Datentypen (von int -> size_t) einiger interne Berechnungen der strLength Funktion angepasst, um potentielle Fehler die by implicit casts entstehen können zu vermeiden und damit der Code kontinuierlicher zu machen.
- Code der anderen Gruppe angeguckt
- Mit anderer Gruppe besprochen, Kommentare für besseres Verständnis in den Code eingefügt. 
- Finalen Pullrequest gestellt


Fares: 

Tag 1:
Weiterentwicklung der StringLen Funktion. Wir haben die neue Implementierung von Bela getestet und debuggt.

Tag 2:
Durchführung von Benchmarks der appendASCII Funktion mithilfe von ToppTools mit drei unterschiedlich großen Dateien. Die Ergebnisse wurden dokumentiert. Nach dem Meeting mit Ihnen haben wir die Funktion analysiert und geschaut wie oft appenascii genutzt wird ( in 99.99 % der Fälle). Anschließend weitere Benchmarks mit den Tools FileInfo und FileConverter durchgeführt. Zudem wurden die stringview Änderungen erneut mit der großen MzML Datei (15 GB) auf Scratch getestet. Dokumentation von der Laufzeit + Flame Graphs.

Tag 3: 

- Nach dem Pull Request traten einige Fehler in den Tests auf. Diese haben wir analysiert und die Ursache gefunden/gelöst. Das Problem lag an der strlen Funktion.

- Wir haben die Stringview Funktion zusammen mit dem FileInfo auf zwei unterschiedlich großen mzML Dateien gebenchmarkt. Dabei haben wir jeweils Flamegraphs erstellt und analysiert. Auf dem Nero Server zeigte sich ein deutlicher Performance Unterschied, abhängig davon, ob die Änderungen aktiv waren oder nicht. Nach einem Gespräch mit Ihnen kamen wir zu dem Schluss, dass möglicherweise andere Faktoren wie Caching eine Rolle spielen könnten.

- Zusätzlich haben wir unseren Code für die andere Gruppe ausführlich kommentiert, um das Verständnis zu erleichtern. In einem kurzen Austausch haben sie uns ihren Code und die Grundidee dahinter vorgestellt.

Tag 4:

- Wir haben die Stringview Funktion auf einem anderen Server (Augustus) getestet, um herauszufinden, ob sich dort ein ähnlicher Performance Unterschied wie auf Nero zeigt. Das war jedoch nicht der Fall, die Laufzeiten blieben nahezu identisch. Dies könnte Ihre Vermutung bestätigen, dass Caching auf Nero eine Rolle spielt. 

- Auch von diesen Tests wurden Flamegraphs erstellt, dokumentiert und mit den Ergebnissen vom Nero-Server verglichen.






