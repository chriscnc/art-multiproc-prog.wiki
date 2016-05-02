# Overview
- The behavior of concurrent objects is best described through their safety and liveness properties, often referred to as correctness and progress.
- All notions of correctness for concurrent objects are based on some notion of equivalence with sequential behavior.
- Different notions of correctness are appropriate for different kinds of systems
 - _**Quiescent consistency**_ - is appropriate for applications that require high performance at the cost of placing relatively weak constraints on object behavior.
 - _**Sequential consistency**_ - is a stronger condition, often useful for describing low-level systems such as hardware memory interfaces.
 - _**Linearizability**_ - even stronger, is useful for describing high-level systems composed from linearizable components.
- Different method implementations provide different progress guarentees
 - _**Blocking**_ - where the delay of any one thread can delay others.
 - _**Non-Blocking**_ - where the delay of a thread cannot delay the others.

## Concurrency and Correctness
- It follows from Amdahl's Law that concurrent objects whose methods hold exclusive locks, and therefore effectively execute one after the other, are less desirable than ones wit finer-grained locking or no locks at all.
- We therefore need a way to specify the behavior of concurrent objects, and to reason about their implementations, without relying on method-level locking.
- It is easier to reason about concurrent objects if we can map their concurrent executions to sequential ones, and limit our reasoning to these sequential executions.

## Sequential Objects
- The use of pre/post conditions on and objects methods is called a _sequential specification_.
- A vast number of of potential interactions among methods can be characterized succinctly by the side effects on the object state.
- Makes perfect in a sequential model of computation where a single thread manipulates a collection of objects.
- For objects shared by multiple threads, this type of specification falls apart.
- When method call overlap in time, it no longer makes sense to talk about their order.
- In single threaded programs, an objects must assume a meaningful state only between method calls.
- For concurrent objects, overlapping method calls may be in progress at every instant, so the object may never be between method calls.

## Quiescent Consistency
- A _method call_ is the interval that starts with an _invocation_ event and ends with a _response_ event.
- A method call is _pending_ if its call event has occurred, but not its response event.
- _**Principle 3.3.1**_ - Method calls should appear to happen in a one-at-a-time, sequential order.
- An object is _quiescent_ if it has no pending method calls.
- _**Principle 3.3.2**_ - Method calls separated by a period of quiescence should appear to take effect in their real-time order.
 - Example - suppose A and B concurrently enqueue _x_ and _y_ in a FIFO queue. The queue becomes quiescent, and then C enqueues _z_. We may not be able to predict the relative order of _x_ and _y_ in the queue, but we know they are ahead of _z_.
- Together, Principles 3.3.1 and 3.3.2 define a correctness property called _quiescent consistency_. Informally, it says that any time an object becomes quiescent, then the execution so far is equivalent to some sequential execution of the completed calls.
- Example - A quiescently-consistent shared counter would return numbers, not necessarily in the order of the `getAndIncrement()` requests, but always without duplicating or omitting a number. In other words, a quiescently consistent counter is an _index distribution_ mechanism, useful as a "loop counter" in programs that do not care about the order in which indexes are issued.
- Quiescent consistency does not limit concurrency, i.e. it does not require one method call to block waiting for another to complete.
- A method is _total_ if it is defined for every object state; otherwise it is _partial_.
- In any concurrent execution, for any pending invocation of a total method, there exists a quiescently consistent reponse.
- Quiescent consistency is a _nonblocking_ correctness condition.
- A correctness property _**P**_ is _compositional_ if, whenever each object in the system satisfies _**P**_, the system as a whole satisfies _**P**_.

## Sequential Consistency
- The order in which a single thread issues method calls is called its _program order_. (Method calls by different threads are unrelated by program order).
- _**Principal 3.4.1**_ - Method calls should appear to take effect in program order. This principal ensures that purely sequential computations behave the way we would expect.
- Together, Principles 3.3.1 and 3.3.4 define a correctness property called _sequential consistency_, which is widely used in the literature on multiprocessor synchronization.
- Sequential consistency require that method calls act as if they occurred in a sequential order consistent with program order. That is, in any concurrent execution, there is a way to order the method calls sequentially so that they...
 - (1) are consistent with program order, and
 - (2) meet the object's sequential specification.
 - There may be more that one order satisfying this condition.
- Sequential consistency and quiescent consistency are _incomparable_: there exist sequentially consistent executions that are not quiescently consistent, and vice versa. Quiescent consistency does not necessarily preserve program order, and sequential consistency is unaffected by quiescent periods.
- In most modern multiprocessor architectures, memory reads and writes are not sequentially consistent: they can be typically reordered in complex ways.
- Architectures provide special instructions (usually called _memory barriers_ or _fences_) that instruct the processor to propagate updates to and from memory as needed, to ensure that reads and writes interact correctly.
- Sequential consistency, like quiescent consistency, is nonblocking: any pending call to a total method can always be completed.
- Sequential consistency is *not* compositionally consistent. Example and proof on page 54.

From "Java Concurrency in Practice", sequential consistency is a memory model in which we imagine that there is a single order in which operations occur in a program regardless of what processor they execute on, and that each read of a variable will see the last write in the execution order to that variable by any processor.

## Linearizability
- The principal drawback of sequential consistency is that it is not compositional: the result of composing sequentially consistent components is not itself necessarily sequentially consistent.
- Replacing the requirement that method calls appear to happen in program order with a stronger restriction we get...
- _**Principal**_ 3.5.1 - Each method call should appear to take effect instantaneously at some moment between its invocation and response. This property states that the real-time behavior of method calls must be preserved. This correctness property is called _linearizability_.
- Every linearizable execution is sequentially consistent, but not vice versa.

### Linearization Points
- The usual way to show that a concurrent object implementation is linearizable is to identify for each method a _linearization_ point where the method takes effect.
- For lock-based implementations, each method's critical section can serve as its linearization point.
- For implementations that do not use locking, the linearization poitn is typically a single step where the effects of the method call become visible to other method calls.

### Remarks
- Sequential consistency is a good way to describe standalone systems, such as hardware memories, where composition is not an issue.
- Linearizability, by contrast, is a good way to describe components of large systems, where components must be implemented and verified independently.
- The techniques used to implement concurrent objects, are all linearizable.
- Linearization does not limit concurrency, that is, is nonblocking.
