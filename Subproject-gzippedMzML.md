## Week 28.04 - 04.05.

Goals for this week: <PLEASE ADD>

### Worked on
Member N.B.:

Day1: Montag 
-Aktualisierung repo


Day2:
Dienstag 8h
* Entfernen unnötiger includes wordexp, ~ expand in file path.
* Schreiben auf tmp entfernt wird jetzt direkt in den file geschrieben.
* In files() die Änderungen rückgängig gemacht.
* Kommentare ins Englisch abgeändert.
* Test_true() in MzMLFile_Test angepasst
* Debugger eingerichtet
* Debugging von compress da access error. 
* Testen von Abwandlungen von der lambda Funktion, da Vermutung, dass Access error dort auftritt.
* Code ohne lambda Funktion ausgeführt. 
—-> Code hat keinen Access error mehr, schreibt .gz, diese ist aber leer. 
Commit von aktuellem Code

Day3: Mittwoch 4h
* Entfernen der lambda Funktion
* 3 Versionen probiert mit debugging
  1. Version mit uniquepointer behalten, da bis dahin beste Ergebnisse
* Nach Rücksprache herausgefunden, es werden 2 streams erstellt deshalb .gz file sehr klein/ Access error.
* Code hat segmentation fault 
* Debugger zeigt auf .hpp, Fehler wird aber in der compress Funktion auftreten.

Commit: https://github.com/cbielow/OpenMS/pull/157/commits/30bb28508d46a7669f67186648f5dd7174f20038

Day4: Donnerstag 4h
* Erstellen von gstream Beispiel um Aublauf besser zu verstehen.
* Testen ob auf dem richtigen Stream geschrieben wird
* flush reimplementiert
* Debugging von Segmentation Fault und Random Access Error.

Commit:

Day5: 8h Freitag
* Anjali Unterstützung beim einrichten des Debugger gegeben, Inhalt von launch.json weitergeleitet.
* Debuggen der aktuellen Version, da wieder Random Access Error, nach Änderungen im Code.
* nach Rücksprache, Tipp bekommen, es gibt os.tellp() bei Int64 offset = os.tellp() dieses entfernt und auf 0 gesetzt.
* Code hat keinen Random Access Error mehr, dafür jetzt 
     1. Validation error in file 'MzMLFile_test_1223.tmp.gz' line 1 column 1: invalid multi-byte sequence
     2. Error: mzML file does not validate against XML schema 'MzMLFile_test_1223.tmp.gz' invalid file 'MzMLFile_test_1223.tmp.gz' (type: 
        mzML): failed
* Implementierung von counter in den Code
     1. Schwierigkeiten beim einbinden von #include <boost/iostreams/device/counter.hpp> nicht erkannt, stattdesssen #include 
        <boost/iostreams/filter/counter.hpp> benutzt.
* Code hat aktuell die Fehler:
     1. Validation error in file 'MzMLFile_test_1223.tmp.gz' line 1 column 1: invalid multi-byte sequence
     2. Error: mzML file does not validate against XML schema 'MzMLFile_test_1223.tmp.gz' - invalid file 

Commits: https://github.com/cbielow/OpenMS/pull/157/commits/d7191d79354ff825626c1ba231eac61f9bffaa49
         https://github.com/cbielow/OpenMS/pull/157/commits/2a0fc3c884e617410f6ad8f8617c8a3e97ece34b

Day6: 8h Sonntag
*Fehler bei MzMLFile_test: Validation error in file 'MzMLFile_test_1209.tmp.gz'
*FileConverter: .gz wird erstellt, .gz ist 1.6gb gross von 3.2gb
*Store index für compress via counter, bei uncompress via tellp(), dafür strategic pattern verwendet
*Debuggen, da random access error wieder aufgetreteten
*Access Error konnte behoben werden
*Mit FileConverter wieder eine .gz erstellbar MzMLFile_test hat selben Fehler wie zu Beginn

Commits:










### Worked on
Member A.G.:

Day1: 
- updated storeBuffer function in MzML.cpp 
- experimented with filtering-streambuf in writeTo function
- wrote a lambda function in writeTo to write the full MzML XML file to any ostream

Major commits: 

https://github.com/OpenMS/OpenMS/commit/b5c32708ed5520c289722c5a094e002a3b40d866
https://github.com/OpenMS/OpenMS/commit/f2e4ce21678c5ca20c29a6d41907328e159b0921
https://github.com/OpenMS/OpenMS/commit/bad5bf3813b9bea87575e681403c3961497446b9
https://github.com/OpenMS/OpenMS/commit/24ef6c2d70efde49f07fe5ceea48e09d8dfc8009
https://github.com/OpenMS/OpenMS/commit/7a0327a4c84ea490d6ee6ebfa949ec3b56af3fe5

Day2: 
- experimented with zlib in writeTo for compression (forgot to commit)
- updated writeTo, store and storeBuffer (https://github.com/OpenMS/OpenMS/commit/2e2b6a84e97036bf53c498b1105ed8e74b7da949) 

 Day3: 
- tried temporary buffer approach in writeTo(compression seemed to work but got issues related to buffer sizes)
-  tried different approaches without using temporary buffer but the compression did not work
-  updated the storeBuffer function in test file to check the indices for spectra and chromatograms
-  switched to temporary buffer, used tempfile in storeBuffer to avoid issues related to buffer sizes, reverted it when that did not work either


Major commits: 

https://github.com/OpenMS/OpenMS/commit/bdb11c23a08a6712dc8e46d9422f982c42f9323e
https://github.com/OpenMS/OpenMS/commit/077641e25cfcaa839edf03b702a8970c41e43c02
https://github.com/OpenMS/OpenMS/commit/a14b3f5b60c4ac8e1e877ff729ebca7c938fb124
https://github.com/OpenMS/OpenMS/commit/597c82c357d2c6148c6a3416cf09c8152a2af3eb
https://github.com/OpenMS/OpenMS/commit/597c82c357d2c6148c6a3416cf09c8152a2af3eb
https://github.com/OpenMS/OpenMS/commit/43100bdf0cbb6104e47360c7bfbb9911089c6f63
https://github.com/OpenMS/OpenMS/commit/d21667a950a146b5532958307758411b9fff1f4f

Day4:

