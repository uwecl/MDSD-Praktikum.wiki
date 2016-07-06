# Installation
Über `Help > ...` Sirius installieren (wenn nicht bereits geschehen).

# Sirius Projekt
Das Projekt wurde nach Anleitung dieses [Tutorials](https://wiki.eclipse.org/Sirius/Tutorials/StarterTutorial#Start_creating_a_diagram_editor_with_Sirius) eingerichtet.

Es wird dafür eine *Innere Eclipse Instanz* mit dem `ComponentBasedSystem`-Projekt gestartet.

## Subpackages im `.ecore`-Modell
**Sirius unterstützt *keine* Subpackages im `.ecore`-Modell!**

[Stackoverflow: Generating separate ecore files for the subepackages](https://stackoverflow.com/questions/38046082/generating-the-separate-ecore-files-for-the-sub-epackes-present-in-the-existing)

# Testen des Modelleditors
Zum Testen des Modelleditors geht man wie folgt vor:

1. neues *Modeling Project* im Workspace anlegen (`Rechtsklick > New > Modeling Project`)
2. `.ecore`-Modell zu *Project Dependencies* hinzufügen (`Rechtsklick auf Project Dependencies > Add Model > Browse File System` dort das `.ecore`-Modell aus dem Git Repository (`ComponentBasedSystem/model/componentBasedSystem.ecore`) auswählen.)
3. Als Viewpoint *cbs* auswählen.
    + entweder direkt nach dem Hinzufügen des `.ecore`-Modells oder über `Rechtsklick auf das Modeling Project > Viewpoints Selection`
4. Editor anwenden
    + [a] existierendes Modell (`.componentbasedsystem`) laden
        + `Rechtsklick > Import > File System > ... > mfs.componentbasedsystem` (oder anderes Modell)
        + im Modell auf dem *Repository*-Element `Rechtsklick > New Representation > new repository diagram`
    + [b] neues Modell erstellen
        + t.b.d.