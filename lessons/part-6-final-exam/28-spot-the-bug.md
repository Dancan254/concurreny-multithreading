# Lesson 28: Spot the Bug

[Lesson 27](27-interview-questions.md) checked that you can explain concurrency. This lesson checks that you can **read** it. Each question is a short piece of code that compiles, usually passes a quick test, and breaks under load or in production.

Interviewers like these because you can't answer them from memorised definitions. You have to trace what two threads do at the same time.

---

## How to use this lesson

Read the code, then say out loud what goes wrong and **when**: which two threads, doing what, in which order. Then open the answer.

Every answer has the same shape:

- **The bug**: what breaks, and the interleaving or condition that triggers it.
- **The fix**: corrected code.
- **Follow-up**: the question they usually ask next.
- **Lesson**: where this is taught in the course.

> **What interviewers listen for.** Don't stop at "it's not thread-safe". Name the scenario: "thread A reads 5, thread B reads 5, both write 6". Then give the fix, and say what it costs.

---

## Part 1: Junior level

### J1. Parallel downloads

The goal is to download all three pages at the same time.

```java
void main() {
    List<String> urls = List.of("https://a.example", "https://b.example", "https://c.example");
    for (String url : urls) {
        Thread worker = new Thread(() -> download(url));
        worker.run();
    }
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** `run()` is a plain method call. Every download runs one after another on `main`, so nothing happens in parallel. The program works, just three times slower than intended, which is why this one slips through review.

**The fix:** call `start()`, keep the threads, and `join()` them. Or let an executor do it:

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (String url : urls) {
        executor.submit(() -> download(url));
    }
}
```

**Follow-up:** "Why virtual threads here?" Downloads are I/O-bound, so cheap threads that wait are exactly right.

**Lesson:** [02](../part-1-threads-from-scratch/02-your-first-thread.md), [21](../part-5-modern-java/21-virtual-threads.md)

</details>

### J2. A visit counter

Every request creates its own `VisitCounter` and calls `recordVisit()`.

```java
class VisitCounter {
    private static int visits = 0;

    synchronized void recordVisit() {
        visits++;
    }
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** a `synchronized` instance method locks `this`. Each request has a different instance, so each one holds a different lock, while all of them update the same `static` field. There's no mutual exclusion at all, and updates are lost.

**The fix:** the lock must protect the data it guards. Make the method `static synchronized` (which locks `VisitCounter.class`), or drop the lock:

```java
private static final AtomicInteger visits = new AtomicInteger();

void recordVisit() {
    visits.incrementAndGet();
}
```

**Follow-up:** "What's the general rule?" Every access to a piece of shared state must use the *same* lock.

**Lesson:** [06](../part-2-shared-state/06-synchronized.md), [12](../part-3-java-util-concurrent/12-atomics.md)

</details>

### J3. A poller that won't stop

`main` starts the poller on a thread, waits five seconds, then calls `stop()`.

```java
class Poller implements Runnable {
    private boolean running = true;

    @Override
    public void run() {
        while (running) {
            pollOnce();
        }
    }

    void stop() {
        running = false;
    }
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** `running` is written by one thread and read by another with no happens-before edge. The poller thread may never see `false`: the JIT is allowed to read the field once and loop forever. It may work on your machine and hang in production.

**The fix:** `private volatile boolean running = true;`. Or use interruption: `while (!Thread.currentThread().isInterrupted())`, which also wakes the thread if `pollOnce()` blocks.

**Follow-up:** "Would `AtomicBoolean` work?" Yes, but it's more than you need. A plain flag only needs visibility, and `volatile` gives exactly that.

**Lesson:** [07](../part-2-shared-state/07-visibility-and-volatile.md), [04](../part-1-threads-from-scratch/04-interruption.md)

</details>

### J4. A hand-made queue

Two consumer threads call `take()`, one producer calls `put()`.

```java
private final Deque<String> queue = new ArrayDeque<>();

synchronized String take() throws InterruptedException {
    if (queue.isEmpty()) {
        wait();
    }
    return queue.removeFirst();
}

synchronized void put(String item) {
    queue.addLast(item);
    notifyAll();
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** `wait()` is guarded by `if`, not `while`. One `put` wakes both consumers. The first takes the item. The second continues past the `if` without checking again and calls `removeFirst()` on an empty queue, which throws `NoSuchElementException`. A spurious wakeup causes the same crash.

**The fix:** recheck the condition after every wakeup:

```java
while (queue.isEmpty()) {
    wait();
}
```

In real code, use an `ArrayBlockingQueue` and none of this is your problem.

**Follow-up:** "Would `notify()` instead of `notifyAll()` fix it?" It hides it here, but `notify()` can wake the wrong waiter in other designs and cause a hang. Fix the `if`, keep `notifyAll()`.

**Lesson:** [08](../part-2-shared-state/08-wait-and-notify.md)

</details>

### J5. A lock that locks nothing

```java
private final List<String> items = new ArrayList<>();

void addItem(String item) {
    synchronized (new Object()) {
        items.add(item);
    }
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** every call creates a brand-new lock object, so no two threads ever compete for the same lock. The block excludes nothing, and concurrent `add` calls corrupt the `ArrayList`.

**The fix:** one lock, shared by every caller, and private so outside code can't use it:

```java
private final Object lock = new Object();

void addItem(String item) {
    synchronized (lock) {
        items.add(item);
    }
}
```

**Follow-up:** "Any simpler fix?" Use a thread-safe collection that fits the access pattern, such as `CopyOnWriteArrayList` or a `ConcurrentLinkedQueue`.

**Lesson:** [06](../part-2-shared-state/06-synchronized.md)

</details>

### J6. Bank transfers

Thread 1 runs `transfer(alice, bob, 50)` while thread 2 runs `transfer(bob, alice, 20)`.

```java
void transfer(Account from, Account to, int amount) {
    synchronized (from) {
        synchronized (to) {
            from.withdraw(amount);
            to.deposit(amount);
        }
    }
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** deadlock. Thread 1 locks `alice` and waits for `bob`. Thread 2 locks `bob` and waits for `alice`. Neither can continue. It only happens when the timing lines up, so it can run fine for weeks.

**The fix:** always lock in the same global order, for example by account ID:

```java
void transfer(Account from, Account to, int amount) {
    Account first = from.id() < to.id() ? from : to;
    Account second = first == from ? to : from;
    synchronized (first) {
        synchronized (second) {
            from.withdraw(amount);
            to.deposit(amount);
        }
    }
}
```

**Follow-up:** "What if accounts have no natural order?" Use `ReentrantLock.tryLock` with a timeout, release both on failure and retry after a short random backoff.

**Lesson:** [09](../part-2-shared-state/09-liveness.md)

</details>

---

## Part 2: Mid level

### M1. Invoices that never send

Some customers say they never got an invoice. The logs show no errors.

```java
try (var executor = Executors.newFixedThreadPool(4)) {
    for (Order order : orders) {
        executor.submit(() -> invoiceService.send(order));
    }
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** `submit()` captures any exception in the returned `Future`. Nobody keeps the futures or calls `get()`, so every failure is thrown away silently.

**The fix:** handle the failure where it happens:

```java
executor.submit(() -> {
    try {
        invoiceService.send(order);
    } catch (Exception e) {
        log.error("Invoice failed for order {}", order.id(), e);
    }
});
```

Or keep the futures and call `get()` on each, which throws `ExecutionException` with the original cause.

**Follow-up:** "Would `execute()` have helped?" The exception would reach the uncaught exception handler and get printed, but the task would still be lost. You still need to decide what a failure means: retry, alert or record it.

**Lesson:** [11](../part-3-java-util-concurrent/11-callable-and-future.md)

</details>

### M2. Exchange rates that stop updating

The rates refresh every minute, until one day they stop and never update again.

```java
scheduler.scheduleAtFixedRate(() -> {
    Map<String, BigDecimal> latest = rateClient.fetchLatest();
    rateCache.replaceAll(latest);
}, 0, 1, TimeUnit.MINUTES);
```

<details>
<summary>Reveal answer</summary>

**The bug:** if a periodic task throws even once (say, the rate API times out), `ScheduledExecutorService` cancels all future runs. Nothing is logged, because the exception goes into a `ScheduledFuture` nobody reads.

**The fix:** never let an exception escape a periodic task:

```java
scheduler.scheduleAtFixedRate(() -> {
    try {
        rateCache.replaceAll(rateClient.fetchLatest());
    } catch (Exception e) {
        log.warn("Rate refresh failed, keeping old rates", e);
    }
}, 0, 1, TimeUnit.MINUTES);
```

**Follow-up:** "`scheduleAtFixedRate` or `scheduleWithFixedDelay`?" Fixed delay for remote calls. If one call is slow, fixed rate tries to catch up and fires back to back.

**Lesson:** [17](../part-4-async-and-parallel/17-scheduled-executors.md)

</details>

### M3. A lock with a timeout

```java
private final ReentrantLock lock = new ReentrantLock();

boolean update(String key, String value) throws InterruptedException {
    try {
        lock.tryLock(100, TimeUnit.MILLISECONDS);
        state.put(key, value);
        return true;
    } finally {
        lock.unlock();
    }
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** the result of `tryLock` is ignored. When it times out and returns `false`, the code updates `state` **without the lock**, and then `unlock()` throws `IllegalMonitorStateException` because this thread never held it.

**The fix:** check the result, and only enter `try` once you hold the lock:

```java
boolean update(String key, String value) throws InterruptedException {
    if (!lock.tryLock(100, TimeUnit.MILLISECONDS)) {
        return false;
    }
    try {
        state.put(key, value);
        return true;
    } finally {
        lock.unlock();
    }
}
```

**Follow-up:** "Why is `lock()` called *before* `try` in the usual idiom?" For the same reason: if acquiring fails, `finally` must not unlock a lock you don't hold.

**Lesson:** [13](../part-3-java-util-concurrent/13-explicit-locks.md)

</details>

### M4. The wrong tenant's data

This runs on a web server's thread pool. Requests from internal tools have no tenant.

```java
private static final ThreadLocal<String> CURRENT_TENANT = new ThreadLocal<>();

void handle(Request request) {
    if (request.tenant() != null) {
        CURRENT_TENANT.set(request.tenant());
    }
    orderService.process(request);
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** the value is never removed, and pool threads are reused. A request with no tenant runs on a thread that still holds the *previous* request's tenant, so it reads another customer's data. That's a security incident, not just a memory leak.

**The fix:** always clear in `finally`, or better, use a `ScopedValue`, which can't leak past its scope:

```java
private static final ScopedValue<String> CURRENT_TENANT = ScopedValue.newInstance();

void handle(Request request) {
    ScopedValue.where(CURRENT_TENANT, request.tenant())
            .run(() -> orderService.process(request));
}
```

**Follow-up:** "Why does this bug show up rarely in tests?" Tests often get a fresh thread or run one request at a time, so there's no previous value to leak.

**Lesson:** [16](../part-3-java-util-concurrent/16-immutability-threadlocal-scopedvalue.md)

</details>

### M5. Squaring in parallel

```java
List<Integer> squares = new ArrayList<>();
numbers.parallelStream().forEach(number -> squares.add(number * number));
```

<details>
<summary>Reveal answer</summary>

**The bug:** many Fork/Join workers call `add` on the same non-thread-safe `ArrayList`. You get missing elements, `null`s, or an `ArrayIndexOutOfBoundsException`, and different results on each run.

**The fix:** don't mutate shared state from a stream. Let the stream build the result:

```java
List<Integer> squares = numbers.parallelStream()
        .map(number -> number * number)
        .toList();
```

**Follow-up:** "Would a `synchronizedList` fix it?" It would be correct, but every element would fight over one lock, so it's probably slower than a sequential stream. Collectors are designed to merge per-thread results without that.

**Lesson:** [20](../part-4-async-and-parallel/20-parallel-streams.md)

</details>

### M6. Fetching 500 prices

`priceClient.fetch()` is a blocking HTTP call that takes about 200 ms.

```java
List<CompletableFuture<Price>> prices = skus.stream()
        .map(sku -> CompletableFuture.supplyAsync(() -> priceClient.fetch(sku)))
        .toList();

List<Price> result = prices.stream().map(CompletableFuture::join).toList();
```

<details>
<summary>Reveal answer</summary>

**The bug:** with no executor argument, `supplyAsync` runs on `ForkJoinPool.commonPool()`, which has about one thread per core. On 8 cores, 500 calls run 7 at a time and take around 15 seconds. Worse, the common pool is shared by the whole JVM, so every parallel stream and other `*Async` call stalls behind these blocking calls.

**The fix:** give blocking work its own executor. Virtual threads fit I/O like this:

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<CompletableFuture<Price>> prices = skus.stream()
            .map(sku -> CompletableFuture.supplyAsync(() -> priceClient.fetch(sku), executor))
            .toList();
    return prices.stream().map(CompletableFuture::join).toList();
}
```

**Follow-up:** "Is 500 concurrent calls OK now?" Only if the price service can take it. Add a `Semaphore` if it has a rate limit.

**Lesson:** [18](../part-4-async-and-parallel/18-completablefuture.md), [21](../part-5-modern-java/21-virtual-threads.md)

</details>

### M7. Broadcasting to sessions

Users connect and disconnect all the time, on other threads.

```java
private final List<String> sessions = Collections.synchronizedList(new ArrayList<>());

void broadcast(String message) {
    for (String session : sessions) {
        send(session, message);
    }
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** a `synchronizedList` makes single calls thread-safe, but iteration is many calls. If a session is added or removed during the loop, it throws `ConcurrentModificationException`. The Javadoc says you must hold the list's lock yourself while iterating.

**The fix:** for a list that is read often and changed rarely, use `CopyOnWriteArrayList`. Its iterators work on a snapshot and never throw:

```java
private final List<String> sessions = new CopyOnWriteArrayList<>();
```

**Follow-up:** "Why not just wrap the loop in `synchronized (sessions)`?" Then `send()`, which is network I/O, runs while holding the lock, so nobody can connect or disconnect until the broadcast finishes.

**Lesson:** [15](../part-3-java-util-concurrent/15-concurrent-collections.md)

</details>

---

## Part 3: Senior level

### S1. A report that hangs under load

It passes every test. In production, the report endpoint hangs as soon as two people use it at once.

```java
private final ExecutorService pool = Executors.newFixedThreadPool(2);

Report buildReport(List<Long> regionIds) throws Exception {
    Future<Report> report = pool.submit(() -> {
        List<Future<Sales>> parts = regionIds.stream()
                .map(regionId -> pool.submit(() -> salesFor(regionId)))
                .toList();
        List<Sales> sales = new ArrayList<>();
        for (Future<Sales> part : parts) {
            sales.add(part.get());
        }
        return new Report(sales);
    });
    return report.get();
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** a thread-starvation deadlock. Each outer task takes a pool thread and then blocks waiting for subtasks queued on the *same* pool. One request works: the outer task uses one thread and the subtasks use the other. Two requests take both threads, both wait, and the subtasks sit in the queue forever. No lock is involved, so the JVM's deadlock detection reports nothing.

**The fix:** never block a pool thread waiting on work queued to the same pool. Here, the outer task doesn't need a pool thread at all. Run it on the caller, and fan out on virtual threads:

```java
Report buildReport(List<Long> regionIds) throws Exception {
    try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
        List<Future<Sales>> parts = regionIds.stream()
                .map(regionId -> executor.submit(() -> salesFor(regionId)))
                .toList();
        List<Sales> sales = new ArrayList<>();
        for (Future<Sales> part : parts) {
            sales.add(part.get());
        }
        return new Report(sales);
    }
}
```

**Follow-up:** "How would you spot it in a thread dump?" Every `pool-1-thread-*` is `WAITING` inside `FutureTask.get`, and the dump has no `Found one Java-level deadlock` section.

**Lesson:** [10](../part-3-java-util-concurrent/10-executors.md), [24](../part-5-modern-java/24-debugging-and-testing.md)

</details>

### S2. A slow exchange-rate cache

It's correct: no races, no lost updates. But under load, p99 latency is terrible, even for currencies already in the cache.

```java
class ExchangeRates {
    private final Map<String, BigDecimal> rates = new HashMap<>();

    synchronized BigDecimal rateFor(String currency) {
        BigDecimal rate = rates.get(currency);
        if (rate == null) {
            rate = rateClient.fetch(currency);
            rates.put(currency, rate);
        }
        return rate;
    }
}
```

`rateClient.fetch` is an HTTP call that takes about 300 ms.

<details>
<summary>Reveal answer</summary>

**The bug:** the HTTP call runs while holding the lock on the whole cache. While one thread fetches `JPY`, every other caller blocks, including those asking for `EUR`, which is already cached. A JFR `contention-by-site` view points straight at this method.

**The fix:** don't do I/O while holding a lock. Cache a *future* per key, so the slow call happens outside any lock and each currency is fetched only once:

```java
class ExchangeRates {
    private final ConcurrentHashMap<String, CompletableFuture<BigDecimal>> rates = new ConcurrentHashMap<>();
    private final ExecutorService executor;

    ExchangeRates(ExecutorService executor) {
        this.executor = executor;
    }

    BigDecimal rateFor(String currency) {
        return rates.computeIfAbsent(currency,
                        key -> CompletableFuture.supplyAsync(() -> rateClient.fetch(key), executor))
                .join();
    }
}
```

**Follow-up:** "Why not `rates.computeIfAbsent(currency, rateClient::fetch)` on a plain `ConcurrentHashMap`?" The mapping function runs while its bucket is locked, so other keys in that bucket would wait 300 ms too. And here's the catch in the fixed version: a failed future stays in the map forever, so remove the entry when the future fails.

**Lesson:** [15](../part-3-java-util-concurrent/15-concurrent-collections.md), [18](../part-4-async-and-parallel/18-completablefuture.md)

</details>

### S3. Reloading a discount table

A scheduler thread calls `reload()` every minute. Request threads call `discountFor()`.

```java
class DiscountTable {
    private Map<String, BigDecimal> discounts = new HashMap<>();

    void reload() {
        Map<String, BigDecimal> fresh = new HashMap<>();
        fresh.putAll(pricingServer.fetchDiscounts());
        discounts = fresh;
    }

    BigDecimal discountFor(String sku) {
        return discounts.getOrDefault(sku, BigDecimal.ZERO);
    }
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** unsafe publication. The new map is assigned to a plain field, so there's no happens-before edge between the scheduler's writes and the request threads' reads. A reader may keep using the old map forever, or see the new reference before the map's internal entries are visible to it.

**The fix:** publish an immutable map through a `volatile` field:

```java
class DiscountTable {
    private volatile Map<String, BigDecimal> discounts = Map.of();

    void reload() {
        discounts = Map.copyOf(pricingServer.fetchDiscounts());
    }

    BigDecimal discountFor(String sku) {
        return discounts.getOrDefault(sku, BigDecimal.ZERO);
    }
}
```

The `volatile` write publishes the whole map. Because it's immutable, nobody can change it afterwards, so readers need no lock.

**Follow-up:** "Why is swapping a whole immutable object better than updating a `ConcurrentHashMap` in place?" Readers always see one complete version. Updating in place, a reader could see half old and half new discounts.

**Lesson:** [07](../part-2-shared-state/07-visibility-and-volatile.md), [16](../part-3-java-util-concurrent/16-immutability-threadlocal-scopedvalue.md)

</details>

### S4. Loading 50,000 customers on virtual threads

The database connection pool has 10 connections.

```java
List<Customer> loadAll(List<Long> customerIds) throws Exception {
    try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
        List<Future<Customer>> futures = customerIds.stream()
                .map(customerId -> executor.submit(() -> customerRepository.findById(customerId)))
                .toList();
        List<Customer> customers = new ArrayList<>();
        for (Future<Customer> future : futures) {
            customers.add(future.get());
        }
        return customers;
    }
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** 50,000 virtual threads all ask for one of 10 connections at once. Most wait so long that the connection pool's timeout fails them, and `get()` throws. Other requests in the service can't get a connection either. Virtual threads removed the thread limit, so nothing limits concurrency anymore.

**The fix:** first, ask whether this needs concurrency at all. One `findAllById` query, in batches, beats 50,000 single-row queries. If the calls must be separate, limit how many run at once to what the resource can take:

```java
private final Semaphore databasePermits = new Semaphore(10);

Customer findWithPermit(long customerId) throws InterruptedException {
    databasePermits.acquire();
    try {
        return customerRepository.findById(customerId);
    } finally {
        databasePermits.release();
    }
}
```

Then submit `() -> findWithPermit(customerId)` instead of calling the repository directly.

**Follow-up:** "Why is waiting on a `Semaphore` fine here?" A blocked virtual thread unmounts from its carrier, so 50,000 of them waiting costs memory, not OS threads.

**Lesson:** [21](../part-5-modern-java/21-virtual-threads.md), [14](../part-3-java-util-concurrent/14-synchronizers.md)

</details>

### S5. An optimistic read

```java
class Point {
    private final StampedLock lock = new StampedLock();
    private double x;
    private double y;

    void move(double deltaX, double deltaY) {
        long stamp = lock.writeLock();
        try {
            x += deltaX;
            y += deltaY;
        } finally {
            lock.unlockWrite(stamp);
        }
    }

    double distanceFromOrigin() {
        long stamp = lock.tryOptimisticRead();
        double currentX = x;
        double currentY = y;
        return Math.sqrt(currentX * currentX + currentY * currentY);
    }
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** the optimistic read never calls `validate(stamp)`. An optimistic read takes no lock, so a `move` can run in the middle of it, and the method may combine the old `x` with the new `y`, a point that never existed.

**The fix:** copy the fields, validate, and fall back to a real read lock if a write happened:

```java
double distanceFromOrigin() {
    long stamp = lock.tryOptimisticRead();
    double currentX = x;
    double currentY = y;
    if (!lock.validate(stamp)) {
        stamp = lock.readLock();
        try {
            currentX = x;
            currentY = y;
        } finally {
            lock.unlockRead(stamp);
        }
    }
    return Math.sqrt(currentX * currentX + currentY * currentY);
}
```

**Follow-up:** "Why copy into locals before validating?" Validation only covers the values you already read. Using the fields again after `validate` would read new, unchecked values.

**Lesson:** [13](../part-3-java-util-concurrent/13-explicit-locks.md)

</details>

### S6. A listener registered too early

The event bus delivers events on its own thread.

```java
class OrderListener implements EventListener {
    private final Map<String, Order> orders;

    OrderListener(EventBus eventBus) {
        eventBus.register(this);
        this.orders = new ConcurrentHashMap<>();
    }

    @Override
    public void onEvent(OrderEvent event) {
        orders.put(event.orderId(), event.order());
    }
}
```

<details>
<summary>Reveal answer</summary>

**The bug:** `this` escapes the constructor. The bus thread can call `onEvent` before `orders` is assigned, and throw `NullPointerException`. Moving `register` to the last line isn't enough: the `final` field guarantee only applies once the constructor has *finished*, so a thread that got `this` earlier has no guarantee of seeing `orders`.

**The fix:** finish construction first, then publish. A static factory does that:

```java
class OrderListener implements EventListener {
    private final Map<String, Order> orders = new ConcurrentHashMap<>();

    private OrderListener() {
    }

    static OrderListener registeredWith(EventBus eventBus) {
        OrderListener listener = new OrderListener();
        eventBus.register(listener);
        return listener;
    }

    @Override
    public void onEvent(OrderEvent event) {
        orders.put(event.orderId(), event.order());
    }
}
```

**Follow-up:** "What else leaks `this` from a constructor?" Starting a thread there, or passing a lambda or inner class that captures `this` to other code.

**Lesson:** [16](../part-3-java-util-concurrent/16-immutability-threadlocal-scopedvalue.md)

</details>

### S7. A thread dump

Checkout requests are timing out. CPU is low. You take a thread dump and see this, with 40 more threads like `exec-7`:

```text
"http-nio-8080-exec-7" #52 [41207] daemon prio=5 ... waiting for monitor entry
   java.lang.Thread.State: BLOCKED (on object monitor)
	at com.shop.PriceCache.priceFor(PriceCache.java:22)
	- waiting to lock <0x000000071a2b3c40> (a com.shop.PriceCache)
	at com.shop.CheckoutService.total(CheckoutService.java:58)

"http-nio-8080-exec-3" #48 [41203] daemon prio=5 ... runnable
   java.lang.Thread.State: RUNNABLE
	at sun.nio.ch.NioSocketImpl.read(NioSocketImpl.java:...)
	...
	at com.shop.PriceClient.fetchAll(PriceClient.java:40)
	at com.shop.PriceCache.refresh(PriceCache.java:31)
	- locked <0x000000071a2b3c40> (a com.shop.PriceCache)
	at com.shop.PriceCache.priceFor(PriceCache.java:24)
	at com.shop.CheckoutService.total(CheckoutService.java:58)
```

<details>
<summary>Reveal answer</summary>

**The bug:** match the addresses. Forty threads are `waiting to lock <0x...3c40>`. Exactly one, `exec-3`, shows `- locked <0x...3c40>`, and it's inside a socket read: `PriceCache.refresh` calls a remote price service while holding the cache's monitor. The remote call is slow, so every checkout waits behind it. It's not a deadlock: `exec-3` will finish eventually. It's slow I/O inside a lock.

Notice that `exec-3` says `RUNNABLE` even though it's waiting on the network. Threads blocked in socket I/O show as `RUNNABLE`, so "runnable" in a dump doesn't mean "using CPU".

**The fix:** move the remote call out of the lock. Refresh on a background thread and swap in an immutable snapshot through a `volatile` field (the S3 pattern), so readers never block. Add a timeout to `PriceClient`, so one hung connection can't hold anything for long.

**Follow-up:** "How do you confirm it's not just a one-off snapshot?" Take two more dumps a few seconds apart. If a thread holding the same lock is in `refresh` each time, that's your bottleneck. A JFR recording with `jfr view contention-by-site` shows the same thing with timings.

**Lesson:** [24](../part-5-modern-java/24-debugging-and-testing.md)

</details>

---

## The shapes behind these bugs

Every bug in this lesson is one of a few shapes. Once you know them, you'll spot them in code reviews too.

| Shape | Questions | What to look for |
|---|---|---|
| **Not concurrent at all** | J1 | Code that looks parallel but runs on one thread |
| **The wrong lock, or none** | J2, J5, M5, M7 | Shared data guarded by different locks, or a compound action with no lock around it |
| **No happens-before** | J3, S3, S5, S6 | A field written by one thread and read by another with no `volatile`, lock or safe publication |
| **A swallowed failure** | M1, M2, M3 | Exceptions in a `Future` nobody reads, a periodic task that throws, an ignored return value |
| **Blocking in the wrong place** | J4, M6, S2, S7 | `wait` without a loop, I/O inside a lock, blocking calls on the shared common pool |
| **Liveness** | J6, S1 | Locks taken in different orders, pool threads waiting on work queued behind them |
| **Nothing bounded** | M4, S4 | State that outlives its request, fan-out with no limit at the scarce resource |

---

## Recap

- Trace two threads through the code. Most bugs appear the moment you write down one bad interleaving.
- Check every shared field for a lock or a happens-before edge, and check that it's the **same** lock everywhere.
- Look for failures that disappear: futures nobody reads, periodic tasks, ignored `tryLock` results.
- Never block while holding a lock or inside a pool you depend on, and always limit concurrency at the scarce resource.

**That's the end of the course. [Back to the course index](../README.md)**
