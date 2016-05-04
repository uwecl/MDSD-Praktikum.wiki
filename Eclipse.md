## Projekt einbinden
Das Eclipse-Projekt befindet sich im Verzeichnis `eclipse`. Dort liegt der Projektordner `ComponentBasedSystem`. Dieser kann in Eclipse ganz einfach über `Import > General / Existing Projects into Workspace` importiert werden.

*Es sollte so problemlos möglich sein, parallel daran zu arbeiten. Wenn es doch noch zu Konflikten kommen sollte, können wir das ja noch anpassen.*

## Eclipse einrichten
Anschließend muss die Eclipse Perspektive auf *Modeling* gestellt werden, wenn dies nicht bereits der Fall ist.

Im *Model Explorer* ist die Diagramm-Datei *componentBasedSystem* für das Metamodell unter folgendem Pfad zu finden: `model/componentBasedSystem.ecore/componentBasedSystem`.

Um OCL-Constraints zu formulieren, müssen die *OCL-Tools* installiert werden. Dies ist über `Help > Install Modelling Components` möglich.