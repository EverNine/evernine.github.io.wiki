# Tactics for Performance

## Control Resource Demand

### Manage Sampling Rate

+ Reduce the resource demand by reducing the data sampling frequency (in signal processing systems)
    + May result in loss of fidelity
    + E.g. using different codecs to ensure smooth video playback
        + Tradeoff: latency VS. fidelity

### Limit Event Response
+ When discrete events can not be "downsampled", process events only up to a set maximum rate
    + Used when a queue size or processor utilization measure exceeding some warning level
+ Two situations for this ta
    + cticUnacceptable to lose any events: use a queue large enough
    + When choose to drop events, corresponding handling policy: log & notify?

### Prioritize Event
+ Use a priority scheme to rank events according to their importance
    + Ignore low-priority events when the system is overloaded
+ E.g. fire alarms VS. informational alarms such as a room is too cold in a building management system

### Reduce Overhead
+ Reduce computational overhead
    + ***Use of intermediaries*** increases resource consumption in processing events: the classic modifiability/performance trade-off
    + ***Separation of concerns*** increase the processing overhead in that an event is serviced by a chain of components instead of a single component: modifiability/performance trade-off
+ Reduce communication overhead
    + Co-locate resources: hosting cooperating components on the same processor to avoid the time delay of network communication

### Bound Execution Times
+   Place a limit on how much execution time is used to respond to an event
    + E.g., limit the number of iterations for iterative, data-dependent algorithms:
        + performance/accuracy tradeoff
+ Frequently paired with the manage sampling rate tactic

### Increase Resource Efficiency
+ Improving the algorithms used in critical areas will decrease latency

## Manage Resources

### Increase Resources
+ Faster processors, more processors
+ Additional memories
+ Faster network
+ …
+ Cost/performance trade-off


### Introduce Concurrency
+ Processing requests in parallel to reduce the blocked time.
    + Multiple threads
    + Paired with scheduling policies (maximize fairness, throughput etc.)

### Maintain Multiple Copies of Computations
+ E.g. multiple servers in a client-server pattern
    + A load balancer will assign tasks with varying criteria such as round-robin or assigning the next request to the least busy server.

### Maintain Multiple Copies of Data
+ Caching (memory hierarchy) : same data replicated on different repositories
    + Data synchronization and consistency is an important issue 
    + hereAnother responsibility is to choose the data to be cached
+ Data replication involves keeping separate copies of the data to reduce the contention (e.g. P2P downloading)

### Bound Queue Sizes
+ Put a limit on the maximum number of queued events
    + Need a policy for what happens when the queues overflow
+ This tactic is frequently paired with the limit event response tactic

### Schedule Resources
+ Whenever there is contention for a resource, the resource must be scheduled
+ Two parts of a scheduling policy: priority assignment & dispatching
+ Scheduling criteria
    + Optimal resource usage, request importance, minimizing latency, maximizing throughput, preventing starvation to ensure fairness…
+ Preemption
    + Anytime
    + Only at special moment
    + Not preempting executing processes
+ First-in/First-out: treats all requests for resources as equals and satisfy them in turn
    + Request priority is not considered
    + A request might be stuck for a long time
+ Fixed-priority scheduling: a fixed priority is assigned to each request and that assignment will remain unchanged.
    + High-priority requests are better served
    + Low-priority requests may wait for an arbitrarily long time
    + Common prioritization strategies:
        + Semantic importance
        + Deadline monotonic – higher priority to streams with shorter deadlines
        + Rate monotonic - higher priority to streams with shorter periods
