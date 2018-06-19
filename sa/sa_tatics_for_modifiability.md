# Tactics for Modifiability

## Reduce the Size of a Module

### Split Module
+ If the module being modified includes a great deal of capability, the modification costs will likely be high 
    + Refining the module into several smaller modules should reduce the average cost of future changes

## Increase Cohesion

### Increase Semantic Coherence
+ Semantic coherence: the relationships among responsibilities in a module
    + Keep things that are related together (serve the same purpose)
+ If the responsibilities A and B in a module do not serve the same purpose, they should be placed in different mod
    + ulesCreating a new module
    + Moving a responsibility to an existing module

## Reduce Coupling

### Encapsulate
+ Encapsulate: visible API + transparent implementation
+ Interface limits the ways in which external responsibilities can interact with the module
    + The external responsibilities can now only directly interact with the module through the exposed interface

### Intermediary
+ Intermediaries are used to break a dependency between responsibility A and responsibility B, e.g.:
    + Directory service in service invocation
    + Data repository separates readers of a piece of data from writers of that data
    + Memory handles for runtime memory location
    + Resource manager for resource contention
    + Publish-subscribe pattern removes the data producer's knowledge of its consumers

### Restrict Dependencies
+ Restricts the modules that a given module interacts with or depends on
    + Restricting a module's visibility
    + Restricting access to only authorized modules
+ Examples
    + In layered pattern,  a layer is only allowed to use lower layers
    + In the use of wrappers, external entities can only see (and hence depend on) the wrapper and not the internal functionality that it wraps

### Refactor
+ Refactoring disciplined technique for restructuring an existing body of code, altering its internal structure without changing its external behavior
+ Code refactoring avoids duplicative or overly complex code using a series techniques
    + Extract method, generalize type, encapsulate field, pull up...

### Abstract Common Services
+ Keep a service required by multiple clients in one place
    + Modifications need not be made separately
+ Parameterizing module's activities to introduce abstraction
    + Simple parameters VS. specialized language 

## Defer Binding
+ The later in the life cycle we can bind values, the more flexibility we have to handle modification
    + Late binding usually are more expensive to implement
+ Defer binding tactics at compile time or build time:
    + Component replacement (for example, in a build script or make file)
    + Compile-time parameterization
+ Tactics to bind values at deployment time include:
    + Configuration-time binding
+ Tactics to bind values at startup or initialization time include:
    + Resource files
+ Tactics to bind values at runtime include these:
    + Runtime registration
    + Dynamic lookup (e.g., for services)
    + Interpret parame
    + tersStartup time
    + bindingN
    + ame 
    + serversPlug-i
    + nsPublish-subscribeShared repositories
    + Polymorphism
