Verschiedene Aspekte des Metamodels für Component Based Systems
## Constraints (WIP)
### AssemblyContextConsistentInv
> If the roles of two assembly
> contexts are connected by an assembly connector they either have to be allocated on the
> same container or the containers on which they are allocated have to be linked. 

    context AllocationContext
    AssemblyConnectors->forall( a | a.RequiredRole.GetContainer() == a.ProvidedRole.GetContainer() || 
    isLinked(a.RequiredRole.GetContainer(), a.ProvidedRole.GetContainer())

TODO: Queries (Wie kann man auf AssemblyConnectors zugreifen?)
### NestedContextAllocation
> Note that assembly contexts that are not a direct part of a system but reside within a composite component cannot be allocated on containers.

    class AssemblyContext{
    invariant NestedContextAllocation : self.CompositeComponent = null or 
    (self.CompositeComponent <> null and self.AllocationContext = null);
    ... }


## Metamodel-Editor 

[Tutorial](http://eclipsesource.com/blogs/tutorials/emf-tutorial/)

... you need to change, in the Properties tab of your genmodel, the model directory, in order to avoid weird behavior (particularly if the project you are working in was not set as a “Java project”): please change the property called `Model Directory` (in the Model folder), to `/MyFirstEMFSamples.model/src`, so that the EMF source code is generated in a new empty project that will exclusively contain this source code.


