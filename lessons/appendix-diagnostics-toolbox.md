# Appendix: The Diagnostics Toolbox

[Lesson 24](part-5-modern-java/24-debugging-and-testing.md) teaches the five tools that solve most concurrency problems: `jcmd` thread dumps, `top -H`, JFR, class histograms and JConsole. This appendix is the reference for everything else: the GUI tools, the rest of the JDK's command-line tools, Spring Boot Actuator, profilers, and what to do when the JVM runs in a container.

Read Lesson 24 first. The examples here reuse its sample programs (`HotLock`, `LockDeadlock`, `BusyPoller`, `HangingService`, `Backlog`), and every output block comes from a real run on JDK 25.

---

## Every tool at a glance

| Tool | Ships with | What it gives you | Cost to the running app |
|---|---|---|---|
| `jcmd` | JDK | Thread dumps, JFR control, heap info, class histograms, heap dumps, VM flags. The one tool to learn. | Low (heap dump: high) |
| `jps -l` | JDK | Lists running JVMs and their main class | None |
| `jstack` | JDK | Older thread-dump tool, same output as `jcmd Thread.print` | Low |
| `kill -3 <pid>` | The OS | Thread dump printed to the app's **own stdout** | Low |
| JFR + `jfr` CLI | JDK and JRE | Recorded events: lock waits, parks, pinning, CPU samples, allocations, GC | About 1% |
| `ThreadMXBean` | JDK API | Deadlock detection and thread info from *inside* the app | Low |
| `jstat` | JDK | GC and heap occupancy over time, one line per interval | None |
| `jinfo` | JDK | The flags and system properties a running JVM was started with | None |
| `jmap` | JDK | Older heap tool: histograms and heap dumps (`jcmd GC.*` does the same) | Medium to high |
| `jhsdb` | JDK | Post-mortem debugger: stacks from a hung JVM that won't answer `jcmd`, or from a core file | **High**. It pauses the JVM. |
| JConsole | JDK | GUI over JMX: live thread, memory and CPU charts, "Detect Deadlock", every MBean | Low |
| VisualVM | Separate download | GUI: thread timeline coloured by state, sampler, heap dump browser | Low to medium |
| JDK Mission Control (JMC) | Separate download | GUI for `.jfr` files with automated analysis, plus a live JMX console | None (offline) |
| Eclipse MAT | Separate download | Heap dump analysis, "Leak Suspects" report | None (offline) |
| Spring Boot Actuator | Spring Boot | `/actuator/threaddump`, `/actuator/heapdump`, thread and executor metrics over HTTP | Low |
| IDE debugger | Your IDE | Step through code, inspect variables | **High**. It changes timing. |
| IDE profiler / async-profiler | IntelliJ / separate download | Flame graphs for CPU, wall clock, locks, allocations | Low |

---

## Thread dumps: more ways and more queries

### `jstack` and `kill -3`

```bash
jstack -l <pid>       # older tool, same output as jcmd <pid> Thread.print -l
kill -3 <pid>         # dump goes to the APP's stdout/log, not your terminal
```

`kill -3` (or `Ctrl+\` in the app's terminal) sends `SIGQUIT`. The JVM catches it, prints a dump and keeps running. It does not kill the process. It is the fallback when no JDK tools are installed, which is common in containers (see "In a container" below). Both show platform threads only.

### More `jq` queries on a JSON dump

Lesson 24 grouped virtual threads by `parkBlocker`. Another useful query counts threads per container, using the JSON dump of `HangingService`:

```bash
jq -r '.threadDump.threadContainers[] | "\(.threadCount)\t\(.container)"' dump.json
```

```
8	<root>
0	ForkJoinPool.commonPool/jdk.internal.vm.SharedThreadContainer@1b9d111b
5	ForkJoinPool-1/jdk.internal.vm.SharedThreadContainer@3cfa5973
0	java.util.concurrent.ThreadPoolExecutor@5e3aaee6
3	java.util.concurrent.ThreadPerTaskExecutor@26475a65
```

And the `parkBlocker` grouping from Lesson 24, for reference:

```bash
jq -r '[.threadDump.threadContainers[].threads[] | select(.virtual) | .parkBlocker.object // "none"]
       | group_by(.) | map("\(length)\t\(.[0])")[]' dump.json
```

```
3	java.util.concurrent.Semaphore$NonfairSync@42ce9fb7
```

### The virtual-thread scheduler

`ForkJoinPool-1` in the first query is the virtual-thread scheduler, and its five threads are the carriers. To see the scheduler itself:

```bash
jcmd <pid> Thread.vthread_scheduler
```

```
java.util.concurrent.ForkJoinPool@48b3d9d8[Running, parallelism = 12, size = 0, active = 0, running = 0, steals = 0, tasks = 0, submissions = 0]
```

`running = 0` while three virtual threads exist confirms what Lesson 21 promised: blocked virtual threads unmount and use no carrier. If you saw `running = 12` (all carriers busy) and a large `submissions` count, the scheduler would be saturated, by CPU-heavy work or by pinning.

### Detecting deadlocks from inside the app

A deadlock in production usually goes unnoticed until the queue backs up. `ThreadMXBean` can check for one from inside the JVM, so a health check or a watchdog thread can report it. `DeadlockWatchdog.java` creates the same deadlock as `LockDeadlock` and detects it:

```java
import java.lang.management.*;

ReentrantLock accounts = new ReentrantLock();
ReentrantLock audit = new ReentrantLock();

void main() throws InterruptedException {
    Thread.ofPlatform().daemon().name("transfer").start(() -> lockBoth(accounts, audit));
    Thread.ofPlatform().daemon().name("report").start(() -> lockBoth(audit, accounts));

    ThreadMXBean threads = ManagementFactory.getThreadMXBean();
    while (true) {
        Thread.sleep(500);
        long[] deadlockedIds = threads.findDeadlockedThreads();
        if (deadlockedIds == null) {
            continue;
        }
        for (ThreadInfo info : threads.getThreadInfo(deadlockedIds, true, true)) {
            IO.println(info.getThreadName() + " waits for " + info.getLockName() + " held by " + info.getLockOwnerName());
        }
        return;
    }
}

void lockBoth(ReentrantLock first, ReentrantLock second) {
    first.lock();
    try {
        sleepQuietly(100);
        second.lock();
        second.unlock();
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

```
transfer waits for java.util.concurrent.locks.ReentrantLock$NonfairSync@1c93084c held by report
report waits for java.util.concurrent.locks.ReentrantLock$NonfairSync@7880cdf3 held by transfer
```

`java.lang.management` lives in the `java.management` module, not `java.base`, so even a compact source file needs the import. `findDeadlockedThreads()` covers both monitors and ownable synchronizers. (The older `findMonitorDeadlockedThreads()` sees only `synchronized`.) Spring Boot Actuator's `/actuator/threaddump` endpoint uses this same API.

---

## JFR: production setup, thresholds and more views

### Starting a recording

At startup:

```bash
java -XX:StartFlightRecording=filename=rec.jfr,settings=profile MyApp.java
java -XX:StartFlightRecording=duration=60s,filename=rec.jfr MyApp.java
java -XX:StartFlightRecording=maxage=1h,maxsize=500m,dumponexit=true,filename=/var/log/app/rec.jfr -jar app.jar
```

The first records until the JVM exits. The second stops after 60 seconds. The third is the production setup: it keeps a rolling last hour on disk and writes the file when the JVM exits, so you always have the hour before an incident.

On a JVM that's already running, without a restart:

```bash
jcmd <pid> JFR.start name=live settings=profile     # start
jcmd <pid> JFR.check                                # list recordings
jcmd <pid> JFR.view contention-by-site              # query it LIVE, no file needed
jcmd <pid> JFR.dump name=live filename=/tmp/live.jfr  # write what's recorded so far
jcmd <pid> JFR.stop name=live                       # stop
```

```
Started recording 1. No limit specified, using maxsize=250MB as default.

Use jcmd 917090 JFR.dump name=live filename=FILEPATH to copy recording data to file.
...
Recording 1: name=live maxsize=250.0MB (running)
...
Dumped recording "live", 386.0 kB written to:

/tmp/live.jfr
```

### Settings and thresholds

JFR ships two settings files. `default` is tuned for always-on production use. `profile` records more detail for a troubleshooting session. The concurrency events have a **threshold**: waits shorter than it are not recorded.

| Event | `default` | `profile` |
|---|---|---|
| `jdk.JavaMonitorEnter` (waited to enter `synchronized`) | 20 ms | 10 ms |
| `jdk.JavaMonitorWait` (`Object.wait()`) | 20 ms | 10 ms |
| `jdk.ThreadPark` (`j.u.c` locks, latches, queues, `LockSupport.park`) | 20 ms | 10 ms |
| `jdk.VirtualThreadPinned` | 20 ms | 20 ms |
| `jdk.ExecutionSample` (CPU sampling) | every 20 ms | every 10 ms |
| `jdk.CPUTimeSample` (JDK 25, experimental) | off | off |

A lock held for 2 ms at a time, 50,000 times a second, never crosses 10 ms and never shows up. To see everything, make your own settings file with `jfr configure`:

```bash
jfr configure --input profile jdk.JavaMonitorEnter#threshold=0ms jdk.ThreadPark#threshold=0ms --output locks.jfc
java -XX:StartFlightRecording=filename=rec.jfr,settings=locks.jfc MyApp.java
```

Zero thresholds record a lot of events, so use them for a short session, not in always-on production recording. You can also override a single setting on the command line, as shown for CPU-time sampling in the next section.

### Every concurrency view

`jfr print --json --events jdk.ThreadPark rec.jfr` prints raw events as JSON, for `jq`. For tables, these are the `jfr view` reports worth knowing:

| View | Answers |
|---|---|
| `contention-by-site` | Which `synchronized` blocks do threads wait for, and for how long? |
| `contention-by-thread` | Which threads wait the most? |
| `contention-by-class` / `contention-by-address` | Which lock objects are hot? |
| `hot-methods` | Where is CPU time spent (sampled)? |
| `cpu-time-hot-methods` | Same, using JDK 25's CPU-time sampler |
| `thread-cpu-load` | CPU per thread |
| `pinned-threads` | Which code pinned virtual threads, and for how long |
| `thread-count` / `thread-start` | Is the app creating threads it never ends? |
| `allocation-by-thread` | Which threads allocate the most? |
| `gc-pauses` | Rule out GC before blaming locks |

### CPU-time sampling (JDK 25)

`jdk.ExecutionSample` only samples threads that are running Java code. JDK 25 adds an experimental CPU-time sampler (JEP 509, Linux only) that uses the OS's CPU timers, so it is more accurate and also counts time spent in native code. It's off by default. Turn it on for one recording of `BusyPoller` from Lesson 24:

```bash
java -XX:StartFlightRecording=filename=cpu.jfr,jdk.CPUTimeSample#enabled=true BusyPoller.java
jfr view cpu-time-hot-methods cpu.jfr
```

```
                       Java Methods that Execute the Most from CPU Time Sampler (Experimental)

Method                                                                                                Samples Percent
----------------------------------------------------------------------------------------------------- ------- -------
java.util.Objects.requireNonNull(Object)                                                                  360  69.63%
BusyPoller.pollForever()                                                                                   68  13.15%
java.util.Arrays.copyOf(byte[], int)                                                                        4   0.77%
```

### The concurrency events, in one table

| Event | Recorded when |
|---|---|
| `jdk.JavaMonitorEnter` | A thread waited to enter a `synchronized` block. Has `previousOwner`. |
| `jdk.JavaMonitorWait` | A thread waited in `Object.wait()` |
| `jdk.ThreadPark` | A thread parked: `ReentrantLock`, `Semaphore`, `CountDownLatch`, `BlockingQueue`, `Future.get` |
| `jdk.VirtualThreadPinned` | A virtual thread blocked while pinned. Has `pinnedReason`. |
| `jdk.VirtualThreadSubmitFailed` | Starting or unparking a virtual thread failed |
| `jdk.ThreadStart` / `jdk.ThreadEnd` | Platform threads created and finished |
| `jdk.ExecutionSample` | Periodic stack sample of a thread running Java code |
| `jdk.CPUTimeSample` | JDK 25 CPU-time sample (experimental, Linux) |
| `jdk.ThreadCPULoad` | Periodic CPU load per thread |

### JDK Mission Control

JMC is the GUI for `.jfr` files, downloaded separately from [jdk.java.net/jmc](https://jdk.java.net/jmc/) or with your JDK distribution. Open a recording and start with **Automated Analysis**, which flags common problems such as heavy contention and long GC pauses. Then look at the **Threads** page (a timeline coloured by state: running, blocked, parked, sleeping), **Lock Instances** (the contended monitors) and **Method Profiling** (a flame graph). Everything in it comes from the same events that `jfr view` reads. The command line is faster for one question, and JMC is better for exploring when you don't know what you're looking for. The **[JMC guide](appendix-jdk-mission-control.md)** covers installing it and using it step by step.

---

## GUI tools: JConsole, VisualVM and Mission Control

The command-line tools give you snapshots. The GUI tools give you **live charts**, which answer a different kind of question: "does the thread count keep climbing?", "does the heap go back down after each GC?", "is this lock contended all the time or only in bursts?". All three talk to the JVM through **JMX** (Java Management Extensions), the same `ThreadMXBean` and friends used by `DeadlockWatchdog` above.

| Question | Best GUI |
|---|---|
| Is there a deadlock right now? What is thread X doing? | JConsole |
| Which threads spend their time blocked, and when? | VisualVM (Threads timeline) |
| Where does CPU go, without setting up JFR? | VisualVM (Sampler) |
| What happened in the last hour, with lock owners and pinning? | JMC (on a `.jfr` file) |
| Why is the heap full? | Eclipse MAT or VisualVM (on a heap dump) |

### Connecting: local and remote

**Local JVMs** (same machine, same user) show up in the connection dialog of all three tools automatically. Pick the process and you're in. No flags are needed.

**Remote JVMs** need a JMX port. You can open one at startup:

```bash
java -Dcom.sun.management.jmxremote.port=9010 \
     -Dcom.sun.management.jmxremote.authenticate=false \
     -Dcom.sun.management.jmxremote.ssl=false \
     -jar app.jar
```

Or, without a restart, on a JVM that's already running:

```bash
jcmd <pid> ManagementAgent.start jmxremote.port=9010 jmxremote.authenticate=false jmxremote.ssl=false
jcmd <pid> ManagementAgent.status
```

```
929027:
Command executed successfully
```

```bash
ss -ltn | grep 9010
```

```
LISTEN 0      50                      *:9010             *:*          
```

Then connect to `host:9010` from JConsole's "Remote Process" field (or "Add JMX Connection" in VisualVM and JMC).

An unauthenticated JMX port gives **anyone who can reach it** full control of the JVM: they can invoke any MBean, including ones that run diagnostic commands and load agents. Use the flags above only on your own machine or inside a private network. For a real server, turn on authentication and SSL (`jmxremote.password.file`, `jmxremote.ssl=true`), or better, keep the port bound to localhost and reach it through an SSH tunnel.

### JConsole

JConsole ships with every JDK. Run `jconsole`, pick the process, and you get six tabs:

| Tab | What to look at for concurrency |
|---|---|
| **Overview** | Four charts: heap, threads, classes, CPU. A thread count that only ever goes up means threads are created and never end (a pool per request, or a forgotten `newThread`). |
| **Memory** | Heap over time. The "Perform GC" button lets you check whether memory drops when you force a collection. |
| **Threads** | Live thread count and peak. Click a thread to see its current state, stack and, for `BLOCKED` threads, the lock and its owner. The **Detect Deadlock** button opens a tab for each deadlock it finds. |
| **Classes** | Loaded class count. Rarely relevant to concurrency. |
| **VM Summary** | JVM version, flags, uptime, GC in use, CPU count, all on one page. |
| **MBeans** | Every management bean in the JVM. This is the most powerful tab, and the least known. |

For `LockDeadlock`, **Detect Deadlock** opens a "Deadlock" tab listing `transfer` and `report`. Clicking each shows the same information as the `Found one Java-level deadlock` section of a dump: the lock it waits for and which thread owns it. It finds `ReentrantLock` deadlocks as well as `synchronized` ones, because it calls `ThreadMXBean.findDeadlockedThreads()`.

The **MBeans** tab lets you call operations on those beans with a button click. Three are worth knowing:

| MBean | Useful operations |
|---|---|
| `java.lang:type=Threading` | `findDeadlockedThreads`, `dumpAllThreads`, `getThreadCpuTime`, `getThreadAllocatedBytes` |
| `com.sun.management:type=HotSpotDiagnostic` | `dumpHeap`, `dumpThreads`, `getVMOption`, `setVMOption` |
| `com.sun.management:type=DiagnosticCommand` | **Every `jcmd` command** as an operation: `threadPrint`, `threadDumpToFile`, `threadVthreadScheduler`, `jfrStart`, `jfrDump`, `jfrView`, `gcClassHistogram`, `gcHeapInfo`, and more |

The `DiagnosticCommand` bean is the important one. Over a remote JMX connection, it gives you `jcmd` on a machine where you can't run `jcmd`: no shell, no JDK installed, just a JMX port. Any JMX client can call these operations. Calling `threadPrint` with the argument `-l` returns the same text as `jcmd <pid> Thread.print -l`, starting with `Full thread dump OpenJDK 64-Bit Server VM (25+36-LTS mixed mode, sharing):`.

What JConsole doesn't have: history. It only charts what happened while it was connected, and it has no profiler. That's what the next two tools are for.

### VisualVM

VisualVM is a free download from [visualvm.github.io](https://visualvm.github.io/). (It used to ship with the JDK as `jvisualvm`, until JDK 9.) Open it, double-click the process in the "Local" tree, and use these tabs:

- **Monitor:** CPU, heap, classes and threads charts, like JConsole's Overview, plus **Heap Dump** and **Perform GC** buttons.
- **Threads:** the reason to use VisualVM. Every thread is a horizontal bar over time, coloured by state: **Running** (green), **Sleeping**, **Wait**, **Park** and **Monitor** (red, meaning `BLOCKED` on `synchronized`). Run `HotLock` and the `request-*` bars are almost all **Monitor**, with a thin green or sleeping slice where each thread finally gets the lock. That one picture explains why eight threads were no faster than one. Run `BusyPoller` and `order-poller` is solid green while `order-producer` is almost entirely **Sleeping**. The **Thread Dump** button on this tab takes a full dump and opens it in a new tab.
- **Sampler:** a CPU or memory profile, made by taking thread dumps many times a second. Click **CPU**, let it run while the problem happens, then read the "Hot Spots" list or the call tree. For `BusyPoller` it points at `pollForever` within seconds. The **Memory** sampler shows live object counts per class, like a self-updating `GC.class_histogram`, which makes `Backlog`'s growing `FutureTask` count obvious.
- **Heap dumps:** open any `.hprof` file (File → Load) and browse classes, instances, and the references that keep an object alive.

VisualVM also opens `.jfr` files, and has plugins (Tools → Plugins). **Visual GC** is the most useful one: it draws `jstat`'s numbers as live charts of each heap area.

### JDK Mission Control as a live console

You met JMC earlier as the viewer for `.jfr` files. It also has a **JMX Console**: right-click a JVM in the JVM Browser and choose "Start JMX Console" for live charts of CPU, heap and threads, a **Threads** tab with per-thread CPU and allocation, and an **MBean Browser** like JConsole's. From the same menu, **Start Flight Recording** starts a JFR recording with a dialog instead of `jcmd`, and opens the result when it's done.

### Which one to use

For a quick look at a JVM on your machine, start JConsole (it's already installed) or VisualVM. For anything that happened in the past, or for production, use JFR files and open them in JMC. For heap problems, take a heap dump and open it in MAT or VisualVM. None of them replaces knowing how to read a thread dump. They mostly put a GUI on top of the same data.

---

### Heap dumps and Eclipse MAT

When a class histogram (Lesson 24) isn't enough, take a heap dump and open it in [Eclipse MAT](https://eclipse.dev/mat/) or VisualVM. MAT's "Leak Suspects" report points at the queue that holds everything:

```bash
jcmd <pid> GC.heap_info                    # quick heap usage numbers
jcmd <pid> GC.heap_dump /tmp/app.hprof     # full heap dump
```

```
Dumping heap to /tmp/app.hprof ...
Heap dump file created [174068173 bytes in 2.459 secs]
```

A heap dump pauses the JVM while it writes, and the file is roughly as large as the live heap. In production, prefer to have the JVM write one automatically when it runs out of memory: `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/log/app/`.

## More command-line tools

`jcmd` covers most of what you need, but a few more tools in the JDK's `bin` folder are worth knowing.

### `jstat`: GC over time

`jstat` shows `Backlog`'s problem from the garbage collector's side. It prints heap occupancy every few seconds, so you can watch a trend without touching the heap:

```bash
jstat -gcutil -t <pid> 3000      # every 3 s: % used per heap area, GC counts and times
```

```
Timestamp         S0     S1     E      O      M     CCS    YGC     YGCT     FGC    FGCT     CGC    CGCT       GCT   
            4.0      -  85.51  18.18   0.21  98.20  94.54      1     0.048     0     0.000     0     0.000     0.048
            7.1      -  85.51  45.45   0.21  98.20  94.54      1     0.048     0     0.000     0     0.000     0.048
           10.1      -  85.51  81.82   0.21  98.20  94.54      1     0.048     0     0.000     0     0.000     0.048
           13.1      - 100.00   0.00  14.08  98.54  94.54      2     0.784     0     0.000     0     0.000     0.784
           16.1      - 100.00  60.00  14.08  98.54  94.54      2     0.784     0     0.000     0     0.000     0.784
           19.1      - 100.00  33.33  22.30  98.54  94.54      3     1.127     0     0.000     0     0.000     1.127
```

`E` is Eden, where new objects are born, and `O` is the old generation, where objects that survive go. In a healthy app, young GCs (`YGC`) empty Eden and `O` stays flat. Here `O` climbs from 0.21% to 22% in 15 seconds, and each young GC takes longer (`YGCT` jumps from 0.048 s to 0.784 s), because the queued tasks are still reachable and must be copied rather than freed. A steadily rising `O` that never drops after GCs is the signature of a leak or a backlog.

It's the cheapest way to watch heap trends on a server with no GUI. Other useful options are `-gc` (sizes in KB instead of percentages) and `-gccause` (why the last GC happened). The interval argument (`3000` above, in milliseconds) makes it print a line until you stop it.

### `jinfo`: what is this JVM running with?

Before blaming your code, check the JVM's configuration. A pool sized from `availableProcessors()` behaves very differently in a container limited to 2 CPUs.

```bash
jinfo -flag MaxHeapSize <pid>
jinfo -flags <pid>
```

```
-XX:MaxHeapSize=10443816960
VM Flags:
-XX:CICompilerCount=4 -XX:ConcGCThreads=3 ... -XX:MaxHeapSize=10443816960 ... -XX:+UseCompressedOops -XX:+UseG1GC ...
```

`jcmd <pid> VM.flags`, `VM.system_properties` and `VM.info` give you the same and more.

### `jmap` and `jstack`: the older tools

Before `jcmd`, each job had its own tool. You'll still see them in older articles and runbooks, so it helps to know what replaced each one:

| Older command | `jcmd` equivalent |
|---|---|
| `jstack -l <pid>` | `jcmd <pid> Thread.print -l` |
| `jmap -histo:live <pid>` | `jcmd <pid> GC.class_histogram` |
| `jmap -dump:live,format=b,file=app.hprof <pid>` | `jcmd <pid> GC.heap_dump app.hprof` |
| `jmap -heap <pid>` (removed) | `jcmd <pid> GC.heap_info` |
| `jinfo -flags <pid>` | `jcmd <pid> VM.flags` |

The output is the same. `jmap -histo:live` on `Backlog` prints the same table as `GC.class_histogram`. The JDK documentation recommends `jcmd`, and none of these tools can see virtual threads.

### `jhsdb`: when the JVM won't answer

`jcmd`, `jstack` and JConsole all *ask* the JVM for information, and a thread inside the JVM answers. If the JVM is completely stuck (for example, in a safepoint that never ends), or has crashed and left a core file, nothing can answer. `jhsdb` (the HotSpot Serviceability Agent) doesn't ask. It attaches like a native debugger and reads the JVM's memory directly:

```bash
jhsdb jstack --pid <pid>                          # thread stacks from a hung JVM
jhsdb jstack --mixed --pid <pid>                  # include native (C/C++) frames too
jhsdb jstack --exe $JAVA_HOME/bin/java --core core.12345   # stacks from a crash's core file
jhsdb hsdb                                        # GUI debugger
```

It pauses the whole JVM while it reads, so it's a last resort. It also needs permission to `ptrace` the process, which most Linux distributions restrict. On this machine, as a normal user:

```
Attaching to process ID 929817, please wait...
ERROR: ptrace(PTRACE_ATTACH, ..) failed for 929817: Operation not permitted
Error attaching to process: Can't attach to the process: ptrace(PTRACE_ATTACH, ..) failed for 929817: Operation not permitted
```

That comes from the kernel setting `/proc/sys/kernel/yama/ptrace_scope` (here `1`: only a parent process may attach). Run `jhsdb` with `sudo`, and in Docker start the container with `--cap-add=SYS_PTRACE`.

---

## From a Spring Boot app: Actuator

If the app is a Spring Boot service, Actuator exposes much of the above over HTTP, which works where you have no shell access at all. The endpoints are off over the web by default. Expose them in `application.yml`, behind authentication, since a heap dump contains every secret in memory:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, metrics, threaddump, heapdump
```

| Endpoint | Gives you |
|---|---|
| `GET /actuator/threaddump` | A thread dump as JSON. Send `Accept: text/plain` to get the familiar `jstack` text format instead. |
| `GET /actuator/heapdump` | Downloads an `.hprof` heap dump. |
| `GET /actuator/metrics/jvm.threads.states` | Thread counts by state. Add `?tag=state:blocked` for just the blocked ones. |
| `GET /actuator/metrics/jvm.threads.live` | Live thread count. Alert if it only ever grows. |
| `GET /actuator/metrics/executor.queued` | Tasks waiting in a Spring-managed executor's queue: the `Backlog` problem, as a number you can alert on. |

Exported to a metrics backend such as Prometheus, `jvm.threads.states` and `executor.queued` warn you about a hot lock or a backlog *before* someone has to take a dump.

---

## IDE: profiler and remote debugging

- **Use the IDE's profiler instead of the debugger for performance questions.** IntelliJ IDEA's **Run with Profiler** action records with async-profiler or JFR and shows a flame graph, a call tree and a timeline of thread states, without you leaving the IDE. It is the same data as the tools above, so the same caveats apply.
- **Debug a remote or containerized JVM** by starting it with the JDWP agent and attaching your IDE to port 5005:

```bash
java -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005 -jar app.jar
```

Never leave JDWP open on a production machine. Anyone who can reach the port can run arbitrary code in your JVM.

---

## async-profiler

[async-profiler](https://github.com/async-profiler/async-profiler) is a widely used third-party profiler for Linux and macOS. It isn't part of the JDK, but it's worth knowing for two modes that JFR doesn't cover as directly:

```bash
asprof -d 30 -e cpu  -f cpu.html  <pid>     # CPU flame graph, including native and kernel frames
asprof -d 30 -e wall -f wall.html <pid>     # wall clock: running AND waiting threads
asprof -d 30 -e lock -f lock.html <pid>     # where threads wait for locks
```

Wall-clock mode is the useful one for concurrency. A CPU profile only shows threads that are running, so a service that is slow because it's waiting looks idle. A wall-clock profile shows where the time goes, including the time spent parked, blocked and in I/O.

---

## In a container

The production `Dockerfile` pattern uses a JRE image, and a JRE doesn't include `jcmd` or `jstack`. Listing `bin` in `eclipse-temurin:25-jre-alpine`:

```
java jfr jrunscript jwebserver keytool rmiregistry
```

You have three options, from simplest to most involved:

1. **`kill -3`.** It needs no JDK tools. The dump goes to the app's stdout, so read it with `docker logs`:

   ```bash
   docker exec <container> kill -3 1
   docker logs <container> | tail -200
   ```

   It shows platform threads only, the same as `Thread.print`.
2. **Start JFR with the app.** Put the flags in `JAVA_TOOL_OPTIONS` so you don't need to rebuild the image, and write to a mounted volume:

   ```bash
   JAVA_TOOL_OPTIONS="-XX:StartFlightRecording=maxage=1h,dumponexit=true,filename=/diagnostics/rec.jfr"
   ```

   Copy the file out with `docker cp` and analyse it locally with `jfr` or JMC.
3. **Use a JDK image while you investigate**, or the Spring Boot Actuator endpoints (`/actuator/threaddump` returns JSON).

---

## Try it yourself

1. Run `HotLock` with VisualVM's Threads tab open. What colour are the `request-*` bars, and how does the picture change after you move `validateAgainstDatabase` out of the lock?
2. Run `Backlog` and watch `jstat -gcutil -t <pid> 2000` for a minute. Which column tells you the heap isn't recovering? Start it again with `-Xmx256m` and watch how it ends.
3. Open a JMX port on a running `LockDeadlock` with `jcmd <pid> ManagementAgent.start ...` and connect JConsole to it as a "Remote Process" on `localhost:9010`. Find `findDeadlockedThreads` under `java.lang:type=Threading` in the MBeans tab and invoke it.
4. Run `DeadlockWatchdog`, then change it to use `findMonitorDeadlockedThreads()`. What does it print now, and why?
5. Record `BusyPoller` with `jdk.CPUTimeSample#enabled=true` and compare `cpu-time-hot-methods` with `hot-methods`.

---

## Common mistakes

- **Watching a GUI instead of keeping evidence.** JConsole and VisualVM only show what happened while they were connected. Save a dump or a `.jfr` file you can come back to.
- **Opening an unauthenticated JMX or JDWP port outside your own machine.** Either one gives whoever reaches it full control of the JVM.
- **Following an old runbook's `jmap -heap`.** It was removed in JDK 9. Use `jcmd <pid> GC.heap_info`.
- **Planning to run `jcmd` inside a JRE container.** It isn't there. Use `kill -3`, or start JFR with the app.

---

## Check your understanding

**1. You can reach a production JVM only through its JMX port. How do you get a thread dump?**

<details>
<summary>Reveal answer</summary>

Connect with JConsole or JMC and use the MBeans tab. The `com.sun.management:type=DiagnosticCommand` bean exposes every `jcmd` command as an operation, so invoking `threadPrint` gives you the dump without a shell. For virtual threads, `threadDumpToFile` writes the dump to a file on the server. `java.lang:type=Threading` also has `dumpAllThreads` and `findDeadlockedThreads`.

</details>

**2. `jstat -gcutil` shows the `O` column rising after every young GC and never falling. What does that tell you, and what do you do next?**

<details>
<summary>Reveal answer</summary>

Objects are surviving GC and filling the old generation, so something is keeping them reachable: a leak or a growing backlog. Take two `GC.class_histogram`s a few seconds apart to see which classes grow, then a heap dump if you need to see what holds them.

</details>

**3. A colleague's runbook says to run `jcmd` inside the production container, but the command isn't found. Why, and what do you do instead?**

<details>
<summary>Reveal answer</summary>

The image is built on a JRE, and a JRE doesn't include `jcmd` or `jstack`. Use `kill -3 1` and read the dump with `docker logs`, or start the app with JFR in `JAVA_TOOL_OPTIONS` so a recording is always available, or use Actuator's `/actuator/threaddump` if it's a Spring Boot app.

</details>

---

**Back to: [Lesson 24, Debugging and testing concurrent code](part-5-modern-java/24-debugging-and-testing.md)**
