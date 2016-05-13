# Overview
- A shared-memory computation consists of multiple _threads_, each of which is a sequential program.
- Threads are _asynchronous_, meaning that they run at different speeds, and any thread can halt for an unpredictable duration at any time (microseconds for cache-misses, milliseconds for page faults, seconds for scheduling interruptions).

## Registers
- A _read-write_ register (or just a _register_), is an object that encapsulates a value that can be observed by a `read()` method and modified by a `write()` method.
- A _boolean register_ stores on a 0 or a 1.
- A _M-valued register_ stores a range of _M_ integers.
- An object implementation is _wait-free_ if each method call finishes in a finite number of steps, independently of how it's execution is interleaved with steps of other concurrent method calls.
- An _atomic register_ is a linearizable implementation of a sequential register. Each read returns the "last" value written.
- SRSW - single-reader, single-writer
- MRSW - multi-reader, single-writer
- MRMW - multi-reader, multi-writer
- Can any data structure implemented from the most powerful registers we define also be implemented from the weakest?
- The weakest form of persistent synchronization is (arguable) the ability to set a single persistent bit in shared memory
- The weakest form of synchronization is (arguably) none at all.
- Different kinds of registers come with different guarantees that make them more of less powerful.
 - Range of values they encapsulate (boolean vs. m-valued)
 - Degree of consistency they provide
- A MRSW register implementation is _safe_ if:
 - A `read()` call that does not overlap a `write()` call returns the value written by the most recent `write()` call.
 - Otherwise, if a `read()` call overlaps a `write()` call, then the `read()` call may return any value within the register's allowed range of values (for example, 0 to _M_ - 1 for an _M_-valued register.
- "Safe" is a historical accident, "safe" registers are actually quite unsafe
- A _regular_ register falls somewhere between _safe_ and _atomic_ on the consistency scale
- A MRSW register implementation is _regular_ if:
 - A regular register is safe, so any `read()` call that does not overlap a `write()` call returns the most recently written value.
 - Suppose a `read()` call overlaps one or more `write()` calls. Let _v<sup>0</sup>_ be the value written by the latest preceding `write()` call, and let _v<sup>1</sup>_,...,_v<sup>k</sup>_ be the sequence of values written by overlapping `write()` calls. The `read()` call may return any of the _v<sup>i</sup>_, for any _i_ in the range 0..._k_.
