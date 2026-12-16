# Java Technical Guide and Interview Questions

A practical reference covering core Java concepts, followed by interview questions with answers, from fundamentals to advanced topics.

## Part 1: Technical Guide

## 1. Java Fundamentals

**What Java is.** Java is a statically typed, object-oriented, class-based language. Source code (`.java`) is compiled by `javac` into bytecode (`.class`), which runs on the Java Virtual Machine (JVM). This is what gives Java "write once, run anywhere" portability.

**JDK, JRE, JVM**

- **JVM**: executes bytecode; includes the class loader, bytecode verifier, interpreter, and JIT compiler.
- **JRE**: JVM plus core libraries (historically what you needed to run programs).
- **JDK**: JRE plus development tools (`javac`, `jar`, `jdb`, `jshell`).

**Primitive types**: `byte` (8-bit), `short` (16), `int` (32), `long` (64), `float` (32), `double` (64), `char` (16, UTF-16), `boolean`. Everything else is a reference type.

**Key language rules**

- Java is always pass-by-value. For objects, the value passed is a copy of the reference.
- `==` compares primitives by value and references by identity; use `.equals()` for logical equality.
- Strings are immutable and pooled; string literals with the same content share one instance in the String Pool.

## 2. Object-Oriented Programming

The four pillars:

- **Encapsulation**: hide state behind private fields, expose behavior via methods.
- **Inheritance**: a class reuses another's members with `extends`. Java supports single class inheritance but multiple interface implementation.
- **Polymorphism**: compile-time (method overloading) and runtime (method overriding, resolved by dynamic dispatch).
- **Abstraction**: expose what an object does, hide how, using abstract classes and interfaces.

**Abstract class vs interface**

| Aspect | Abstract class | Interface |
|---|---|---|
| State | Can have instance fields | Only constants (`public static final`) |
| Constructors | Yes | No |
| Inheritance | Single | Multiple |
| Methods | Abstract and concrete | Abstract, `default`, `static`, `private` |
| Use when | Sharing code among related classes | Defining a capability or contract |

**Access modifiers**: `private` (class), package-private (default, same package), `protected` (package plus subclasses), `public` (everywhere).

**Important keywords**

- `final`: variable can't be reassigned, method can't be overridden, class can't be extended.
- `static`: belongs to the class, not an instance.
- `this` / `super`: refer to the current instance / the parent class.

## 3. Memory Management and the JVM

**Memory areas**

- **Heap**: all objects and arrays; shared across threads; garbage collected. Divided into Young (Eden, Survivor S0/S1) and Old generations.
- **Stack**: one per thread; holds frames with local variables and partial results.
- **Metaspace** (Java 8+): class metadata; replaced PermGen and uses native memory.
- **PC register** and **native method stack**: per-thread bookkeeping.

**Garbage collection.** Objects are eligible for collection when no live reference reaches them (reachability from GC roots). Common collectors:

- **Serial / Parallel**: simple, throughput-oriented.
- **G1** (default since Java 9): region-based, balances pause time and throughput.
- **ZGC / Shenandoah**: very low pause times, suited to large heaps.

Typical flow: new objects go to Eden; survivors of minor GCs move between survivor spaces and are eventually promoted to the Old generation; a major/mixed GC cleans the Old generation.

**Reference types**: strong (default), soft (cleared under memory pressure, good for caches), weak (cleared at next GC, used by `WeakHashMap`), phantom (post-finalization cleanup hooks).

**Common memory problems**: `OutOfMemoryError` (heap, metaspace, or native), `StackOverflowError` (deep recursion), and leaks caused by static collections, unclosed resources, or listeners that are never removed.

## 4. Collections Framework

**Hierarchy**

- `Collection` → `List`, `Set`, `Queue`/`Deque`
- `Map` (separate hierarchy)

**Choosing an implementation**

| Need | Use | Notes |
|---|---|---|
| Indexed list, fast reads | `ArrayList` | O(1) get, amortized O(1) add at end |
| Frequent insert/remove at ends | `ArrayDeque` / `LinkedList` | `ArrayDeque` is usually faster |
| Unique elements, no order | `HashSet` | O(1) average |
| Unique, insertion order | `LinkedHashSet` | |
| Unique, sorted | `TreeSet` | O(log n), red-black tree |
| Key-value lookup | `HashMap` | O(1) average, allows one null key |
| Key-value, sorted keys | `TreeMap` | O(log n) |
| Concurrent key-value | `ConcurrentHashMap` | No null keys/values |
| Priority ordering | `PriorityQueue` | Binary heap |

**How HashMap works.** The key's `hashCode()` is spread and masked to pick a bucket. Collisions are stored in a linked list; since Java 8, a bucket converts to a balanced tree when it exceeds 8 entries (and the table is at least 64). Default capacity is 16 and load factor 0.75; when the size exceeds capacity × load factor, the table doubles and entries are rehashed.

**equals/hashCode contract**: equal objects must have equal hash codes. Violating it breaks hash-based collections. Use immutable keys.

## 5. Generics

Generics provide compile-time type safety and remove the need for casts.

```java
public class Box<T extends Comparable<T>> {
    private T value;
    public Box(T value) { this.value = value; }
    public boolean isGreaterThan(Box<T> other) {
        return value.compareTo(other.value) > 0;
    }
}
```

- **Type erasure**: generic type information is removed at compile time, so `List<String>` and `List<Integer>` are the same class at runtime. You can't do `new T()` or `instanceof List<String>`.
- **Wildcards**: `? extends T` (read-only producer), `? super T` (write-only consumer). Remember **PECS**: Producer Extends, Consumer Super.

## 6. Exception Handling

- `Throwable` → `Error` (don't catch) and `Exception`.
- **Checked exceptions** (e.g., `IOException`) must be caught or declared. **Unchecked** (`RuntimeException` subclasses) need not be.
- Use **try-with-resources** for anything implementing `AutoCloseable`:

```java
try (BufferedReader br = new BufferedReader(new FileReader(path))) {
    return br.readLine();
} catch (IOException e) {
    throw new UncheckedIOException(e);
}
```

Best practices: catch specific exceptions, never swallow them silently, preserve the cause when rethrowing, and don't use exceptions for normal control flow.

## 7. Multithreading and Concurrency

**Creating threads**: implement `Runnable`/`Callable` and submit to an `ExecutorService` rather than managing raw `Thread` objects.

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
Future<Integer> f = pool.submit(() -> compute());
int result = f.get();
pool.shutdown();
```

**Thread lifecycle**: NEW → RUNNABLE → (BLOCKED / WAITING / TIMED_WAITING) → TERMINATED.

**Synchronization tools**

- `synchronized`: intrinsic lock on a monitor; guarantees mutual exclusion and visibility.
- `volatile`: guarantees visibility and ordering of a variable, but not atomicity of compound actions like `count++`.
- `java.util.concurrent.locks.ReentrantLock`: explicit locking with `tryLock`, timeouts, and fairness.
- **Atomics** (`AtomicInteger`, `LongAdder`): lock-free updates via compare-and-swap.
- **Utilities**: `CountDownLatch`, `CyclicBarrier`, `Semaphore`, `BlockingQueue`.

**Java Memory Model.** Defines *happens-before* relationships that guarantee when one thread's writes are visible to another (e.g., unlock happens-before a later lock of the same monitor; a volatile write happens-before a later read).

**Common hazards**: race conditions, deadlock (circular lock waiting), livelock, starvation.

**CompletableFuture** supports asynchronous pipelines:

```java
CompletableFuture.supplyAsync(() -> fetchUser(id))
    .thenApply(User::getEmail)
    .thenAccept(System.out::println)
    .exceptionally(ex -> { log(ex); return null; });
```

**Virtual threads** (final in Java 21): lightweight threads managed by the JVM, ideal for large numbers of blocking I/O tasks. Create with `Executors.newVirtualThreadPerTaskExecutor()`.

## 8. Modern Java Features (8 to 21)

- **Lambdas and functional interfaces** (Java 8): `Function`, `Predicate`, `Consumer`, `Supplier`.
- **Streams**: declarative pipelines over data.

```java
List<String> names = employees.stream()
    .filter(e -> e.getSalary() > 50_000)
    .map(Employee::getName)
    .sorted()
    .collect(Collectors.toList());
```

- **Optional**: a container to model absence of a value; use as a return type, not for fields or parameters.
- **var** (10): local variable type inference.
- **Records** (16): concise immutable data carriers: `record Point(int x, int y) {}`.
- **Sealed classes** (17): restrict which classes may extend a type.
- **Switch expressions and pattern matching** (14 to 21):

```java
String label = switch (shape) {
    case Circle c -> "circle r=" + c.radius();
    case Square s -> "square";
    default -> "unknown";
};
```

- **Text blocks** (15): multi-line strings with `"""`.

## 9. Design Principles and Patterns

**SOLID**

- **S**ingle Responsibility: a class has one reason to change.
- **O**pen/Closed: open for extension, closed for modification.
- **L**iskov Substitution: subtypes must be usable wherever the base type is.
- **I**nterface Segregation: prefer small, focused interfaces.
- **D**ependency Inversion: depend on abstractions, not concretions.

**Frequently used patterns**: Singleton, Factory, Builder, Strategy, Observer, Decorator, Adapter, Proxy.

Thread-safe Singleton using an enum:

```java
public enum Config {
    INSTANCE;
    public String get(String key) { /* ... */ return null; }
}
```

## 10. Spring Boot Essentials

Most Java jobs involve Spring. Core ideas:

- **Inversion of Control / Dependency Injection**: the container creates and wires beans. Prefer constructor injection.
- **Auto-configuration**: Boot configures beans based on the classpath and properties.
- **Key annotations**: `@SpringBootApplication`, `@RestController`, `@Service`, `@Repository`, `@Autowired`, `@Transactional`, `@Configuration`, `@Bean`.
- **Bean scopes**: singleton (default), prototype, request, session.
- **Spring Data JPA**: repositories with derived queries; `@Transactional` demarcates transaction boundaries (note it works through proxies, so self-invocation bypasses it).

```java
@RestController
@RequestMapping("/api/users")
class UserController {
    private final UserService service;
    UserController(UserService service) { this.service = service; }

    @GetMapping("/{id}")
    ResponseEntity<User> get(@PathVariable Long id) {
        return ResponseEntity.ok(service.find(id));
    }
}
```

## 11. Testing and Tooling

- **Build tools**: Maven (`pom.xml`) and Gradle.
- **Testing**: JUnit 5, Mockito for mocking, Testcontainers for integration tests.
- **Profiling and diagnostics**: `jstack` (thread dumps), `jmap` (heap dumps), `jcmd`, VisualVM, Java Flight Recorder.
- **Useful JVM flags**: `-Xms` / `-Xmx` (heap size), `-XX:+UseG1GC`, `-XX:+HeapDumpOnOutOfMemoryError`.

## Part 2: Interview Questions and Answers

## Core Java (Beginner)

**Q1. What is the difference between JDK, JRE, and JVM?**
The JVM runs bytecode. The JRE bundles the JVM with standard libraries. The JDK adds development tools like the compiler on top of the JRE.

**Q2. Why are Strings immutable in Java?**
Immutability enables the String Pool (safe sharing of literals), makes strings thread-safe, allows hash code caching (good for map keys), and improves security since values like file paths and class names can't be altered after validation.

**Q3. What is the difference between `==` and `.equals()`?**
`==` compares primitive values or object references (identity). `.equals()` compares logical content when overridden, as in `String` and wrapper classes.

**Q4. What is the difference between `String`, `StringBuilder`, and `StringBuffer`?**
`String` is immutable. `StringBuilder` is mutable and not thread-safe (fast). `StringBuffer` is mutable and synchronized (slower). Use `StringBuilder` for building strings in loops within a single thread.

**Q5. What is the difference between method overloading and overriding?**
Overloading: same method name, different parameters, same class, resolved at compile time. Overriding: a subclass redefines an inherited method with the same signature, resolved at runtime.

**Q6. Can we override static or private methods?**
No. Static methods are hidden, not overridden. Private methods aren't visible to subclasses.

**Q7. What is the difference between an abstract class and an interface?**
See the table in Section 2. In short: use an abstract class to share state and code among closely related types, and an interface to define a capability that unrelated classes can implement.

**Q8. What are wrapper classes, autoboxing, and unboxing?**
Wrappers (`Integer`, `Double`, etc.) represent primitives as objects. Autoboxing converts primitive to wrapper automatically; unboxing does the reverse. A pitfall: unboxing a `null` throws `NullPointerException`, and `Integer` values outside -128 to 127 aren't cached, so `==` can give surprising results.

**Q9. What does `static` mean?**
A static member belongs to the class rather than an instance. Static blocks run once when the class is initialized. Static methods can't access instance members directly.

**Q10. What is the `final` keyword used for?**
Final variables can't be reassigned, final methods can't be overridden, and final classes can't be subclassed. Note that a final reference can still point to a mutable object.

## Collections

**Q11. How does `HashMap` work internally?**
It hashes the key to find a bucket, then uses `equals()` to find the exact entry in that bucket. Collisions form a linked list, converted to a red-black tree when a bucket grows past 8 entries (Java 8+). The table resizes (doubles) when the load factor of 0.75 is exceeded.

**Q12. What is the difference between `HashMap` and `Hashtable`?**
`Hashtable` is legacy, synchronized, and disallows null keys and values. `HashMap` is unsynchronized and allows one null key and multiple null values. For concurrency, use `ConcurrentHashMap`.

**Q13. How does `ConcurrentHashMap` achieve thread safety?**
Since Java 8, it uses CAS operations for empty buckets and synchronizes on the first node of a bucket for updates, so locking is fine-grained and reads are mostly lock-free.

**Q14. `ArrayList` vs `LinkedList`?**
`ArrayList` is backed by an array: fast random access, slower mid-list inserts. `LinkedList` is a doubly linked list: fast insert/remove at known nodes but slow indexed access and higher memory overhead. In practice `ArrayList` wins in most workloads.

**Q15. What is the difference between fail-fast and fail-safe iterators?**
Fail-fast iterators (`ArrayList`, `HashMap`) throw `ConcurrentModificationException` if the collection is structurally modified during iteration. Fail-safe/weakly consistent iterators (`CopyOnWriteArrayList`, `ConcurrentHashMap`) work on a snapshot or tolerate concurrent changes.

**Q16. `Comparable` vs `Comparator`?**
`Comparable` defines a class's natural ordering via `compareTo` (one ordering). `Comparator` defines external, custom orderings via `compare` (many orderings), e.g. `Comparator.comparing(Employee::getSalary).reversed()`.

**Q17. Why must you override `hashCode()` when you override `equals()`?**
Hash-based collections rely on equal objects having equal hash codes. Without it, two logically equal keys may land in different buckets and lookups fail.

**Q18. How do you make a collection immutable?**
Use `List.of(...)`, `Set.of(...)`, `Map.of(...)` (Java 9+), or `Collections.unmodifiableList(...)` (a read-only view, not a copy).

## Exceptions

**Q19. Checked vs unchecked exceptions?**
Checked exceptions are verified at compile time and must be handled or declared (`IOException`). Unchecked exceptions extend `RuntimeException` and typically indicate programming errors (`NullPointerException`).

**Q20. Does `finally` always execute?**
Almost always. It doesn't run if the JVM exits (`System.exit`), the thread is killed, or the JVM crashes. A `return` inside `finally` overrides one in `try`, which is considered bad practice.

**Q21. What is try-with-resources?**
Syntax that automatically closes resources implementing `AutoCloseable` at the end of the block, even on exceptions. Suppressed exceptions from `close()` are attached to the primary exception.

**Q22. `throw` vs `throws`?**
`throw` actually raises an exception instance. `throws` declares in a method signature that it may propagate certain checked exceptions.

## Multithreading

**Q23. `synchronized` vs `volatile`?**
`synchronized` provides mutual exclusion and visibility. `volatile` provides only visibility and ordering for a single variable; it does not make `count++` atomic.

**Q24. What is a deadlock and how do you prevent it?**
Two or more threads wait forever for locks held by each other. Prevent it by acquiring locks in a consistent global order, using `tryLock` with timeouts, minimizing lock scope, and avoiding nested locks where possible. Detect it with `jstack`.

**Q25. `wait()` vs `sleep()`?**
`wait()` is an `Object` method that releases the monitor and waits for `notify()`. `sleep()` is a `Thread` method that pauses without releasing any locks.

**Q26. What is the difference between `Runnable` and `Callable`?**
`Runnable.run()` returns nothing and can't throw checked exceptions. `Callable.call()` returns a value and may throw checked exceptions; results are retrieved through a `Future`.

**Q27. How does a thread pool work and how do you size it?**
Worker threads pull tasks from a queue, avoiding the cost of creating threads per task. For CPU-bound work, size is roughly the number of cores; for I/O-bound work it can be larger (cores × (1 + wait time / compute time)). Prefer constructing `ThreadPoolExecutor` explicitly with a bounded queue and a rejection policy instead of unbounded `Executors` factory defaults.

**Q28. What is `ThreadLocal`?**
It gives each thread its own copy of a variable. Always call `remove()` in pooled threads to avoid leaks and stale data.

**Q29. What are virtual threads?**
Lightweight JVM-managed threads (Java 21) that make blocking code scale to hundreds of thousands of concurrent tasks. They're best for I/O-bound workloads, not CPU-bound ones, and you shouldn't pool them.

**Q30. What is the Java Memory Model's happens-before relationship?**
A guarantee that if action A happens-before action B, then A's effects are visible to B. Examples: a monitor unlock before a subsequent lock, a volatile write before a subsequent read, and `Thread.start()` before actions in the started thread.

## JVM and Memory

**Q31. How does garbage collection work?**
The GC finds objects unreachable from GC roots (thread stacks, static fields) and reclaims them. Generational collectors exploit the fact that most objects die young: minor GCs clean the young generation frequently, while the old generation is collected less often.

**Q32. Stack vs heap?**
The stack stores method frames, primitives, and references, one per thread, with automatic cleanup on method exit. The heap stores objects, is shared across threads, and is managed by the GC.

**Q33. Can you force garbage collection?**
No. `System.gc()` is only a hint, and the JVM may ignore it.

**Q34. What causes `OutOfMemoryError` and how do you debug it?**
Causes include memory leaks, oversized caches, loading huge datasets, or too small a heap. Enable `-XX:+HeapDumpOnOutOfMemoryError`, then analyze the dump with Eclipse MAT or VisualVM to find what's retaining objects.

**Q35. What are class loaders?**
They load classes into the JVM on demand. The hierarchy is Bootstrap → Platform → Application, using parent delegation: a loader asks its parent first before loading a class itself.

**Q36. What is the JIT compiler?**
The Just-In-Time compiler compiles frequently executed ("hot") bytecode to native code at runtime, applying optimizations like inlining, which is why Java performance improves after warm-up.

## Java 8+ Features

**Q37. What is a functional interface?**
An interface with exactly one abstract method (optionally annotated `@FunctionalInterface`), usable as the target type for lambdas and method references.

**Q38. `map()` vs `flatMap()` in streams?**
`map` transforms each element one-to-one. `flatMap` transforms each element into a stream and flattens the results into one stream (one-to-many).

**Q39. Intermediate vs terminal stream operations?**
Intermediate operations (`filter`, `map`, `sorted`) are lazy and return a stream. Terminal operations (`collect`, `forEach`, `count`) trigger processing and consume the stream.

**Q40. When should you use parallel streams?**
Only for large, CPU-bound, stateless, non-blocking workloads over splittable sources. They share the common ForkJoinPool, so blocking operations or small data sets usually make them slower.

**Q41. What is `Optional` and how should it be used?**
A container that may or may not hold a value. Use `map`, `orElse`, `orElseGet`, `orElseThrow` instead of calling `get()` blindly. Avoid it for fields, method parameters, and collections.

**Q42. What are records, and how do they differ from regular classes?**
Records are concise, shallowly immutable data classes that auto-generate the constructor, accessors, `equals`, `hashCode`, and `toString`. They can't extend other classes or declare instance fields beyond their components.

**Q43. What are default methods in interfaces?**
Methods with a body in an interface, added in Java 8 so interfaces can evolve without breaking implementers. If two interfaces provide conflicting defaults, the class must override and resolve the conflict explicitly.

## Design and Patterns

**Q44. Explain the SOLID principles briefly.**
See Section 9. Be ready to give a concrete example for each, such as Dependency Inversion via injecting an interface-typed repository into a service.

**Q45. How do you implement a thread-safe Singleton?**
The simplest robust way is a single-element enum. Alternatives are the initialization-on-demand holder idiom or double-checked locking with a `volatile` instance field.

**Q46. What is the Builder pattern and when do you use it?**
It constructs complex objects step by step, avoiding telescoping constructors and allowing optional parameters and immutable results (e.g., Lombok `@Builder`, `StringBuilder`).

**Q47. How would you make a class immutable?**
Make the class `final`, make all fields `private final`, provide no setters, initialize via the constructor, and defensively copy any mutable components both on input and output.

## Spring and Backend

**Q48. What is Dependency Injection and why use constructor injection?**
DI lets the container supply an object's dependencies rather than the object creating them. Constructor injection makes dependencies explicit and required, supports `final` fields, and makes unit testing easy without a container.

**Q49. What happens when a Spring Boot application starts?**
`SpringApplication.run` creates the application context, performs component scanning and auto-configuration based on the classpath, instantiates and wires beans, and starts the embedded server (Tomcat by default).

**Q50. How does `@Transactional` work and what are its pitfalls?**
Spring wraps the bean in a proxy that begins and commits/rolls back a transaction around the method. Pitfalls: self-invocation within the same class bypasses the proxy; by default only unchecked exceptions trigger rollback; and it only applies to public methods called through the proxy.

**Q51. What is the N+1 query problem in JPA/Hibernate?**
Loading N parent entities and then lazily triggering one extra query per parent to fetch its children, producing N+1 queries. Fix with `JOIN FETCH`, entity graphs, or batch fetching.

**Q52. REST: PUT vs PATCH vs POST?**
POST creates a resource (not idempotent). PUT replaces a resource entirely (idempotent). PATCH partially updates a resource.

**Q53. How would you handle exceptions globally in a Spring REST API?**
Use `@RestControllerAdvice` with `@ExceptionHandler` methods that map exceptions to consistent error responses and HTTP status codes.

## Scenario-Based Questions

**Q54. Your application's response time suddenly degrades in production. How do you investigate?**
Check metrics and logs first (CPU, memory, GC pauses, thread count, DB latency). Take thread dumps (`jstack`) to find blocked or busy threads, review GC logs for long pauses, inspect slow queries and connection pool exhaustion, and compare against recent deployments. Fix the root cause, then add monitoring or alerts so it's caught earlier.

**Q55. How would you debug a memory leak?**
Observe heap usage trending upward after full GCs, capture a heap dump, and use a tool like Eclipse MAT to find the dominator tree and the GC root paths that retain suspicious objects. Common culprits are static collections, unbounded caches, unclosed resources, and `ThreadLocal` misuse.

**Q56. How would you design a thread-safe cache with expiry?**
Use `ConcurrentHashMap` to store entries with timestamps, use `computeIfAbsent` for atomic loading, and evict via a scheduled executor or lazily on access. In production, prefer a proven library such as Caffeine, which offers size limits, expiry, and statistics.

## Coding Questions to Practice

- Reverse a string and check whether it is a palindrome.
- Find the first non-repeating character in a string.
- Detect a cycle in a linked list (Floyd's algorithm).
- Implement an LRU cache using `LinkedHashMap` (override `removeEldestEntry`).
- Producer-consumer with `BlockingQueue`.
- Group a list of employees by department and compute the average salary using streams.
- Implement a custom immutable class with a mutable `Date` field.
- Print odd and even numbers alternately using two threads.

Example: LRU cache

```java
class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    LRUCache(int capacity) {
        super(capacity, 0.75f, true); // access order
        this.capacity = capacity;
    }
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

## Preparation Tips

- Be able to explain concepts in your own words and back them with a short code example.
- For experienced roles, expect depth on concurrency, JVM tuning, system design, and trade-offs.
- Know your own projects thoroughly: architecture, bottlenecks you solved, and decisions you'd change.
- Practice writing code without an IDE, and talk through your reasoning aloud.
- Check which Java LTS version (17 or 21) the target company uses and review its features.
