# Overview
- Focus is on shared-memory multiprocessors
- Modern computer systems are inherently asynchronous: activities can be halted or delayed without warning by interrupts, preemption, cache misses, failures, and other events.
- Surprisingly, there are easy-to-specify shared objects that cannot be implemented by any concurrent algorithm.
- Program correctness - the specification and verification of what a given program actually does.
- Sequential correctness is mostly concerned with safety properties.
- A _**Safety**_ property states that some "bad thing" never happens.
- Concurrent correctness is also concerned with safety, but the problem is much harder, because safety must be ensured despite the vast number of ways that the steps of concurrent threads can be interleaved.

