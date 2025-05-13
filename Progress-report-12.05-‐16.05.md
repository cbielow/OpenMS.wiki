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


Fares: 

Tag 1:
Weiterentwicklung der StringLen Funktion. Wir haben die neue Implementierung von Bela getestet und debuggt.

Tag 2:
Durchführung von Benchmarks der appendASCII Funktion mithilfe von ToppTools mit drei unterschiedlich großen Dateien. Die Ergebnisse wurden dokumentiert. Nach dem Meeting mit Ihnen haben wir die Funktion analysiert und geschaut wie oft appenascii genutzt wird ( in 99.99 % der Fälle). Anschließend weitere Benchmarks mit den Tools FileInfo und FileConverter durchgeführt. Zudem wurden die string_view Änderungen erneut mit der großen MzML Datei (15 GB) auf Scratch getestet. Dokumentation von der Laufzeit + Flame Graphs.
