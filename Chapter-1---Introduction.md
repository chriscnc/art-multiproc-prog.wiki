# Overview
- Focus is on shared-memory multiprocessors
- Modern computer systems are inherently asynchronous: activities can be halted or delayed without warning by interrupts, preemption, cache misses, failures, and other events.
- Surprisingly, there are easy-to-specify shared objects that cannot be implemented by any concurrent algorithm.
- Program correctness - the specification and verification of what a given program actually does.
- Sequential correctness is mostly concerned with safety properties.
- A _**safety**_ property states that some "bad thing" never happens.
- Concurrent correctness is also concerned with safety, but the problem is much harder, because safety must be ensured despite the vast number of ways that the steps of concurrent threads can be interleaved.
- Concurrent correctness also encompasses a variety of liveness properties that have no counterparts in the sequential world.
- A _**liveness**_ property states that a particular good thing will happen.
- The problem of making sure that only one thread at a time can excute a particular block of code is called the _**mutual exclusion**_ problem.

## Amdahl's Law
- Speedup - the ratio between the time it takes one processor to complete the job _(as measured by a wall clock)_, versus the time it takes _n_ concurrent processors to complete the same job.
- Amdahl's law characterizes the maximum speedup that can be achieved by _n_ processors collaboration on an application, where _p_ is the fraction of the job that can be executed in parallel.



