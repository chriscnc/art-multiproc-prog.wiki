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
The starvation-freedom property guarantees that every thread that calls `lock()` eventually enters the critical section, but it makes no guarantees about how long this may take.
- The `lock()` method can be split into two sections of code (with corresponding execution intervals)
 - A _doorway_ section, whose execution consists of a bounded number of steps
 - A _waiting_ section, whose execution interval may take an unbounded number of steps
- The requirement that the doorway section always finish in a bounded number of step is a strong requirement called the _bounded wait-free_ progress property.

**Definition (fairness)** - A lock is _first-come-first-served_ if, whenever, thread A finishes its doorway before thread B starts its doorway, then A cannot be overtaken by B.

# Lamport's Bakery Algorithm
- Maintains the _first-come-first-served_ property by using a distributed version of the number-despensing machines often found in bakeries. 
- Each thread takes a number in the doorway, and then waits until no thread with an earlier number is trying to enter it.

# Lower Bounds on the Number of Locations
- The Bakery lock is succinct, elegant, and fair. So why is it not consider practical?
- The principal drawback is the need to read and write _n_ distinct locations, where _n_ (which may be very large) is the maximum number of concurrent threads.
- Is there a clever Lock algorithm based on reading and writing memory that avoids this overhead? No.
- Any deadlock-free Lock algorithm requires allocating and then reading or writing at least _n_ distinct location in the worst case.
- The result is important in that it motivates us to add to our multiprocessor machines, synchronization operations stronger than read-write, and use them as the basis of our mutual exclusion algorithms.