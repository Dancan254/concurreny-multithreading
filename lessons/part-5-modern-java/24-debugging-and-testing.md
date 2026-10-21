# Lesson 24: Debugging and Testing Concurrent Code

## What you'll learn

- Which tool to reach for first, based on the symptom
- How to take a thread dump with `jcmd` and read every line of one
- How to find a hot lock, a deadlock (including `ReentrantLock` deadlocks) and a permit leak from a dump
- Why `Thread.print` doesn't show virtual threads, and how a JSON dump and `jq` do
- How to find the thread that is burning CPU with `top -H` and `cpu=` deltas
- How to record and read Java Flight Recorder (JFR) data: contention, hot methods and virtual-thread pinning
- How to spot an executor backlog with a class histogram
- How to use JConsole and your IDE debugger without hiding the bug
- How to write stress tests that make race conditions show up, and what jcstress is for

---

## Why this matters

Concurrency bugs are rare, depend on timing, and often disappear when you watch them. Adding a `println` changes the timing, a debugger's breakpoints serialize threads, and the bug stops happening. You need tools that observe a running JVM *without* changing its behaviour, and tests designed to *provoke* bad interleavings instead of hoping for them.

The good news is that the JDK ships almost everything you need. `jcmd` and `jfr` are in the `bin` folder of every JDK, they work on production JVMs, and their overhead is low enough to use under real load. This lesson goes through them one symptom at a time, using a small broken program for each.

---

## The toolbox

Five tools cover almost every concurrency problem you'll meet. `jcmd`, `jfr` and JConsole ship with every JDK, `top` ships with Linux, and the debugger is part of your IDE:

| Tool | What it gives you |
|---|---|
| `jcmd` | Thread dumps, JFR control, class histograms, heap dumps. The one tool to learn. |
| `top -H` | CPU usage per thread |
| JFR + the `jfr` command | A recording of lock waits, parks, pinning and CPU samples, at about 1% overhead |
| JConsole | Live charts of threads, heap and CPU, and a "Detect Deadlock" button |
| Your IDE debugger | Stepping through code, if you stop it from serializing your threads |

Everything else (VisualVM, Mission Control, `jstat`, `jhsdb`, async-profiler, Spring Boot Actuator, remote JMX, containers without `jcmd`) is in the **[diagnostics toolbox appendix](../appendix-diagnostics-toolbox.md)**. Learn the five here first. The appendix builds on them.

### Symptom → first tool

| Symptom | First thing to do |
|---|---|
| Hangs, never finishes | Thread dump. Look for `BLOCKED`/`WAITING` threads and "Found one Java-level deadlock". |
| Slow under load, CPU low | Thread dump, then JFR `contention-by-site`. Threads are waiting on locks, pools or I/O. |
| Slow under load, CPU high | `top -H` to find the thread, then a thread dump and JFR `hot-methods`. |
| Virtual-thread app hangs or is slow | JSON thread dump, then JFR `pinned-threads`. |
| Wrong results sometimes | Code review ("what protects this state?"), then a stress test |
| Memory grows | `GC.class_histogram` twice, then a heap dump. Look for unbounded queues and `ThreadLocal` leaks. |

### Before anything: find the JVM, and name your threads

`jcmd` with no arguments lists every JVM you can attach to:

```bash
jcmd                  # PID and main class of every JVM
jcmd <pid> help       # every diagnostic command this JVM supports
```

You can attach only to JVMs running as your own user. On a server, run the tool as the same user as the app (`sudo -u app jcmd ...`).

Name your threads before you need them. A dump full of `pool-3-thread-7` tells you nothing. A dump full of `request-7` tells you which pool to look at. Every sample in this lesson names its threads with a thread factory:

```java
Executors.newFixedThreadPool(8, Thread.ofPlatform().name("request-", 1).factory());
Thread.ofPlatform().name("order-poller").start(this::pollForever);
```

---

## Thread dumps

### Taking one

```bash
jcmd <pid> Thread.print                         # platform threads, to your terminal
jcmd <pid> Thread.print -l                      # plus "Locked ownable synchronizers" (ReentrantLock owners)
jcmd <pid> Thread.dump_to_file dump.txt         # every thread, including virtual threads, plain text
jcmd <pid> Thread.dump_to_file -format=json dump.json
```

You'll also see `jstack <pid>` and `kill -3 <pid>` in older guides. They print the same dump. The appendix covers when `kill -3` is the only option.

### Anatomy of a dump entry

Here is one thread from a dump of `HotLock.java` (shown in full in the next section):

```
"request-5" #29 [917604] prio=5 os_prio=0 cpu=7.39ms elapsed=1.75s tid=0x000074c408418de0 nid=917604 sleeping [0x000074c3d87fe000]
   java.lang.Thread.State: TIMED_WAITING (sleeping)
	at java.lang.Thread.sleepNanos0(java.base@25/Native Method)
	at java.lang.Thread.sleepNanos(java.base@25/Thread.java:509)
	at java.lang.Thread.sleep(java.base@25/Thread.java:540)
	at HotLock.validateAgainstDatabase(HotLock.java:25)
	at HotLock.lookup(HotLock.java:18)
	- locked <0x00000005b5018070> (a java.lang.Object)
	at HotLock.lambda$main$0(HotLock.java:9)
	at HotLock$$Lambda/0x000000009c138218.call(Unknown Source)
```

| Part | Meaning |
|---|---|
| `"request-5"` | Thread name. This is why you name threads. |
| `#29` | Java thread ID (`Thread.threadId()`) |
| `[917604]` and `nid=917604` | The OS thread ID. It matches the `PID` column of `top -H`. Modern JDKs print it in decimal; JDK 8 printed `nid=0x...` in hex. |
| `daemon` | Present only for daemon threads (Lesson 03) |
| `cpu=7.39ms` | CPU time this thread has used so far. Compare it across two dumps to find busy threads. |
| `elapsed=1.75s` | How long the thread has existed |
| `java.lang.Thread.State` | One of the six states from Lesson 03, with a reason in brackets |
| `at ...` frames | The stack, **most recent call first**. Read down until you reach your own code. |
| `- locked <addr>` | This thread **holds** that monitor (`synchronized`) |
| `- waiting to lock <addr>` | This thread is `BLOCKED` trying to enter `synchronized` on that monitor |
| `- waiting on <addr>` | This thread called `wait()` on that monitor |
| `- parking to wait for <addr>` | Parked inside a `java.util.concurrent` lock, latch, semaphore or queue. The address is the synchronizer. |
| `Locked ownable synchronizers` | With `-l` only: the `ReentrantLock`s / `ReentrantReadWriteLock`s this thread holds |

The addresses are the key to reading a dump. A thread that is `waiting to lock <0x...070>` is waiting for whichever thread shows `- locked <0x...070>`. Search the dump for the address.

### Reading a contention dump

`HotLock.java` is a cache whose lock is held during a slow "database check". Eight request threads share it:

```java
final Object cacheLock = new Object();
final Map<Integer, Long> cache = new HashMap<>();

void main() {
    long start = System.nanoTime();
    try (ExecutorService pool = Executors.newFixedThreadPool(8, Thread.ofPlatform().name("request-", 1).factory())) {
        for (int request = 0; request < 1_000; request++) {
            int key = request % 50;
            pool.submit(() -> lookup(key));
        }
    }
    IO.println("1000 lookups on 8 threads took " + (System.nanoTime() - start) / 1_000_000 + " ms");
}

long lookup(int key) {
    synchronized (cacheLock) {
        long value = cache.computeIfAbsent(key, k -> k * 31L);
        validateAgainstDatabase(key);
        return value;
    }
}

void validateAgainstDatabase(int key) {
    try {
        Thread.sleep(5);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
}
```

```
1000 lookups on 8 threads took 5464 ms
```

1,000 lookups × 5 ms = 5 s. Eight threads gave no speed-up at all. A dump taken while it runs shows why:

```
"request-2" #26 [917601] prio=5 os_prio=0 cpu=7.39ms elapsed=1.75s tid=0x000074c408415820 nid=917601 waiting for monitor entry  [0x000074c3d8afe000]
   java.lang.Thread.State: BLOCKED (on object monitor)
	at HotLock.lookup(HotLock.java:16)
	- waiting to lock <0x00000005b5018070> (a java.lang.Object)
	at HotLock.lambda$main$0(HotLock.java:9)
	...
"request-5" #29 [917604] prio=5 os_prio=0 cpu=7.39ms elapsed=1.75s tid=0x000074c408418de0 nid=917604 sleeping [0x000074c3d87fe000]
   java.lang.Thread.State: TIMED_WAITING (sleeping)
	...
	at HotLock.validateAgainstDatabase(HotLock.java:25)
	at HotLock.lookup(HotLock.java:18)
	- locked <0x00000005b5018070> (a java.lang.Object)
```

Seven threads are `waiting to lock <0x00000005b5018070>`. One thread, `request-5`, shows `- locked <0x00000005b5018070>` and is sleeping inside `validateAgainstDatabase`. That's the diagnosis: **slow work inside a lock**. The fix is to do the slow part outside `synchronized`, or to use a `ConcurrentHashMap` and drop the lock.

A quick way to get the big picture before reading individual threads is to count states:

```bash
jcmd <pid> Thread.print | grep 'java.lang.Thread.State' | sort | uniq -c | sort -rn
```

```
      8    java.lang.Thread.State: RUNNABLE
      7    java.lang.Thread.State: BLOCKED (on object monitor)
      1    java.lang.Thread.State: WAITING (on object monitor)
      1    java.lang.Thread.State: TIMED_WAITING (sleeping)
      1    java.lang.Thread.State: TIMED_WAITING (parking)
      1    java.lang.Thread.State: TIMED_WAITING (on object monitor)
```

(The `RUNNABLE` ones are mostly JVM threads such as the JIT compilers and `Signal Dispatcher`.)

### Deadlocks with `ReentrantLock`, and why `-l` matters

Lesson 09 showed the JVM reporting a `synchronized` deadlock. `LockDeadlock.java` does the same with `ReentrantLock`:

```java
ReentrantLock accounts = new ReentrantLock();
ReentrantLock audit = new ReentrantLock();

void main() {
    Thread.ofPlatform().name("transfer").start(() -> lockBoth(accounts, audit));
    Thread.ofPlatform().name("report").start(() -> lockBoth(audit, accounts));
}

void lockBoth(ReentrantLock first, ReentrantLock second) {
    first.lock();
    try {
        sleepQuietly(100);
        second.lock();
        try {
            IO.println("never printed");
        } finally {
            second.unlock();
        }
    } finally {
        first.unlock();
    }
}

void sleepQuietly(long millis) {
    try {
        Thread.sleep(millis);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
}
```

The JVM detects `ReentrantLock` deadlocks too. The end of `jcmd <pid> Thread.print -l`:

```
Found one Java-level deadlock:
=============================
"transfer":
  waiting for ownable synchronizer 0x00000005b5a6bdb0, (a java.util.concurrent.locks.ReentrantLock$NonfairSync),
  which is held by "report"

"report":
  waiting for ownable synchronizer 0x00000005b5a6bd80, (a java.util.concurrent.locks.ReentrantLock$NonfairSync),
  which is held by "transfer"

Java stack information for the threads listed above:
===================================================
"transfer":
	at jdk.internal.misc.Unsafe.park(java.base@25/Native Method)
	- parking to wait for  <0x00000005b5a6bdb0> (a java.util.concurrent.locks.ReentrantLock$NonfairSync)
	...
	at java.util.concurrent.locks.ReentrantLock.lock(java.base@25/ReentrantLock.java:323)
	at LockDeadlock.lockBoth(LockDeadlock.java:13)
	at LockDeadlock.lambda$main$0(LockDeadlock.java:5)
	...

Found 1 deadlock.
```

The deadlock report works without `-l`. What `-l` adds is the **ownership** section under each thread, which you need when there is no deadlock, just a lock someone forgot to `unlock()`:

```
"transfer" #25 [916195] prio=5 os_prio=0 cpu=2.04ms elapsed=3.73s tid=0x0000735e00466350 nid=916195 waiting on condition  [0x0000735dce7fe000]
   java.lang.Thread.State: WAITING (parking)
	...
   Locked ownable synchronizers:
	- <0x00000005b5a6bd80> (a java.util.concurrent.locks.ReentrantLock$NonfairSync)
```

A `synchronized` monitor shows up as `- locked` in the holder's stack. A `ReentrantLock` doesn't, because the holder may be anywhere in its code by now. Without `-l` you see the waiters but not the owner.

The JVM does **not** detect deadlocks involving `Semaphore`, `CountDownLatch` or `wait()`/`notify()`. They have no owner, so there is no cycle to find. Those show up as threads parked forever, and you reason about them from the stacks, as in the next section.

### Virtual threads: plain and JSON dumps

`Thread.print` (and `jstack`, and `kill -3`) list **platform threads only**. A service with 10,000 virtual threads blocked on something shows you the carriers, and nothing about your tasks. `Thread.dump_to_file` includes virtual threads.

`HangingService.java` leaks two permits of a two-permit "connection pool". Every request after that hangs:

```java
Semaphore connectionPool = new Semaphore(2);

void main() throws InterruptedException {
    try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
        executor.submit(() -> leakyRequest(1));
        executor.submit(() -> leakyRequest(2));
        Thread.sleep(100);
        for (int i = 3; i <= 5; i++) {
            int requestId = i;
            executor.submit(() -> goodRequest(requestId));
        }
    }
}

Void leakyRequest(int requestId) throws InterruptedException {
    connectionPool.acquire();
    IO.println("request " + requestId + " took a connection and never released it");
    return null;
}

Void goodRequest(int requestId) throws InterruptedException {
    connectionPool.acquire();
    try {
        IO.println("request " + requestId + " working");
        return null;
    } finally {
        connectionPool.release();
    }
}
```

```
request 1 took a connection and never released it
request 2 took a connection and never released it
```

Then it hangs forever. `jcmd <pid> Thread.print | grep -c goodRequest` prints `0`. The plain-text file dump shows them, marked `virtual`:

```bash
jcmd <pid> Thread.dump_to_file dump.txt
```

```
#32 "" virtual WAITING 2026-10-09T08:13:04.563079503Z
    at java.base/java.lang.VirtualThread.park(VirtualThread.java:738)
    - parking to wait for <java.util.concurrent.Semaphore$NonfairSync@42ce9fb7>
    at java.base/java.lang.System$1.parkVirtualThread(System.java:2284)
    at java.base/java.util.concurrent.locks.LockSupport.park(LockSupport.java:221)
    at java.base/java.util.concurrent.locks.AbstractQueuedSynchronizer.acquire(AbstractQueuedSynchronizer.java:790)
    at java.base/java.util.concurrent.locks.AbstractQueuedSynchronizer.acquireSharedInterruptibly(AbstractQueuedSynchronizer.java:1139)
    at java.base/java.util.concurrent.Semaphore.acquire(Semaphore.java:318)
    at HangingService.goodRequest(HangingService.java:22)
    at HangingService.lambda$main$2(HangingService.java:10)
    at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:328)
    at java.base/java.util.concurrent.ThreadPerTaskExecutor$ThreadBoundFuture.run(ThreadPerTaskExecutor.java:323)
    at java.base/java.lang.VirtualThread.run(VirtualThread.java:456)
```

The thread is `WAITING`, parked on a `Semaphore`, stuck at `goodRequest` line 22, the `acquire()`. Three entries like this on the **same** semaphore (`@42ce9fb7`), and no thread anywhere doing work, point straight at a permit leak. The two leaky threads don't appear at all: they finished, and took their permits with them.

The JSON format adds structure. Threads are grouped by the **thread container** that owns them: an executor, a `StructuredTaskScope` (Lesson 22), or `<root>` for threads started directly:

```bash
jcmd <pid> Thread.dump_to_file -format=json dump.json
```

```json
{
  "container": "java.util.concurrent.ThreadPerTaskExecutor@26475a65",
  "parent": "<root>",
  "owner": null,
  "threads": [
    {
      "tid": "32",
      "virtual": true,
      "name": "",
      "state": "WAITING",
      "parkBlocker": {
        "object": "java.util.concurrent.Semaphore$NonfairSync@42ce9fb7"
      },
      "stack": [ ..., "HangingService.goodRequest(HangingService.java:22)", ... ]
    },
    ...
  ],
  "threadCount": "3"
}
```

With 10,000 virtual threads, you don't read this file. You query it with `jq`. This groups the virtual threads by what they're parked on, which finds a leak among thousands of threads:

```bash
jq -r '[.threadDump.threadContainers[].threads[] | select(.virtual) | .parkBlocker.object // "none"]
       | group_by(.) | map("\(length)\t\(.[0])")[]' dump.json
```

```
3	java.util.concurrent.Semaphore$NonfairSync@42ce9fb7
```

### Patterns to recognize

| Pattern in the dump | Likely cause |
|---|---|
| Many threads `BLOCKED` / `waiting to lock` the same address | A hot lock, or slow work inside `synchronized` (find the `- locked` holder) |
| "Found one Java-level deadlock" | Lock-ordering deadlock (Lesson 09) |
| Threads parked on a `ReentrantLock` whose owner (`-l`) is idle elsewhere | A missing `unlock()`, usually not in a `finally` |
| Many threads `WAITING` in `Semaphore.acquire` / a connection pool | Exhausted resource or a permit leak |
| Many threads parked in `CountDownLatch.await` | A `countDown()` that never happens (not in a `finally`?) |
| Pool threads all `RUNNABLE` in the same socket read | A slow downstream service, and no timeouts |
| All pool threads `WAITING` in `LinkedBlockingQueue.take` | The pool is idle. The problem is upstream: nobody is submitting. |
| One thread `RUNNABLE` in your code, with `cpu=` growing fast | A busy loop (see the next section) |

Take **two or three dumps a few seconds apart**. A single dump is a photo. You can't tell a thread that has been stuck for an hour from one that passed through that line a microsecond ago. Threads that haven't moved between dumps are the stuck ones.

## High CPU: which thread is it?

`BusyPoller.java` has a consumer that checks a queue in a tight loop instead of blocking on it. Orders arrive every two seconds, and the poller spins the whole time in between:

```java
final ConcurrentLinkedQueue<String> orders = new ConcurrentLinkedQueue<>();

void main() throws InterruptedException {
    Thread poller = Thread.ofPlatform().name("order-poller").start(this::pollForever);
    Thread.ofPlatform().name("order-producer").start(this::produceSlowly);
    poller.join();
}

void pollForever() {
    while (true) {
        String order = orders.poll();
        if (order != null) {
            IO.println("processing " + order);
        }
    }
}

void produceSlowly() {
    for (int i = 1; ; i++) {
        orders.offer("order-" + i);
        try {
            Thread.sleep(2_000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return;
        }
    }
}
```

**Step 1: `top -H` shows threads, not processes.** Plain `top` tells you the JVM is busy. `-H` tells you which thread:

```bash
top -H -p <pid>
```

```
    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
 918600 champez   25   5   13.5g 165852  36252 R  27.3   0.4   0:01.01 order-p+
 918503 champez   25   5   13.5g 165852  36252 S   0.0   0.4   0:00.00 java
 918505 champez   25   5   13.5g 165852  36252 S   0.0   0.4   0:03.25 java
```

The `PID` column here is the OS **thread** ID. Linux also shows the first 15 characters of the Java thread name (`order-p+`), which is another reason to name threads. (This run shared the machine with other busy processes. On a quiet machine a spinning thread uses a full core, 100%.)

**Step 2: match it to the dump.** Thread ID `918600` is the `nid` in the dump:

```
"order-poller" #38 [918600] prio=5 os_prio=0 cpu=1309.45ms elapsed=3.19s tid=0x0000789f3d186fc0 nid=918600 runnable  [0x0000789ed3afc000]
   java.lang.Thread.State: RUNNABLE
	at BusyPoller.pollForever(BusyPoller.java:15)
	at BusyPoller$$Lambda/0x0000000013154218.run(Unknown Source)
	at java.lang.Thread.runWith(java.base@25/Thread.java:1487)
	at java.lang.Thread.run(java.base@25/Thread.java:1474)
```

**Step 3: confirm with `cpu=` across two dumps.** Without `top`, compare the `cpu=` field of two dumps taken a moment apart:

```bash
jcmd <pid> Thread.print | grep '"order-poller"'; sleep 1; jcmd <pid> Thread.print | grep '"order-poller"'
```

```
"order-poller" #39 [918998] prio=5 os_prio=0 cpu=3313.22ms elapsed=4.26s ...
"order-poller" #39 [918998] prio=5 os_prio=0 cpu=4415.92ms elapsed=5.94s ...
```

1.1 seconds of CPU in 1.7 seconds of wall time, while it had nothing to do. An idle consumer should use almost none. The fix is a `BlockingQueue` and `take()`, which parks the thread until an order arrives (Lesson 15).

`RUNNABLE` doesn't mean "using CPU". A thread blocked in a socket read is also `RUNNABLE` in a dump, because the JVM can't tell native I/O waits apart from running. That's why the `cpu=` delta, not the state, is the real test.

---

## Java Flight Recorder in depth

A thread dump is a photo. JFR is a video. It records **events** (a thread waited 40 ms to enter a monitor, a virtual thread was pinned, a method was on the CPU) with stack traces and timestamps, continuously, at about 1% overhead. It's built into the JVM and safe to leave running in production.

### Starting a recording

At startup, or on a JVM that's already running:

```bash
java -XX:StartFlightRecording=filename=rec.jfr,settings=profile MyApp.java

jcmd <pid> JFR.start name=live settings=profile
jcmd <pid> JFR.dump name=live filename=rec.jfr      # write what's recorded so far
jcmd <pid> JFR.stop name=live
```

`settings=profile` records more detail than the default settings, which suits a troubleshooting session. The appendix has the always-on production setup.

### Thresholds hide short waits

Lock and park events have a **threshold**: waits shorter than 20 ms (10 ms with `settings=profile`) are not recorded. A lock held for 2 ms at a time, 50,000 times a second, never shows up. The appendix shows how to lower the thresholds with `jfr configure`.

### Reading a recording

Three commands, from overview to detail:

```bash
jfr summary rec.jfr                                                  # which events, how many
jfr view contention-by-site rec.jfr                                  # pre-built report tables
jfr print --events jdk.JavaMonitorEnter --stack-depth 5 rec.jfr      # raw events
```

`jfr view` (JDK 21+) is the one to learn. It turns events into tables, and it's the fastest way to an answer. `jfr help view` lists them all. Four of them answer most concurrency questions:

| View | Answers |
|---|---|
| `contention-by-site` | Which `synchronized` blocks do threads wait for, and for how long? |
| `contention-by-thread` | Which threads wait the most? |
| `hot-methods` | Where is CPU time spent? |
| `pinned-threads` | Which code pinned virtual threads, and for how long? |

### Contention: `HotLock` in JFR

```bash
java -XX:StartFlightRecording=filename=hotlock.jfr,settings=profile HotLock.java
jfr view contention-by-site hotlock.jfr
jfr view contention-by-thread hotlock.jfr
```

```
                               Contention by Site

StackTrace                                                Count    Avg.    Max.
--------------------------------------------------------- ----- ------- -------
HotLock.lookup(int)                                         281  134 ms  343 ms
jdk.jfr.internal.PlatformRecorder.periodicTask()              1 12.6 ms 12.6 ms

                              Contention by Thread

Thread                                            Count     Avg     P90    Max.
------------------------------------------------- ----- ------- ------- -------
request-4                                            36  133 ms  192 ms  343 ms
request-3                                            35  133 ms  183 ms  343 ms
request-2                                            35  135 ms  184 ms  333 ms
request-6                                            35  138 ms  216 ms  329 ms
request-1                                            35  132 ms  199 ms  319 ms
request-5                                            35  137 ms  202 ms  317 ms
request-7                                            35  134 ms  229 ms  292 ms
request-8                                            35  133 ms  225 ms  256 ms
JFR Periodic Tasks                                    1 12.6 ms 12.6 ms 12.6 ms
```

The first table names the line. The second shows that every thread suffers equally, which means the lock itself is the problem, not one unlucky thread. A single event shows who held the lock at the time (`previousOwner`):

```bash
jfr print --events jdk.JavaMonitorEnter --stack-depth 3 hotlock.jfr
```

```
jdk.JavaMonitorEnter {
  startTime = 11:13:46.539 (2026-10-09)
  duration = 32.8 ms
  monitorClass = java.lang.Object (classLoader = bootstrap)
  previousOwner = "request-2" (javaThreadId = 39)
  address = 0x7B005C002F70
  eventThread = "request-4" (javaThreadId = 41)
  stackTrace = [
    HotLock.lookup(int) line: 17
    HotLock.lambda$main$0(int) line: 9
    java.util.concurrent.FutureTask.run() line: 328
  ]
}
```

`jdk.JavaMonitorEnter` covers `synchronized` only. Waits on `ReentrantLock`, `Semaphore`, latches and blocking queues are `jdk.ThreadPark` events. Check both before you decide there's no contention.

### CPU: `BusyPoller` in JFR

```bash
jfr view hot-methods busy.jfr
```

```
                                           Java Methods that Execute the Most

Method                                                                                                  Samples Percent
------------------------------------------------------------------------------------------------------- ------- -------
java.util.Objects.requireNonNull(Object)                                                                    381  55.14%
BusyPoller.pollForever()                                                                                     83  12.01%
java.util.HashMap.getNode(Object)                                                                             6   0.87%
```

The top method is `Objects.requireNonNull`, which looks like nonsense. `hot-methods` counts the **top frame** of each sample, and the top frame is often a small JDK method. Print a few samples with their stacks to see who called it:

```bash
jfr print --events jdk.ExecutionSample --stack-depth 4 busy.jfr
```

```
    java.util.Objects.requireNonNull(Object) line: 219
    java.lang.invoke.VarHandleReferences$FieldInstanceReadWrite.setRelease(VarHandle, Object, Object) line: 172
    java.util.concurrent.ConcurrentLinkedQueue.updateHead(ConcurrentLinkedQueue$Node, ConcurrentLinkedQueue$Node) line: 293
    java.util.concurrent.ConcurrentLinkedQueue.poll() line: 395
```

It's `ConcurrentLinkedQueue.poll()`, called in a loop by `pollForever`. Read up the stack until you reach your own code. That's the method to fix.

### Pinning: `jdk.VirtualThreadPinned`

Lesson 21 explained that since Java 24, `synchronized` no longer pins. Pinning still happens when a virtual thread blocks with a native frame on its stack, and one common way to get one is a **class initializer**. The JVM itself calls `static` initializers, which puts a VM frame on the stack, so a virtual thread that blocks inside one, or waits for another thread to finish one, holds its carrier.

`PinnedInit.java` loads configuration "from a remote server" in a `static` initializer, and four virtual threads touch it at once:

```java
void main() throws InterruptedException {
    try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
        for (int i = 0; i < 4; i++) {
            executor.submit(() -> Config.TIMEOUT_MILLIS);
        }
    }
    IO.println("config loaded");
}

class Config {
    static final long TIMEOUT_MILLIS = loadFromRemote();

    static long loadFromRemote() {
        try {
            Thread.sleep(100);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        return 5_000;
    }
}
```

```bash
java -XX:StartFlightRecording=filename=pin.jfr PinnedInit.java
jfr view pinned-threads pin.jfr
```

```
config loaded

                              Pinned Virtual Threads

Method                             Pinned Count Longest Pinning Total Time Pinned
---------------------------------- ------------ --------------- -----------------
PinnedInit.lambda$main$0()                    3          102 ms            303 ms
PinnedInit$Config.loadFromRemote()            1          100 ms            100 ms
```

The raw events tell you **why** each thread was pinned:

```bash
jfr print --events jdk.VirtualThreadPinned --stack-depth 8 pin.jfr
```

```
jdk.VirtualThreadPinned {
  startTime = 11:17:24.191 (2026-10-09)
  duration = 100 ms
  blockingOperation = "LockSupport.park"
  pinnedReason = "VM call to PinnedInit$Config.<clinit> on stack"
  carrierThread = "ForkJoinPool-1-worker-2" (javaThreadId = 42)
  eventThread = "" (javaThreadId = 39, virtual)
  stackTrace = [
    ...
    java.lang.Thread.sleep(long) line: 540
    PinnedInit$Config.loadFromRemote() line: 15
    PinnedInit$Config.<clinit>() line: 11
    PinnedInit.lambda$main$0() line: 4
  ]
}

jdk.VirtualThreadPinned {
  startTime = 11:17:24.191 (2026-10-09)
  duration = 101 ms
  blockingOperation = "Object.wait"
  pinnedReason = "Waited for initialization of PinnedInit$Config by another thread"
  ...
}
```

One thread ran the initializer and slept inside it (`<clinit> on stack`). The other three waited for that initialization to finish. All four held a carrier for about 100 ms. With four carriers, that's a stalled scheduler. The fix is to keep blocking I/O out of `static` initializers: load the configuration explicitly at startup, or lazily in a normal method.

When you'd rather click than type, JDK Mission Control opens the same `.jfr` files in a GUI. See the [JMC guide](../appendix-jdk-mission-control.md).

---

## Memory that grows: an executor backlog

A common concurrency memory leak isn't a leak at all. It's a queue that grows faster than the workers drain it. `Executors.newFixedThreadPool` uses an **unbounded** `LinkedBlockingQueue` (Lesson 10). `Backlog.java` submits work faster than two threads can do it:

```java
void main() throws InterruptedException {
    ExecutorService emailSender = Executors.newFixedThreadPool(2);
    for (int i = 1; ; i++) {
        int emailId = i;
        emailSender.submit(() -> sendEmail(emailId));
        if (i % 1_000 == 0) {
            Thread.sleep(10);
        }
    }
}

void sendEmail(int emailId) {
    try {
        Thread.sleep(50);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
}
```

The quickest leak check needs no heap dump. A class histogram counts live objects by class. Take two, a few seconds apart, and see what grows:

```bash
jcmd <pid> GC.class_histogram | head -10
```

```
 num     #instances         #bytes  class name (module)
-------------------------------------------------------
   1:        271880        8700160  java.util.concurrent.FutureTask (java.base@25)
   2:        271880        6525120  Backlog$$Lambda/0x000000003e12c210
   3:        271880        6525120  java.util.concurrent.Executors$RunnableAdapter (java.base@25)
   4:        271879        6525096  java.util.concurrent.LinkedBlockingQueue$Node (java.base@25)
```

Five seconds later:

```
   1:        775657       24821024  java.util.concurrent.FutureTask (java.base@25)
   2:        775657       18615768  Backlog$$Lambda/0x000000003e12c210
   3:        775657       18615768  java.util.concurrent.Executors$RunnableAdapter (java.base@25)
   4:        775656       18615744  java.util.concurrent.LinkedBlockingQueue$Node (java.base@25)
```

Hundreds of thousands of `FutureTask`s, each in a `LinkedBlockingQueue$Node`, and the count is climbing. That's a backlog of submitted tasks nobody has run yet. It ends in an `OutOfMemoryError`. The fix is a bounded queue with a rejection policy (Lesson 10), so the producer slows down instead of the heap filling up.

The same check finds `ThreadLocal` leaks. If the histogram shows growing counts of whatever you store in a `ThreadLocal`, in a pool whose threads never die, look for a missing `remove()` (Lesson 16).

When the histogram isn't enough, take a heap dump with `jcmd <pid> GC.heap_dump /tmp/app.hprof` and open it in a heap analyser. The appendix covers how.

---

## JConsole: a quick visual check

JConsole ships with the JDK. Run `jconsole`, pick your process from the "Local Process" list, and you're connected. No flags are needed for a JVM on your own machine.

The **Overview** tab shows four live charts: heap, threads, classes and CPU. For concurrency, watch the thread chart. A thread count that only ever goes up means threads are created and never end, for example a new pool per request.

The **Threads** tab lists every live thread. Click one to see its state and current stack. For a `BLOCKED` thread, it also shows the lock and the thread that owns it, which is the address matching you did by hand in a dump. At the bottom, the **Detect Deadlock** button finds deadlocks. Run `LockDeadlock`, press it, and JConsole opens a "Deadlock" tab listing `transfer` and `report`, with the lock each one waits for and its owner. It finds `ReentrantLock` deadlocks as well as `synchronized` ones.

JConsole only shows what happens while it's connected, and it keeps no history. For anything you need to come back to, save a thread dump or a `.jfr` file. The appendix covers JConsole's MBeans tab, connecting to remote JVMs, and the more capable GUIs, VisualVM and Mission Control.

---

## Using the IDE debugger without hiding the bug

The debugger isn't useless for concurrent code. You just have to stop it from serializing your threads.

- **Suspend only the thread that hits the breakpoint.** By default, IntelliJ suspends *all* threads when one hits a breakpoint. In the breakpoint's settings, set **Suspend: Thread**. The other threads keep running, so you can inspect one thread while the race still happens around it. In the Debug tool window you can switch between suspended threads in the **Frames** drop-down.
- **Use non-suspending breakpoints as logging.** Uncheck **Suspend** and check **Evaluate and log** with an expression such as `Thread.currentThread().getName() + " balance=" + balance`. You get trace output without editing the code. It still slows the line down a little, so a very tight race may still hide.
- **Use a condition** such as `Thread.currentThread().getName().equals("report")` to stop only in the thread you care about.
- **Take a thread dump from the debugger.** The Debug toolbar has a **Get Thread Dump** action. It works while the app is running, not just when it's paused, so you can use it on a hang while debugging.

The appendix covers the IDE's profiler and debugging a remote JVM.

---

## Testing concurrent code

### Test the logic without threads first

Most of a concurrent class is ordinary logic: what happens on deposit, what happens when a buffer is full. Test that single-threaded, like any other code. Then add a small number of focused **concurrency tests** for the thread-safety claims.

### A stress test with a starting gun

A race only shows up when threads really overlap. If you start threads one at a time, the first may finish before the last one starts. A `CountDownLatch(1)` releases them all at once (Lesson 14), and repeating the round many times gives the bad interleaving many chances to happen.

`StressTest.java`:

```java
interface Counter {
    void increment();
    int value();
}

class UnsafeCounter implements Counter {
    private int value;
    public void increment() { value++; }
    public int value() { return value; }
}

class AtomicCounter implements Counter {
    private final AtomicInteger value = new AtomicInteger();
    public void increment() { value.incrementAndGet(); }
    public int value() { return value.get(); }
}

void main() throws InterruptedException {
    IO.println("UnsafeCounter failed " + stress(UnsafeCounter::new) + " of 200 rounds");
    IO.println("AtomicCounter failed " + stress(AtomicCounter::new) + " of 200 rounds");
}

int stress(Supplier<Counter> newCounter) throws InterruptedException {
    int threads = 8;
    int incrementsPerThread = 1_000;
    int failures = 0;

    try (ExecutorService pool = Executors.newFixedThreadPool(threads)) {
        for (int round = 0; round < 200; round++) {
            Counter counter = newCounter.get();
            var startingGun = new CountDownLatch(1);
            var finished = new CountDownLatch(threads);

            for (int t = 0; t < threads; t++) {
                pool.submit(() -> {
                    try {
                        startingGun.await();
                        for (int i = 0; i < incrementsPerThread; i++) {
                            counter.increment();
                        }
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    } finally {
                        finished.countDown();
                    }
                });
            }

            startingGun.countDown();
            if (!finished.await(5, TimeUnit.SECONDS)) {
                throw new IllegalStateException("round " + round + " timed out, possible deadlock");
            }
            if (counter.value() != threads * incrementsPerThread) {
                failures++;
            }
        }
    }
    return failures;
}
```

One run:

```
UnsafeCounter failed 40 of 200 rounds
AtomicCounter failed 0 of 200 rounds
```

Only 1 round in 5 caught the unsafe counter. A single run would have passed 80% of the time. The techniques that make this work:

- **A starting gun** so threads truly overlap.
- **Many rounds**, because each round is another chance to hit the bad interleaving.
- **More threads than cores**, which forces context switches in the middle of operations.
- **`await` with a timeout**, so that a deadlock fails the test instead of hanging your build.
- **Assertions after `join`/`await`**, since the latch's happens-before makes all results visible (Lesson 07).

In a JUnit test, the same shape goes inside a `@Test` method with an `assertThat(failures).isZero()`. Awaitility (`await().atMost(...).until(...)`) is useful for "eventually true" checks, and is much better than `Thread.sleep` in tests.

When a stress test times out, don't just rerun it. Before the test throws, take a thread dump of the test JVM (`jcmd`, or `ThreadMXBean.dumpAllThreads` from inside the test). A hang that you can't reproduce is a hang you can only diagnose from the dump you took at the time.

A passing stress test is **evidence, not proof**. The absence of failures in 200 rounds on your laptop says nothing certain about production hardware.

### jcstress

For code where you need real confidence, such as lock-free algorithms, custom synchronizers or anything relying on `volatile` or `final` semantics, the OpenJDK project has **jcstress** (the Java Concurrency Stress tests harness). You describe a few actors that run at the same time and the outcomes you consider acceptable, and it runs them billions of times with a lot of variation in timing. The JDK developers use it to test the JVM itself. It's overkill for application code, but it's the right tool if you ever write your own `AtomicReference`-based data structure.

### Stay deterministic where you can

- **Inject the executor.** Code that accepts an `Executor` can be given a direct executor (`Runnable::run`) in unit tests, so the logic runs step by step on the test thread.
- **Inject the clock** (`java.time.Clock`) instead of calling `System.currentTimeMillis()`, so timeouts and schedules can be tested without sleeping.
- **Never `Thread.sleep` to wait for a result in a test.** Use `join`, latches, `Future.get(timeout)` or Awaitility.

---

## Try it yourself

1. Run `HangingService`, take a `Thread.print` dump, a plain `Thread.dump_to_file` dump and a JSON dump, and compare what each one shows. Then use the `jq` query to group the virtual threads by `parkBlocker`.
2. Run `LockDeadlock` and take one dump with `Thread.print` and one with `Thread.print -l`. Using only the addresses in the `-l` dump, write down which lock each thread holds and which one it waits for. Which of those facts is missing from the dump without `-l`?
3. Run `HotLock` and find the lock holder in a thread dump by searching for the address. Then move `validateAgainstDatabase` outside the `synchronized` block, record it with JFR again and compare `contention-by-site` and the total time.
4. Run `BusyPoller`, find the spinning thread with `top -H -p <pid>`, and match it to the dump. Rewrite it with a `LinkedBlockingQueue` and `take()`, and compare the `cpu=` values again.
5. Run `PinnedInit` with JFR and read `pinned-threads`. Then move the slow loading out of the `static` initializer and record again. Does the pinning disappear?
6. Run `Backlog`, take two class histograms ten seconds apart, then fix it with a bounded `ThreadPoolExecutor` and `CallerRunsPolicy` (Lesson 10). What do the histograms show now?
7. Run `LockDeadlock`, open JConsole, connect to it and press **Detect Deadlock** on the Threads tab. Compare what it shows with the `Found one Java-level deadlock` section of a dump.
8. Record `Deadlock.java` from Lesson 09 with JFR. Why are there almost no `jdk.JavaMonitorEnter` events, even though both threads wait forever? (Hint: when is the event written?)
9. Change `StressTest` to 2 threads and 10 increments per thread. How often does the unsafe counter fail now? What does this tell you about small tests?
10. Write a stress test for Lesson 05's `CheckThenAct` ticket office and its fixed version from Lesson 06.

---

## Common mistakes

- **Debugging races with `println` or breakpoints that suspend all threads.** Both change the timing and hide the bug. Use dumps, JFR, and "Suspend: Thread" breakpoints.
- **Taking one thread dump.** One dump can't tell stuck from passing through. Take two or three.
- **Using `Thread.print` on a virtual-thread application.** Use `Thread.dump_to_file`, ideally as JSON.
- **Leaving out `-l` when `ReentrantLock`s are involved.** Without it, you see the waiters but not the owner.
- **Running plain `top` instead of `top -H`.** It tells you the JVM is busy, not which thread.
- **Trusting the thread state for CPU usage.** `RUNNABLE` includes threads blocked in native I/O. Compare `cpu=` across dumps.
- **Blaming the top frame of a profile.** `Objects.requireNonNull` isn't your bug. Read up the stack to your own code.
- **Looking only at `JavaMonitorEnter`.** `ReentrantLock`, semaphores and queues show up as `ThreadPark`.
- **Concluding "no contention" from a recording with the default 20 ms threshold.** Many short waits never cross it. Lower the threshold (see the appendix).
- **Stress tests without a starting gun.** The threads barely overlap.
- **Tests that `sleep` and hope.** They're slow and flaky. Use latches and timeouts.
- **Treating a green stress test as proof.** It's a probability, not a guarantee.
- **Waiting with no timeout in tests.** A deadlock hangs the build forever.

---

## Check your understanding

**1. Your Spring Boot service uses virtual threads and hangs. `jcmd <pid> Thread.print` shows nothing interesting. What next?**

<details>
<summary>Reveal answer</summary>

`Thread.print` shows platform threads only. Take a dump with `jcmd <pid> Thread.dump_to_file -format=json dump.json`, which includes virtual threads grouped by their thread container, with their states, park blockers and stacks. Then query it with `jq`, grouping the virtual threads by `parkBlocker`.

</details>

**2. A thread dump shows 200 threads `WAITING` in `HikariPool.getConnection`. What's your hypothesis?**

<details>
<summary>Reveal answer</summary>

The database connection pool is exhausted. Either connections are leaking (not closed or returned), queries are slow, or too many concurrent requests are hitting a small pool, which is common after switching to virtual threads. Check which threads hold connections and what they're doing.

</details>

**3. Seven threads in a dump show `- waiting to lock <0x00000005b5018070>`. How do you find the thread that's holding them up?**

<details>
<summary>Reveal answer</summary>

Search the dump for `- locked <0x00000005b5018070>`. The thread whose stack has that line holds the monitor, and the frames above that line show what it's doing while holding it. For a `ReentrantLock`, take the dump with `-l` and look for the address under `Locked ownable synchronizers`.

</details>

**4. A JVM uses 100% of one core while idle. How do you find the code responsible?**

<details>
<summary>Reveal answer</summary>

Run `top -H -p <pid>` to find the busy thread's ID, then find that ID as `nid=` in a thread dump to see its name and stack. Alternatively, compare the `cpu=` field of each thread across two dumps taken a second apart. Then confirm with JFR `hot-methods`, reading up the stack from the top frame until you reach your own code.

</details>

**5. JFR `contention-by-site` shows nothing, but the service is slow and its threads are mostly parked. What might you have missed?**

<details>
<summary>Reveal answer</summary>

`contention-by-site` covers `synchronized` (`jdk.JavaMonitorEnter`) only. Waits on `ReentrantLock`, `Semaphore`, latches and queues are `jdk.ThreadPark` events. Also, every wait shorter than the threshold (20 ms in `default`, 10 ms in `profile`) is not recorded, so many short waits are invisible. Look at `ThreadPark` events and lower the thresholds.

</details>

**6. Which JFR event tells you a virtual thread was pinned, and how do you find out why?**

<details>
<summary>Reveal answer</summary>

`jdk.VirtualThreadPinned`. It's recorded when a virtual thread blocks while pinned to its carrier for longer than the threshold (20 ms by default). `jfr view pinned-threads` summarises them, and `jfr print --events jdk.VirtualThreadPinned` shows the `pinnedReason` field, for example a native frame or a class initializer on the stack.

</details>

**7. Two class histograms ten seconds apart show `FutureTask` and `LinkedBlockingQueue$Node` growing by hundreds of thousands. What's wrong?**

<details>
<summary>Reveal answer</summary>

Tasks are submitted to an executor with an unbounded queue faster than its threads can run them, so the backlog grows until the heap runs out. Use a bounded queue with a rejection policy such as `CallerRunsPolicy`, so that the producer slows down.

</details>

**8. Why start threads with a `CountDownLatch(1)` in a stress test?**

<details>
<summary>Reveal answer</summary>

It releases all threads at the same instant, which maximises how much they overlap. Started one by one, early threads may finish before later ones begin, and the race never gets a chance to happen.

</details>

**9. Your stress test passed 1,000 rounds. Is the class thread-safe?**

<details>
<summary>Reveal answer</summary>

Not necessarily. It's evidence, not proof, because different hardware, JIT decisions or load can produce interleavings your test never hit. Thread-safety has to be argued from the code, by knowing what protects each piece of shared state, and supported by testing.

</details>

---

## Recap

- Pick the tool from the symptom: a hang needs a dump, high CPU needs `top -H` and `hot-methods`, slowness with low CPU needs contention data, and growing memory needs class histograms.
- `jcmd` is the one tool to learn: `Thread.print -l`, `Thread.dump_to_file`, `JFR.*`, `GC.class_histogram`.
- Read dumps by matching addresses: `waiting to lock` points at a `- locked` holder. Take several dumps and compare them.
- Virtual threads need `Thread.dump_to_file`. At scale, use JSON and `jq`.
- JFR records what dumps can't: how long threads waited, who held the lock, where the CPU went and why a thread was pinned. `jfr view` answers most questions in one command.
- Thresholds hide short waits, and the top frame of a profile is rarely the culprit.
- JConsole gives you live charts and deadlock detection, but no history.
- Debuggers and `println` change timing. If you must debug, suspend one thread, not all.
- Tests: check the logic on one thread first, then stress with a starting gun, many rounds and timeouts. jcstress is for lock-free and memory-model-sensitive code.
- Everything else, from VisualVM to containers without `jcmd`, is in the [diagnostics toolbox appendix](../appendix-diagnostics-toolbox.md).

**Next: [Lesson 25, Capstone](25-capstone.md)**
