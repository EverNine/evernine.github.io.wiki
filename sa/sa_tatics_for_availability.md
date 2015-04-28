#Tactics for Availability

## Fault Detection

### Ping/Echo
+ Ping/echo determines the reachability and the round-trip delay
    + Sometimes also check whether the pinged component is alive and responding correctly
+ Often sent by a system monitor
+ Ping/echo requires a time threshold to be set

### Monitor, Watchdog and Heartbeat
+ A system monitor watches the running state of other system components: processors, processes, I/O, memory, detect failure or congestion in the network or other shared resources
    + E.g. Process monitor in Oracle
    + Detect failure or congestion in the network or other shared resources
+ Watchdog: the detection mechanism is implemented using a counter or timer that is periodically reset by the process being monitored ("petting the watchdog")
    + The expiration of the timer indicates to the system monitor of a fault occurrence in the process
+ Heartbeat: a periodic message exchange between a system monitor and a process being monitored
    + Reducing overhead by piggybacking heartbeat messages on to other control messages being exchanged between the process being monitored and the distributed system controller.

### Time Stamp
+ Time stamp detects incorrect sequences of events, primarily in distributed message-passing systems
    + Assigning a sequence number or local clock to the event immediately after it occurs

### Sanity Checking & Condition Monitoring
+ ***Sanity checking*** checks the validity or reasonableness of specific operations or outputs of a component
+ ***Condition monitoring*** involves checking conditions in a process or device, or validating assumptions made during the design
    + E.g. checksums

### Voting
+ Processes running on redundant processors each take the equivalent input, compute  and report a simple output to a “voter”
    + Majority rules
    + Preferred component
+ Replication: multiple copies of identical components
    + Effective in protecting against random failures of hardware, but this cannot protect against design or implementation errors
+ Functional redundancy
    + Components must always give the same output given the same input
    + But they are diversely designed and diversely implemented: separate processors, separate implementation teams, … dissimilar platforms
+ Analytic redundancy: Functional redundancy + diversity among the components' inputs and outputs
    + E.g. avionics programs use multiple ways to compute aircraft altitude: barometric pressure, the radar altimeter, and geometrically using the straight-line distance and look-down angle of a point ahead on the ground.

### Exception Detection
+ System exception
    + System raises an exception when it detects a fault (divide by zero, bus and address faults, il-legal program instructions)
+ Parameter fence
    + A special data pattern placed immediately after any variable-length parameters of an object to detect memory overwriting
+ Parameter typing
    + TLV, Strong typing
+ Timeout
    + Exceptions raised when time constraints fail

### Self-test
+ Components  run procedures to test themselves for correct operation
    + Can be initiated by the component itself or invoked from time to time by a system monitor

## Recover from Faults

### Recovery Preparation and Repair

#### Active Redundancy
+ Redundant components synchronized at start and respond to events in parallel, usually the first component to return is accepted as the correct answer.
+ Synchronization
    + Ensuring that all messages to any redundant component are sent to all redundant components.
+ Downtime is switching time
    + Usually only milliseconds (switching to another component).
+ E.g. highly available LANs, DB

#### Passive Redundancy
+ One component responds to events and informs the standbys of state updates.
+ Synchronization is the responsibility of the primary component
    + May use atomic broadcasts to the secondaries to guarantee synchronization.
+ Upon failure the system must:
    + Ensure that the backup is sufficiently fresh (checkpoint + log). 
    + The standby components take over from the primary. 

#### Spare 
+ A standby spare computing platform is configured to replace many different failed components.
+ The spare must be rebooted to the appropriate software configuration and have its state initialized when a failure occurs.
+ Synchronization and taking over: checkpoint + logging
    + A checkpoint is an event that flushes the modified data from the buffer cache to the disk, resulting in a consistent snapshot.

#### Exception Handling
+ Information return from an captured exception depends on development environment
    + Error codes
    + Exception classes
        + Containing helpful information such as the name of the exception thrown, the origin of the exception, and the cause of the exception thrown etc.
+ Exception information can be used to mask the fault by correcting the cause of the exception and retrying the operation

#### Rollback
+ In case of failure, rollback reverts the system to a previous known good state, referred to as the "rollback line"
    + A copy of a previous good state can be saved by making a checkpoint of the system
    + Usually combines with active or passive redundancy
        + After a rollback, a standby version of the failed component is promoted to active status

#### Retry
+ In networks and in server farms where failures are common and usually transient, the retry tactic will retry the failed operation which usually lead to success
    + A limit on the number of retries shall also be placed

#### Ignore Faulty Behavior
+ Ignoring messages sent from a particular source when we determine that those messages are spurious
    + E.g. ignoring the message from a specific source in an DOS attack

#### Degradation
+ Maintaining the most critical system functions in the presence of component failures, dropping less critical functions

#### Reconfiguration
+ Recovering from component failures by reassigning responsibilities to the (potentially restricted) resources left functioning, while maintaining as much functionality as possible

### Recovery Reintroduction

#### Shadow
+ A previously failed or in-service upgraded component runs in a "shadow mode" temporarily prior to reverting the component back to an active role
    + Observe its behavior
    + Reinstatement can be done incrementally

#### State Resynchronization
+ Usually used with the active redundancy or passive redundancy tactic
    + In active redundancy, state resynchronization is achieved by processing identical inputs in parallel
        + The states of the active and standby are periodically compared to ensure synchronization (e.g. checksum etc.)
    + In passive redundancy, state resynchronization is done by the active component periodically updating the state of the standby

#### Escalating Restart
+ A fault recovery tactic that minimizes the level of service affected by varying the granularity of the components restarted
    + E.g. an application running on a server provides multiple services and one of the service components failed. Available escalating restart options:
        + Restart the failed services component
        + Restart the whole affected service
        + Restart the application
        + Restart the server

#### Non-stop Forwarding
+ Used in router design. Router functions consist of
    + Supervisory (managing connectivity and routing information)
    + Packet routing
+ When the supervisory part in a router fails, NSF tactic dictates that the packet routing part shall forward packets to the known neighboring routers
    + Meanwhile, the supervisory part is recovered using "graceful restart"

## Prevention

### Removal from Service
+ Temporarily taking a system component out of service to mitigate potential system failures (also known as software rejuvenation)
    + E.g. avoiding memory leaks, fragmentation, or soft errors in an unprotected cache

### Transactions
+ Using the transactional semantics to ensure the ACID properties of the asynchronous messages exchanged between distributed components
    + E.g. two-phase commit (2PC)

### Two-phase Commit

### Predictive Model
+ A predictive model in fault detection is an monitor coupled with intelligent prediction
    + Operational performance metrics are used to predict the state of health of a system process
    + Corrective actions will be taken when potentially faulty conditions are detected
    + Examples
        + session establishment rate in an HTTP server
        + statistics for process state (in service, out of service, under maintenance, idle)
        + message queue length statistics

### Exception Prevention
+ Techniques that prevents system exceptions from occurring
+ Examples
    + The use of exception classes
    + The use of wrappers to avoid dangling pointers and semaphore access violations
    + Smart pointers (prevent exceptions by bounds checking on pointers and avoid resource leak by automatic resource deallocation)

### Increase Competence Set
+ Employ more tolerance in component design, i.e. make it handle more cases and reduce the exceptions thrown
