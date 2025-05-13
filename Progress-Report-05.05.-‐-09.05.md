Bela 

Tag1: Google Benchmarks für appendAscii Implementierung mit Loopunrolling
Ergebnis Loop -Unrolling ändert nichts -> verworfen.
- Meeting: Besprochen wie man die strLen funktion aus der Xerces Library durch Simde ersetzen kann
- Notewendige details  Ansatzpunkt im Programm für die Änderung identifiziert für die Implementierung der Idee angeeignet und erstes Konzept für Programm entwickelt
Tag2: 
- Überlegt welche Randfülle vom Programm abgedeckt werden müssen, welche Probleme es bei dem Entwickeln des Programms geben kann
- Auf Überlegung basierten test geschrieben um Programm zu Debuggern
- Angefangen mit der Programmierung. Schwierigkeiten mit der unterschiedlichen Größe von Datencontainern gehabt.
Tag3: 
- Probleme mit den Größen der Datencontainer verstanden. Die notwendig Änderungen an dem Programm vorgenommen zb.:( __builtin_ctz verarbeitet 32 bit  -> d.h. ich muss dies bei der Betrachtung oder Weiterverarbeitung des Ergebnisses beachten)
- Probleme mit der Bedingung um die letzten Zeichen die nicht mehr als ganzer 8er Block vorliegen zu verarbeiten und an der richtigen stelle abzubrechen
-> Treffen mit Bielow und Besprechung des Problems 
-> XOR Problemlösung nach dem Meeting nochmal nachvollzogen aufgezeichnet und verstanden und geguckt welche Funktionen ich dafür brauche. Pseudocode geschrieben
Tag4:
XOR Abbruchbedingung implementiert. Angefangen Programm zu testen bugs zu entfernen und neue entstehende Probleme behoben und Test angepasst. Versucht mit GoogleBenchmarks die Neue Implementierung zu benchmarken aber es gab ein Problem mit der Abbruch Bedingung des while loops in isAscii


Fares: 

Tag 1:
Besprechung mit Bela zur geplanten Änderung der StringLen Funktion. Wir haben die Vorgehensweise sowie mögliche Randfälle diskutiert.

Tag 2:
Meeting mit Ihnen zum Problem Hotspot. Dabei haben wir auch die StringLen Funktion betrachtet (wirkt sich nur mit 0.5 % auf die Gesamtlaufzeit aus, kann man aber trozdem verbessern). Außerdem Analyse des Problems mit std::string_view und kleine Recherche zum Unterschied zwischen der Verwendung eines std::string_view Objekts und einem normalen String in der Funktion addSpectrumMetadata. Zudem auch, was genau string_view-Literals sind.

Tag 3:
Vergleichstests der Funktion vor und nach der Umstellung auf string_view, sowohl mit als auch ohne dessen Verwendung. Tests durchgeführt mit dem FileConverter und einer großen Datei (15 GB, nicht auf Scratch). Parallel dazu Weiterarbeit an der appendASCII Funktion, inklusive kleiner Anpassungen und Kommentierung/Dokumentation des Codes.

Tag 4:
Aktuellen Stand der StringLen Implementierung mit Bela besprochen. Versuch, Benchmarks mit Google Benchmark durchzuführen, dabei traten jedoch einige Probleme auf. 