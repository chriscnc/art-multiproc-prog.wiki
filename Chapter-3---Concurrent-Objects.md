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

