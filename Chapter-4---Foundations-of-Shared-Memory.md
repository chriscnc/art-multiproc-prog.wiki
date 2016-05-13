# Overview
- A shared-memory computation consists of multiple _threads_, each of which is a sequential program.
- Threads are _asynchronous_, meaning that they run at different speeds, and any thread can halt for an unpredictable duration at any time (microseconds for cache-misses, milliseconds for page faults, seconds for scheduling interruptions).

## Registers
- A _read-write_ register (or just a _register_), is an object that encapsulates a value that can be observed by a read() method and modified by a write() method.