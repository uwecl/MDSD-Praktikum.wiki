## Projekt einbinden
Das Eclipse-Projekt befindet sich im Verzeichnis `eclipse`. Dort liegt der Projektordner `ComponentBasedSystem`. Dieser kann in Eclipse ganz einfach über `Import > General / Existing Projects into Workspace` importiert werden.

*Es sollte so problemlos möglich sein, parallel daran zu arbeiten. Wenn es doch noch zu Konflikten kommen sollte, können wir das ja noch anpassen.*

## Eclipse einrichten
Anschließend muss die Eclipse Perspektive auf *Modeling* gestellt werden, wenn dies nicht bereits der Fall ist.

Im *Model Explorer* ist die Diagramm-Datei *componentBasedSystem* für das Metamodell unter folgendem Pfad zu finden: `model/componentBasedSystem.ecore/componentBasedSystem`.

Um OCL-Constraints zu formulieren, müssen die *OCL-Tools* installiert werden. Dies ist über `Help > Install Modelling Components` möglich.

## Instanzen des Meta-Modells
### Media Files System Beispiel
Im Repository liegt ein Verzeichnis `ComponentBasedSystemApplication`, dieses enthält konkrete Instanzen unseres Meta-Modells. Darin befindet sich ein Eclipse-Projekt `MediaFilesSystem`. Dieses Projekt soll für die Media Files System Modelle verwendet werden.

Um ein konkretes Modell wie das Media Files System Modell zu erstellen, wird eine neue Eclipse-Instanz gestartet.
Hierfür müssen zuerst noch Einstellungen vorgenommen werden, dass diese innere Eclipse-Instanz im richtigen Workspace ausgeführt wird. Der korrekte Workspace für die innere Eclipse-Instanz ist das Verzeichnis `ComponentBasedSystemApplication`.

Mit Rechtsklick auf `ComponentBasedSystem` und `Run As > Run Configurations ...` öffnet sich der Dialog für die benötigten Einstellungen. Dort muss unter `Eclipse Application > Eclipse Applciation` die *Location* auf folgenden Pfad gesetzt werden: `${git_dir}/../ComponentBasedSystemApplication`.

Nun lässt sich die innere Eclipse-Instanz über Rechtsklick auf das `ComponentBasedSystem` Projekt und `Run As > Eclipse Application` starten.
Im Projekt Explorer der inneren Eclipse-Instanz sollte dann ein Projekt `MediaFilesSystem` erscheinen. Darin können die einzelnen Modelle des Media Files Systems erstellt und verwaltet werden.
