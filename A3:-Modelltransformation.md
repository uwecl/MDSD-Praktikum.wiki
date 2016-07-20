# Allgemeines
~~Die Modelltransformation in das Palladio Modell (PCM) wird mit ATL realisiert. Nähere Information dazu findet man in der [Eclipse Dokumentation zu ATL](https://www.eclipse.org/atl/documentation/).~~

Die Implementierung der Transformation befindet sich im Branch [modelTransformation](https://github.com/uwecl/MDSD-Praktikum/tree/modelTransformation).

# QVT-O
## Installation
Über den Eclipse Marketplace muss **QVT Operational** 3.6 installiert werden.

## Ausführen einer Transformation
Sollte im Projekt-Ordner noch kein `.launch`-File vorhanden sein, müssen zum Ausführen einer Transformation zuerst ein paar Einstellungen vorgenommen werden. Dazu auf der `.qvto`-Datei über Rechtsklick `Run as > Run Configurations` unter `Operational QVT Interpreter` für die Transformation ein Input- und Output-Model festlegen.

## QVToDemo
Im Branch [QVTODemo](https://github.com/uwecl/MDSD-Praktikum/tree/QVTODemo) liegt ein Beispiel QVTo-Projekt für die Transformation eines CBS in ein PCM. **Folgende Punkte müssen beachtet werden, damit dieses Beispiel ausgeführt werden kann.** Das Beispiel orientiert sich an diesem [QVTo-Tutorial](http://www.levysiqueira.com.br/2011/01/eclipse-qvto-hello-world/).

### CBS Plug-ins "installieren"
Im Verzeichnis `eclipse/CBS-PlugIn-Export/` liegen `.jar`-Dateien unseres Metamodells (ComponentBasedSystem). Diese müssen in den Plugin-Ordner eurer Eclipse Instanz kopiert werden. Anschließend Eclipse starten.

### Projekt in Eclipse Workspace einbinden
**Leider ist es bisher nicht möglich das QVTo-Projekt in den eigenen Eclipse-Workspace zu *verlinken*.** Es muss deshalb in den Workspace *kopiert* werden! Das geht auch über `Import > Existing Projects into Workspace`. Dort muss dann jedoch bei *Copy projects into workspace* ein Haken gesetzt werden.

### Aufbau Projekt
Das Projekt ist wie folgt strukturiert:

    input/                                       # Enthält alle Input-Modelle
        simpleRepository.componentbasedsystem    # Einfaches CBS-Modell mit einem Repository

    output/                                      # Enthält das transformierte Modell
    
    transforms/                                  # Enthält das eigentliche Transformation
         CBS2PCM.launch                          # Konfigurations-Datei für die Transformation
         CBS2PCM.qvto                            # Transformations-Datei

### Transformationsergebnis
Als Ergebnis der Transformation sollte im `output/`-Verzeichnis eine neues PCM-Modell erstellt werden. Dieses Modell sollte im Falle des `input/simpleRepository.componentbasedsystem`-Eingabemodells ein PCM-Repository-Element mit Namen, Id und Beschreibung enthalten.

# ATL
## Installation
Über den Eclipse Marketplace muss **ATL 3.5** installiert werden.

## Beispiel-Projekt
Ein Beispiel-Projekt befindet sich im Repository unter `eclipse/DemoATL` und ist auf Basis eines [ATL Tutorial](https://wiki.eclipse.org/ATL/Tutorials_-_Create_a_simple_ATL_transformation) entstanden.
Die Transformation transformiert die Mitglieder einer Familie in Personen (männlich oder weiblich).

Die benötigten `.ecore`-Modelle liegen unter `DemoATL/model`. Die Daten der Familie, die transformiert werden sollen, liegen unter `DemoATL/data/sample-Families.xmi`. In diesem Verzeichnis liegt dann auch die Ergebnisdatei `sample-Persons.xmi`, welche die transformierten Personen enthält.

Die eigentlichen Transformationsregeln sind in der Datei `Families2Persons.asm` definiert.

### Ausführen der ATL-Transformation
Ausgeführt wird die Transformation über Rechtsklick auf die Datei `Families2Persons.atl` und `Run As > ATL transformation`. Die Datei `Families2Persons.launch` dient dabei als Konfigurationsdatei für die Transformation. Das Ergebnis der Transformation wird in die Datei `data/sample-Persons.xmi` geschrieben.



