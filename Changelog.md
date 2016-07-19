# Meta-Modell

+ `Environment` Klasse hinzugefügt, welche `Container` und `Links` aggregiert.

+  `Repository` Klasse hinzugefügt, um `Components` und `Interfaces` zu aggregieren.

+ Richtung der Assoziation zwischen `ComponentBasedSystem` und `AssemblyContext` getauscht. Das System verwaltet die Instanzen der Komponenten (`AssemblyContexts`), nicht umgekehrt.

+ Falsche Referenz zwischen `AllocationContext` und `Component` gelöscht und durch eine Referenz zwischen `AssemblyContext` und `Component` ersetzt.

+ Referenz zwischen `AssemblyContext` und `Role` entfernt, weil bereits über die `Component` spezifiziert.

+ `CompositeComponent` aggregiert jetzt `AssemblyContexts` statt `Components`.

+ `Types` angepasst
    + Types werden jetzt von `ComponentBasedSystem` aggregiert.
    + `Simple`-Type enthält ein Attribut `kind`, welches die Art des Simple-Type angibt.
    + Arten von Simple-Types werden durch das Enum `simpleTypes` definiert.
    + `Complex`-Types aggregieren mind. 2 `Simple`-Types

+ `Components` aggregieren jetzt Rollen, anstelle auf `Interfaces` zu referenzieren. Jede Rolle wiederum referenziert ein `Interface`.

+ `DelegationConnectors` werden jetzt von `CompositeComponents` aggregiert und referenzieren auf zwei Rollen.

    + *Zum Verständnis:* `DelegationConnectors` verbinden die provided Schnittstelle einer inneren Komponente mit der provided Schnittstelle der `CompositeComponent` oder die required Schnittstelle einer inneren Komponente mit der required Schnittstelle der `CompositeComponent`. Für jede Schnittstelle der `CompositeComponent` muss daher ein `DelegationConnector` existieren.

+ `AssemblyConnectors` werden jetzt von `ComponentBasedSystem` aggregiert. Bisher war das noch nicht modelliert. Damit ist es nun möglich, `AssemblyConnectors` für das *MediaStore*-Beispiel anzulegen.

+ `AssemblyConnectors` haben jetzt einen Namen, um sie im *MediaStore*-Modell besser unterscheiden zu können.

+ `AssemblyConnectors`haben jetzt zwei Referenzen auf `AssemblyContexts`. Damit sind sie zu diesen eindeutig zuweisbar, was für das Constraint `AssemblyContextConsistent` benötigt wird.

    + Die Referenzliste wird aufgeteilt in eine RequiredAssemblyContext` und eine `ProvidedAssemblyReferenz`um den Zugriff zu erleichtern. Sonst müsste überprüft werden, welcher Context zu der provided/required Rolle gehört, was z.B. bei dem Constraints `AssemblyConnectorsConsistent` benötigt wird. 

+ Attribut `name` zu `Environment`-Klasse hinzugefügt (für Xtext).

+ `ComponentBasedSystem` hat jetzt Kompositionen anstatt Referenzen zu `Environment`, `Allocation` und `Repository`. Somit ist `ComponentBasedSystem` das Root Element, welche ALLE anderen Klassen aggregiert und nicht nur teilweise referenziert.

+ `BehaviourDescription`aggregiert jetzt `DescriptionElements`, von welcher `InternalAction`, `ExternalCall`, `Loop `und `Branch `erben. `Loop `und `Branch `können weitere `DescriptionElements` aggregieren. Erst dadurch kann eine vollständige `BehaviourDescription `erstellt werden (ähnlich wie in Palladio).

+ `ComponentBasedSystem`hat jetzt 0..* Referenzen auf `RequiredRole`und 1..* Referenzen auf `ProvidedRole`. Damit kann das System Rollen nach außen anbieten und benötigen. Da diese Rollen schon für die `Components` angelegt wurden, werden sie nur referenziert.

+ `Components`können nun 1..* `ProvividedRoles` besitzen. 
>  Components have a name and provide interfaces to other components)

+ Änderung im Editor-Branch: Interfaces können von anderen Interfaces erben (Selbstreferenz `inherited`)