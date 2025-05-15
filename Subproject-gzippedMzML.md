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


5.5: 
*Cache löschen, da Problem mit VSC Server installation
*


6.5 8h
*Benchmarken, mit und ohne gz Zeiten notiert
  1. Boost recht langsam 2 Minuten reine compress Zeit
*Pigz testen 
  1. Pigz via terminal getestet, Dauer 5-8 Sekunden
*Entschieden eine Implementierung mit pigz als option
*Pigz implementiert, prüfen ob pigz vorhanden, wenn ja use pigz sonst default boost
  1. Es gibt noch Fehler beim stream, .gz nur 2.7mb gross
Änderungen vorgenommen .gz jetzt 1.6kb gross

Commit: 

7.5 4h
*Code gefixt, Datei wird jetzt richitg komprimiert
  1. boost noch testen, mzml schreiben funktioniert.
*Wir brauchen statt poppen eine andere Implementierung, da Windows dies nicht kann
*Einlesen in _poppen
*Implementierung von process für pigz

8.5 
*Schreiben direkt in outputfile
*best_speed für boost eingefügt, war nicht mehr vorhanden
*_popen implementiert
*Debuggen
 - Fix von Segmentation fault und Fehler beim Anzeigen von Anzahl Chromatograms behoben

9.5
- Implementierung von -threads für pigz
- Löschen von .tmp files aus openms
- Revert Anpassungen im Code


11.5
- Einfügen von Änderungen aus den Kommentaren, aktuell noch Probleme beim kompilieren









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

Day4 and 5: 
- tried on-the fly compression approach with and without pointer, added debug in the test file
- used counter_filter approach instead of tellp() for offsets as suggested, reset filter, moved chromatograms and spectra offsets to writeTo
- modified writeFooter_ in HandlerHelper, storeBuffer and safeParse_ in MzMLFile (compression worked)
- used counter_filter for compressed and tellp() for uncompressed files as suggested
- moved spectra and chromatogram offsets back to writeSpectrum_ and writeChromatograms_ as suggested, modified both functions according to the new approach, made debug output conditional in storeBuffer
(current storeBuffer is implemented to get fixed-sized output files in order to avoid size related errors but there could be a better way to do it)

Commits: 
https://github.com/anjag01/OpenMS/commit/755f43b4ff729125639f8ecac91d296954ea3075
https://github.com/anjag01/OpenMS/commit/9227b48b2268a2bfce6f90928bf957c96ac41c27
https://github.com/anjag01/OpenMS/commit/330993f238f622ac65475159e42d8c66a0386b37
https://github.com/anjag01/OpenMS/commit/eb5f07470d210a47ebc1234d8152e9cd94eef6de
https://github.com/anjag01/OpenMS/commit/a50bf293b3ce6ab7ad28256ebb345aab9c424e97
https://github.com/anjag01/OpenMS/commit/73491132d8805cba7a1b7f41ea167055c92e7ed9
https://github.com/anjag01/OpenMS/commit/a5fc8b1aac1c61a45002395e02aade16191b6d10
https://github.com/anjag01/OpenMS/commit/9f05be9dc5075e828ae95899c773ee42b665584e
https://github.com/anjag01/OpenMS/commit/1b5b9c99f8206775825141987a4064b954d843e2
https://github.com/anjag01/OpenMS/commit/3639eb2120aae3820800c929303dd0dab2b50df1
https://github.com/anjag01/OpenMS/commit/fff6aa845bc3dec8089564b0a17eb04c16f53354
https://github.com/anjag01/OpenMS/commit/8d005c13948a27cfca338192aa572f1bbde0aabc
https://github.com/anjag01/OpenMS/commit/27e9db96e396f44358419d27a3858ce01849cc20
https://github.com/anjag01/OpenMS/commit/51954396fd3d07f6ae9750a4b2fa1cc81741eff5
https://github.com/anjag01/OpenMS/commit/8c44c0e3e36aa14c3e053c1d6cee4170a2b83f84
https://github.com/anjag01/OpenMS/commit/f67ceed8afdc52e00c5890296a829fd2636e5ed8
https://github.com/anjag01/OpenMS/commit/5dc34aac5653e9982c87fc8fed0bb820560f976b
https://github.com/anjag01/OpenMS/commit/f528e5e3cf669591b2c7a2643cecfbf9ef6f65fa
https://github.com/anjag01/OpenMS/commit/d43ce1bdde083a169297830b3dc085ba11a48b66
https://github.com/anjag01/OpenMS/commit/f1b7312b228fc4bf955dc8d02a46101e210ed8d4

05.05: 
- benchmarked in build directory, new clean directory , used boost's best_speed parameter and benchmarked
- removed debugs and definition of expected sizes and trailers from storeBuffer to see if it affected the speed(was just 3 secs faster)
- looked into the current error invalid byte-sequence error, added header encoding in writeTo to see if it'd help(it didn't so reverted it) and tested without compression

Commits:
https://github.com/OpenMS/OpenMS/commit/35cff7c89589896825b72c744bf651b987ae90a0
https://github.com/OpenMS/OpenMS/commit/b73e774782e52002a44514a03b72dcef1b1968b6
https://github.com/OpenMS/OpenMS/commit/64c04f3faa2b811795383c28f0deebeebc8b6f6b
https://github.com/OpenMS/OpenMS/commit/cff34c95a936cc515dc4b5f567501259d23ad501

06.05: 
- removed validate section from Classtest as suggested, looked into pigz (was sick so couldn't do much, would make up for that in the coming days)

Commits: 
https://github.com/OpenMS/OpenMS/commit/92710e4fdd218de12b37d9394b590d274ed092d0
https://github.com/OpenMS/OpenMS/commit/b0d7f5a2efe20c1a4d29d58796cced83c56907f4

07.05: 
- looked into Nils's pigz implementation in writeTo, enabled offsets when indexing in writeSpectrum_ und writeChromatogram_, tested the implementation (indexing was not supported), used boost::iostreams::filtering_ostream and counter in writeTo as suggested, replaced the PipeStreamBuf and popen logic with bp::opstream and bp::child (got errors related to declarations of use_pigz and c_idx so modified the code again), the test passed but pigz was still refusing to process the output file, updated the code to make it use pigz -c instead and write directly to the .gz file (code didn't work,build stopped)

Commits: 
https://github.com/anjag01/OpenMS/commit/ff0c47bf6cc513194f15aecb6c944c95a651ab20
https://github.com/anjag01/OpenMS/commit/26d5734f5a1ea717ec53ca58e136459833573abe
https://github.com/anjag01/OpenMS/commit/726fe576316129bbf3a6eaad39031876097756e9
https://github.com/anjag01/OpenMS/commit/7762e9eaf51e8e18e38befba297dac9627b55983
https://github.com/anjag01/OpenMS/commit/8a44a7ca5eb9fef45b95903c5077e6533acbf6c3
https://github.com/anjag01/OpenMS/commit/a5e0eccdadbc6fe09ab187a0c2e46101300b430b

08.05:

looked into _popen, went through Nil's implementation of pigz in writeTo and talked to him about it, benchmarked with that implementation, added a subsection Compression of mzML files as suggested

Commit: 
https://github.com/OpenMS/OpenMS/commit/dc031b84e803e4bb65757a28644bb77b7fa9c632

09.05 and 11.05: 

added max_threads in pigz implementation as suggested and ran the test, forward declared the class basic_counter in MzMLHandler.h as suggested, removed definitions of expected sizes and trailers from storeBuffer(got buffer size related error), worked on the documentation for the project 

Commits: 
https://github.com/OpenMS/OpenMS/commit/64ad5094e5d6d041f96f23500a8f49442ffd357b
https://github.com/OpenMS/OpenMS/commit/0be3059ca25bf1dcbeae8ef1c0bf1b0bbf86ae29
https://github.com/OpenMS/OpenMS/commit/36212b6ce4d4b8a9aa6a0b2f3fff3da2c77e4706

12.05: 
added num_threads in writeTo, reverted it, modified writeFooter, looked into pimpl and dynamic compression

Commits:
https://github.com/OpenMS/OpenMS/commit/1a9011d019b1e73c8ad2eafbdd73e8b896aaa7ed
https://github.com/OpenMS/OpenMS/commit/129db2ff4a68c4902164c5419cc10acddc6f8e62

13.05:
tried to figure out the buffer size related error(made several changes related to indexing in writeTo, writeFooter_, storeBuffer and test file to tackle it), removed duplicate offsets from writeTo as suggested, looked into Nils's dynamic compression and pimpl in writeTo and added it to my repository

Commits: 
https://github.com/OpenMS/OpenMS/commit/40f03dac5d5e8001a9f0d590f5456d6c0f4299a2
https://github.com/OpenMS/OpenMS/commit/8c6965fc0ef63a5ebbb61460844572986cce109a

14.05:
fixed some errors in writeTo, added pimpl in writeHeader, writeSpectra_, and writeChromatogram_, tried to run the test, got some issues related to Boost::filesystem during cmake (so added it in CMakeLists.txt), set boost to stop using static libraries, cmake was throwing a lot of errors related to boost and some other liibraries (probably cause i messed up some cmake files), set some more explicit flags to run cmake, went through the other group's PR

Commits: 
https://github.com/anjag01/OpenMS/commit/9835e78d5ca1ddfc7b9e92cab0f11f05b26db9c8
https://github.com/anjag01/OpenMS/commit/152b433fa13b69b232fcd9afef99e163864c61f6
https://github.com/anjag01/OpenMS/commit/79157c4ca3c33432c9801d76629e1f7875f0180b

15.05:
set cmake -fPIC on, set some flags in includes.cmake, modified writeTo to use _popen/popen again, fixed some issues in writeFooter_ in MzMLHandlerHelper, added impl in offsets in writeSpectra_ and writeChromatogram_, added impl in delegated c'tor in handler file, removed header encoding from storeBuffer, modified header encoding and substring length in test file based on expected output, added debugs in safeparse_ and test file to figure out the cause of parse error, compression returned empty files

Commits: 
https://github.com/OpenMS/OpenMS/commit/7b7687efaf16de2f033c4c740d49ab3526741b02
https://github.com/OpenMS/OpenMS/commit/640a1749e1ae99e594435cec7168108dc724dfb8
https://github.com/OpenMS/OpenMS/commit/b396b838ef295b318708e735c722302417b79fc6
https://github.com/OpenMS/OpenMS/commit/9a44950a903c40d4144f24b0f04bd90fdae125a4
https://github.com/OpenMS/OpenMS/commit/e53a4ee6a334f1d9b8c6a4e6cb66868861478aa6
https://github.com/OpenMS/OpenMS/commit/0bae9145674b482fb6ce1ee0cde49e6a9c900d68


