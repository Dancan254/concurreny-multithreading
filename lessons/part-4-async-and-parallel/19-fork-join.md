# Lesson 19: Fork/Join and Work Stealing

## What you'll learn

- **Divide and conquer**: splitting a big CPU-bound job into pieces that all the cores can work on
- How to write a `RecursiveTask` with `fork()`, `compute()` and `join()`
- **Work stealing**: how `ForkJoinPool` keeps every core busy
- **Granularity control**: why the size at which you stop splitting matters so much

---

## Why this matters

So far, concurrency has mostly been about *waiting* well: overlapping I/O and coordinating threads. Fork/Join is about *computing* faster. It's for CPU-bound work on big data, such as summing, searching, sorting, image processing and simulations, where the goal is to use every core at once.

Picture a teacher with 1,000 exams to mark and a room of assistants. The teacher doesn't count out 1,000 ÷ N piles in advance. They split the stack in half, hand one half off, and keep splitting their own half until a pile is small enough to just mark. Any assistant who runs out of work walks over and takes a big pile from someone who is still busy. That's Fork/Join: **split until small, work on the pieces in parallel, let idle workers take work from busy ones.**

It's also the engine under parallel streams (Lesson 20) and the default pool for `CompletableFuture` (Lesson 18). Knowing how it works explains when those tools help and when they hurt.

---

## The concept

### Divide and conquer

```mermaid
flowchart TD
    A["count primes in 2..5,000,000"] --> B["2..2,500,000"]
    A --> C["2,500,000..5,000,000"]
    B --> D["2..1,250,000"]
    B --> E["1,250,000..2,500,000"]
    C --> F["..."]
    C --> G["..."]
    D --> H["small enough:<br/>count directly"]
    E --> I["small enough:<br/>count directly"]
```

Each task asks itself one question: *am I small enough to just do the work?*

- **Yes:** compute the answer directly with a plain loop.
- **No:** split into two halves, run them in parallel, and combine their answers.

In code, every Fork/Join task has this shape:

```java
if (problem is small) {
    return solveDirectly();
}
split into left and right;
left.fork();                     // 1. put the left half on the queue, where another thread can pick it up
rightResult = right.compute();   // 2. work on the right half yourself, right now
leftResult = left.join();        // 3. collect the left half's answer (running it yourself if nobody took it)
return combine(leftResult, rightResult);
```

The order of those three lines is the whole trick. Between steps 1 and 3, *two* halves are in progress: yours, and the one you forked. Swap steps 2 and 3 and you'd wait for the left half before starting the right one, which is just a sequential loop with extra overhead.

Pick the base class by what the task produces:

| Class | `compute()` returns | Use it when |
|---|---|---|
| `RecursiveTask<V>` | a `V` | each piece produces a result to combine (a count, a sum, a max) |
| `RecursiveAction` | nothing | each piece changes its own slice of data in place (sorting, scaling an array) |

### Work stealing

That split-and-fork pattern creates thousands of small tasks. A normal executor would put them all in one shared queue, and every thread would compete for its lock. A `ForkJoinPool` avoids that by giving **every worker thread its own double-ended queue (deque)**, with the owner and everyone else working at opposite ends:

```mermaid
flowchart LR
    subgraph W1["worker 1 (busy)"]
        direction LR
        H["head: newest, smallest<br/>(owner pushes and pops here)"] --- M["[small] [medium] [BIG]"] --- T["tail: oldest, biggest<br/>(thieves take from here)"]
    end
    W2["worker 2 (idle)"] -- "steals BIG" --> T
```

1. **The owner works at the head.** Every task a worker forks goes onto the head of its own deque, and it takes its next task from the head as well (last in, first out). Those are the tasks it created most recently, so their data is probably still in the CPU cache.
2. **Thieves take from the tail.** An idle worker picks another worker's deque and takes the task at the tail. Tasks near the tail were forked earliest, when the problem hadn't been split much yet, so they are the *biggest* pieces. One steal gives the thief plenty to do, and it will split that piece further on its own deque.
3. **Opposite ends mean few collisions.** The owner and the thief rarely reach for the same task, so they almost never have to contend for it.

The result is that uneven work balances itself: threads that finish early steal from threads that are behind. There's one more detail: `join()` inside a fork/join task doesn't just block. While it waits, the worker runs other queued tasks, so a thread waiting on a result is still doing useful work.

### The common pool

`ForkJoinPool.commonPool()` is a JVM-wide pool with **cores − 1** worker threads. It's one fewer than the number of cores because the thread that calls `invoke` helps with the work too, so together they use every core. Parallel streams and `CompletableFuture`'s default async methods share this pool. When you need an isolated pool, create your own with `new ForkJoinPool(parallelism)`.

### Fork/Join or a normal executor?

| Your work looks like | Use |
|---|---|
| One big CPU-bound job that splits recursively into similar pieces | `ForkJoinPool` with a `RecursiveTask` / `RecursiveAction` |
| Many independent tasks that don't split (requests, jobs, messages) | an `ExecutorService` (Lesson 10) |
| Many tasks that mostly wait on I/O | virtual threads (Lesson 21) |

---

## Hands-on

### 1. Counting primes with Fork/Join

The job: count the primes below 5,000,000, once on a single thread and once with Fork/Join, and compare the times.

`ForkJoinPrimes.java`:

```java
void main() {
    int limit = 5_000_000;

    long start = System.currentTimeMillis();
    long sequential = PrimeCountTask.countDirectly(2, limit);
    IO.println("sequential: " + sequential + " primes in " + (System.currentTimeMillis() - start) + " ms");

    start = System.currentTimeMillis();
    long parallel = ForkJoinPool.commonPool().invoke(new PrimeCountTask(2, limit));
    IO.println("fork/join:  " + parallel + " primes in " + (System.currentTimeMillis() - start) + " ms");
    IO.println("common pool parallelism: " + ForkJoinPool.commonPool().getParallelism());
}

class PrimeCountTask extends RecursiveTask<Long> {
    private static final int THRESHOLD = 50_000;
    private final int from;
    private final int to;

    PrimeCountTask(int from, int to) {
        this.from = from;
        this.to = to;
    }

    @Override
    protected Long compute() {
        if (to - from <= THRESHOLD) {
            return countDirectly(from, to);
        }
        int middle = (from + to) >>> 1;
        PrimeCountTask left = new PrimeCountTask(from, middle);
        PrimeCountTask right = new PrimeCountTask(middle, to);
        left.fork();
        long rightCount = right.compute();
        long leftCount = left.join();
        return leftCount + rightCount;
    }

    static long countDirectly(int from, int to) {
        long count = 0;
        for (int n = from; n < to; n++) {
            if (isPrime(n)) {
                count++;
            }
        }
        return count;
    }

    static boolean isPrime(int n) {
        for (int divisor = 2; (long) divisor * divisor <= n; divisor++) {
            if (n % divisor == 0) {
                return false;
            }
        }
        return true;
    }
}
```

Read `compute()` against the template from the concept section. It's the same shape line for line: a threshold check, a split at the midpoint, then fork, compute, join. `countDirectly` is the plain loop that runs at the leaves, and the sequential run reuses it, so both versions do exactly the same arithmetic.

On a 12-core machine:

```
sequential: 348513 primes in 3906 ms
fork/join:  348513 primes in 707 ms
common pool parallelism: 11
```

Same answer, about 5.5 times faster. Your numbers will vary with your core count, so run it a few times. Things to notice:

- **`invoke`** submits the root task and blocks until the result is ready. It's how ordinary code outside the pool starts a Fork/Join computation.
- **The threshold of 50,000** means the range of about 5,000,000 is halved 7 times, which gives 128 leaf tasks: roughly ten per core, enough for work stealing to balance the load.
- **Uneven work is fine.** Big numbers take longer to test than small ones, so the upper half of the range is more work than the lower half. Nobody had to plan for that. Work stealing evens it out.
- **`(from + to) >>> 1`** finds the midpoint without the integer overflow that `(from + to) / 2` can cause for very large indexes.

### 2. Granularity: where do you stop splitting?

The threshold is the most important tuning decision in Fork/Join (chapter 3 of Jay Wang's book spends a lot of time on it). Split too finely, and you spend more time creating and scheduling tasks than doing work. Split too coarsely, and some cores sit idle.

`ThresholdMatters.java` sums 20 million numbers with four different thresholds and keeps the best of five runs for each. The threshold is a constructor parameter here only so the experiment can vary it. In real code it's a constant, as in `PrimeCountTask`.

```java
void main() {
    long[] numbers = LongStream.rangeClosed(1, 20_000_000).toArray();
    for (int threshold : new int[] {10, 1_000, 100_000, 20_000_000}) {
        long best = Long.MAX_VALUE;
        for (int attempt = 0; attempt < 5; attempt++) {
            long start = System.nanoTime();
            ForkJoinPool.commonPool().invoke(new SumTask(numbers, 0, numbers.length, threshold));
            best = Math.min(best, (System.nanoTime() - start) / 1_000_000);
        }
        IO.println(String.format("threshold %,11d -> %4d ms", threshold, best));
    }
}

class SumTask extends RecursiveTask<Long> {
    private final long[] numbers;
    private final int from;
    private final int to;
    private final int threshold;

    SumTask(long[] numbers, int from, int to, int threshold) {
        this.numbers = numbers;
        this.from = from;
        this.to = to;
        this.threshold = threshold;
    }

    @Override
    protected Long compute() {
        if (to - from <= threshold) {
            return sumDirectly();
        }
        int middle = (from + to) >>> 1;
        SumTask left = new SumTask(numbers, from, middle, threshold);
        SumTask right = new SumTask(numbers, middle, to, threshold);
        left.fork();
        long rightSum = right.compute();
        long leftSum = left.join();
        return leftSum + rightSum;
    }

    private long sumDirectly() {
        long sum = 0;
        for (int i = from; i < to; i++) {
            sum += numbers[i];
        }
        return sum;
    }
}
```

```
threshold          10 ->   52 ms
threshold       1,000 ->   12 ms
threshold     100,000 ->   17 ms
threshold  20,000,000 ->   34 ms
```

The number of leaf tasks explains every line:

| Threshold | Leaf tasks | What happens |
|---|---|---|
| 10 | about 2 million | Each leaf adds up 10 numbers. Creating, queueing and joining it costs far more than that. **Slowest.** |
| 1,000 | about 33,000 | Each leaf does real work, and there are plenty to share out. **Sweet spot.** |
| 100,000 | 256 | Bigger leaves, still about 20 per core. **Sweet spot.** Run it a few times and these two will swap places. |
| 20,000,000 | 1 | Never splits, so one thread does everything. Same as a plain loop. |

A good starting point is 10,000 to 100,000 basic operations per leaf task, or `size / (parallelism × 4)` so each core gets several chunks to balance. Then **measure**, because there's no universal number.

Notice that the best result is only about 3 times faster than one thread, compared with 5.5 times for the primes. Adding two numbers is so cheap that the cores spend most of their time waiting for memory, and memory bandwidth doesn't scale with the number of cores. The more work you do per element, the more Fork/Join pays off.

---

## Try it yourself

1. In `PrimeCountTask`, swap the order to `left.fork(); long leftCount = left.join(); long rightCount = right.compute();`. Time it. What went wrong?
2. Run `ForkJoinPrimes` with `new ForkJoinPool(2).invoke(...)` and then `new ForkJoinPool(4)`. How does the time scale?
3. Write a `RecursiveAction` that multiplies every element of a `double[]` by 2 in place.
4. Put a blocking `Thread.sleep(100)` inside each leaf task. Why is this a bad idea in a `ForkJoinPool`, and in the common pool especially?

---

## Common mistakes

- **Calling `join()` before doing your own half of the work.** Everything runs one step at a time.
- **A threshold that's too small or too large.** Measure. There's no universal number.
- **Blocking I/O in fork/join tasks.** The pool is sized for CPU work. Blocked workers leave cores idle, and in the common pool they slow down every parallel stream in the JVM.
- **Shared mutable state between subtasks.** Each subtask should work on its own slice and *return* its result.
- **Using Fork/Join for small inputs.** Below some size, a plain loop wins.

---

## Check your understanding

**1. In `compute()`, why call `right.compute()` directly instead of forking both halves?**

<details>
<summary>Reveal answer</summary>

If you fork both halves, the current thread has nothing left to do and just waits for them. Computing one half itself keeps it busy, and it saves a trip through the deque for every split.

</details>

**2. What is work stealing?**

<details>
<summary>Reveal answer</summary>

Each worker has its own deque of tasks. An idle worker takes a task from the *tail* of a busy worker's deque, where the oldest and largest tasks are. This balances uneven work automatically and keeps all the cores busy.

</details>

**3. What happens if the splitting threshold is far too small?**

<details>
<summary>Reveal answer</summary>

Millions of tiny tasks are created. The cost of creating, queueing and joining them outweighs the useful work, and it can end up slower than a plain sequential loop.

</details>

**4. Is Fork/Join a good fit for making 1,000 HTTP calls?**

<details>
<summary>Reveal answer</summary>

No. Fork/Join is designed for CPU-bound divide-and-conquer work, and its threads are sized to the number of cores. Blocking calls would leave most of those threads waiting. Use virtual threads (Lesson 21), or an executor sized for I/O.

</details>

---

## Recap

- Fork/Join is divide and conquer: split until the pieces are small, compute each directly, then combine.
- The idiom is `left.fork()`, then `right.compute()`, then `left.join()`.
- Work stealing balances uneven workloads automatically.
- **Granularity** decides performance, so measure your threshold.
- It's for CPU-bound work only. Never block in it.

**Next: [Lesson 20, Parallel streams](20-parallel-streams.md)**
