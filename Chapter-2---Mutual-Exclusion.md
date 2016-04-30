# Overview
Properties a good 'Lock' algorithm should satisfy
- _**Mutual Exclusion**_ - Critical sections of different threads do not overlap.
- _**Deadlock-Freedom**_ - If some thread attempts to acquire the lock, then some thread will succeed in acquiring the lock.
 - Implies that the system never "freezes". Individual threads may be stuck forever (called _starvation_), but some thread makes progress.
- _**Starvation-Freedom**_ - Every thread that attempts to acquire the lock eventually succeeds.
 - Cleary desirable, but the least compelling of the three. 
 - There are practical mutual exclusion algorithms that fail to be starvation-free.
 - The starvation-freedom property is also weak in the sense that there is no guarantee for how long a thread waits to enter the critical section.

# Algorithms
Some classical mutual exclusion algorithms that work by reading and writing shared memory. Not used in practice.
- _**Peterson Lock**_ - a 2 thread solution to the mutual exclusion problem that is dead-lock free and starvation-free.
- _**Filter lock**_ - a generalization of the Peterson lock to _n_ threads.

# Fairness
The starvation-freedom property guarantees that every thread that calls lock() eventually enters the critical section, but it makes no guarantees about how long this may take.
- The lock() method can be split into two sections of code (with corresponding execution intervals)
 - A _doorway_ section, whose execution consists of a bounded number of steps
 - A _waiting_ section, whose execution interval may take an unbounded number of steps
- The requirement that the doorway section always finish in a bounded number of step is a strong requirement called the _bounded wait-free_ progress property.

**Definition (fairness)** - A lock is _first-come-first-served_ if, whenever, thread A finishes its doorway before thread B starts its doorway, then A cannot be overtaken by B.

