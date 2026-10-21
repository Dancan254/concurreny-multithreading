# Lesson 27: Interview Questions

The final exam checks that you understood the course. This lesson checks that you can **talk** about it. These are the concurrency questions that come up most often in Java interviews, grouped by the level they're usually asked at.

| Level | What the interviewer is checking |
|---|---|
| **Junior** | You know what a thread is, why shared state is dangerous, and which keyword or class fixes it |
| **Mid** | You've used `java.util.concurrent` in real code and know its trade-offs and traps |
| **Senior** | You understand the memory model, can design for throughput and failure, and can diagnose a production problem with profiling tools |

Levels overlap. A senior candidate still gets junior questions, and they're expected to answer them in more depth.

---

## How to use this lesson

Say each answer **out loud** before you open it. Reading an answer and recognising it is not the same as producing it under pressure.

Every answer has the same shape:

- **Short answer**: the one or two sentences to lead with. Interviewers often stop you here.
- **Go deeper**: what to add if they ask for more, or if you want to show depth.
- **Follow-up**: the question they usually ask next.
- **Lesson**: where this is taught in the course, if you need to go back.

When you can answer these, move on to **[Lesson 28: Spot the bug](28-spot-the-bug.md)**, the code-reading questions for the same three levels.

> **The habit that impresses interviewers.** Lead with the short answer, then give a concrete example or a trade-off. "It depends" is fine, as long as you say what it depends on.

---

## Part 1: Junior level

### J1. What's the difference between a process and a thread?

<details>
<summary>Reveal answer</summary>

**Short answer:** A process is a running program with its own memory. A thread is a path of execution inside a process. Threads in the same process share the heap, so they can share objects directly, which is both why they're fast to communicate and why they're dangerous.

**Go deeper:** Each thread has its own stack (local variables, call frames) and program counter. Everything on the heap (objects, static fields) is shared. Creating a platform thread is cheaper than creating a process, but not free: each one maps to an OS thread and reserves stack memory.

**Follow-up:** "So what's safe to use without synchronization?" Local variables and anything only one thread can reach. Problems start when two threads can reach the same mutable object.

**Lesson:** [01](../part-1-threads-from-scratch/01-concurrency-vs-parallelism.md)

</details>

### J2. What's the difference between concurrency and parallelism?

<details>
<summary>Reveal answer</summary>

**Short answer:** Concurrency is about *dealing with* many tasks at once by interleaving them. Parallelism is about *doing* many tasks at the same instant on multiple cores. You can have concurrency on one core. You need multiple cores for parallelism.

**Go deeper:** Concurrency is a way of structuring a program. Parallelism is a way of executing it. A web server handling 1,000 requests on 8 cores is concurrent (1,000 in progress) and parallel (8 running right now).

**Follow-up:** "Which one helps an I/O-bound service?" Concurrency. While one request waits on the network, another can use the CPU.

**Lesson:** [01](../part-1-threads-from-scratch/01-concurrency-vs-parallelism.md)

</details>

### J3. What are the ways to create a thread in Java?

<details>
<summary>Reveal answer</summary>

**Short answer:** Pass a `Runnable` to a `Thread` (or use `Thread.ofPlatform()` / `Thread.ofVirtual()`), extend `Thread`, or, in real code, submit a `Runnable` or `Callable` to an `ExecutorService`.

**Go deeper:** Prefer `Runnable` over extending `Thread`: it separates *the task* from *the thing that runs it*, so the same task can run on a raw thread, a pool or a virtual thread. In production code you rarely call `new Thread` at all. An executor manages the threads for you.

```java
Thread.ofVirtual().name("worker").start(() -> IO.println("hello"));
```

**Follow-up:** "Runnable or Callable?" `Callable` returns a value and can throw checked exceptions. `Runnable` does neither.

**Lesson:** [02](../part-1-threads-from-scratch/02-your-first-thread.md), [11](../part-3-java-util-concurrent/11-callable-and-future.md)

</details>

### J4. What's the difference between `start()` and `run()`?

<details>
<summary>Reveal answer</summary>

**Short answer:** `start()` creates a new thread, and that new thread calls `run()`. Calling `run()` directly is just a normal method call on the current thread. Nothing runs concurrently.

**Go deeper:** Calling `start()` twice on the same `Thread` throws `IllegalThreadStateException`. A thread can only be started once.

**Follow-up:** "What does `Thread.currentThread().getName()` print inside `run()` if you call `run()` directly from `main`?" `main`.

**Lesson:** [02](../part-1-threads-from-scratch/02-your-first-thread.md)

</details>

### J5. What are the states of a thread?

<details>
<summary>Reveal answer</summary>

**Short answer:** Six states in `Thread.State`: `NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING` and `TERMINATED`.

**Go deeper:**

| State | How a thread gets there |
|---|---|
| `NEW` | Created, `start()` not called yet |
| `RUNNABLE` | Running, or ready to run. Also covers threads blocked in native I/O |
| `BLOCKED` | Waiting to enter a `synchronized` block another thread holds |
| `WAITING` | `wait()`, `join()` or `LockSupport.park()` with no timeout |
| `TIMED_WAITING` | `sleep(ms)`, `wait(ms)`, `join(ms)`, `parkNanos` |
| `TERMINATED` | `run()` finished, normally or with an exception |

**Follow-up:** "A thread is waiting for a `ReentrantLock`. Which state?" `WAITING`, not `BLOCKED`. `BLOCKED` is only for intrinsic (`synchronized`) locks. Explicit locks park the thread.

**Lesson:** [03](../part-1-threads-from-scratch/03-thread-lifecycle.md)

</details>

### J6. What's the difference between `sleep()` and `wait()`?

<details>
<summary>Reveal answer</summary>

**Short answer:** `sleep()` pauses the thread and **keeps** any locks it holds. `wait()` must be called while holding the object's monitor, and it **releases** that monitor while waiting until another thread calls `notify()`/`notifyAll()`.

**Go deeper:**

| | `Thread.sleep()` | `Object.wait()` |
|---|---|---|
| Defined on | `Thread` (static) | `Object` |
| Needs a lock held | No | Yes, or `IllegalMonitorStateException` |
| Releases the lock | No | Yes |
| Wakes up when | Time passes, or interrupt | `notify`, timeout, interrupt, or spuriously |

**Follow-up:** "Why must `wait()` be called in a loop?" Spurious wakeups, and because another thread may have changed the condition between the `notify` and you getting the lock back. Always `while (!condition) wait();`.

**Lesson:** [03](../part-1-threads-from-scratch/03-thread-lifecycle.md), [08](../part-2-shared-state/08-wait-and-notify.md)

</details>

### J7. What does `join()` do?

<details>
<summary>Reveal answer</summary>

**Short answer:** `thread.join()` makes the calling thread wait until `thread` finishes. It also guarantees that everything the finished thread wrote is visible to the caller afterwards.

**Go deeper:** That visibility guarantee is a happens-before edge. It's why you can read a result field written by a worker after `join()` without `volatile`. `join(ms)` waits at most that long.

**Follow-up:** "What's the modern alternative?" `Future.get()`, `CompletableFuture.join()`, or `ExecutorService.close()` (an executor in try-with-resources waits for its tasks).

**Lesson:** [03](../part-1-threads-from-scratch/03-thread-lifecycle.md)

</details>

### J8. What is a daemon thread?

<details>
<summary>Reveal answer</summary>

**Short answer:** A background thread that doesn't keep the JVM alive. The JVM exits when only daemon threads are left, and it doesn't wait for them to finish.

**Go deeper:** Set it with `setDaemon(true)` before `start()`. Don't use daemons for work that must complete, such as writing a file, because they can be killed mid-write. Virtual threads are always daemon threads.

**Follow-up:** "Your `main` method returns but the program doesn't exit. Why?" A non-daemon thread is still running, often a thread pool that was never shut down.

**Lesson:** [03](../part-1-threads-from-scratch/03-thread-lifecycle.md)

</details>

### J9. How do you stop a thread?

<details>
<summary>Reveal answer</summary>

**Short answer:** You ask it to stop with `interrupt()`, and the thread's code cooperates by checking `isInterrupted()` or handling `InterruptedException`. Java has no safe way to force-kill a thread. `Thread.stop()` was deprecated for decades and now throws `UnsupportedOperationException`.

**Go deeper:** Interruption sets a flag. Blocking methods like `sleep`, `wait` and `BlockingQueue.take` notice it, clear it and throw `InterruptedException`. A loop that does pure CPU work must check the flag itself.

**Follow-up:** "What do you do in `catch (InterruptedException e)`?" See J10.

**Lesson:** [04](../part-1-threads-from-scratch/04-interruption.md)

</details>

### J10. What's wrong with an empty `catch (InterruptedException e) {}`?

<details>
<summary>Reveal answer</summary>

**Short answer:** It swallows the stop request. The exception cleared the interrupt flag, so nothing further up the stack will ever know someone asked this thread to stop.

**Go deeper:** Either rethrow it (declare `throws InterruptedException`), or restore the flag and exit:

```java
catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    return;
}
```

**Follow-up:** "Why does this matter with executors?" `shutdownNow()` and `Future.cancel(true)` work by interrupting. Swallowed interrupts make a pool impossible to shut down.

**Lesson:** [04](../part-1-threads-from-scratch/04-interruption.md)

</details>

### J11. What is a race condition? Give an example.

<details>
<summary>Reveal answer</summary>

**Short answer:** A bug where the result depends on the timing of threads. The classic example is two threads running `count++` on a shared field and losing updates.

**Go deeper:** `count++` is three steps: read, add, write. Two threads can both read 5, both write 6, and one increment disappears. The other common shape is **check-then-act**: `if (!map.containsKey(k)) map.put(k, v);`, where two threads can both pass the check.

**Follow-up:** "Why do races often pass tests?" They depend on timing. A test on a quiet laptop may never hit the bad interleaving, while a loaded production server hits it daily.

**Lesson:** [05](../part-2-shared-state/05-race-conditions.md)

</details>

### J12. What does `synchronized` do?

<details>
<summary>Reveal answer</summary>

**Short answer:** It makes a block or method run under a lock (the object's monitor), giving two guarantees: **mutual exclusion** (one thread at a time) and **visibility** (changes made before releasing the lock are seen by the next thread that takes it).

**Go deeper:** A `synchronized` instance method locks `this`. A `static synchronized` method locks the `Class` object. These are different locks, so a static and an instance method don't block each other. Intrinsic locks are reentrant: a thread holding the lock can enter another block on the same lock.

**Follow-up:** "What should you never synchronize on?" A `String` literal, a boxed `Integer`, or anything public. Other code might lock the same object. Use a `private final Object lock = new Object();`.

**Lesson:** [06](../part-2-shared-state/06-synchronized.md)

</details>

### J13. What does `volatile` do? Does it make `count++` safe?

<details>
<summary>Reveal answer</summary>

**Short answer:** `volatile` guarantees **visibility**: a write by one thread is seen by later reads in other threads, and the reads and writes can't be reordered around it. It does **not** make `count++` atomic, because that's still read, add, write.

**Go deeper:** Use `volatile` for a flag written by one thread and read by others, like `private volatile boolean running = true;`. For counters, use `AtomicInteger` or `LongAdder`.

**Follow-up:** "Without `volatile`, can a `while (running)` loop run forever after another thread sets `running = false`?" Yes. The JIT can hoist the read out of the loop, and the thread never sees the change.

**Lesson:** [07](../part-2-shared-state/07-visibility-and-volatile.md)

</details>

### J14. What is a deadlock? How do you prevent one?

<details>
<summary>Reveal answer</summary>

**Short answer:** Two or more threads each hold a lock and wait for a lock the other holds, so none can continue. The usual fix is to always acquire locks in the **same global order**.

**Go deeper:** Deadlock needs all four Coffman conditions: mutual exclusion, hold and wait, no preemption, and circular wait. Break any one and it can't happen. Lock ordering breaks circular wait. `tryLock` with a timeout breaks hold and wait.

**Follow-up:** "How do you find one in production?" Take a thread dump with `jcmd <pid> Thread.print`. The JVM detects monitor and `ReentrantLock` deadlocks and prints `Found one Java-level deadlock` with both stacks.

**Lesson:** [09](../part-2-shared-state/09-liveness.md)

</details>

### J15. Why use a thread pool instead of creating a thread per task?

<details>
<summary>Reveal answer</summary>

**Short answer:** Platform threads are expensive to create and each one uses memory, so a pool reuses a fixed set of threads and limits how many run at once. It also gives you a queue, a shutdown lifecycle and results via `Future`.

**Go deeper:** Thousands of platform threads waste memory and spend CPU on context switches. A pool bounds that. With virtual threads this changes: they're cheap, so you create one per task and don't pool them.

**Follow-up:** "What happens if you forget to shut the pool down?" Its non-daemon threads keep the JVM alive. Use try-with-resources: `ExecutorService` is `AutoCloseable` since Java 19.

**Lesson:** [10](../part-3-java-util-concurrent/10-executors.md)

</details>

---

## Part 2: Mid level

### M1. Explain how `ThreadPoolExecutor` handles a new task.

<details>
<summary>Reveal answer</summary>

**Short answer:** If fewer than `corePoolSize` threads are running, start a new thread. Otherwise, put the task in the queue. If the queue is full, start a thread up to `maximumPoolSize`. If that's reached too, reject the task.

**Go deeper:** The surprising consequence: with an **unbounded** queue, the pool never grows past `corePoolSize`, because the queue is never full. So `maximumPoolSize` does nothing. The four built-in rejection policies are `AbortPolicy` (throw, the default), `CallerRunsPolicy` (the submitting thread runs it, which slows the producer down), `DiscardPolicy` and `DiscardOldestPolicy`.

```mermaid
flowchart TD
    T[New task] --> C{Threads < core?}
    C -- yes --> N1[Start thread]
    C -- no --> Q{Queue full?}
    Q -- no --> E[Enqueue]
    Q -- yes --> M{Threads < max?}
    M -- yes --> N2[Start thread]
    M -- no --> R[Reject]
```

**Follow-up:** "Which policy gives you backpressure?" `CallerRunsPolicy`.

**Lesson:** [10](../part-3-java-util-concurrent/10-executors.md)

</details>

### M2. What's wrong with `Executors.newFixedThreadPool` and `newCachedThreadPool` in production?

<details>
<summary>Reveal answer</summary>

**Short answer:** `newFixedThreadPool` uses an **unbounded** queue, so under load tasks pile up until you run out of memory. `newCachedThreadPool` has **unbounded** threads, so a burst can create thousands of them.

**Go deeper:** In production, build a `ThreadPoolExecutor` directly with a bounded queue, an explicit rejection policy and a `ThreadFactory` that names threads (named threads make thread dumps readable). For I/O-bound work, consider virtual threads with a `Semaphore` limiting the scarce resource.

**Follow-up:** "How do you size the pool?" See S7.

**Lesson:** [10](../part-3-java-util-concurrent/10-executors.md)

</details>

### M3. `submit()` vs `execute()`: what happens to an exception?

<details>
<summary>Reveal answer</summary>

**Short answer:** With `execute()`, an exception reaches the thread's uncaught exception handler and gets printed. With `submit()`, the exception is captured inside the `Future`. If nobody calls `get()`, it disappears silently.

**Go deeper:** This is one of the most common "my task just stopped and there's no log" bugs. The same applies to `ScheduledExecutorService`: if a periodic task throws, all future runs are cancelled, silently. Catch and log inside periodic tasks.

**Follow-up:** "How do you get the exception out?" `future.get()` throws `ExecutionException` with the original as its cause.

**Lesson:** [11](../part-3-java-util-concurrent/11-callable-and-future.md), [17](../part-4-async-and-parallel/17-scheduled-executors.md)

</details>

### M4. What is CAS, and how do atomic classes use it?

<details>
<summary>Reveal answer</summary>

**Short answer:** Compare-and-swap is a single CPU instruction that says "set this value to B only if it is still A". `AtomicInteger.incrementAndGet()` loops: read the value, try to CAS it to value + 1, and retry if another thread changed it first. No lock is taken.

**Go deeper:** CAS is fast when contention is low. Under heavy contention, threads keep retrying and waste CPU. That's why `LongAdder` exists: it spreads updates across several cells and sums them when you read, so writers rarely collide.

**Follow-up:** "When would you pick `LongAdder` over `AtomicLong`?" A counter written by many threads and read rarely, like request metrics. If you need compare-and-set or an exact value on every read, use `AtomicLong`.

**Lesson:** [12](../part-3-java-util-concurrent/12-atomics.md)

</details>

### M5. What is the ABA problem?

<details>
<summary>Reveal answer</summary>

**Short answer:** A thread reads value A, gets paused, another thread changes it to B and back to A, and the first thread's CAS succeeds because it still sees A, even though the state changed underneath it.

**Go deeper:** It matters in lock-free data structures where A is a reference to a node that was removed and reused. `AtomicStampedReference` fixes it by pairing the reference with a version number that changes on every update. In Java the garbage collector makes it rarer than in C, because a node can't be freed and reused while you still hold a reference to it.

**Follow-up:** "Have you needed it in practice?" An honest "rarely, because I use `java.util.concurrent` instead of writing lock-free structures" is a good answer.

**Lesson:** [12](../part-3-java-util-concurrent/12-atomics.md)

</details>

### M6. `synchronized` vs `ReentrantLock`: when do you pick which?

<details>
<summary>Reveal answer</summary>

**Short answer:** Use `synchronized` by default: it's simpler and you can't forget to unlock. Use `ReentrantLock` when you need something it can't do: `tryLock` with a timeout, an interruptible wait for the lock, fairness, or several `Condition`s on one lock.

**Go deeper:** Always unlock in `finally`:

```java
lock.lock();
try {
    // critical section
} finally {
    lock.unlock();
}
```

Since Java 24, the old reason to avoid `synchronized` with virtual threads (pinning) is gone. Performance between the two is similar on modern JVMs.

**Follow-up:** "What's a fair lock, and why is it off by default?" A fair lock hands the lock to the longest-waiting thread. It prevents starvation but lowers throughput a lot, because it blocks lock barging.

**Lesson:** [13](../part-3-java-util-concurrent/13-explicit-locks.md)

</details>

### M7. When would you use a `ReadWriteLock` or `StampedLock`?

<details>
<summary>Reveal answer</summary>

**Short answer:** When reads vastly outnumber writes and reads take long enough to matter. Many readers can hold a read lock at once, and a writer gets exclusive access.

**Go deeper:** `StampedLock` adds **optimistic reads**: read without locking, then check with `validate(stamp)` that no write happened. If one did, retry with a real read lock. It's faster but harder to use correctly, and it is **not reentrant**. For simple shared maps, a `ConcurrentHashMap` usually beats both.

**Follow-up:** "Can a `ReentrantReadWriteLock` upgrade a read lock to a write lock?" No, it deadlocks. You can downgrade (write to read), not upgrade.

**Lesson:** [13](../part-3-java-util-concurrent/13-explicit-locks.md)

</details>

### M8. `CountDownLatch` vs `CyclicBarrier` vs `Semaphore`.

<details>
<summary>Reveal answer</summary>

**Short answer:**

| Tool | What it does | Reusable |
|---|---|---|
| `CountDownLatch` | One or more threads wait until a count reaches zero | No |
| `CyclicBarrier` | N threads wait for each other at a meeting point, then all continue | Yes |
| `Semaphore` | Limits how many threads can do something at once (N permits) | Yes |

**Go deeper:** A latch is "wait for these events". A barrier is "wait for each other". A semaphore is "at most N at a time", the classic tool for protecting a limited resource like database connections or calls to a rate-limited API.

**Follow-up:** "What's a `Phaser`?" A reusable barrier where the number of parties can change between phases.

**Lesson:** [14](../part-3-java-util-concurrent/14-synchronizers.md)

</details>

### M9. How does `ConcurrentHashMap` achieve thread safety?

<details>
<summary>Reveal answer</summary>

**Short answer:** Since Java 8 it locks per bucket, not the whole map. Inserting into an empty bucket uses CAS with no lock. Inserting into a non-empty bucket synchronizes on that bucket's first node. Reads take no lock at all.

**Go deeper:** Long buckets turn into red-black trees (at 8 entries) so lookups stay fast. It doesn't allow `null` keys or values, because `get()` returning `null` must mean "absent". Iterators are **weakly consistent**: they never throw `ConcurrentModificationException` but may or may not show changes made during iteration. `size()` is an estimate under concurrent writes.

**Follow-up:** "How is that different from `Collections.synchronizedMap` or `Hashtable`?" Those use one lock for the whole map, so every operation waits for every other one.

**Lesson:** [15](../part-3-java-util-concurrent/15-concurrent-collections.md), deep dive in [`docs/map-internals.md`](../../docs/map-internals.md)

</details>

### M10. Is this thread-safe? `if (!map.containsKey(k)) map.put(k, v);` on a `ConcurrentHashMap`

<details>
<summary>Reveal answer</summary>

**Short answer:** No. Each call is thread-safe, but the sequence isn't. Two threads can both see the key missing and both put. Use `map.putIfAbsent(k, v)` or `map.computeIfAbsent(k, key -> create())`.

**Go deeper:** Same for counting: `map.put(k, map.get(k) + 1)` loses updates. Use `map.merge(k, 1, Integer::sum)`. Keep the function in `compute*` short, since it runs while that bucket is locked.

**Follow-up:** "So is a 'thread-safe class' always safe to use?" Only for single operations. Compound actions need an atomic method or your own lock.

**Lesson:** [05](../part-2-shared-state/05-race-conditions.md), [15](../part-3-java-util-concurrent/15-concurrent-collections.md)

</details>

### M11. How would you implement producer-consumer?

<details>
<summary>Reveal answer</summary>

**Short answer:** Use a bounded `BlockingQueue` such as `ArrayBlockingQueue`. Producers call `put()`, which blocks when the queue is full. Consumers call `take()`, which blocks when it's empty. The queue handles all the locking and signalling.

**Go deeper:** Bounded matters: it gives you backpressure, so a fast producer can't fill the heap. To stop consumers, send a "poison pill" item, or interrupt them. Being able to write it with `wait`/`notify` shows you understand it, but in real code use the queue.

**Follow-up:** "Which queue for a hand-off with no buffer?" `SynchronousQueue`.

**Lesson:** [08](../part-2-shared-state/08-wait-and-notify.md), [15](../part-3-java-util-concurrent/15-concurrent-collections.md), [23](../part-5-modern-java/23-concurrency-patterns.md)

</details>

### M12. What's `ThreadLocal`, and how can it leak memory?

<details>
<summary>Reveal answer</summary>

**Short answer:** `ThreadLocal` gives each thread its own copy of a value. In a thread pool, threads live forever, so a value you set and never `remove()` stays attached to that thread, leaking memory and leaking data into the next request that runs on it.

**Go deeper:** Always clear it in `finally`. With virtual threads, `ThreadLocal` works but can be costly with millions of threads. `ScopedValue` (final in Java 25) is the modern alternative: immutable, bound for a scope, and cleaned up automatically when the scope ends.

```java
private static final ScopedValue<User> CURRENT_USER = ScopedValue.newInstance();

ScopedValue.where(CURRENT_USER, user).run(() -> handle(request));
```

**Follow-up:** "When is `ThreadLocal` still right?" Caching an expensive, non-thread-safe object per platform thread, like a `MessageDigest`.

**Lesson:** [16](../part-3-java-util-concurrent/16-immutability-threadlocal-scopedvalue.md)

</details>

### M13. `Future` vs `CompletableFuture`?

<details>
<summary>Reveal answer</summary>

**Short answer:** A `Future` can only be checked or blocked on with `get()`. A `CompletableFuture` lets you chain what happens next (`thenApply`, `thenCompose`, `thenCombine`), handle errors (`exceptionally`, `handle`) and combine many with `allOf`/`anyOf`, without blocking.

**Go deeper:** `thenApply` is like `map`, `thenCompose` is like `flatMap` (use it when the next step itself returns a `CompletableFuture`). The `*Async` methods run on `ForkJoinPool.commonPool()` unless you pass an executor. Pass one for I/O work, so you don't starve the common pool.

**Follow-up:** "How do you add a timeout?" `orTimeout(2, SECONDS)` fails it, `completeOnTimeout(fallback, 2, SECONDS)` supplies a default.

**Lesson:** [18](../part-4-async-and-parallel/18-completablefuture.md)

</details>

### M14. When should you *not* use a parallel stream?

<details>
<summary>Reveal answer</summary>

**Short answer:** For small data sets, for I/O or blocking work, for sources that split badly (like `LinkedList` or `Stream.iterate`), when order-dependent operations are involved, and when the lambdas touch shared mutable state.

**Go deeper:** All parallel streams share `ForkJoinPool.commonPool()`, sized to cores minus one. One parallel stream doing blocking calls can stall every other parallel stream and `CompletableFuture.*Async` call in the JVM. Measure before and after: parallel is often slower.

**Follow-up:** "What's work stealing?" Each Fork/Join worker has its own deque of tasks. Idle workers steal from the other end of busy workers' deques, which keeps all cores busy with little contention.

**Lesson:** [19](../part-4-async-and-parallel/19-fork-join.md), [20](../part-4-async-and-parallel/20-parallel-streams.md)

</details>

### M15. What are virtual threads and when should you use them?

<details>
<summary>Reveal answer</summary>

**Short answer:** Lightweight threads managed by the JVM instead of the OS. When a virtual thread blocks on I/O, it unmounts from its carrier (platform) thread, which goes off to run another virtual thread. You can have millions. Use them for I/O-bound, thread-per-request work.

**Go deeper:** They don't make code faster. They make *waiting* cheap, which raises throughput when you have lots of concurrent blocking calls. They don't help CPU-bound work: you still only have N cores. Create one per task, never pool them. In Spring Boot, `spring.threads.virtual.enabled=true` switches request handling to them.

**Follow-up:** "What's pinning?" See S10.

**Lesson:** [21](../part-5-modern-java/21-virtual-threads.md)

</details>

---

## Part 3: Senior level

### S1. What is the Java Memory Model and happens-before?

<details>
<summary>Reveal answer</summary>

**Short answer:** The JMM defines when a write by one thread is guaranteed to be visible to a read in another. Happens-before is the rule: if action A happens-before B, then B sees A's effects. Without a happens-before edge, the compiler and CPU are free to reorder and cache, and another thread may see stale or partial values.

**Go deeper:** The main edges:

- Unlocking a monitor happens-before every later lock of the same monitor
- A write to a `volatile` field happens-before every later read of it
- `Thread.start()` happens-before anything in the started thread
- Everything in a thread happens-before another thread's `join()` on it returns
- Submitting a task to an executor happens-before it runs, and a task's result happens-before `Future.get()` returns

Edges are transitive, which is how a `volatile` flag can "publish" ordinary fields written before it.

**Follow-up:** "Where are all the `java.util.concurrent` guarantees written down?" The package Javadoc, section "Memory Consistency Properties".

**Lesson:** [07](../part-2-shared-state/07-visibility-and-volatile.md)

</details>

### S2. Why is double-checked locking broken without `volatile`?

<details>
<summary>Reveal answer</summary>

**Short answer:** `instance = new Singleton()` is allocate, construct, assign, and the assignment can be reordered before the constructor finishes. A second thread can see a non-null `instance` on the unsynchronized first check and use a half-built object. `volatile` forbids that reordering.

**Go deeper:**

```java
private static volatile Singleton instance;

static Singleton getInstance() {
    Singleton local = instance;
    if (local != null) {
        return local;
    }
    synchronized (Singleton.class) {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

Mention the simpler alternatives: the holder-class idiom (the JVM's class initialization is lazy and thread-safe), or an `enum` singleton.

**Follow-up:** "What does 'safe publication' mean?" Making an object visible to other threads in a way that guarantees they see it fully constructed: through a `volatile` or `final` field, a lock, a concurrent collection, or static initialization.

**Lesson:** [07](../part-2-shared-state/07-visibility-and-volatile.md)

</details>

### S3. What guarantees do `final` fields give?

<details>
<summary>Reveal answer</summary>

**Short answer:** If an object's constructor doesn't leak `this`, any thread that sees a reference to the object is guaranteed to see its `final` fields fully initialized, even if the reference was published without synchronization.

**Go deeper:** That's why immutable objects (all fields `final`, no setters, defensive copies of mutable inputs) are thread-safe with no locks at all. Records give you this for free. The guarantee covers what's reachable through the `final` field at construction time, not changes made later to a mutable object it points to.

**Follow-up:** "How can a constructor leak `this`?" Registering a listener, starting a thread or storing `this` in a static field from inside the constructor.

**Lesson:** [16](../part-3-java-util-concurrent/16-immutability-threadlocal-scopedvalue.md)

</details>

### S4. What is false sharing?

<details>
<summary>Reveal answer</summary>

**Short answer:** Two threads write to different variables that happen to sit on the same CPU cache line (usually 64 bytes). Each write invalidates the other core's copy of the line, so the cores fight over it even though they never share data. It can make "independent" counters many times slower.

**Go deeper:** The fix is padding, so hot fields land on separate cache lines. The JDK does this internally with `@jdk.internal.vm.annotation.Contended`, for example in `LongAdder`'s cells and `Thread`'s random seed fields. Application code uses manual padding or just uses `LongAdder`. You find it with hardware counters (`perf c2c` on Linux), not with a normal profiler.

**Follow-up:** "How would you suspect it?" Adding threads makes a "lock-free, no shared data" loop slower instead of faster.

**Lesson:** [12](../part-3-java-util-concurrent/12-atomics.md)

</details>

### S5. Lock-free vs wait-free vs blocking: what's the difference?

<details>
<summary>Reveal answer</summary>

**Short answer:** **Blocking**: a thread holding a lock can stop everyone else. **Lock-free**: at least one thread always makes progress, though an individual thread may retry forever (CAS loops). **Wait-free**: every thread finishes in a bounded number of steps.

**Go deeper:** `ConcurrentLinkedQueue` and `AtomicInteger` are lock-free. True wait-free algorithms are rare and complex. Lock-free isn't automatically faster: under heavy contention, CAS retries waste CPU, and a well-placed lock can win. The real benefit is that a thread being descheduled while "holding" something can't stall the others.

**Follow-up:** "Would you write your own lock-free structure at work?" Almost never. Use `java.util.concurrent`, which is written and tested by experts.

**Lesson:** [12](../part-3-java-util-concurrent/12-atomics.md), [15](../part-3-java-util-concurrent/15-concurrent-collections.md)

</details>

### S6. Explain Amdahl's Law and what it means for adding threads.

<details>
<summary>Reveal answer</summary>

**Short answer:** If a fraction *s* of the work is serial, the maximum speedup on any number of cores is 1 / *s*. If 10% is serial, you'll never get more than 10x, no matter how many cores you add.

**Go deeper:** The serial part includes every lock everyone must take, every shared queue, and every merge step. So reducing contention (smaller critical sections, lock striping, per-thread accumulation then merge) often matters more than adding threads. In practice, coordination overhead means throughput can even *drop* past a certain thread count.

**Follow-up:** "How would you see that in a profile?" Lock contention events (JFR `jdk.JavaMonitorEnter`, `jdk.ThreadPark`) grow while CPU usage stays flat.

**Lesson:** [01](../part-1-threads-from-scratch/01-concurrency-vs-parallelism.md), [20](../part-4-async-and-parallel/20-parallel-streams.md)

</details>

### S7. How do you size a thread pool?

<details>
<summary>Reveal answer</summary>

**Short answer:** For CPU-bound work, about the number of cores. For I/O-bound work, more: roughly `cores × (1 + wait time / compute time)`. Then measure and adjust, because the formula is only a starting point.

**Go deeper:** Little's Law is the other angle: concurrency needed = throughput × latency. 200 requests/second at 50 ms each needs about 10 in flight. The real limit is often downstream: there's no point running 200 threads against a 20-connection database pool. In containers, check that `Runtime.availableProcessors()` reflects the CPU limit. With virtual threads, you stop sizing threads and start sizing the scarce resource with a `Semaphore` or connection pool.

**Follow-up:** "Why not one huge pool for everything?" Bulkheads: a slow dependency fills a shared pool and takes down unrelated features. Separate pools isolate failures.

**Lesson:** [10](../part-3-java-util-concurrent/10-executors.md), [23](../part-5-modern-java/23-concurrency-patterns.md)

</details>

### S8. How do you design for backpressure?

<details>
<summary>Reveal answer</summary>

**Short answer:** Make every buffer bounded, and decide explicitly what happens when it's full: block the producer, slow it down (`CallerRunsPolicy`), reject with an error the caller can retry (HTTP 429/503), or drop low-value work.

**Go deeper:** Unbounded queues don't remove the overload, they hide it until you run out of memory, and meanwhile latency grows without limit because every task waits behind the whole queue. Pair bounds with timeouts on every remote call, so a slow dependency can't hold your threads forever.

**Follow-up:** "What would you monitor?" Queue depth, active threads, rejection count and task wait time, not just CPU.

**Lesson:** [10](../part-3-java-util-concurrent/10-executors.md), [23](../part-5-modern-java/23-concurrency-patterns.md)

</details>

### S9. A team moves to virtual threads, and the database starts refusing connections. Why?

<details>
<summary>Reveal answer</summary>

**Short answer:** The old 200-thread pool was quietly limiting concurrency to 200. With virtual threads, every request gets its own thread, so far more requests hit the database at once. Limit the resource, not the threads: size the connection pool properly or use a `Semaphore`.

**Go deeper:** Waiting for a connection on a virtual thread is cheap, so a correctly sized connection pool becomes the natural limit. Also check for libraries that cached things per thread in `ThreadLocal`, which now creates a copy per request instead of per pool thread.

**Follow-up:** "Would you pool virtual threads to fix it?" No. Pooling virtual threads defeats their purpose. Limit the scarce resource.

**Lesson:** [21](../part-5-modern-java/21-virtual-threads.md)

</details>

### S10. What is pinning, and what changed in Java 24?

<details>
<summary>Reveal answer</summary>

**Short answer:** A virtual thread is pinned when it can't unmount from its carrier while blocked, so it holds the carrier hostage. Until Java 24, blocking inside `synchronized` caused pinning. JEP 491 (Java 24) fixed that, so on Java 25 `synchronized` no longer pins.

**Go deeper:** Pinning still happens when a virtual thread blocks inside native code (JNI or a foreign function call). If enough virtual threads pin, all carriers are stuck and the app stalls. You detect it with the JFR event `jdk.VirtualThreadPinned`, viewed with `jfr view pinned-threads rec.jfr`.

**Follow-up:** "Then is there any reason to prefer `ReentrantLock` with virtual threads now?" Only for its features (`tryLock`, timeouts, conditions), not for pinning.

**Lesson:** [21](../part-5-modern-java/21-virtual-threads.md), [24](../part-5-modern-java/24-debugging-and-testing.md)

</details>

### S11. What problem does structured concurrency solve?

<details>
<summary>Reveal answer</summary>

**Short answer:** With plain futures, if one subtask fails, the others keep running after the caller has given up, leaking threads and work. `StructuredTaskScope` ties subtasks to a block of code: if one fails, the rest are cancelled, and no subtask can outlive the block.

**Go deeper:**

```java
try (var scope = StructuredTaskScope.open()) {
    var user = scope.fork(() -> findUser(id));
    var orders = scope.fork(() -> fetchOrders(id));
    scope.join();
    return new Profile(user.get(), orders.get());
}
```

It also makes thread dumps show the parent-child relationship. In Java 25 it's still a **preview** API (JEP 505), so say that in the interview: it shows you know what's production-ready.

**Follow-up:** "How would you do this without preview APIs?" `CompletableFuture.allOf` with explicit cancellation of the others in `exceptionally`, which is more code and easier to get wrong.

**Lesson:** [22](../part-5-modern-java/22-structured-concurrency.md)

</details>

### S12. How do you test concurrent code?

<details>
<summary>Reveal answer</summary>

**Short answer:** Run the operation from many threads at once, many times, with a `CountDownLatch` so they all start together, then check an invariant (like the final count). Tests can show a bug exists, never prove one is absent, so also rely on design (immutability, `java.util.concurrent`) and code review.

**Go deeper:** Use more threads than cores to force interleavings. Use Awaitility instead of `Thread.sleep` to wait for async results. For low-level code, OpenJDK's **jcstress** explores memory-model outcomes that ordinary tests can't reach.

**Follow-up:** "A test fails once in 500 runs. What do you do?" Treat it as a real race, not a flaky test. Loop it until it fails reliably, then take a thread dump or add JFR to the run.

**Lesson:** [24](../part-5-modern-java/24-debugging-and-testing.md)

</details>

### S13. Production is hung: requests time out, but CPU is near zero. How do you diagnose it?

<details>
<summary>Reveal answer</summary>

**Short answer:** Low CPU plus no progress means threads are **waiting**, not working. Take two or three thread dumps a few seconds apart with `jcmd <pid> Thread.print -l` and see what the threads are stuck on and whether it changes between dumps.

**Go deeper:** What to look for:

- `Found one Java-level deadlock`: the JVM found it for you, with both stacks
- Many threads `BLOCKED` on the same monitor: one thread holds a lock and is slow, often doing I/O inside it
- Pool threads all `WAITING` in a `Future.get()` or a connection pool's `getConnection()`: pool starvation or an exhausted downstream resource
- A pool with all threads waiting on tasks submitted to *the same pool*: thread-starvation deadlock

For virtual-thread apps, `Thread.print` only shows carriers. Use `jcmd <pid> Thread.dump_to_file -format=json dump.json`, which includes virtual threads.

**Follow-up:** "Why several dumps, not one?" One dump is a snapshot. A thread in the same place in every dump is stuck. A thread that moves is just busy.

**Lesson:** [24](../part-5-modern-java/24-debugging-and-testing.md), [Appendix A](../appendix-diagnostics-toolbox.md)

</details>

### S14. CPU is at 100% on one core. How do you find the culprit thread?

<details>
<summary>Reveal answer</summary>

**Short answer:** Find the hot OS thread with `top -H -p <pid>`, then look for that ID as `nid=<id>` in a thread dump. Modern JDKs print it in decimal, so it matches `top` directly (JDK 8 printed hex). That gives you the Java thread name and stack. For a fuller picture, record JFR and run `jfr view hot-methods rec.jfr`.

**Go deeper:** Common causes in concurrent code: a busy-spin loop (`while (!ready) {}`), a CAS retry loop under heavy contention, or an infinite loop from a non-thread-safe `HashMap` corrupted by concurrent writes. Take a few dumps: if the same thread is always in the same method, that's your spin.

**Follow-up:** "Why not just use a debugger?" A debugger pauses threads and changes the timing, which often makes concurrency bugs disappear. Dumps and JFR observe without stopping the app.

**Lesson:** [24](../part-5-modern-java/24-debugging-and-testing.md)

</details>

### S15. How do you profile lock contention in a running service?

<details>
<summary>Reveal answer</summary>

**Short answer:** Use Java Flight Recorder, which is built into the JDK and cheap enough for production (around 1% overhead). Start a recording, let it capture the problem, then ask which locks threads spent the most time waiting on.

```bash
jcmd <pid> JFR.start name=live settings=profile
jcmd <pid> JFR.dump name=live filename=rec.jfr
jfr view contention-by-site rec.jfr
jfr view contention-by-thread rec.jfr
```

**Go deeper:** `contention-by-site` points at the line of code, but it only covers `synchronized`, which JFR records as `jdk.JavaMonitorEnter`. Waits on `ReentrantLock`, semaphores and queues are `jdk.ThreadPark` events, so read those with `jfr print --events jdk.ThreadPark rec.jfr`. Open the same file in **JDK Mission Control** to see the Threads timeline and Lock Instances page. Fixes are usually: shrink the critical section, move I/O out of the lock, split one lock into several (striping), or switch to a concurrent collection.

**Follow-up:** "Why the `profile` settings?" The `default` settings only record lock waits longer than 20 ms. `profile` lowers that threshold and samples more often, which catches short, frequent contention.

**Lesson:** [24](../part-5-modern-java/24-debugging-and-testing.md), [Appendix B](../appendix-jdk-mission-control.md)

</details>

### S16. JFR vs async-profiler vs a thread dump: which do you reach for?

<details>
<summary>Reveal answer</summary>

**Short answer:**

| Question | Tool |
|---|---|
| "Why is it stuck *right now*?" | Thread dump (`jcmd <pid> Thread.print -l`) |
| "What was it doing over the last few minutes?" | JFR, then `jfr view` or JMC |
| "Where does wall-clock time go, including waiting?" | async-profiler in wall-clock mode |
| "Is a native call or the kernel burning CPU?" | async-profiler CPU mode (it sees native frames) |

**Go deeper:** A thread dump costs nothing and answers "now". JFR is always available in the JDK, records CPU, locks, I/O, GC and virtual-thread events together, and is safe to leave running in production. async-profiler is a third-party tool that avoids safepoint bias and draws flame graphs, and its wall-clock mode shows where threads *wait*, which a CPU profile hides.

**Follow-up:** "What's safepoint bias?" Some profilers can only sample threads at safepoints, so they over-report the code near safepoints and miss tight loops. JFR's method sampling and async-profiler don't have this problem.

**Lesson:** [24](../part-5-modern-java/24-debugging-and-testing.md), [Appendix A](../appendix-diagnostics-toolbox.md)

</details>

### S17. Latency is fine on average but terrible at p99. Where do you look?

<details>
<summary>Reveal answer</summary>

**Short answer:** Averages hide queueing. Look for where requests **wait**: a thread pool queue, a connection pool, a contended lock, or a GC pause. A few requests stuck behind those make the tail long while the average looks fine.

**Go deeper:** Steps: check pool queue depth and connection-pool wait time metrics; record JFR and look at `jdk.ThreadPark`, `jdk.JavaMonitorEnter` and GC pause events at the times of the slow requests; check whether one slow downstream call is holding threads shared with fast calls (missing bulkhead). Also check your load test: tools that wait for each response before sending the next one hide this (coordinated omission).

**Follow-up:** "How would you fix lock-related tail latency?" Shorten or remove the critical section, never do I/O while holding a lock, and add timeouts so waits are bounded.

**Lesson:** [23](../part-5-modern-java/23-concurrency-patterns.md), [24](../part-5-modern-java/24-debugging-and-testing.md)

</details>

### S18. What is a thread-starvation deadlock in a pool?

<details>
<summary>Reveal answer</summary>

**Short answer:** Tasks running in a pool submit subtasks to the **same** pool and block waiting for them. Once every thread is blocked waiting, nothing is left to run the subtasks, and the pool hangs forever, with no lock involved.

**Go deeper:** It's common with small fixed pools and with `CompletableFuture` chains that call `.join()` inside an async stage. The thread dump shows every pool thread `WAITING` in `Future.get()` or `join()`, and no `Found one Java-level deadlock` message, because the JVM can't detect it. Fixes: use separate pools for parent and child tasks, compose instead of blocking (`thenCompose`), or use Fork/Join, which is designed for tasks that wait on subtasks.

**Follow-up:** "Why does Fork/Join avoid this?" A worker that calls `join()` on a subtask runs other queued tasks while it waits, instead of just blocking.

**Lesson:** [10](../part-3-java-util-concurrent/10-executors.md), [19](../part-4-async-and-parallel/19-fork-join.md)

</details>

---

## Rapid-fire round

Interviewers often finish with quick questions. Aim for one sentence each.

| Question | Answer |
|---|---|
| Can you call `start()` twice? | No, `IllegalThreadStateException`. |
| Does `sleep()` release locks? | No. |
| Can a constructor be `synchronized`? | No. Nothing else can see the object until the constructor finishes. |
| Is `i++` on a `volatile int` atomic? | No. |
| Is `long` assignment atomic? | Not guaranteed for non-`volatile` `long`/`double` on all platforms. `volatile` makes it atomic. |
| `notify()` or `notifyAll()`? | `notifyAll()`, unless you're certain any single waiter can handle the condition. |
| Is `HashMap` safe for concurrent writes? | No. It can lose entries or corrupt its structure. |
| What does `ConcurrentModificationException` mean? | A collection was modified while being iterated, often from the same thread. |
| Is `SimpleDateFormat` thread-safe? | No. Use `DateTimeFormatter`, which is immutable. |
| Are virtual threads faster? | No. They make waiting cheaper, which raises throughput for I/O-bound work. |
| Which pool do `*Async` methods use by default? | `ForkJoinPool.commonPool()`. |
| How do you detect a deadlock in code? | `ThreadMXBean.findDeadlockedThreads()`. |
| What's the overhead of JFR? | Around 1% with the default settings, low enough for production. |
| Does `Thread.print` show virtual threads? | No. Use `Thread.dump_to_file`. |

---

## Common mistakes in interviews

- **Saying `volatile` makes things thread-safe.** It gives visibility, not atomicity. Say both words.
- **Reaching for `synchronized` on everything.** Interviewers want to hear about the right tool: an atomic, a concurrent collection, immutability, or confinement.
- **Saying "virtual threads replace thread pools".** They replace pools of *threads* for I/O work. You still limit the resources the threads use.
- **Forgetting failure.** For every design, say what happens when a task throws, a dependency is slow or a queue fills up.
- **Answering profiling questions with "I'd add logs".** Name the tools: thread dumps for "now", JFR for "over time", and the specific view or event that answers the question.
- **Not saying "I'd measure".** Every performance claim (parallel streams, pool sizes, lock-free) ends with "and I'd verify it with a benchmark or a profile".

---

## Recap

- **Junior** questions test threads, the lifecycle, interruption, races, `synchronized`, `volatile` and deadlock.
- **Mid** questions test `java.util.concurrent`: pools and their traps, atomics, locks, synchronizers, `ConcurrentHashMap`, `CompletableFuture` and virtual threads.
- **Senior** questions test the memory model, design for throughput and failure, and diagnosing production with thread dumps, JFR, JMC and async-profiler.
- Lead with the short answer, then add a trade-off or an example, and name the tool you'd use to prove it.

**Next: [Lesson 28, Spot the bug](28-spot-the-bug.md)**
