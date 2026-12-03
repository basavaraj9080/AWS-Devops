# **JVM Memory Management – Complete Explanation for Java Interviews**

JVM (Java Virtual Machine) Memory is one of the most important topics for a Senior Java Backend Engineer interview, especially when discussing Java performance, garbage collection, memory leaks, and OutOfMemoryError.

Let's understand it from basics to advanced level with practical examples and interview questions.

## **1. What is JVM Memory?**

JVM Memory is the memory allocated by the Java Virtual Machine to execute Java applications.

When you run a Java application, JVM divides memory into different runtime data areas.

These memory areas help JVM manage:

- Objects and their lifecycle.
- Method execution.
- Local variables.
- Class information.
- Thread execution.
- Garbage collection.

[Java Memory Management - Complete explanation](https://images.openai.com/static-rsc-4/cr1sXHdfUlwJhCeSw_8kxrx7OlAgOU_1xA_FA33fcqPllwT5iR3KBtbFknGpYHydk7Y-ke9HYijglQr2ACXTDqYwCUKDETwy6ma4rREILLv75UpX6Y0DujmMaviimD3Foe594n8iEpoV7ojD2VFiuEVH0-XG4McN2auOz9WTz-w?purpose=inline)

[sanjaydev.tech](https://sanjaydev.tech/blog/java-memory-management-complete-explanation?utm_source=chatgpt.com)

## **2. JVM Memory Architecture**

JVM memory is divided into two major categories:

**JVM Runtime Memory**

**Shared among threads**

Heap Memory

Method Area

**Per-thread memory**

Java Stack

PC Register

Native Method Stack

Conceptual classification of JVM runtime data areas.

Let's understand each component.

## **3. Heap Memory**

Very important for interviews

Heap is the memory area where Java objects and arrays are generally allocated.

It is:

- Shared among all application threads.
- Created when JVM starts.
- Managed by Garbage Collector (GC).
- Configurable using JVM arguments.

Example:

```
public class Employee {
    int id;
    String name;

    public static void main(String[] args) {
        Employee emp = new Employee();

        emp.id = 101;
        emp.name = "Basavaraj";
    }
}
```

What happens internally?

1. `new Employee()` creates an Employee object on the heap.
2. `emp` is a local reference variable stored in the main thread's stack frame.
3. The reference points to the Employee object in heap memory.
4. When the object becomes unreachable, it becomes eligible for garbage collection.

### **Heap memory structure**

Traditionally, the heap is explained using these generations:

[How Garbage Collection Works in Java | Uppalapati Naga Vimala posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/-3CxskRQ-gRMvCqkvaFHNccPpqewSYfeh89HAT0eeewdV5U60cCHSJ586__Jl5tKB4vhn0aQQH4S98EL-wBf8QzrbvDgZxiwetV5a5hhG_FtMTqX4Kktz48cHP5kZpvaT4oPaYJtCidcp6wwt_ndUxWkf2ds3NDNbeR-5GP__Ig?purpose=inline)

[linkedin.com](https://www.linkedin.com/feed/update/urn%3Ali%3Aactivity%3A7392491979718221825/?utm_source=chatgpt.com)

| Memory area    | Purpose                                               |
| -------------- | ----------------------------------------------------- |
| Eden Space     | Most new objects are initially allocated here         |
| Survivor S0    | Holds objects surviving garbage collection            |
| Survivor S1    | Alternate survivor space                              |
| Old Generation | Holds objects that survive long enough to be promoted |

**Example:**

```
public class Test {
    public static void main(String[] args) {
        Employee emp = new Employee();

        emp = null;
    }
}
```

The Employee object becomes eligible for garbage collection if no other references point to it.

Important: Garbage collection does not necessarily happen immediately.

## **4. Stack Memory**

Each Java thread has its own JVM stack.

Stack memory stores:

- Local primitive variables.
- Object references.
- Method call frames.
- Intermediate execution information.

Example:

```
public class StackExample {

    public static void main(String[] args) {
        int a = 10;
        int b = 20;

        calculate(a, b);
    }

    static void calculate(int x, int y) {
        int result = x + y;
    }
}
```

When `main()` executes:

- JVM creates a stack frame for `main()`.
- Variables `a` and `b` are stored in that frame.
- When `calculate()` is called, another stack frame is created.
- When `calculate()` finishes, its frame is removed.
- When `main()` finishes, its frame is removed.

[PPT - Under the Hood: The Java Virtual Machine II PowerPoint Presentation - ID:5641530](https://images.openai.com/static-rsc-4/tMyZF0tOKxU93Y37hZMD8FwLrwUim5gPmgrSgPzQbqPF2t1K7sJX-nBzWs4QV1zvZJlIXP_bnRg3W-xOegaxvK3MnLP2Tm_DCdRI2nJj0oZWxs0e2TZiIy_k2R5MnySIzqYANq0-DJb4N9GsgeOMZDBbBjQXsyIjmUFknKyUgIU?purpose=inline)

[slideserve.com](https://www.slideserve.com/chaela/under-the-hood-the-java-virtual-machine-ii?utm_source=chatgpt.com)

### **Important interview question**

**Q: Are objects stored in stack or heap?**

Answer:

Objects are generally allocated in heap memory, while references to those objects may be stored in stack frames.

However, JVM optimizations such as escape analysis and scalar replacement can eliminate some object allocations or avoid actual heap allocation.

### **StackOverflowError example**

```
public class Test {
    public static void main(String[] args) {
        call();
    }

    static void call() {
        call();
    }
}
```

This creates infinite recursive method calls.

Eventually, stack memory gets exhausted.

Result:

```
java.lang.StackOverflowError
```

## **5. Method Area (Metaspace)**

Method Area is a logical JVM runtime memory area shared among threads.

It stores class-level information, such as:

- Class metadata.
- Method metadata.
- Runtime constant pool.
- Field information.
- Method bytecode.

In HotSpot JVM, class metadata is stored in **Metaspace**.

Before Java 8, HotSpot used Permanent Generation (PermGen).

From Java 8 onwards, PermGen was replaced by Metaspace.

| PermGen                          | Metaspace                                                    |
| -------------------------------- | ------------------------------------------------------------ |
| Used until Java 7                | Introduced in Java 8                                         |
| Part of JVM heap                 | Uses native memory                                           |
| Fixed or configured maximum size | Can grow based on available native memory, subject to limits |
| Stored class metadata            | Stores class metadata                                        |

Example:

```
public class Employee {
    int id;

    void display() {
        System.out.println(id);
    }
}
```

When JVM loads Employee.class, its class metadata is maintained in Metaspace in HotSpot JVM.

Useful JVM argument:

```
-XX:MaxMetaspaceSize=256m
```

## **6. PC Register (Program Counter)**

Each JVM thread has its own PC Register.

It stores the address or position of the current JVM instruction being executed.

Example:

```
public class Test {
    public static void main(String[] args) {
        int a = 10;
        int b = 20;
        int c = a + b;
    }
}
```

The PC Register helps track which bytecode instruction the current thread should execute next.

**Interview answer:** Each thread has its own PC Register because multiple threads can execute different instructions simultaneously.

## **7. Native Method Stack**

Native Method Stack supports native methods written in languages such as C and C++.

Java interacts with native code using JNI (Java Native Interface).

Example:

```
public class Test {
    public static void main(String[] args) {
        System.out.println(
            Thread.currentThread().getName()
        );
    }
}
```

Native method execution may involve native stack frames.

## **8. JVM Memory: Complete Comparison**

| Memory area         | Shared or per-thread? | Stores                            |
| ------------------- | --------------------- | --------------------------------- |
| Heap                | Shared                | Objects and arrays                |
| Stack               | Per-thread            | Method frames and local variables |
| Method Area         | Shared                | Class metadata                    |
| PC Register         | Per-thread            | Current instruction position      |
| Native Method Stack | Per-thread            | Native method execution           |

## **9. What is Garbage Collection?**

Garbage Collection is the JVM process of identifying and reclaiming heap memory occupied by objects that are no longer reachable.

Example:

```
public class GCExample {
    public static void main(String[] args) {

        Employee emp = new Employee();

        emp = null;

        System.gc();
    }
}
```

Here:

- Employee object is created in heap.
- Reference is assigned `null`.
- The object becomes eligible for GC if no other references exist.
- `System.gc()` requests garbage collection, but JVM does not guarantee immediate execution.

### **Garbage Collection process**

[How Garbage Collection Works in Java (JVM Internals — Part 2) | by Istiyak Ahamed Milon | Medium](https://images.openai.com/static-rsc-4/S6bkVKZQcZHvBCmcSCSReu8tknrPF1qH9__D3O2WD7Lcuu5y6694KgJokXuFYShfYIejVwr7MHFJdwKsA4gzas_zJ-rLL6MnEjR7XRFPBT5xuS26vyx1IWP30LgNm39iiLKwRBGQJXp2_NZEgpJuaIsNGm0aLiF5wC2l5fi9ABU?purpose=inline)

[medium.com](https://medium.com/%40milon.istiyak/how-garbage-collection-works-in-java-jvm-internals-part-2-83221d864ec1?utm_source=chatgpt.com)

Common GC phases and techniques include:

1. Mark: Identify reachable objects.
2. Sweep: Reclaim memory occupied by unreachable objects.
3. Compact: Reduce fragmentation by moving surviving objects where supported.

Common garbage collectors:

| Garbage Collector | Purpose                                |
| ----------------- | -------------------------------------- |
| Serial GC         | Small applications, single-threaded GC |
| Parallel GC       | Throughput-focused applications        |
| G1 GC             | Balanced throughput and pause times    |
| ZGC               | Very low pause-time applications       |
| Shenandoah        | Low-pause garbage collection           |

## **10. JVM Memory Configuration**

As a Senior Java Engineer, you should know these JVM arguments.

| JVM argument                | Purpose                        |
| --------------------------- | ------------------------------ |
| `-Xms512m`                  | Initial heap size              |
| `-Xmx2g`                    | Maximum heap size              |
| `-Xss1m`                    | Thread stack size              |
| `-XX:MetaspaceSize=128m`    | Initial Metaspace GC threshold |
| `-XX:MaxMetaspaceSize=256m` | Maximum Metaspace size         |
| `-XX:+UseG1GC`              | Enable G1 Garbage Collector    |

Example:

```
java \
-Xms512m \
-Xmx2g \
-Xss1m \
-XX:MaxMetaspaceSize=256m \
-XX:+UseG1GC \
-jar application.jar
```

Note: Heap, Metaspace, thread stacks, code cache, direct buffers and other native allocations all contribute to the JVM process's memory consumption. `-Xmx` is not the total JVM memory limit.

## **11. Important JVM Memory Errors**

These are frequently asked in senior-level interviews.

| Error                                            | Reason                     | Example                      |
| ------------------------------------------------ | -------------------------- | ---------------------------- |
| OutOfMemoryError: Java heap space                | Heap exhausted             | Creating too many objects    |
| StackOverflowError                               | Stack exhausted            | Infinite recursion           |
| OutOfMemoryError: Metaspace                      | Metaspace limit reached    | Excessive class loading      |
| OutOfMemoryError: unable to create native thread | Native resources exhausted | Too many threads             |
| Direct buffer memory                             | Direct memory exhausted    | Excessive direct ByteBuffers |

### **Scenario: Production application is getting OutOfMemoryError. What will you do?**

A strong senior-level answer:

1. Check application logs and identify the exact OutOfMemoryError.
2. Check heap usage and GC logs.
3. Capture a heap dump.
4. Analyze the heap dump using Eclipse MAT or VisualVM.
5. Identify objects consuming excessive memory.
6. Check for memory leaks, static collections, caches and unclosed resources.
7. Fix the root cause and validate memory usage under load.

Useful commands:

```
jcmd <pid> GC.heap_info

jcmd <pid> GC.class_histogram

jcmd <pid> GC.heap_dump /tmp/heapdump.hprof
```

For production applications, capture heap dumps carefully because they can be large and may temporarily affect application performance.

# **12. Senior Java Interview Questions**

These are the questions I recommend mastering for your Senior Java Engineer interviews.

**10 essential interview questions**

10/10 reviewed

1\. What is the difference between Heap and Stack memory?ANSWERHeap is shared among threads and generally stores objects. Each thread has its own stack containing method frames, local variables and references.

2\. Where are String objects stored?ANSWERString objects are generally allocated on the heap. String literals are managed through the String Pool, which is also on the heap in modern HotSpot JVMs.

3\. What happens when heap memory is full?ANSWERJVM attempts garbage collection. If sufficient memory cannot be reclaimed and allocation cannot proceed, it may throw OutOfMemoryError: Java heap space.

4\. What is the difference between PermGen and Metaspace?ANSWERPermGen was used in HotSpot through Java 7. Java 8 replaced it with Metaspace, which uses native memory for class metadata.

5\. Can we increase Stack memory?ANSWERYes. Use -Xss, for example -Xss2m, to configure the per-thread Java stack size.

6\. What is a memory leak in Java?ANSWERA memory leak occurs when objects are no longer needed but remain reachable, preventing garbage collection.

7\. What is the difference between System.gc() and Runtime.gc()?ANSWERBoth request garbage collection. Neither guarantees that GC will run immediately.

8\. Does garbage collection clean Stack memory?ANSWERStack frames are removed automatically as methods return. Garbage collection primarily manages heap objects.

9\. What is escape analysis?ANSWERA JIT optimization that determines whether an object escapes a method or thread, enabling optimizations such as scalar replacement and lock elimination.

10\. What is the difference between heap memory and native memory?ANSWERHeap is the JVM-managed object allocation area. Native memory includes Metaspace, thread stacks, direct buffers, code cache and other JVM or native allocations.

## **13. Practical learning exercise**

Try this example to understand heap and stack together:

```
public class MemoryDemo {

    public static void main(String[] args) {

        int number = 100;

        Employee emp = new Employee();

        emp.id = 101;

        process(emp);
    }

    static void process(Employee employee) {

        int salary = 50000;

        System.out.println(employee.id);
    }
}

class Employee {
    int id;
}
```

Try to explain:

1. Where is `number` stored?
2. Where is `emp` stored?
3. Where is the Employee object stored?
4. Where is `salary` stored?
5. What happens to the `process()` stack frame after method execution?

## **My recommended learning order**

For your 9.8 years of Java experience and Senior Java Engineer with AWS target, study JVM in this sequence:

| Day   | Topic                                        |
| ----- | -------------------------------------------- |
| Day 1 | JVM architecture, Heap and Stack             |
| Day 2 | Metaspace, Class Loading and PC Register     |
| Day 3 | Garbage Collection and GC algorithms         |
| Day 4 | Memory leaks, heap dumps and troubleshooting |
| Day 5 | JVM tuning and production scenarios          |

**My recommendation:** Don't just memorize the memory areas. Be able to explain what happens internally when a Spring Boot REST API receives a request, creates objects, invokes methods, processes data and eventually makes objects eligible for garbage collection.

That is the kind of explanation expected from a Senior Java Backend Engineer.
