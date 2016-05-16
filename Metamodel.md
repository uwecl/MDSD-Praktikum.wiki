Verschiedene Aspekte des Metamodels für Component Based Systems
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

Constraint prohibits allocation of an assemblyContext (specified in AllocationContext),
if it is allocated inside a CompositeComponent.

    class Allocation{
    [...]
    invariant NestedComponentAllocation: 
    let composites : Collection(CompositeComponent) = 
    self.allocationcontext->select(a | a.assemblycontext.component.oclIsTypeOf(CompositeComponent)).
    assemblycontext.component.oclAsType(CompositeComponent)

### Delegation Connector
#### DelegationConnectorRolesType
Constraint ensures that the roles of the delegation connector are both either required or provided type

    invariant DelegationConnectorRolesType :		 
    self.role->first().oclType() = self.role->last().oclType();  

#### DelegationConnector Roles Interface
Constraint ensures that the interface of the roles are the same

    invariant DelegationConnectorRolesInterface :		 
    self.role->first().interface = self.role->last().interface;

#### Same Interface Delegated 
Ensures that the delegated role of the composite component is also in the delegation connector 
Includes for the providedrole -sequence type and IncludesAll because of the requiredrole - OrderedSet type  

    invariant SameInterfaceDelegated : self.delegationconnector->
    forAll( d | d.role->includes(providedrole) or d.role->includesAll(requiredrole));
  

## Metamodel-Editor 

[Tutorial](http://eclipsesource.com/blogs/tutorials/emf-tutorial/)

... you need to change, in the Properties tab of your genmodel, the model directory, in order to avoid weird behavior (particularly if the project you are working in was not set as a “Java project”): please change the property called `Model Directory` (in the Model folder), to `/MyFirstEMFSamples.model/src`, so that the EMF source code is generated in a new empty project that will exclusively contain this source code.

