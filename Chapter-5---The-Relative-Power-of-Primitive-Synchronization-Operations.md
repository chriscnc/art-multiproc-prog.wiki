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
 - Assumption 2: Any modern system can provide a generous amount of read-write memory for bookkepping
 - Definition 5.1.1: A class _C_ _solves_ _n_-thread consensus if there exist a consensu protocol using any number of objects of class _C_ and any number of atomic registers.
 - Dfinition 5.1.2: The _consensus number_ of a class _C_