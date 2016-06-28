Verschiedene Aspekte des Metamodels für Component Based Systems

## Änderungen am Metamodell
Nach Änderungen am Metamodell müssen folgende Dinge angepasst / durchgeführt werden:

1. Plug-Ins generieren (in der `.genmodel`-Datei auf dem `ComponentBasedSystem` `Rechtsklick > Generate All` ausführen)
2. Plug-Ins exportieren (in der `MANIFEST.MF`-Datei im *ComponentBasedSystem*-Projekt unter `Exporting > Export Wizard` *alle 4* Plug-Ins auswählen und in das Verzeichnis `eclipse/CBS-PlugIn-Export` im Repo exportieren)
3. Eclipse schließen
4. Plug-Ins in Eclipse kopieren (in den `Eclipse/Plugins`)
5. Eclipse starten
6. Änderungen im Wiki dokumentieren: [Changelog](https://github.com/uwecl/MDSD-Praktikum/wiki/Changelog)
7. Modell-Instanz (Media File System) entsprechend anpassen
8. Git-Commit erstellen (Wenn möglich Issue verlinken)

## Constraints (WIP)
### AssemblyContextConsistent
> If the roles of two assembly
> contexts are connected by an assembly connector they either have to be allocated on the
> same container or the containers on which they are allocated have to be linked. 

    context AllocationContext
    AssemblyConnectors->forall( a | a.RequiredRole.GetContainer() == a.ProvidedRole.GetContainer() || 
    isLinked(a.RequiredRole.GetContainer(), a.ProvidedRole.GetContainer())

TODO: Queries (Wie kann man auf AssemblyConnectors zugreifen?)
### NestedComponentAllocation
> Note that assembly contexts that are not a direct part of a system but reside within a composite component cannot be allocated on containers.

Ein `AssemblyContext` darf nicht allokiert werden, wenn es sich in einer `CompositeComponent` befindet

    class Allocation{
    [...]
    invariant NestedComponentAllocation: 
    let composites : Collection(CompositeComponent) = 
    self.allocationcontext->select(a | a.assemblycontext.component.oclIsTypeOf(CompositeComponent)).
    assemblycontext.component.oclAsType(CompositeComponent)

### Delegation Connector
#### DelegationConnectorRolesType
Die beiden Rollen des `DelegationConnector` müssen entweder **beides** `RequiredRoles` oder **beides** `ProvidedRoles` sein.

    invariant DelegationConnectorRolesType :		 
    self.role->first().oclType() = self.role->last().oclType();  

#### DelegationConnector Roles Interface
Die Interfaces der beiden Rollen im `DelegationConnector` müssen gleich sein

    invariant DelegationConnectorRolesInterface :		 
    self.role->first().interface = self.role->last().interface;

#### Same Interface Delegated 
Eine der beiden Rollen des `DelegationConnector `muss gleichzeitig eine Rolle der `CompositeComponent `sein, welche den `DelegationConnector `aggregiert.
`Includes `für den `providedrole sequence `Typ und `IncludesAll` da `requiredrole` den `OrderedSet` Typ hat.

    invariant SameInterfaceDelegated : self.delegationconnector->
    forAll( d | d.role->includes(providedrole) or d.role->includesAll(requiredrole));

#### Role Count 		
Die Anzahl der Rollen einer `CompositeComponent` muss gleich der Anzahl der `DelegationConnectors` sein.
		
    invariant RoleCount :
    self.delegationconnector->size() = self.requiredrole->size() + self.providedrole->size();  

## Metamodel-Editor 

[Tutorial](http://eclipsesource.com/blogs/tutorials/emf-tutorial/)

... you need to change, in the Properties tab of your genmodel, the model directory, in order to avoid weird behavior (particularly if the project you are working in was not set as a “Java project”): please change the property called `Model Directory` (in the Model folder), to `/MyFirstEMFSamples.model/src`, so that the EMF source code is generated in a new empty project that will exclusively contain this source code.