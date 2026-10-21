# Appendix: JDK Mission Control (JMC)

JFR records what your JVM did. JMC is the tool you use to **read** those recordings: a desktop GUI that opens a `.jfr` file, runs an automated health check on it, and lets you click from a symptom ("threads are blocked") down to the exact line of code.

This guide covers installing JMC, getting a recording, the screens you need, and three walkthroughs using the samples from [Lesson 24](part-5-modern-java/24-debugging-and-testing.md).

---

## When to use JMC

| Situation | Use |
|---|---|
| You have one specific question ("which lock is hot?") | `jfr view` on the command line. It's faster. |
| You don't know what's wrong yet | **JMC**. Automated Analysis tells you where to look. |
| You need to see *when* something happened, and to which threads | **JMC**. The Threads timeline shows it. |
| Something happened in production an hour ago | **JMC** on the `.jfr` file from that server |
| The app is hung right now | A thread dump (`jcmd <pid> Thread.print -l`) first |

JMC adds no overhead to your app. It reads a file after the fact. The ~1% cost comes from JFR doing the recording.

---

## 1. Install

JMC isn't included in the JDK. Install it separately. It runs on JDK 17 or newer, so your JDK 25 is fine.

### Option A: SDKMAN (Linux, macOS, WSL)

```bash
sdk list jmc                 # see available builds
sdk install jmc 9.1.1.1-zulu
jmc                          # launch
```

### Option B: download it

Get the build for your OS from **[jdk.java.net/jmc](https://jdk.java.net/jmc/)** (latest: **JMC 9.1.2**).

| OS | File | Launch |
|---|---|---|
| Linux | `jmc-9.1.2_linux-x64.tar.gz` | `tar xzf jmc-*.tar.gz`, then run `./jmc` inside the extracted `JDK Mission Control` folder |
| macOS | `jmc-9.1.2_macos-aarch64.tar.gz` (Apple Silicon) or `-x64` | Extract it, move `JDK Mission Control.app` to `/Applications`, then open it |
| Windows | `jmc-9.1.2_windows-x64.zip` | Unzip it and run `jmc.exe` |

### If it doesn't start

JMC couldn't find a Java runtime it can use. Point it at one in the `jmc.ini` file next to the launcher. Add these two lines **at the top**, before `-vmargs`:

```
-vm
/path/to/jdk-25/bin
```

On macOS, if Gatekeeper says the app "is damaged", run `xattr -dr com.apple.quarantine "/Applications/JDK Mission Control.app"`.

---

## 2. The workflow, in one picture

```mermaid
flowchart LR
    A["Record<br/>JFR, profile settings"] --> B["Open the .jfr<br/>in JMC"]
    B --> C["Automated Analysis<br/>read the red and yellow rules"]
    C --> D["Drill down<br/>Threads, Lock Instances,<br/>Method Profiling"]
    D --> E["Stack Trace view<br/>find your line"]
```

Every investigation follows these steps. Don't skip step 3.

---

## 3. Get a recording

Three ways to get one. **Always use `settings=profile` when you're troubleshooting.** It records more detail than `default`.

**At startup:**

```bash
java -XX:StartFlightRecording=duration=60s,filename=rec.jfr,settings=profile HotLock.java
```

**On a running JVM, without restarting it:**

```bash
jcmd <pid> JFR.start name=debug settings=profile
# ...reproduce the problem...
jcmd <pid> JFR.dump name=debug filename=rec.jfr
jcmd <pid> JFR.stop name=debug
```

**From JMC itself (local JVMs only):**

1. In the **JVM Browser** on the left, expand your process.
2. Right-click **Flight Recorder** → **Start Flight Recording…**
3. Pick **Time fixed recording** and a duration, and set the template to **Profiling**.
4. Click **Finish**. When the time is up, JMC opens the recording for you.

Then open the file with **File → Open File…**, or drag the `.jfr` onto the JMC window.

> Record **while the problem happens**. If you start the recording after the slowdown is over, the file won't show it.

---

## 4. The screen

```
┌─────────────────┬─────────────────────────────────────────────┐
│ Outline         │                                             │
│  Automated      │          The selected page                  │
│   Analysis      │   (charts, tables, timelines)               │
│  Java App       │                                             │
│   Threads       │                                             │
│   Lock Inst.    ├─────────────────────────────────────────────┤
│   Method Prof.  │  Stack Trace view: the code behind          │
│  JVM Internals  │  whatever rows you select above             │
│  Event Browser  │                                             │
└─────────────────┴─────────────────────────────────────────────┘
```

Two rules make the UI easy:

- **Select something, then read the Stack Trace view.** Every table and chart works this way. Select rows, and the bottom panel shows the stacks that produced them, aggregated, with a count. Expand a stack until you reach your own package.
- **Drag across a chart's timeline to zoom.** All the tables on that page then show only that time window, which is how you look at just the slow minute.

If you close a view by accident, use **Window → Reset Perspective**.

---

## 5. The pages that matter for concurrency

| Page (in the Outline) | Question it answers | What to look at |
|---|---|---|
| **Automated Analysis Results** | Is anything obviously wrong? | Rules are scored and coloured: **red** means a likely problem, **yellow** is worth a look, **green** is fine. Click a rule for the explanation and a suggested fix. |
| **Java Application** | What's the big picture? | CPU and thread activity over time. Look for spikes, and drag across one to zoom into it. |
| **Threads** | What was each thread doing, and when? | One lane per thread, coloured by state. Long blocked or parked stretches on many threads at once point to contention. Right-click → **Edit Thread Activity Lanes** to show more event types. |
| **Lock Instances** | Which locks did threads wait for? | Sort by **Total Duration**. Select a row, and the Stack Trace view shows the `synchronized` line. |
| **Method Profiling** | Where did the CPU go? | The top methods by sample count. Select one and read **up** the stack trace until you reach your own code. |
| **Thread Dumps** | What did the stacks look like at a given moment? | Only appears if the recording contains thread dumps. `profile` settings take one periodically. |
| **Memory / Garbage Collections** | Is GC stealing time? | Long pauses and heap that keeps rising. |
| **Event Browser** | Anything else | Every event type in the recording. Use it for `Java Thread Park` (`ReentrantLock`, queues, latches) and `Virtual Thread Pinned`. |

For a flame graph, go to **Window → Show View → Flame Graph**. It follows whatever you select, like the Stack Trace view does.

---

## 6. Walkthroughs

### Lock contention: `HotLock`

```bash
java -XX:StartFlightRecording=duration=30s,filename=hotlock.jfr,settings=profile HotLock.java
```

1. Open `hotlock.jfr`. **Automated Analysis** flags a red or yellow **Java Blocking** rule.
2. Open **Threads**. The `request-*` lanes are almost all blocked, with short slices where each thread holds the lock. That's why eight threads run no faster than one.
3. Open **Lock Instances**. There's one `java.lang.Object` monitor, and almost all the wait time is on it.
4. Select it. The Stack Trace view shows `HotLock.lookup(int) line: 17`, the `synchronized` block.

The fix is the one from Lesson 24: move `validateAgainstDatabase` out of the lock. Record again and compare the two files.

### High CPU: `BusyPoller`

1. Record `BusyPoller` the same way and open the file.
2. Open **Method Profiling**. The top method is a small JDK method such as `Objects.requireNonNull`.
3. Select it and expand the stack: `ConcurrentLinkedQueue.poll()` ← **`BusyPoller.pollForever()`**. That method is the one to fix.
4. In **Threads**, the `order-poller` lane is running the whole time, while `order-producer` is almost always sleeping.

### Virtual thread pinning

1. Open **Event Browser** and search for **Virtual Thread Pinned** (`jdk.VirtualThreadPinned`).
2. Select the events and read the Stack Trace view. It shows the code that held the carrier thread.

If the event type doesn't appear, nothing was pinned for longer than 20 ms.

---

## 7. Lower the thresholds when you see nothing

JFR doesn't record waits shorter than a threshold: 10 ms with `profile`, 20 ms with `default`. A lock that's held for 2 ms at a time, thousands of times a second, never shows up in **Lock Instances**.

To change the thresholds in JMC:

1. Open **Window → Flight Recording Template Manager**.
2. Duplicate **Profiling**, then click **Edit** → **Advanced**.
3. Set **Java Monitor Blocked**, **Java Monitor Wait** and **Java Thread Park** to `0 ms`.
4. Export it as `locks.jfc`, and use it with `settings=locks.jfc` (or pick it in the Start Flight Recording dialog).

You can do the same from the command line with `jfr configure` (see the [toolbox appendix](appendix-diagnostics-toolbox.md#settings-and-thresholds)). Zero thresholds produce a lot of events, so keep these sessions short.

---

## 8. Live monitoring: the JMX Console

Right-click a JVM in the JVM Browser → **Start JMX Console**. It's JConsole with more features:

| Tab | Use it for |
|---|---|
| **Overview** | Live CPU and heap dials and charts |
| **Threads** | Live thread list with per-thread CPU and allocation. Tick **Deadlock Detection** to find deadlocks. |
| **MBean Browser** | Call any MBean, including `DiagnosticCommand` (which runs every `jcmd` command) |
| **Diagnostic Commands** | `jcmd` with a form, for example `Thread.print` |

For a remote JVM, add it with **File → Connect… → Create a new connection** and enter `host:port`. See [Connecting: local and remote](appendix-diagnostics-toolbox.md#connecting-local-and-remote) for how to open the port safely. The live console only shows what happens while you're connected. To keep a record, use a JFR file.

---

## 9. Production and containers

JMC never needs to reach production. **Record on the server, analyse on your laptop:**

```bash
# on the server: always-on recording that keeps the last hour
java -XX:StartFlightRecording=maxage=1h,maxsize=500m,dumponexit=true,filename=/var/log/app/rec.jfr -jar app.jar

# when something goes wrong: dump what's in memory right now
jcmd <pid> JFR.dump filename=/tmp/incident.jfr

# copy it to your machine and open it in JMC
docker cp app:/tmp/incident.jfr .      # or scp
```

A JRE-only image doesn't have `jcmd`. Put the flag in `JAVA_TOOL_OPTIONS` so the recording starts without one. The [toolbox appendix](appendix-diagnostics-toolbox.md#in-a-container) covers this.

---

## Guidelines

- **Record during the problem, with `settings=profile`.** Most "JMC shows nothing" reports come from recording at the wrong time.
- **Start with Automated Analysis every time.** It takes ten seconds and often names the problem.
- **Read stack traces up to your own code.** The top frame is usually a JDK method.
- **Check `Java Thread Park` as well as Lock Instances.** Lock Instances only covers `synchronized`. Waits on `ReentrantLock`, queues and latches are park events.
- **Name your threads.** A lane called `order-poller` tells you something. `Thread-7` tells you nothing.
- **Compare before and after.** Open both recordings side by side after a fix, and look at the same page in each.
- **Don't use JMC for a hang that's happening right now.** Take a thread dump.

---

## Cheat sheet

| I want to… | Do this |
|---|---|
| Install | `sdk install jmc 9.1.1.1-zulu`, or download from jdk.java.net/jmc |
| Record from startup | `-XX:StartFlightRecording=duration=60s,filename=rec.jfr,settings=profile` |
| Record a running app | `jcmd <pid> JFR.start settings=profile`, then `JFR.dump filename=rec.jfr` |
| Open a file | **File → Open File…**, or drag and drop it |
| Find the problem | **Automated Analysis Results** |
| Find a hot lock | **Lock Instances** → sort by Total Duration → Stack Trace view |
| Find a CPU hog | **Method Profiling** → expand the stack to your own code |
| See thread states over time | **Threads** |
| Find pinning or `j.u.c` waits | **Event Browser** → Virtual Thread Pinned or Java Thread Park |
| Zoom into a time window | Drag across any chart |
| Get a flame graph | **Window → Show View → Flame Graph** |
| Watch a JVM live | JVM Browser → right-click → **Start JMX Console** |
| Lose a panel | **Window → Reset Perspective** |

---

## Check your understanding

**1. Lock Instances is empty, but the app is clearly slow and its threads are waiting. What two things do you check?**

<details>
<summary>Reveal answer</summary>

First, the **Event Browser** for `Java Thread Park`. Lock Instances only shows `synchronized` monitors, and waits on `ReentrantLock`, `Semaphore` or a blocking queue are recorded as park events. Second, the **thresholds**. If each wait is shorter than 10 ms (20 ms with `default` settings), JFR never records it. Record again with a template where those thresholds are set to `0 ms`.

</details>

**2. Method Profiling's top method is `java.util.HashMap.getNode`. Do you go and optimise `HashMap`?**

<details>
<summary>Reveal answer</summary>

No. Method Profiling counts the **top frame** of each sample, and that's usually a small JDK method. Select it and read up the Stack Trace view until you reach your own code. That caller (for example, a method that looks something up in a tight loop) is what you fix.

</details>

---

**Back to: [Appendix: The Diagnostics Toolbox](appendix-diagnostics-toolbox.md)** · **[Lesson 24](part-5-modern-java/24-debugging-and-testing.md)**
