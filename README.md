# thread_pool

A thread pool in Java that runs read and write tasks on a shared in-memory database, solving the
**readers-writers problem** in three ways: reader priority and two kinds of writer priority.

> The task executor, the database and the tests were provided as starter code; the thread pool
> (`pool/`) and the synchronization strategies (`priority/`) are my implementation.

## The thread pool

- A fixed number of **worker threads** is started once, in the constructor.
- `submit` puts a task in a `LinkedBlockingQueue`, and the workers take tasks from it.
- `shutdown` lets the workers finish every task already in the queue, then joins them.

## The readers-writers problem

Many tasks read and write the same database entries at the same time. Several readers may share
an entry, but a writer needs it alone. Every entry has its own locks, so tasks on different entries
never wait for each other.

| Strategy | Who goes first | Built with |
|---|---|---|
| `ReaderPriority` | readers: new readers join while others are reading, so writers may wait | semaphores |
| `Writer1Priority` | writers: once a writer is waiting, new readers are held back | semaphores |
| `Writer2Priority` | writers, same policy as above | Java monitors (`synchronized`, `wait`, `notifyAll`) |

Each strategy implements the same four hooks: before and after a read, before and after a write.
The executor picks the strategy for a run.

## What I observed

- The pool beats creating one thread per task, since its threads are reused across many tasks.
- Larger databases mean fewer tasks compete for the same entry, so runs get faster.
- Reader priority suits read-heavy workloads and writer priority suits write-heavy ones; with
  reader priority, writers can starve while readers keep arriving.

## Possible improvements

- Idle workers poll the queue in a loop, which keeps a core busy while there is no work; taking
  tasks with the blocking `take()`, plus a stop signal for shutdown, would let them sleep instead.

## Tests

The tests in `src/test/java/org/apd/executor/ExecutorTests.java` run every strategy on several
mixes of readers and writers, check that every result is consistent, and fail any run that takes
too long.
