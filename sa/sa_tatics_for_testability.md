#Tactics for Testability

## Control and Observe System State 

### Specialized Interfaces
+ Allows the capturing or specification of variable values for a component through a test harness or through its normal execution.
+ Some common examples:
    + A set and get method for important variables, modes, or attributes
    + A report method that returns the full state of the object
    + A reset method to set the internal state
    + A method to turn on verbose output, various levels of event logging, performance instrumentation, or resource monitoring

### Record/Playback
+ The state that caused a fault is often difficult to re-createRecording the state when it crosses an interface allows that state to be used to "play the system back" and to recreate the fault

### Localize State Storage
+ If the state control is distributed for a module (or system), the state setting in testing will be difficult
    + Localize state storage thus makes testing convenient
    + May use a state machine object to more effectively manipulate, track and report a module state

### Abstract Data Sources
+ Flexibly controlling input data will make testing easier
+ Abstracting the data source interfaces lets you substitute test data easily
    + E.g. a system with a database of customer transactions, flexible data source connection means it can easily connects to files of test data

### Sandbox
+ Sandboxes are a specific example of virtualization that isolates untested code changes and experimentation from the production environment or repository
    + E.g. The Spring framework supports running tests as a "transaction", which is rolled back at the end
+ The sandbox typically provides a tightly controlled set of virtualized resources for running tests
    + Network access, the ability to inspect the host system or read from input devices are usually disallowed or heavily restricted

### Executable Assertions
+ An assertion is a predicate (a true–false statement) placed in a program, where the checking code is automatically executed, and warnings are generated if any conditions are violated

## Limit Complexity

### Limit Structural Complexity  
+ Avoiding cyclic dependencies between components
+ Isolating and encapsulating dependencies on the external environment
+ Reducing dependencies between components in general

### Limit Non-determinism
+ In object-oriented systems
    + Inheritance hierarchy: 
        + Number of classes derived from (multiple inheritance)
        + Number of classes der
        + ivedDepth of the inherita
    + nce treePolymorphism and d
    + ynamic callsMethod invocation: response of a class
        + The number of methods of a class plus the number of methods of other classes that invoked by this class
+ Using modifiability tactics such as high cohesion, loose coupling, and separation of concerns etc. can effective reduce the complexity of the architectural elements
    + Giving each element a focused task with limited interaction with other elements
