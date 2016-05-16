# Overview
- Imagine you are designing a new multiprocessor. What kinds of atomic instructions should you include?
- Goal is to identify a set of primitive synchronization operations powerful enough to solve synchronization problems likely to arise in practice.
- Need a way to evaluate the _power_ of various synchronization primitives: what synchronization problems they can solve, and how efficiently they can solve them.
- A concurrent object is _wait-free_ if each method call finishes in a finite number of steps.
- A method is _lock-free_ if it guarantees that infinitely often _some_ method call finishes in a finite number of steps.
- There is an infinite hierarchy of synchronization primitives, such that no primitive at one level can be used for a wait-free or lock-free implementation of any primitives at higher levels.
- Each class in the hierarchy has an associated _consensus number_ which is the maximum number of threads for which objects of the class can solve an elementary synchronization problem called _consensus_.
- In a system of _n_ or more concurrent threads, it is impossible to construct a wait-fre or lock-free implementation of an object with consensus number _n_ from an object with a lower consensus number.

## Consensus Numbers
- A _consensus object_ provides a single method `decide()`.
- Each thread calls the `decide()` method with its input _v_ _at most once_.
- The object's `decided()` method will return a value meeting the following conditions:
 - _consistent_: all threads decide the same value
 - _valid_: the common decision value is some thread's input
- A concurrent consensus object is linearizable to a sequential consensus object in which the thread whose value was chosen completes its `decide()` first.
- Any class that implements _consensus_ in a wait-free_ manner a called a _consensus protocol_.
- Is a particular class of objects powerful enough to solve the consensus problem?
 - Assumption 1: If the system can provide one object of this class, it can probably provide more
 - Assumption 2: Any modern system can provide a generous amount of read-write memory for bookkeeping
 - Definition 5.1.1: A class _C_ _solves_ _n_-thread consensus if there exist a consensus protocol using any number of objects of class _C_ and any number of atomic registers.
 - Definition 5.1.2: The _consensus number_ of a class _C_ is the largest _n_ for which that class solves _n_-thread consensus. If no largest _n_ exists, we say the consensus number of the class is _infinite_
 - Corollary 5.1.1: Suppose one can implement an object of class _C_ from one of more objects of class _D_, together with some number of atomic registers. If class _C_ solves _n_-consensus, then so does class _D_.

### States and Valence
In the context of binary consensus (i.e., inputs 0 or 1)
- Each thread makes moves until it decides on a value.
- A _move_ is a method call to a shared object.
- A _protocol state_ consists of the states of the threads and the shared objects.
- An _initial state_ is a protocol state before any thread has moved.
- A _final state_ is a protocol state after all threads have finished.
- The _decision value_ of any final state is the value decided by all threads in that state.
- A wait-free protocol's set of possible states forms a tree, where each node represents a possible protocol state, and each edge represents a possible move by some thread.
- Because the protocol is wait-free, the tree must be finite.
- A protocol state is _bivalent_ if the decision value is not yet fixed: there is some execution starting from that state in which the threads decide 0 , and one in which they decide 1.
- A protocol statie is _univalent_ if the outcome is fixed.
- _Lemma 5.1.1._ Every 2-thread consensus protocol has a bivalent initial state
 - This means that the outcome of the protocol cannot be fixed in advance, but must depend on how `reads` and `writes` are interleaved.
- _Lemma 5.1.2._ Every n-thread consensus protocol has a bivalent initial state.
- A protocol state is _critical_ if:
 - It is bivalent, and
 - if any thread moves, the protocol state becomes univalent.
- _Lemma 5.1.3._ Every wait-free consensus protocol has a critical state.

## Atomic Registers
- Can we solve consensus using atomic registers?  Answer: No.
- _**Theorem 5.2.1.**_ Atomic registers have consensus number 1.
- _**Corollary 5.2.1.**_ It is impossible to construct a wait-free implementation of any object with consensus number greater than 1 using atomic registers.
- All this means... if we want to implement lock-free concurrent data structures on modern multiprocessors, our hardware must provide primitive synchronization operations other than loads and stores (reads-writes).
