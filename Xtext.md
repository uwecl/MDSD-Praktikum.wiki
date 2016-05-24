# Installation
Über den Eclipse-Marketplace `Xtext 2.9.1` installieren.

# Generieren der Grammatik aus dem existierenden Metamodell
Dafür bitte wie in diesem [Tutorial](http://rtsys.informatik.uni-kiel.de/confluence/display/TUT/Xtext+1+-+Creating+a+Grammar+for+an+Existing+Metamodel) vorgehen.

Zudem sind die im Folgenden aufgeführten Schritte zu beachten!

## Anpassen der `import`-Statements
Die Importpfade in der generierten `.xtext` Datei müssen *Platform URIs* sein (obwohl diese eigentlich veraltet sind), weil sonst verschachtelte Pakete nicht erkannt werden können. D.h. anstelle der *Namespace URIs* ( `edu.kit.ipd.sdq.mdsdpc.componentBasedSystem`-Pfade) bitte Folgendes dort einfügen:

    import "platform:/resource/ComponentBasedSystem/model/componentBasedSystem.ecore"
    import "http://www.eclipse.org/emf/2002/Ecore" as ecore
    import "platform:/resource/ComponentBasedSystem/model/componentBasedSystem.ecore#//dataTypes" as dataTypes
    import "platform:/resource/ComponentBasedSystem/model/componentBasedSystem.ecore#//roles" as roles
    import "platform:/resource/ComponentBasedSystem/model/componentBasedSystem.ecore#//behaviourDescription" as behaviourDescription


## Anpassen des Workflows
Damit die `.ecore`- und `.genmodel`-Dateien gefunden werden können, muss der Workflow in der `.mwe2`-Datei wie folgt um den Abschnitt `bean` erweitert werden:

    Workflow {

        bean = org.eclipse.emf.mwe.utils.StandaloneSetup {
            scanClassPath = true
            platformUri = rootPath
            registerGenModelFile = "platform:/resource/ComponentBasedSystem/model/ComponentBasedSystem.genmodel"
        }
	
        component = XtextGenerator {
           // ...
        }
    }

Im Abschnitt `language` muss zudem die folgende Zeile mit dem Pfad zur `referencedResource` ergänzt werden (wenn nicht bereits vorhanden):

    referencedResource = "platform:/resource/ComponentBasedSystem/model/ComponentBasedSystem.genmodel"

## Generieren der Grammatik
Zum Generieren der Grammatik muss der Workflow gestartet werden. Dies geschieht mit Rechtsklick auf die `GenerateMyDsl.mwe2`-Datei und `Run as > MWE2 Workflow`.