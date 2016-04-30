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