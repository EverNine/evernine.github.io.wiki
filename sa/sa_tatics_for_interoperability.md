#Tactics for Interoperability

## Locate: Discover Service
+ Used when the systems that interoperate must be discovered at runtime
+ Locate a service through searching a known directory service
    + May be multiple levels of indirection in this location process
    + The service can be located by type of service, by name, by location, or by some other attribute

## Manage Interfaces

### Orchestrate
+ Coordinating, managing and sequencing the invocation of particular services
+ Orchestration is used when the interoperating systems must interact in a complex fashion to accomplish a complex task
    + E.g. Workflow engines
    + The mediator design pattern can serve this function for simple orchestration
    + Complex orchestration can be specified in a language such as BPEL

### Tailor Interface
+ Adding or removing capabilities to an interface
    + Capabilities such as translation, adding buffering, or smoothing data can be added
    + Capabilities may be removed as well
        + E.g. removing capabilities is to hide particular functions from untrusted users
