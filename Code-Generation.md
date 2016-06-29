# Model-to-Code Generation mit Xtend

## Ohne MWE2-Workflow
Verwendet wird das Projekt `CBSCodeGenerationSimple`.

### Installation
In Eclipse müssen folgende Plug-Ins installiert sein:

+ Xtend
+ Xtext
+ Maven

### Maven
Xtext muss via Maven eingebunden werden. Dazu folgenden Codeschnipsel im POM-File im `<dependencies>`-Tag einfügen [[1] ](http://mvnrepository.com/artifact/org.eclipse.xtext/org.eclipse.xtext/2.10.0):

    <!-- https://mvnrepository.com/artifact/org.eclipse.xtext/org.eclipse.xtext -->
    <dependency>
        <groupId>org.eclipse.xtext</groupId>
        <artifactId>org.eclipse.xtext</artifactId>
        <version>2.10.0</version>
     </dependency>

### Code-Generation
Die Code-Generation findet in den beiden Xtend-Dateien `Generation.xtend` und `Generator.xtend` statt. Ausgeführt werden muss die Datei `Generation.xtend` via Rechtsklick `Run as > Java Application`.

Die Generation findet derzeit ohne Workflow statt, weil dieser nicht zum Laufen gebracht werden konnte. Deshalb wird in der Datei `Generation.xtend` das Eingabemodell (`inputModels/mfs.componentbasedsystem`) mittels Xtend "händisch" eingelesen. Anschließend wird der `IGenerator` `Generator.xtend` aufgerufen, welcher die eigentliche Code-Generation durchführt.

Angelehnt ist diese einfache Projektstruktur an:
+ [IGenerator](https://christiandietrich.wordpress.com/2011/07/29/xtend2-code-generators-with-non-xtext-models/)
+ [Einlesen des Eingabemodells](https://stackoverflow.com/questions/12458852/load-emf-model-instance-in-xtend)


## mit MWE2-Workflow (derzeit nicht lauffähig)
Verwendet wird das Projekt `CBSCodeGeneration`.

In Eclipse muss (wenn nicht bereits geschehen) die Xtend Umgebung installiert werden (`Help > Install Modelling Components`).

Das Erstellen einer Xtend-Klasse für die M2C-Transformation wird in diesem [Tutorial](http://rtsys.informatik.uni-kiel.de/confluence/display/TUT/Xtend+1b+-+Code+Generation) beschrieben.

> If you notice that your new class is marked with an error marker because of a missing dependency of the new plug-in project to org.eclipse.xtext.xbase.lib, you can hover over the error with your mouse and have Eclipse add all libraries required by Xtend to your project. [[Quelle](http://rtsys.informatik.uni-kiel.de/confluence/display/TUT/Xtend+2+-+Model+Transformations)]

## Probleme mit OCL
Bei Problemen mit OCL muss beachtet werden, dass die Initialisierung von OCL manuell gestartet werden muss. Mehr dazu hier:

+ [https://wiki.eclipse.org/OCL/FAQ#Embedded_OCL_Issues](https://wiki.eclipse.org/OCL/FAQ#Embedded_OCL_Issues)
+ [https://www.eclipse.org/forums/index.php?t=msg&th=526868&goto=1112295&#msg_1112295](https://www.eclipse.org/forums/index.php?t=msg&th=526868&goto=1112295&#msg_1112295)
+ [https://www.eclipse.org/forums/index.php/t/173157/](https://www.eclipse.org/forums/index.php/t/173157/)

### Pivot Delegates
>If you have textual OCL embedded within Ecore models you need to register the EMF delegates so that EMF gets, calls or validates dispatch the embedded OCL to the OCL delegates. The required registrations may be provided by `OCLDelegateDomain.initialize(ResourceSet)` from the `org.eclipse.ocl.examples.pivot.delegate` package.

>This may be invoked with a null argument to install the registrations in the global EPackage.Registry rather than a specified local registry.

>If you neglect to register delegates, you may get an error of the form "An exception occurred while delegating evaluation of the ..."