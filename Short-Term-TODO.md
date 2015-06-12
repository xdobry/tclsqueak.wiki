# (Done) Safe Class body version like method body

class definition in method damit die änderungen versionier sind

**Idee**
Das body ändert sich nur bei klassen und prozeduren (superclass, variable, parameter)
Erstmal nur klassen

* object def is eine methode von typ (object_def) name __object_def
* Bei einlesen muss es als erster ausgeführt sein (wenn es da ist wird body ignoriert)
* Es wird immer ein methoden descriptor defür gemacht die Updates werden dann umgeleitet 
   Für die Kompatibilität kann man body auch updaten
* Bei Change script muss es besonders behandelt werden ()
* Wo wird es geladen. Direkt in IDEStart
* Wenn es immer doppelt in body ist dann muss man das laden nicht ändern.
* Gui für body versionen - Extra Element
   definition - versions
              - info
* Bei landen wird die methode Method Type wird dynamisch benutzt
   
    `my get${type}Method $name` -   man braucht also getDefMethod

           IDE::ClassDescription instproc updateDefbody {} {
                 my updateAttributes defbody
                 [my getComponent] checkRequirementsForClass [my getObject]
           } 

* brauche methode get body descriptor (mit lazy init)
* der body descriptor leitet von besonderen klasse. Es kann richtig den inhalt auslesen
(es geht auf object getBody)
* Änderungen über name()
* Import
* Load

# (Done) Support for Namespaces

###Grundliegendes
* eine componente hat ein namespace (dann kann man keine namespace bei procs group definieren)
* Alle definitionen werden in einen namespace durchgefürht
* kann man namespace ändern (wenn ja dann solte es nur in der componenten gespeichert werden)

###Probleme
* Intro Proxy kennt keine namespaces kann aber mit full namen umgehen (wichtig für introspection)
* Außer Component browser müssten alle tools (debugger, stack, object browser) mit namespaces umgehen können
* Namespaces sind einfach namen (gemeinsames prefix der namen) - stimmt nicht ganz
* Namespaces sollen in comp browser angezeigt werden (Auch klassen hierarchy? wenn alle gleich)
* viele componenten können gleiche namespace verwenden
* Es gibt keine besondere namespace init script (kann man nicht abfragen)

###Ideen
* IntroProxy ist namespace gebunden (? nicht so gut)
* Was gibt getObject getClasses der Component (full namen oder nicht full namen)
* Component hat methode getFullName
* Es gibt getObjects und getObjectsFull
* IDE zeigt namespace der Componenten neben dem Namen
* Man muss die Script erzeugung anpassen
* Der Method View muss den Namen ohne Namespace anzeigen oder Mit (besser erstmal mit)
 

Idee alles arbeitet intern mit vollen namen.
* Die Imports in Source sind in namespace
* Dann gibt es nur methoden getObjectsLocal getClassesLocal (für die Anzeige)
* Es muss 2 arten von proxy methoden geben (full und lokal) oder bentzt component eigene methoden (oder modifiziert es durch abschneiden)

- GUI Autocompletion muss angepasst werden
- Wie funktioniert dann namespace browser

## (Done) Adapt datetime handling for sqlite3

* column type DATETIME
* NOW is datetime('now')
* time function datetime(t,'localtime')
