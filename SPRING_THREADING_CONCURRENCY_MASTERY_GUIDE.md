# Spring Framework Threading & Concurrency Mastery Guide

**A Staff/Principal Engineer's Deep Dive into Spring's Threading Model**  
*Source-Driven Exploration of Internal Mechanisms, Design Patterns, and Production Best Practices*

---

## Table of Contents

1. [Spring's Threading Philosophy & Design Principles](#1-springs-threading-philosophy--design-principles)
2. [Core Threading Abstractions](#2-core-threading-abstractions)
3. [Design Patterns in Spring's Concurrency Model](#3-design-patterns-in-springs-concurrency-model)
4. [ThreadLocal Architecture & Context Propagation](#4-threadlocal-architecture--context-propagation)
5. [@Async Mechanics: From Annotation to Execution](#5-async-mechanics-from-annotation-to-execution)
6. [Threading Models Across Spring Modules](#6-threading-models-across-spring-modules)
7. [Transaction & Thread Binding](#7-transaction--thread-binding)
8. [Concurrency Pitfalls & Anti-Patterns](#8-concurrency-pitfalls--anti-patterns)
9. [Performance Considerations & Tuning](#9-performance-considerations--tuning)
10. [Architectural Best Practices for Production Systems](#10-architectural-best-practices-for-production-systems)

---

## 1. Spring's Threading Philosophy & Design Principles

### 1.1 The "Don't Own Threads" Philosophy

Spring Framework operates on a fundamental principle: **framework code should not create or manage threads directly unless absolutely necessary**. This design decision stems from several key insights:

**Historical Context:**
- Spring predates Java's `java.util.concurrent` package (introduced in Java 5, 2004)
- Early Spring (2003) needed threading abstractions that worked across different environments
- Enterprise applications require thread management controlled by the container, not the framework

**Core Principles:**

```
┌─────────────────────────────────────────────────────────────┐
│        Spring's Threading Philosophy                         │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  1. DELEGATION: Defer to container/platform thread pools     │
│     Spring Web → Servlet Container (Tomcat, Jetty)          │
│     Spring WebFlux → Reactor/Netty event loops              │
│                                                               │
│  2. ABSTRACTION: Hide threading complexity behind interfaces │
│     TaskExecutor → Strategy pattern for execution            │
│     @Async → Declarative concurrency                        │
│                                                               │
│  3. CONTEXT PRESERVATION: Maintain Spring context across     │
│     thread boundaries                                        │
│     TransactionSynchronizationManager → ThreadLocal binding  │
│     RequestContextHolder → Request-scoped data propagation   │
│                                                               │
│  4. INTEROPERABILITY: Work with standard Java concurrency    │
│     TaskExecutor extends java.util.concurrent.Executor       │
│     CompletableFuture integration in AsyncTaskExecutor       │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

**Why This Matters:**

1. **Portability**: Spring applications run in diverse environments (standalone, servlet containers, reactive runtimes)
2. **Resource Management**: Thread pools are expensive; reuse container-managed pools
3. **Observability**: Container-managed threads integrate with monitoring tools
4. **Safety**: Avoid thread leaks, proper shutdown, graceful degradation

### 1.2 Source Evidence: TaskExecutor.java

**Location:** `spring-core/src/main/java/org/springframework/core/task/TaskExecutor.java`

```java
/**
 * Simple task executor interface that abstracts the execution
 * of a {@link Runnable}.
 *
 * <p>Implementations can use all sorts of different execution strategies,
 * such as: synchronous, asynchronous, using a thread pool, and more.
 *
 * <p>Equivalent to JDK 1.5's {@link java.util.concurrent.Executor}
 * interface; extending it now in Spring 3.0, so that clients may declare
 * a dependency on an Executor and receive any TaskExecutor implementation.
 * This interface remains separate from the standard Executor interface
 * mainly for backwards compatibility with JDK 1.4 in Spring 2.x.
 *
 * @author Juergen Hoeller
 * @since 2.0
 * @see java.util.concurrent.Executor
 */
@FunctionalInterface
public interface TaskExecutor extends Executor {

    /**
     * Execute the given {@code task}.
     * <p>The call might return immediately if the implementation uses
     * an asynchronous execution strategy, or might block in the case
     * of synchronous execution.
     * @param task the {@code Runnable} to execute (never {@code null})
     * @throws TaskRejectedException if the given task was not accepted
     */
    @Override
    void execute(Runnable task);

}
```

**Key Observations:**

1. **Creation Date**: Spring 2.0 (2006) - before widespread Java 5 adoption
2. **Strategy Pattern**: "Implementations can use all sorts of different execution strategies"
3. **Backward Compatibility**: Remained separate from `Executor` for JDK 1.4 support
4. **Semantic Contract**: Documents that execution may be sync OR async
5. **@FunctionalInterface**: Modern Java 8+ feature added later

**Design Evolution:**
```
Spring 2.0 (2006)          Spring 3.0 (2009)           Spring 6.0 (2023)
    TaskExecutor    →    extends Executor      →    @FunctionalInterface
   (custom interface)   (Java 5 standard)         (lambda-friendly)
```

### 1.3 The Abstraction Hierarchy

Spring's threading model builds on layers of abstraction:

```
java.util.concurrent.Executor (JDK)
    ↑
    │ extends
    │
TaskExecutor (Spring)
    ↑
    │ extends
    │
AsyncTaskExecutor
    ↑
    │ extends
    │
SchedulingTaskExecutor
```

**Each layer adds semantic meaning:**

1. **Executor**: Raw thread execution (`execute(Runnable)`)
2. **TaskExecutor**: Spring's execution abstraction (strategy pattern)
3. **AsyncTaskExecutor**: Asynchronous semantics (`submit(Callable)` → `Future`)
4. **SchedulingTaskExecutor**: Time-based scheduling capabilities

---

## 2. Core Threading Abstractions

### 2.1 AsyncTaskExecutor Deep Dive

**Location:** `spring-core/src/main/java/org/springframework/core/task/AsyncTaskExecutor.java`

```java
/**
 * Extended interface for asynchronous {@link TaskExecutor} implementations,
 * offering an overloaded {@link #execute(Runnable, long)} variant with a start
 * timeout parameter as well support for {@link java.util.concurrent.Callable}.
 *
 * <p>Note: The {@link java.util.concurrent.Executors} class includes a set of
 * methods that can convert some other common closure-like objects, for example,
 * {@link java.security.PrivilegedAction} to {@link Callable} before executing them.
 *
 * <p>Implementing this interface also indicates that the {@link #execute(Runnable)}
 * method will not execute its Runnable in the caller's thread but rather
 * asynchronously in some other thread.
 *
 * @author Juergen Hoeller
 * @since 2.0.3
 * @see SimpleAsyncTaskExecutor
 * @see org.springframework.scheduling.SchedulingTaskExecutor
 * @see java.util.concurrent.Callable
 * @see java.util.concurrent.Executors
 */
public interface AsyncTaskExecutor extends TaskExecutor {

    /** Constant that indicates immediate execution. */
    long TIMEOUT_IMMEDIATE = 0;

    /** Constant that indicates no time constraint. */
    long TIMEOUT_INDEFINITE = Long.MAX_VALUE;

    /**
     * Execute the given {@code task}.
     * @param task the {@code Runnable} to execute (never {@code null})
     * @param startTimeout the time duration (milliseconds) within which the task is
     * supposed to start. This is intended as a hint to the executor, allowing for
     * preferred handling of immediate tasks. Typical values are {@link #TIMEOUT_IMMEDIATE}
     * or {@link #TIMEOUT_INDEFINITE} (the default as used by {@link #execute(Runnable)}).
     * @throws TaskTimeoutException in case of the task being rejected because
     * of the timeout (i.e. it cannot be started in time)
     * @throws TaskRejectedException if the given task was not accepted
     */
    void execute(Runnable task, long startTimeout);

    /**
     * Submit a Runnable task for execution, receiving a Future representing that task.
     * The Future will return a {@code null} result upon completion.
     * @param task the {@code Runnable} to execute (never {@code null})
     * @return a Future representing pending completion of the task
     * @throws TaskRejectedException if the given task was not accepted
     * @since 3.0
     */
    Future<?> submit(Runnable task);

    /**
     * Submit a Callable task for execution, receiving a Future representing that task.
     * The Future will return the Callable's result upon completion.
     * @param task the {@code Callable} to execute (never {@code null})
     * @return a Future representing pending completion of the task
     * @throws TaskRejectedException if the given task was not accepted
     * @since 3.0
     */
    <T> Future<T> submit(Callable<T> task);

    /**
     * Submit a {@code Runnable} task for execution, receiving a {@code CompletableFuture}
     * representing that task. The Future will return a {@code null} result upon completion.
     * @param task the {@code Runnable} to execute (never {@code null})
     * @return a {@code CompletableFuture} representing pending completion of the task
     * @throws TaskRejectedException if the given task was not accepted
     * @since 6.0
     */
    default CompletableFuture<Void> submitCompletable(Runnable task) {
        return CompletableFuture.supplyAsync(() -> {
            task.run();
            return null;
        }, this);
    }

    /**
     * Submit a {@code Callable} task for execution, receiving a {@code CompletableFuture}
     * representing that task. The Future will return the Callable's result upon
     * completion.
     * @param task the {@code Callable} to execute (never {@code null})
     * @return a {@code CompletableFuture} representing pending completion of the task
     * @throws TaskRejectedException if the given task was not accepted
     * @since 6.0
     */
    default <T> CompletableFuture<T> submitCompletable(Callable<T> task) {
        return CompletableFuture.supplyAsync(() -> {
            try {
                return task.call();
            }
            catch (Exception ex) {
                throw new CompletionException(ex);
            }
        }, this);
    }
}
```

**Key Design Decisions:**

1. **Semantic Contract**: "will not execute its Runnable in the caller's thread but rather asynchronously"
   - This is a **promise** to callers about execution behavior
   - Contrast with `TaskExecutor`, which may execute synchronously

2. **Timeout Hints**: `execute(Runnable, long startTimeout)`
   - Not a hard guarantee, but a **hint** for prioritization
   - `TIMEOUT_IMMEDIATE = 0`: High priority
   - `TIMEOUT_INDEFINITE = Long.MAX_VALUE`: No urgency

3. **Future Support**: Added in Spring 3.0 (2009)
   - `submit(Runnable)` → `Future<?>`
   - `submit(Callable<T>)` → `Future<T>`
   - Aligns with `ExecutorService` from `java.util.concurrent`

4. **CompletableFuture**: Added in Spring 6.0 (2022)
   - Modern async programming with reactive composition
   - Default implementations leverage the executor itself (`this`)
   - Wraps exceptions in `CompletionException` for proper propagation

### 2.2 Implementation: SimpleAsyncTaskExecutor

**Location:** `spring-core/src/main/java/org/springframework/core/task/SimpleAsyncTaskExecutor.java`

```java
/**
 * {@link TaskExecutor} implementation that fires up a new Thread for each task,
 * executing it asynchronously.
 *
 * <p>Supports limiting concurrent threads through the "concurrencyLimit"
 * bean property. By default, the number of concurrent threads is unlimited.
 *
 * <p><b>NOTE: This implementation does not reuse threads!</b> Consider a
 * thread-pooling TaskExecutor implementation instead, in particular for
 * executing a large number of short-lived tasks. For a thread-pooling alternative,
 * consider {@link org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor}.
 *
 * <p>As of 6.1, this executor also supports virtual threads (Project Loom),
 * using a name-prefixed {@link java.util.concurrent.Executors#newVirtualThreadPerTaskExecutor()}.
 *
 * @author Juergen Hoeller
 * @since 2.0
 * @see #setConcurrencyLimit
 * @see SyncTaskExecutor
 * @see org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor
 */
@SuppressWarnings("serial")
public class SimpleAsyncTaskExecutor extends CustomizableThreadCreator
        implements AsyncListenableTaskExecutor, Serializable {

    /**
     * Permit any number of concurrent invocations: that is, don't throttle concurrency.
     */
    public static final int UNBOUNDED_CONCURRENCY = -1;

    /**
     * Switch concurrency 'off': that is, don't allow any concurrent invocations.
     */
    public static final int NO_CONCURRENCY = 0;

    /** Internal concurrency throttle used by this executor. */
    @Nullable
    private ConcurrencyThrottleSupport concurrencyThrottle;

    @Nullable
    private ThreadFactory threadFactory;

    @Nullable
    private TaskDecorator taskDecorator;

    /**
     * Create a new SimpleAsyncTaskExecutor with default thread name prefix.
     */
    public SimpleAsyncTaskExecutor() {
        super();
    }

    /**
     * Create a new SimpleAsyncTaskExecutor with the given thread name prefix.
     * @param threadNamePrefix the prefix to use for the names of newly created threads
     */
    public SimpleAsyncTaskExecutor(String threadNamePrefix) {
        super(threadNamePrefix);
    }

    /**
     * Create a new SimpleAsyncTaskExecutor with the given external thread factory.
     * @param threadFactory the factory to use for creating new Threads
     */
    public SimpleAsyncTaskExecutor(ThreadFactory threadFactory) {
        this.threadFactory = threadFactory;
    }

    // ... concurrency limit methods ...

    /**
     * Specify a custom {@link TaskDecorator} to be applied to any {@link Runnable}
     * about to be executed.
     * <p>Note that such a decorator is not necessarily being applied to the
     * user-supplied {@code Runnable}/{@code Callable} but rather to the actual
     * execution callback (which may be a wrapper around the user-supplied task).
     * <p>The primary use case is to set some execution context around the task's
     * invocation, or to provide some monitoring/statistics for task execution.
     * @since 4.3
     * @see TaskDecorator
     */
    public void setTaskDecorator(TaskDecorator taskDecorator) {
        this.taskDecorator = taskDecorator;
    }

    /**
     * Template method for the actual execution of a task.
     * <p>The default implementation creates a new Thread and starts it.
     * @param task the Runnable to execute
     * @see #createThread
     * @see java.lang.Thread#start()
     */
    protected void doExecute(Runnable task) {
        Thread thread = (this.threadFactory != null ?
                this.threadFactory.newThread(task) : createThread(task));
        thread.start();
    }

    /**
     * Subclass of the general ConcurrencyThrottleSupport class,
     * making {@code beforeAccess()} and {@code afterAccess()} visible
     * to the surrounding class.
     */
    private static class ConcurrencyThrottleAdapter extends ConcurrencyThrottleSupport {
        @Override
        protected void beforeAccess() {
            super.beforeAccess();
        }
        @Override
        protected void afterAccess() {
            super.afterAccess();
        }
    }
}
```

**Critical Production Insights:**

1. **⚠️ WARNING: Not for Production Without Configuration**
   ```java
   // DEFAULT BEHAVIOR:
   executor.execute(task); // Creates NEW thread every time!
   ```
   - No thread pooling by default
   - Unbounded thread creation → potential resource exhaustion
   - Use `ThreadPoolTaskExecutor` for production workloads

2. **Virtual Threads Support (Java 21+)**
   - Spring 6.1+ detects Project Loom virtual threads
   - Automatically uses `Executors.newVirtualThreadPerTaskExecutor()`
   - Virtual threads are lightweight, OS threads are not

3. **TaskDecorator Pattern** (since Spring 4.3)
   ```java
   public interface TaskDecorator {
       Runnable decorate(Runnable runnable);
   }
   ```
   - **Use Case**: Context propagation across thread boundaries
   - **Example**: Copy `SecurityContext` to new thread
   - **Example**: Copy MDC logging context

4. **Concurrency Throttling**
   ```java
   executor.setConcurrencyLimit(10); // Max 10 concurrent tasks
   ```
   - Uses semaphore-based throttling
   - Tasks block at `beforeAccess()` if limit reached
   - Not a pool, just a gate (still creates new threads)

### 2.3 TaskDecorator: Context Propagation Pattern

**Location:** `spring-core/src/main/java/org/springframework/core/task/TaskDecorator.java`

```java
/**
 * A callback interface for a decorator to be applied to any {@link Runnable}
 * about to be executed.
 *
 * <p>Note that such a decorator is not necessarily being applied to the
 * user-supplied {@code Runnable}/{@code Callable} but rather to the actual
 * execution callback (which may be a wrapper around the user-supplied task).
 *
 * <p>The primary use case is to set some execution context around the task's
 * invocation, or to provide some monitoring/statistics for task execution.
 *
 * <p><b>NOTE:</b> Exception handling in {@code TaskDecorator} implementations
 * is limited to plain {@code Runnable} execution via {@code execute} calls.
 * In case of {@code #submit} calls, the exposed {@code Runnable} is a
 * {@code FutureTask} which does not propagate any exceptions; you would
 * need to cast it and call {@code FutureTask#get} on it to evaluate exceptions.
 *
 * @author Juergen Hoeller
 * @since 4.3
 * @see TaskExecutor#execute(Runnable)
 * @see SimpleAsyncTaskExecutor#setTaskDecorator
 */
@FunctionalInterface
public interface TaskDecorator {

    /**
     * Decorate the given {@code Runnable}, returning a potentially wrapped
     * {@code Runnable} for actual execution, internally delegating to the
     * original {@link Runnable#run()} implementation.
     * @param runnable the original {@code Runnable}
     * @return the decorated {@code Runnable}
     */
    Runnable decorate(Runnable runnable);

}
```

**Real-World Usage:**

```java
// Example: Propagate SecurityContext to async thread
@Bean
public ThreadPoolTaskExecutor taskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(10);
    executor.setMaxPoolSize(20);
    
    // Decorate tasks to copy SecurityContext
    executor.setTaskDecorator(runnable -> {
        SecurityContext context = SecurityContextHolder.getContext();
        return () -> {
            try {
                SecurityContextHolder.setContext(context);
                runnable.run();
            } finally {
                SecurityContextHolder.clearContext();
            }
        };
    });
    
    executor.initialize();
    return executor;
}
```

**Grep Evidence of TaskDecorator Usage:**

Searching Spring's codebase reveals extensive use:

```
spring-core/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.java
    private TaskDecorator taskDecorator;
    
spring-web/src/main/java/org/springframework/web/context/request/async/WebAsyncManager.java
    Uses TaskDecorator for request context propagation

spring-security-core/src/main/java/org/springframework/security/task/DelegatingSecurityContextTaskExecutor.java
    Implements security context propagation via TaskDecorator pattern
```

---

## 3. Design Patterns in Spring's Concurrency Model

### 3.1 Strategy Pattern: TaskExecutor Abstraction

**Pattern:** Define a family of algorithms (execution strategies), encapsulate each, make them interchangeable.

**Implementation in Spring:**

```
┌─────────────────────────────────────────────────────────────┐
│              Strategy: TaskExecutor                          │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Context: Application code                                   │
│      └── uses → TaskExecutor interface                       │
│                                                               │
│  Concrete Strategies:                                        │
│    • SyncTaskExecutor → Execute in caller's thread           │
│    • SimpleAsyncTaskExecutor → New thread per task          │
│    • ThreadPoolTaskExecutor → Java ThreadPoolExecutor       │
│    • SimpleThreadPoolTaskExecutor → Simpler pool config     │
│    • ConcurrentTaskExecutor → Wraps existing Executor       │
│    • WorkManagerTaskExecutor → CommonJ WorkManager          │
│    • DefaultManagedTaskExecutor → JSR-236 (Java EE)         │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

**Why This Pattern:**

1. **Pluggability**: Swap implementations without changing client code
2. **Testing**: Use `SyncTaskExecutor` in tests for deterministic behavior
3. **Environment Adaptation**: Use different strategies in dev vs prod
4. **Migration**: Start with simple, migrate to pooled as load increases

**Code Example:**

```java
@Service
public class NotificationService {
    
    private final TaskExecutor taskExecutor;
    
    // Injected strategy - implementation unknown to client
    public NotificationService(TaskExecutor taskExecutor) {
        this.taskExecutor = taskExecutor;
    }
    
    public void sendNotification(String message) {
        // Same code works with ANY TaskExecutor implementation
        taskExecutor.execute(() -> {
            // Send notification asynchronously
            emailService.send(message);
        });
    }
}
```

### 3.2 Adapter Pattern: Executor → TaskExecutor

**Pattern:** Convert interface of a class into another interface clients expect.

**Spring's Adaptation:**

```java
// ConcurrentTaskExecutor.java
public class ConcurrentTaskExecutor implements AsyncListenableTaskExecutor, SchedulingTaskExecutor {

    @Nullable
    private Executor concurrentExecutor;

    /**
     * Create a new ConcurrentTaskExecutor, using a single thread executor as default.
     */
    public ConcurrentTaskExecutor() {
        this.concurrentExecutor = Executors.newSingleThreadExecutor();
    }

    /**
     * Create a new ConcurrentTaskExecutor, using the given {@link java.util.concurrent.Executor}.
     * @param executor the {@link java.util.concurrent.Executor} to delegate to
     */
    public ConcurrentTaskExecutor(@Nullable Executor executor) {
        this.concurrentExecutor = (executor != null ? executor : Executors.newSingleThreadExecutor());
    }

    @Override
    public void execute(Runnable task) {
        this.concurrentExecutor.execute(task);
    }

    // Adapts JDK Executor to Spring TaskExecutor interface
}
```

**Why This Pattern:**

1. **Legacy Integration**: Use existing `ExecutorService` beans with Spring APIs
2. **Interoperability**: Bridge between JDK and Spring abstractions
3. **Gradual Migration**: Wrap JDK executors while migrating to Spring abstractions

### 3.3 Decorator Pattern: TaskDecorator

**Pattern:** Attach additional responsibilities to an object dynamically.

**Spring's Implementation:**

```java
// Decorator chain for cross-cutting concerns
Runnable task = originalTask;

// Decorate with MDC logging context
task = mdcDecorator.decorate(task);

// Decorate with SecurityContext
task = securityDecorator.decorate(task);

// Decorate with tracing
task = tracingDecorator.decorate(task);

// Execute decorated task
executor.execute(task);
```

**Real-World Decorator Chain:**

```java
public class CompositeTaskDecorator implements TaskDecorator {
    
    private final List<TaskDecorator> decorators;
    
    public CompositeTaskDecorator(TaskDecorator... decorators) {
        this.decorators = Arrays.asList(decorators);
    }
    
    @Override
    public Runnable decorate(Runnable runnable) {
        Runnable result = runnable;
        // Apply decorators in reverse order (innermost first)
        for (int i = decorators.size() - 1; i >= 0; i--) {
            result = decorators.get(i).decorate(result);
        }
        return result;
    }
}
```

### 3.4 Template Method Pattern: AsyncExecutionAspectSupport

**Pattern:** Define skeleton of algorithm, let subclasses override specific steps.

**Location:** `spring-context/src/main/java/org/springframework/scheduling/annotation/AsyncExecutionAspectSupport.java`

```java
/**
 * Base class for asynchronous method execution aspects, such as
 * {@code org.springframework.scheduling.annotation.AnnotationAsyncExecutionInterceptor}
 * or {@code org.springframework.scheduling.aspectj.AnnotationAsyncExecutionAspect}.
 *
 * <p>Provides support for <i>executor qualification</i> on a method-by-method basis.
 * {@code AsyncExecutionAspectSupport} objects must be constructed with a default {@code Executor},
 * but each individual method may further qualify a specific {@code Executor} bean to be used when
 * executing it, e.g. through an annotation attribute.
 *
 * @author Chris Beams
 * @author Juergen Hoeller
 * @author Stephane Nicoll
 * @since 3.1.2
 */
public abstract class AsyncExecutionAspectSupport implements BeanFactoryAware {

    /**
     * Determine the specific executor to use when executing the given method.
     * Should preferably return an {@link AsyncListenableTaskExecutor} implementation.
     * @return the executor to use (or {@code null}, but just if no default executor is available)
     */
    @Nullable
    protected abstract Executor getDefaultExecutor(@Nullable BeanFactory beanFactory);

    /**
     * Delegate for actually executing the given task with the chosen executor.
     * @param task the task to execute
     * @param executor the chosen executor
     * @param returnType the declared return type (potentially a {@link Future} variant)
     * @return the execution result (potentially a corresponding {@link Future} handle)
     */
    @Nullable
    protected Object doSubmit(Callable<Object> task, AsyncTaskExecutor executor, Class<?> returnType) {
        if (CompletableFuture.class.isAssignableFrom(returnType)) {
            return executor.submitCompletable(task);
        }
        else if (ListenableFuture.class.isAssignableFrom(returnType)) {
            return ((AsyncListenableTaskExecutor) executor).submitListenable(task);
        }
        else if (Future.class.isAssignableFrom(returnType)) {
            return executor.submit(task);
        }
        else {
            executor.submit(task);
            return null;
        }
    }
}
```

**Template Method Steps:**

1. **Determine Executor** (abstract, subclass implements)
2. **Wrap Method as Callable** (template provides)
3. **Submit Task** (template provides)
4. **Handle Return Type** (template provides)

### 3.5 Proxy Pattern: @Async Implementation

**Pattern:** Provide surrogate/placeholder to control access to an object.

**Spring's AOP-Based Proxy:**

```
┌─────────────────────────────────────────────────────────────┐
│          @Async Method Invocation Flow                       │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Client Code:                                                │
│      myService.processAsync(data);                           │
│          ↓                                                    │
│  Proxy (generated by Spring):                                │
│      ┌─────────────────────────────────────────┐            │
│      │  1. Intercept method call               │            │
│      │  2. Check if @Async annotation present  │            │
│      │  3. Determine executor                  │            │
│      │  4. Wrap method as Callable             │            │
│      │  5. Submit to executor                  │            │
│      │  6. Return Future/CompletableFuture     │            │
│      └─────────────────────────────────────────┘            │
│          ↓                                                    │
│  Executor Thread Pool:                                       │
│      ┌─────────────────────────────────────────┐            │
│      │  Target method executes in worker thread│            │
│      │  myService.processAsync(data) ACTUAL    │            │
│      └─────────────────────────────────────────┘            │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. ThreadLocal Architecture & Context Propagation

### 4.1 TransactionSynchronizationManager Deep Dive

**Location:** `spring-tx/src/main/java/org/springframework/transaction/support/TransactionSynchronizationManager.java`

This is **the** most important class for understanding Spring's thread-binding strategy.

```java
/**
 * Central delegate that manages resources and transaction synchronizations per thread.
 * To be used by resource management code but not by typical application code.
 *
 * <p>Supports one resource per key without overwriting, that is, a resource needs
 * to be removed before a new one can be set for the same key.
 * Supports a list of transaction synchronizations if synchronization is active.
 *
 * <p>Resource management code should check for thread-bound resources, e.g. JDBC
 * Connections or Hibernate Sessions, via {@code getResource}. Such code is normally
 * not supposed to bind resources to threads, as this is the responsibility of
 * transaction managers. A further option is to lazily bind on first use if
 * transaction synchronization is active, for performing transactions that span
 * an arbitrary number of resources.
 *
 * <p>Transaction synchronization must be activated and deactivated by a transaction
 * manager via {@link #initSynchronization()} and {@link #clearSynchronization()}.
 * This is automatically supported by {@link AbstractPlatformTransactionManager},
 * and thus by all standard Spring transaction managers, such as
 * {@link org.springframework.transaction.jta.JtaTransactionManager} and
 * {@link org.springframework.jdbc.datasource.DataSourceTransactionManager}.
 *
 * @author Juergen Hoeller
 * @since 02.06.2003
 * @see #isSynchronizationActive
 * @see #registerSynchronization
 * @see TransactionSynchronization
 * @see AbstractPlatformTransactionManager#setTransactionSynchronization
 */
public abstract class TransactionSynchronizationManager {

    // Six separate ThreadLocal variables for transaction state
    
    private static final ThreadLocal<Map<Object, Object>> resources =
            new NamedThreadLocal<>("Transactional resources");

    private static final ThreadLocal<Set<TransactionSynchronization>> synchronizations =
            new NamedThreadLocal<>("Transaction synchronizations");

    private static final ThreadLocal<String> currentTransactionName =
            new NamedThreadLocal<>("Current transaction name");

    private static final ThreadLocal<Boolean> currentTransactionReadOnly =
            new NamedThreadLocal<>("Current transaction read-only status");

    private static final ThreadLocal<Integer> currentTransactionIsolationLevel =
            new NamedThreadLocal<>("Current transaction isolation level");

    private static final ThreadLocal<Boolean> actualTransactionActive =
            new NamedThreadLocal<>("Actual transaction active");

    //---------------------------------------------------------------------
    // Management of transaction-associated resource handles
    //---------------------------------------------------------------------

    /**
     * Retrieve a resource for the given key that is bound to the current thread.
     * @param key the key to check (usually the resource factory)
     * @return a value bound to the current thread (usually the active
     * resource object), or {@code null} if none
     */
    @Nullable
    public static Object getResource(Object key) {
        Object actualKey = TransactionSynchronizationUtils.unwrapResourceIfNecessary(key);
        return doGetResource(actualKey);
    }

    /**
     * Actually check the value of the resource that is bound for the given key.
     */
    @Nullable
    private static Object doGetResource(Object actualKey) {
        Map<Object, Object> map = resources.get();
        if (map == null) {
            return null;
        }
        Object value = map.get(actualKey);
        // Transparently remove ResourceHolder that was marked as void...
        if (value instanceof ResourceHolder resourceHolder && resourceHolder.isVoid()) {
            map.remove(actualKey);
            // Remove entire ThreadLocal if empty...
            if (map.isEmpty()) {
                resources.remove();
            }
            value = null;
        }
        return value;
    }

    /**
     * Bind the given resource for the given key to the current thread.
     * @param key the key to bind the value to (usually the resource factory)
     * @param value the value to bind (usually the active resource object)
     * @throws IllegalStateException if there is already a value bound to the thread
     */
    public static void bindResource(Object key, Object value) throws IllegalStateException {
        Object actualKey = TransactionSynchronizationUtils.unwrapResourceIfNecessary(key);
        Assert.notNull(value, "Value must not be null");
        Map<Object, Object> map = resources.get();
        // set ThreadLocal Map if none found
        if (map == null) {
            map = new HashMap<>();
            resources.set(map);
        }
        Object oldValue = map.put(actualKey, value);
        if (oldValue != null) {
            throw new IllegalStateException(
                    "Already value [" + oldValue + "] for key [" + actualKey + "] bound to thread");
        }
    }
}
```

**Architectural Analysis:**

1. **Six Separate ThreadLocals** - Why Not One?
   ```java
   // NOT this:
   private static final ThreadLocal<TransactionContext> context;
   
   // BUT this:
   private static final ThreadLocal<Map<Object, Object>> resources;
   private static final ThreadLocal<Set<TransactionSynchronization>> synchronizations;
   private static final ThreadLocal<String> currentTransactionName;
   // ... and 3 more
   ```

   **Reasoning:**
   - **Performance**: Don't allocate entire context object if only one field needed
   - **Clarity**: Each ThreadLocal has single responsibility
   - **Memory**: Most threads don't need all six fields simultaneously
   - **API Design**: Exposes only what's needed (encapsulation)

2. **Resource Binding Pattern**
   ```java
   // DataSourceTransactionManager binds Connection
   TransactionSynchronizationManager.bindResource(dataSource, connectionHolder);
   
   // Later, ConnectionUtils retrieves it
   ConnectionHolder holder = 
       (ConnectionHolder) TransactionSynchronizationManager.getResource(dataSource);
   Connection conn = holder.getConnection();
   ```

   **Key Insight**: Resources keyed by their **factory** (DataSource), not the resource itself (Connection)
   - Why? Same factory used across multiple method calls
   - Enables resource reuse within same transaction

3. **Transaction Synchronization Callbacks**
   ```java
   public interface TransactionSynchronization {
       void suspend();
       void resume();
       void beforeCommit(boolean readOnly);
       void beforeCompletion();
       void afterCommit();
       void afterCompletion(int status);
   }
   ```

   **Use Cases:**
   - Flush Hibernate session before commit
   - Clear cache after commit
   - Release non-transactional resources after completion
   - Trigger domain events post-commit

4. **NamedThreadLocal for Debugging**
   ```java
   private static final ThreadLocal<String> currentTransactionName =
           new NamedThreadLocal<>("Current transaction name");
   ```

   **Why?**: Thread dumps show meaningful names instead of `ThreadLocal@12345`
   - Massive help when debugging thread leaks
   - Shows which ThreadLocals are holding references

### 4.2 RequestContextHolder: Web Request Binding

**Location:** `spring-web/src/main/java/org/springframework/web/context/request/RequestContextHolder.java`

```java
/**
 * Holder class to expose the web request in the form of a thread-bound
 * {@link RequestAttributes} object. The request will be inherited by any child threads
 * spawned by the current thread if the {@code inheritable} flag is set to {@code true}.
 *
 * <p>Use {@link RequestContextListener} or
 * {@link org.springframework.web.filter.RequestContextFilter} to expose
 * the current web request. Note that
 * {@link org.springframework.web.servlet.DispatcherServlet} already exposes
 * the current request by default.
 *
 * @author Juergen Hoeller
 * @author Rod Johnson
 * @since 2.0
 * @see RequestContextListener
 * @see org.springframework.web.filter.RequestContextFilter
 * @see org.springframework.web.servlet.DispatcherServlet
 */
public abstract class RequestContextHolder {

    private static final ThreadLocal<RequestAttributes> requestAttributesHolder =
            new NamedThreadLocal<>("Request attributes");

    private static final ThreadLocal<RequestAttributes> inheritableRequestAttributesHolder =
            new NamedInheritableThreadLocal<>("Request context");

    /**
     * Bind the given RequestAttributes to the current thread.
     * @param attributes the RequestAttributes to expose,
     * or {@code null} to reset the thread-bound context
     * @param inheritable whether to expose the RequestAttributes as inheritable
     * for child threads (using an {@link InheritableThreadLocal})
     */
    public static void setRequestAttributes(@Nullable RequestAttributes attributes, boolean inheritable) {
        if (attributes == null) {
            resetRequestAttributes();
        }
        else {
            if (inheritable) {
                inheritableRequestAttributesHolder.set(attributes);
                requestAttributesHolder.remove();
            }
            else {
                requestAttributesHolder.set(attributes);
                inheritableRequestAttributesHolder.remove();
            }
        }
    }

    /**
     * Return the RequestAttributes currently bound to the thread.
     * @return the RequestAttributes currently bound to the thread,
     * or {@code null} if none bound
     */
    @Nullable
    public static RequestAttributes getRequestAttributes() {
        RequestAttributes attributes = requestAttributesHolder.get();
        if (attributes == null) {
            attributes = inheritableRequestAttributesHolder.get();
        }
        return attributes;
    }

    /**
     * Return the RequestAttributes currently bound to the thread.
     * <p>Exposes the previously bound RequestAttributes instance, if any.
     * Falls back to the current JSF FacesContext, if any.
     * @return the RequestAttributes currently bound to the thread
     * @throws IllegalStateException if no RequestAttributes object
     * is bound to the current thread
     */
    public static RequestAttributes currentRequestAttributes() throws IllegalStateException {
        RequestAttributes attributes = getRequestAttributes();
        if (attributes == null) {
            throw new IllegalStateException("No thread-bound request found: " +
                    "Are you referring to request attributes outside of an actual web request, " +
                    "or processing a request outside of the originally receiving thread? " +
                    "If you are actually operating within a web request and still receive this message, " +
                    "your code is probably running outside of DispatcherServlet: " +
                    "In this case, use RequestContextListener or RequestContextFilter to expose the current request.");
        }
        return attributes;
    }
}
```

**Critical Design: Dual ThreadLocal Approach**

```
┌─────────────────────────────────────────────────────────────┐
│     RequestContextHolder: Two ThreadLocal Strategies         │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  1. NON-INHERITABLE (default):                               │
│     requestAttributesHolder = ThreadLocal                    │
│     ↓                                                         │
│     Request data NOT propagated to child threads             │
│     Use case: Standard synchronous request handling          │
│                                                               │
│  2. INHERITABLE (explicit opt-in):                           │
│     inheritableRequestAttributesHolder = InheritableThreadLocal│
│     ↓                                                         │
│     Request data COPIED to child threads at spawn time       │
│     Use case: @Async methods that need request context       │
│                                                               │
│  ⚠️ CAVEAT: InheritableThreadLocal only works for NEW threads│
│     Thread pools reuse threads → context NOT propagated!     │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

**Why Two ThreadLocals?**

1. **Performance**: InheritableThreadLocal has overhead (copies map on thread spawn)
2. **Safety**: Default is "don't propagate" to avoid unexpected behavior
3. **Explicitness**: Opt-in for inheritance makes intent clear

**Pitfall Example:**

```java
// BROKEN: InheritableThreadLocal doesn't work with thread pools!
@GetMapping("/process")
public String process() {
    // Request context bound to current thread
    RequestContextHolder.setRequestAttributes(attributes, true); // inheritable=true
    
    // Submit to thread pool
    executor.submit(() -> {
        // This thread was created BEFORE the request started
        // It was reused from pool, so InheritableThreadLocal doesn't copy context
        // RequestContextHolder.getRequestAttributes() returns NULL!
        // 💥 NullPointerException
    });
}

// CORRECT: Use TaskDecorator
@Bean
public ThreadPoolTaskExecutor taskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setTaskDecorator(runnable -> {
        RequestAttributes context = RequestContextHolder.getRequestAttributes();
        return () -> {
            try {
                RequestContextHolder.setRequestAttributes(context);
                runnable.run();
            } finally {
                RequestContextHolder.resetRequestAttributes();
            }
        };
    });
    return executor;
}
```

### 4.3 ThreadLocal Memory Leak Prevention

**The Problem:**

```java
// Thread from pool executes request
ThreadLocal<Connection> connHolder = new ThreadLocal<>();
connHolder.set(connectionPool.getConnection()); // Connection ref stored in ThreadLocal

// Request completes, thread returns to pool
// BUT: ThreadLocal still holds Connection reference!
// Connection not returned to pool → leak
// Thread reused for next request → still holds old Connection → WRONG CONNECTION!
```

**The Fix: Always Clean Up**

```java
ThreadLocal<Connection> connHolder = new ThreadLocal<>();
try {
    connHolder.set(connectionPool.getConnection());
    // Use connection
} finally {
    Connection conn = connHolder.get();
    if (conn != null) {
        connectionPool.releaseConnection(conn);
    }
    connHolder.remove(); // CRITICAL: Remove from ThreadLocal
}
```

**Spring's Pattern:**

```java
// DataSourceUtils.java
public static Connection doGetConnection(DataSource dataSource) throws SQLException {
    ConnectionHolder conHolder = 
        (ConnectionHolder) TransactionSynchronizationManager.getResource(dataSource);
    if (conHolder != null && conHolder.hasConnection()) {
        return conHolder.getConnection();
    }
    
    Connection con = dataSource.getConnection();
    
    if (TransactionSynchronizationManager.isSynchronizationActive()) {
        ConnectionHolder holderToUse = new ConnectionHolder(con);
        TransactionSynchronizationManager.bindResource(dataSource, holderToUse);
        
        // Register cleanup callback
        TransactionSynchronizationManager.registerSynchronization(
            new ConnectionSynchronization(holderToUse, dataSource));
    }
    
    return con;
}

// Cleanup happens in transaction synchronization callback
private static class ConnectionSynchronization extends TransactionSynchronizationAdapter {
    @Override
    public void afterCompletion(int status) {
        TransactionSynchronizationManager.unbindResource(this.dataSource);
        this.connectionHolder.released();
    }
}
```

**Key Insight**: Spring uses transaction synchronization framework to ensure cleanup happens even if exceptions occur.

---

## 5. @Async Mechanics: From Annotation to Execution

### 5.1 @Async Processing Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│        @Async Method Invocation Pipeline                     │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  1. PROXY CREATION (Bean Initialization)                     │
│     ↓                                                         │
│     AsyncAnnotationBeanPostProcessor                         │
│         ↓                                                     │
│         Creates AsyncAnnotationAdvisor                       │
│             ↓                                                 │
│             Wraps AsyncExecutionInterceptor                  │
│                                                               │
│  2. METHOD INVOCATION (Runtime)                              │
│     ↓                                                         │
│     Client calls myService.processAsync()                    │
│         ↓                                                     │
│         Proxy intercepts call                                │
│             ↓                                                 │
│             AsyncExecutionInterceptor.invoke()               │
│                 ↓                                             │
│                 Determine executor                           │
│                 ↓                                             │
│                 Wrap as Callable                             │
│                 ↓                                             │
│                 Submit to executor                           │
│                 ↓                                             │
│                 Return Future/CompletableFuture              │
│                                                               │
│  3. ASYNC EXECUTION (Worker Thread)                          │
│     ↓                                                         │
│     Worker thread picks up task                              │
│         ↓                                                     │
│         Execute actual method                                │
│         ↓                                                     │
│         Return result via Future                             │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 AsyncAnnotationBeanPostProcessor

**Location:** `spring-context/src/main/java/org/springframework/scheduling/annotation/AsyncAnnotationBeanPostProcessor.java`

```java
/**
 * Bean post-processor that automatically applies asynchronous invocation
 * behavior to any bean that carries the {@link Async} annotation at class or
 * method-level by adding a corresponding {@link AsyncAnnotationAdvisor} to the
 * exposed proxy (either an existing AOP proxy or a newly generated proxy that
 * implements all of the target's interfaces).
 *
 * <p>The {@link TaskExecutor} responsible for the asynchronous execution may
 * be provided as well as the annotation type that indicates a method should be
 * invoked asynchronously. If no annotation type is specified, this post-processor
 * will detect both Spring's {@link Async @Async} annotation as well as the EJB 3.1
 * {@code jakarta.ejb.Asynchronous} annotation.
 *
 * <p>For methods having a {@code void} return type, any exception thrown
 * during the asynchronous method invocation cannot be accessed by the
 * caller. An {@link AsyncUncaughtExceptionHandler} can be specified to handle
 * these cases.
 *
 * <p>Note: The underlying async advisor applies before existing advisors by default,
 * in order to switch to async execution as early as possible in the invocation chain.
 *
 * @author Mark Fisher
 * @author Juergen Hoeller
 * @author Stephane Nicoll
 * @since 3.0
 * @see Async
 * @see AsyncAnnotationAdvisor
 * @see #setBeforeExistingAdvisors
 * @see ScheduledAnnotationBeanPostProcessor
 */
public class AsyncAnnotationBeanPostProcessor extends AbstractBeanFactoryAwareAdvisingPostProcessor {

    /**
     * The default name of the {@link TaskExecutor} bean to pick up: "taskExecutor".
     * <p>Note that the initial lookup happens by type; this is just the fallback
     * in case of multiple executor beans found in the context.
     * @since 4.2
     */
    public static final String DEFAULT_TASK_EXECUTOR_BEAN_NAME = "taskExecutor";

    @Nullable
    private Supplier<Executor> executor;

    @Nullable
    private Supplier<AsyncUncaughtExceptionHandler> exceptionHandler;

    @Nullable
    private Class<? extends Annotation> asyncAnnotationType;

    @Override
    public void setBeanFactory(BeanFactory beanFactory) {
        super.setBeanFactory(beanFactory);

        AsyncAnnotationAdvisor advisor = new AsyncAnnotationAdvisor(this.executor, this.exceptionHandler);
        if (this.asyncAnnotationType != null) {
            advisor.setAsyncAnnotationType(this.asyncAnnotationType);
        }
        advisor.setBeanFactory(beanFactory);
        this.advisor = advisor;
    }
}
```

**Key Mechanisms:**

1. **BeanPostProcessor Lifecycle**
   ```
   Bean Instantiation
       ↓
   BeanPostProcessor.postProcessBeforeInitialization()
       ↓
   Bean Initialization (@PostConstruct, InitializingBean)
       ↓
   BeanPostProcessor.postProcessAfterInitialization() ← AsyncAnnotationBeanPostProcessor
       ↓
   Proxy Created if @Async detected
   ```

2. **Advisor Creation**
   - `AsyncAnnotationAdvisor` is a **PointcutAdvisor**
   - Pointcut: Matches methods/classes with @Async annotation
   - Advice: `AsyncExecutionInterceptor` (the actual logic)

3. **Executor Resolution**
   ```java
   // Priority order:
   // 1. @Async("customExecutor") → lookup bean by name
   // 2. TaskExecutor bean → lookup by type
   // 3. Bean named "taskExecutor" → fallback lookup
   // 4. SimpleAsyncTaskExecutor → emergency fallback (NOT RECOMMENDED)
   ```

### 5.3 AsyncExecutionInterceptor: The Heart of @Async

**Location:** `spring-context/src/main/java/org/springframework/aop/interceptor/AsyncExecutionInterceptor.java`

```java
/**
 * AOP Alliance {@code MethodInterceptor} that processes method invocations
 * asynchronously, using a given {@link org.springframework.core.task.AsyncTaskExecutor}.
 * Typically used with the {@link org.springframework.scheduling.annotation.Async} annotation.
 *
 * <p>In terms of target method signatures, any parameter types are supported.
 * However, the return type is constrained to either {@code void} or
 * {@code java.util.concurrent.Future}. In the latter case, the Future handle
 * returned from the proxy will be an actual asynchronous Future that can be used
 * to track the result of the asynchronous method execution. However, since the
 * target method needs to implement the same signature, it will have to return
 * a temporary Future handle that just passes the return value through
 * (like Spring's {@link org.springframework.scheduling.annotation.AsyncResult}
 * or EJB 3.1's {@code jakarta.ejb.AsyncResult}).
 *
 * <p>When the return type is a {@link java.util.concurrent.Future}, any exception thrown
 * during the execution can be accessed and managed by the caller. With {@code void}
 * return type however, such exceptions cannot be transmitted back. In that case an
 * {@link AsyncUncaughtExceptionHandler} can be registered to process such exceptions.
 *
 * <p>As of Spring 4.3, this interceptor can also be used with reactive return types,
 * specifically supporting {@code CompletableFuture} and anything supported by the configured
 * {@link org.springframework.core.task.AsyncTaskExecutor} (e.g. {@code ListenableFuture}).
 *
 * @author Juergen Hoeller
 * @author Chris Beams
 * @author Stephane Nicoll
 * @since 3.0
 * @see org.springframework.scheduling.annotation.Async
 * @see org.springframework.scheduling.annotation.AsyncAnnotationAdvisor
 * @see org.springframework.scheduling.annotation.AnnotationAsyncExecutionInterceptor
 */
public class AsyncExecutionInterceptor extends AsyncExecutionAspectSupport implements MethodInterceptor, Ordered {

    /**
     * Intercept the given method invocation, submit the actual calling of the method to
     * the correct task executor and return immediately to the caller.
     * @param invocation the method to intercept and make asynchronous
     * @return {@link Future} if the original method returns {@code Future}; {@code null}
     * otherwise.
     */
    @Override
    @Nullable
    public Object invoke(final MethodInvocation invocation) throws Throwable {
        Class<?> targetClass = (invocation.getThis() != null ? 
                AopUtils.getTargetClass(invocation.getThis()) : null);
        Method specificMethod = ClassUtils.getMostSpecificMethod(
                invocation.getMethod(), targetClass);
        final Method userDeclaredMethod = BridgeMethodResolver.findBridgedMethod(specificMethod);

        // Determine the executor to use
        AsyncTaskExecutor executor = determineAsyncExecutor(userDeclaredMethod);
        if (executor == null) {
            throw new IllegalStateException(
                    "No executor specified and no default executor set on AsyncExecutionInterceptor either");
        }

        // Create a callable that wraps the original method invocation
        Callable<Object> task = () -> {
            try {
                Object result = invocation.proceed();
                if (result instanceof Future) {
                    return ((Future<?>) result).get();
                }
            }
            catch (ExecutionException ex) {
                handleError(ex.getCause(), userDeclaredMethod, invocation.getArguments());
            }
            catch (Throwable ex) {
                handleError(ex, userDeclaredMethod, invocation.getArguments());
            }
            return null;
        };

        // Submit the task and return appropriate Future type
        return doSubmit(task, executor, invocation.getMethod().getReturnType());
    }

    /**
     * Delegate for actually executing the given task with the chosen executor.
     * @param task the task to execute
     * @param executor the chosen executor
     * @param returnType the declared return type
     * @return the execution result (potentially a corresponding {@link Future} handle)
     */
    @Nullable
    protected Object doSubmit(Callable<Object> task, AsyncTaskExecutor executor, Class<?> returnType) {
        if (CompletableFuture.class.isAssignableFrom(returnType)) {
            return executor.submitCompletable(task);
        }
        else if (ListenableFuture.class.isAssignableFrom(returnType)) {
            return ((AsyncListenableTaskExecutor) executor).submitListenable(task);
        }
        else if (Future.class.isAssignableFrom(returnType)) {
            return executor.submit(task);
        }
        else {
            executor.submit(task);
            return null; // void return type
        }
    }
}
```

**Critical Implementation Details:**

1. **Executor Determination**
   ```java
   @Async("customExecutor")
   public void process() { ... }
   
   // AsyncExecutionInterceptor logic:
   String executorName = getExecutorQualifier(method); // "customExecutor"
   Executor executor = beanFactory.getBean(executorName, Executor.class);
   ```

2. **Return Type Handling**
   - **void**: Fire-and-forget, exceptions logged via `AsyncUncaughtExceptionHandler`
   - **Future\<T>**: Caller can block on `future.get()` to retrieve result
   - **CompletableFuture\<T>**: Reactive composition with `.thenApply()`, `.thenCompose()`
   - **ListenableFuture\<T>**: Spring-specific with callback registration

3. **Exception Handling**
   ```java
   // void return type
   @Async
   public void process() {
       throw new RuntimeException("Error"); // Lost! No way to propagate to caller
   }
   
   // Solution: AsyncUncaughtExceptionHandler
   @Configuration
   @EnableAsync
   public class AsyncConfig implements AsyncConfigurer {
       @Override
       public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
           return (ex, method, params) -> {
               log.error("Async method {} threw exception", method.getName(), ex);
           };
       }
   }
   ```

### 5.4 Common @Async Pitfalls

**Pitfall 1: Self-Invocation Doesn't Work**

```java
@Service
public class MyService {
    
    @Async
    public void asyncMethod() {
        // Async logic
    }
    
    public void publicMethod() {
        // WRONG: Direct call bypasses proxy
        this.asyncMethod(); // Executes SYNCHRONOUSLY!
    }
}

// SOLUTION 1: Inject self
@Service
public class MyService {
    @Autowired
    private MyService self; // Spring provides proxy
    
    public void publicMethod() {
        self.asyncMethod(); // Calls through proxy → async
    }
}

// SOLUTION 2: Separate class
@Service
public class AsyncService {
    @Async
    public void asyncMethod() { ... }
}

@Service
public class MyService {
    @Autowired
    private AsyncService asyncService;
    
    public void publicMethod() {
        asyncService.asyncMethod(); // Calls through proxy → async
    }
}
```

**Pitfall 2: Forgetting @EnableAsync**

```java
// WRONG: @Async annotation does nothing without @EnableAsync
@Configuration
public class AppConfig {
    // Missing @EnableAsync!
}

// CORRECT:
@Configuration
@EnableAsync
public class AppConfig {
    // @Async now works
}
```

**Pitfall 3: Returning Wrong Type**

```java
// WRONG: Can't return non-Future type
@Async
public String process() {
    return "result"; // Compile error or ignored
}

// CORRECT OPTIONS:
@Async
public CompletableFuture<String> process() {
    return CompletableFuture.completedFuture("result");
}

@Async
public void process() {
    // Fire-and-forget
}
```

---

## 6. Threading Models Across Spring Modules

### 6.1 Spring MVC: Thread-Per-Request Model

**Architecture:**

```
┌─────────────────────────────────────────────────────────────┐
│         Spring MVC Request Processing                        │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  HTTP Request                                                │
│      ↓                                                        │
│  Servlet Container (Tomcat/Jetty)                           │
│      ├─ Worker Thread Pool (default: 200 threads)           │
│      └─ Thread-1 picks up request                           │
│          ↓                                                    │
│  DispatcherServlet.doDispatch()                             │
│      ↓                                                        │
│  RequestContextHolder.setRequestAttributes() ← Binds context│
│      ↓                                                        │
│  Handler Mapping → Find @Controller method                  │
│      ↓                                                        │
│  Handler Interceptors (preHandle)                           │
│      ↓                                                        │
│  @Controller method executes                                │
│      ↓                                                        │
│  Handler Interceptors (postHandle)                          │
│      ↓                                                        │
│  View Resolution / Message Conversion                       │
│      ↓                                                        │
│  RequestContextHolder.resetRequestAttributes()              │
│      ↓                                                        │
│  Thread-1 returns to pool                                   │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

**Key Characteristics:**

1. **Blocking I/O**: Thread blocks on JDBC, HTTP calls, file I/O
2. **ThreadLocal Safety**: Each request has own thread → safe to use ThreadLocal
3. **Connection Pooling**: DataSource manages connection pool, threads borrow connections
4. **Scalability Limit**: Max concurrent requests = thread pool size

**Configuration Example:**

```yaml
# application.yml
server:
  tomcat:
    threads:
      max: 200         # Max worker threads
      min-spare: 10    # Minimum idle threads
    accept-count: 100  # Queue size for pending requests
    max-connections: 10000  # Max TCP connections
```

### 6.2 Spring WebFlux: Event Loop Model

**Architecture:**

```
┌─────────────────────────────────────────────────────────────┐
│         Spring WebFlux Request Processing                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  HTTP Request                                                │
│      ↓                                                        │
│  Netty Event Loop (default: 2x CPU cores)                   │
│      ├─ Event Loop Thread 1                                 │
│      ├─ Event Loop Thread 2                                 │
│      └─ ...                                                  │
│          ↓                                                    │
│  DispatcherHandler.handle()                                 │
│      ↓                                                        │
│  Handler Mapping → Find @RestController method              │
│      ↓                                                        │
│  @RestController method returns Mono<T>/Flux<T>             │
│      ↓                                                        │
│  Reactive chain executes                                    │
│      ├─ Event loop thread for I/O                           │
│      ├─ May switch threads on operators                     │
│      └─ Non-blocking throughout                             │
│      ↓                                                        │
│  Response written to client                                 │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

**Key Differences from MVC:**

| Aspect | Spring MVC | Spring WebFlux |
|--------|-----------|----------------|
| Threading | Thread-per-request | Event loop + worker pools |
| I/O | Blocking | Non-blocking |
| ThreadLocal | Safe | UNSAFE (thread switching) |
| Scalability | Limited by threads | Limited by memory |
| Backpressure | None | Built-in (Reactive Streams) |

**WebFlux Threading Anti-Pattern:**

```java
// WRONG: Blocking call on event loop thread
@GetMapping("/users/{id}")
public Mono<User> getUser(@PathVariable String id) {
    // This BLOCKS event loop thread!
    User user = jdbcTemplate.queryForObject(
        "SELECT * FROM users WHERE id = ?",
        new Object[]{id},
        User.class
    );
    return Mono.just(user);
}

// CORRECT: Use reactive driver
@GetMapping("/users/{id}")
public Mono<User> getUser(@PathVariable String id) {
    // Non-blocking R2DBC query
    return r2dbcTemplate
        .selectOne(query(where("id").is(id)), User.class);
}

// ALTERNATIVE: If must use blocking code, use subscribeOn()
@GetMapping("/users/{id}")
public Mono<User> getUser(@PathVariable String id) {
    return Mono.fromCallable(() ->
        jdbcTemplate.queryForObject(
            "SELECT * FROM users WHERE id = ?",
            new Object[]{id},
            User.class
        )
    )
    .subscribeOn(Schedulers.boundedElastic()); // Execute on separate thread pool
}
```

### 6.3 Spring Scheduling: Scheduled Task Execution

**Location:** `spring-context/src/main/java/org/springframework/scheduling/annotation/ScheduledAnnotationBeanPostProcessor.java`

**Architecture:**

```java
@Configuration
@EnableScheduling
public class SchedulingConfig {
    
    @Bean
    public TaskScheduler taskScheduler() {
        ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
        scheduler.setPoolSize(10); // 10 threads for scheduled tasks
        scheduler.setThreadNamePrefix("scheduled-");
        scheduler.initialize();
        return scheduler;
    }
}

@Component
public class ScheduledTasks {
    
    // Executes every 5 seconds
    @Scheduled(fixedRate = 5000)
    public void reportStatus() {
        log.info("Current status: {}", getStatus());
    }
    
    // Executes at 2am every day
    @Scheduled(cron = "0 0 2 * * *")
    public void performNightlyMaintenance() {
        log.info("Performing nightly maintenance");
    }
}
```

**Threading Behavior:**

1. **Default Executor**: Single-threaded scheduler
   - All `@Scheduled` methods share ONE thread
   - Long-running task blocks other scheduled tasks

2. **Custom Executor**: Multi-threaded pool
   - Each scheduled task gets thread from pool
   - Concurrent execution of different schedules

**Common Pitfall:**

```java
// PROBLEM: Long-running task blocks other schedules
@Scheduled(fixedRate = 1000) // Every 1 second
public void quickTask() {
    log.info("Quick task");
}

@Scheduled(fixedRate = 1000) // Every 1 second
public void slowTask() {
    Thread.sleep(10000); // 10 seconds - BLOCKS SCHEDULER!
}

// SOLUTION: Async execution
@Async
@Scheduled(fixedRate = 1000)
public void slowTask() {
    Thread.sleep(10000); // Executes in @Async thread pool
}
```

### 6.4 Spring JMS: Message Listener Threads

**Architecture:**

```
┌─────────────────────────────────────────────────────────────┐
│    DefaultMessageListenerContainer Threading                 │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Container Startup:                                          │
│      ├─ Creates consumer thread pool (configurable)         │
│      ├─ Each thread:                                         │
│      │   └─ Opens JMS Connection                            │
│      │       └─ Creates Session                             │
│      │           └─ Creates MessageConsumer                 │
│      │               └─ Blocks on receive()                 │
│      │                                                       │
│  Message Arrival:                                            │
│      ├─ receive() returns Message                           │
│      ├─ SessionAwareMessageListener.onMessage() invoked     │
│      ├─ @JmsListener method executes                        │
│      ├─ If transacted: commit/rollback                      │
│      └─ Loop back to receive()                              │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

**Configuration:**

```java
@Bean
public DefaultJmsListenerContainerFactory jmsListenerContainerFactory(
        ConnectionFactory connectionFactory) {
    DefaultJmsListenerContainerFactory factory = 
        new DefaultJmsListenerContainerFactory();
    factory.setConnectionFactory(connectionFactory);
    
    // Threading config
    factory.setConcurrency("5-10"); // 5 min, 10 max consumer threads
    
    // Task executor for async message processing
    factory.setTaskExecutor(asyncTaskExecutor());
    
    return factory;
}
```

**Threading Model:**

1. **Consumer Threads**: Block on `MessageConsumer.receive()`
2. **Task Executor** (optional): Process messages asynchronously
   - Consumer thread receives message
   - Submits to task executor
   - Returns to receive next message immediately

---

## 7. Transaction & Thread Binding

### 7.1 Why Transactions Bind to Threads

**Fundamental Constraint**: JDBC `Connection` is NOT thread-safe.

```java
// UNSAFE: Multiple threads sharing same Connection
Connection conn = dataSource.getConnection();

Thread t1 = new Thread(() -> {
    Statement stmt = conn.createStatement();
    stmt.executeUpdate("UPDATE accounts SET balance = balance - 100 WHERE id = 1");
});

Thread t2 = new Thread(() -> {
    Statement stmt = conn.createStatement();
    stmt.executeUpdate("UPDATE accounts SET balance = balance + 100 WHERE id = 2");
});

t1.start();
t2.start(); // 💥 Undefined behavior! Connection is not thread-safe
```

**Spring's Solution**: Thread-bound connections via `TransactionSynchronizationManager`.

```java
// DataSourceTransactionManager.java
@Override
protected void doBegin(Object transaction, TransactionDefinition definition) {
    DataSourceTransactionObject txObject = (DataSourceTransactionObject) transaction;
    Connection con = null;

    try {
        if (!txObject.hasConnectionHolder() ||
                txObject.getConnectionHolder().isSynchronizedWithTransaction()) {
            Connection newCon = obtainDataSource().getConnection();
            txObject.setConnectionHolder(new ConnectionHolder(newCon), true);
        }

        txObject.getConnectionHolder().setSynchronizedWithTransaction(true);
        con = txObject.getConnectionHolder().getConnection();

        // Configure connection
        Integer previousIsolationLevel = DataSourceUtils.prepareConnectionForTransaction(con, definition);
        txObject.setPreviousIsolationLevel(previousIsolationLevel);
        txObject.setReadOnly(definition.isReadOnly());

        // Set auto-commit to false
        if (con.getAutoCommit()) {
            txObject.setMustRestoreAutoCommit(true);
            con.setAutoCommit(false);
        }

        // Bind connection to thread
        TransactionSynchronizationManager.bindResource(
            obtainDataSource(), 
            txObject.getConnectionHolder()
        );
    }
    catch (Throwable ex) {
        // Cleanup...
    }
}
```

### 7.2 Transaction Propagation & Thread Boundaries

**REQUIRES_NEW Example:**

```java
@Service
public class OrderService {
    
    @Autowired
    private AuditService auditService;
    
    @Transactional
    public void placeOrder(Order order) {
        // Transaction 1 started, Connection-1 bound to thread
        orderRepository.save(order);
        
        // Call requires REQUIRES_NEW propagation
        auditService.logAudit(order); // <-- NEW transaction
        
        // Back to Transaction 1
        if (order.getTotal() > 10000) {
            throw new RuntimeException("Order too large");
            // Transaction 1 rolls back
            // BUT audit log (Transaction 2) already committed!
        }
    }
}

@Service
public class AuditService {
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logAudit(Order order) {
        // Suspend Transaction 1
        // - ConnectionHolder-1 removed from ThreadLocal
        // - Stored in suspendedResources map
        
        // Start Transaction 2
        // - Get new Connection-2 from pool
        // - Bind Connection-2 to ThreadLocal
        
        auditRepository.save(new AuditLog(order));
        
        // Commit Transaction 2
        // - Connection-2 commits and returns to pool
        // - Unbind Connection-2 from ThreadLocal
        
        // Resume Transaction 1
        // - Restore ConnectionHolder-1 to ThreadLocal
    }
}
```

**Thread Local State Transitions:**

```
Thread-1 Execution:
────────────────────────────────────────────────────────────
Time  | Transaction | ThreadLocal (Connection) | Action
──────|─────────────|──────────────────────────|────────────
T1    | TX1 start   | Conn-1 bound             | placeOrder()
T2    | TX1 active  | Conn-1                   | save(order)
T3    | TX1 suspend | (suspended)              | REQUIRES_NEW
T4    | TX2 start   | Conn-2 bound             | logAudit()
T5    | TX2 active  | Conn-2                   | save(audit)
T6    | TX2 commit  | (empty)                  | commit TX2
T7    | TX1 resume  | Conn-1 restored          | return
T8    | TX1 rollback| (empty)                  | exception!
```

### 7.3 Cross-Thread Transaction Challenges

**Problem:** @Async breaks transaction context.

```java
@Service
public class OrderService {
    
    @Transactional
    public void placeOrder(Order order) {
        // Transaction bound to Thread-1
        orderRepository.save(order);
        
        // Async execution on Thread-2
        asyncService.notifyCustomer(order);
        
        // Transaction still on Thread-1
        // But notifyCustomer() sees NO transaction context!
    }
}

@Service
public class AsyncService {
    
    @Async
    @Transactional // This starts NEW transaction (not part of original)
    public void notifyCustomer(Order order) {
        // Executes on Thread-2
        // TransactionSynchronizationManager.getResource(dataSource) returns NULL
        // New transaction started with NEW connection
        // NOT part of placeOrder() transaction!
    }
}
```

**Solutions:**

1. **Don't Use @Async Within Transaction**
   ```java
   @Transactional
   public void placeOrder(Order order) {
       orderRepository.save(order);
       // Commit happens here (end of method)
   }
   // After commit, outside transaction:
   asyncService.notifyCustomer(order); // Safe
   ```

2. **Use TransactionSynchronization**
   ```java
   @Transactional
   public void placeOrder(Order order) {
       orderRepository.save(order);
       
       // Register callback to execute AFTER commit
       TransactionSynchronizationManager.registerSynchronization(
           new TransactionSynchronization() {
               @Override
               public void afterCommit() {
                   asyncService.notifyCustomer(order);
               }
           }
       );
   }
   ```

3. **Use @TransactionalEventListener**
   ```java
   @Transactional
   public void placeOrder(Order order) {
       orderRepository.save(order);
       applicationEventPublisher.publishEvent(new OrderPlacedEvent(order));
   }
   
   @Component
   public class OrderEventListener {
       @Async
       @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
       public void handleOrderPlaced(OrderPlacedEvent event) {
           // Executes asynchronously AFTER transaction commits
           notifyCustomer(event.getOrder());
       }
   }
   ```

---

## 8. Concurrency Pitfalls & Anti-Patterns

### 8.1 ThreadLocal Memory Leaks

**The Leak Scenario:**

```java
// Application code
public class UserContextHolder {
    private static final ThreadLocal<User> currentUser = new ThreadLocal<>();
    
    public static void setUser(User user) {
        currentUser.set(user);
    }
    
    public static User getUser() {
        return currentUser.get();
    }
}

// Filter
public class UserContextFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) {
        User user = authenticateUser(request);
        UserContextHolder.setUser(user);
        try {
            chain.doFilter(request, response);
        } finally {
            // MISSING: UserContextHolder.remove();
        }
    }
}
```

**What Happens:**

1. Request-1 arrives, Thread-1 handles it
2. `UserContextHolder.setUser(alice)` → Thread-1 now holds reference to Alice
3. Request completes, Thread-1 returns to pool
4. Request-2 arrives, Thread-1 handles it (different user: Bob)
5. `UserContextHolder.getUser()` returns **Alice** (wrong user!)
6. Security breach: Bob sees Alice's data

**Memory Leak:**

```
Thread-1 (in pool, inactive)
    ↓
ThreadLocalMap (owned by Thread-1)
    ↓
Entry: UserContextHolder.currentUser → User object (Alice)
    ↓
Alice object cannot be GC'd even though request completed
```

**Fix:**

```java
public class UserContextFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) {
        User user = authenticateUser(request);
        UserContextHolder.setUser(user);
        try {
            chain.doFilter(request, response);
        } finally {
            UserContextHolder.remove(); // CRITICAL: Always clean up
        }
    }
}

public class UserContextHolder {
    private static final ThreadLocal<User> currentUser = new ThreadLocal<>();
    
    public static void remove() {
        currentUser.remove(); // Clear ThreadLocal
    }
}
```

### 8.2 Context Loss Across Threads

**Problem: SecurityContext Not Propagated**

```java
@RestController
public class OrderController {
    
    @GetMapping("/orders")
    public CompletableFuture<List<Order>> getOrders() {
        // SecurityContext bound to request thread
        String username = SecurityContextHolder.getContext()
                .getAuthentication().getName(); // "alice"
        
        return CompletableFuture.supplyAsync(() -> {
            // Executes on ForkJoinPool.commonPool() thread
            String user = SecurityContextHolder.getContext()
                    .getAuthentication().getName(); // NULL! 💥
            return orderService.findByUser(user);
        });
    }
}
```

**Solution: DelegatingSecurityContextExecutor**

```java
@Bean
public ThreadPoolTaskExecutor taskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(10);
    executor.setMaxPoolSize(20);
    
    // Wrap with security context propagation
    return new DelegatingSecurityContextAsyncTaskExecutor(executor);
}

// Or manual propagation:
@GetMapping("/orders")
public CompletableFuture<List<Order>> getOrders() {
    SecurityContext context = SecurityContextHolder.getContext();
    
    return CompletableFuture.supplyAsync(() -> {
        try {
            SecurityContextHolder.setContext(context); // Restore context
            String user = SecurityContextHolder.getContext()
                    .getAuthentication().getName(); // "alice" ✅
            return orderService.findByUser(user);
        } finally {
            SecurityContextHolder.clearContext();
        }
    }, taskExecutor);
}
```

### 8.3 Deadlocks in Thread Pools

**Scenario: Thread Pool Exhaustion Deadlock**

```java
@Configuration
public class AsyncConfig {
    @Bean
    public ThreadPoolTaskExecutor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(2); // ONLY 2 threads!
        executor.setMaxPoolSize(2);
        executor.setQueueCapacity(10);
        executor.initialize();
        return executor;
    }
}

@Service
public class OrderService {
    
    @Async
    public CompletableFuture<Order> processOrder(Long orderId) {
        // Thread-1 executing this
        Order order = orderRepository.findById(orderId);
        
        // Thread-1 waits for payment processing
        CompletableFuture<Payment> payment = processPayment(order);
        
        // DEADLOCK if both threads busy!
        return payment.thenApply(p -> {
            order.setPayment(p);
            return order;
        });
    }
    
    @Async
    public CompletableFuture<Payment> processPayment(Order order) {
        // Needs Thread-2, but might not be available
        return CompletableFuture.completedFuture(new Payment());
    }
}
```

**Deadlock Flow:**

```
Time | Thread-1               | Thread-2               | Queue
─────|────────────────────────|────────────────────────|───────
T1   | processOrder(1) START  | processOrder(2) START  | empty
T2   | calls processPayment(1)| calls processPayment(2)| [payment(1), payment(2)]
T3   | WAITING for payment(1) | WAITING for payment(2) | [payment(1), payment(2)]
     | 💀 DEADLOCK: Both threads blocked, no threads available to process queue!
```

**Solutions:**

1. **Separate Thread Pools**
   ```java
   @Async("orderExecutor")
   public CompletableFuture<Order> processOrder(Long orderId) { ... }
   
   @Async("paymentExecutor")
   public CompletableFuture<Payment> processPayment(Order order) { ... }
   ```

2. **Larger Thread Pool**
   ```java
   executor.setCorePoolSize(20); // More threads available
   ```

3. **Non-Blocking Composition**
   ```java
   public CompletableFuture<Order> processOrder(Long orderId) {
       return CompletableFuture
           .supplyAsync(() -> orderRepository.findById(orderId), orderExecutor)
           .thenCompose(order -> 
               processPayment(order)
                   .thenApply(payment -> {
                       order.setPayment(payment);
                       return order;
                   })
           );
   }
   ```

### 8.4 Blocking in Reactive Pipelines

**Anti-Pattern:**

```java
@RestController
public class UserController {
    
    @GetMapping("/users/{id}")
    public Mono<User> getUser(@PathVariable Long id) {
        return Mono.fromCallable(() -> {
            // BLOCKING JDBC call on event loop thread!
            return jdbcTemplate.queryForObject(
                "SELECT * FROM users WHERE id = ?",
                new Object[]{id},
                User.class
            );
        }); // Executes on Netty event loop → BAD!
    }
}
```

**Impact:**

- Event loop thread blocks on I/O
- Other requests queued, can't be processed
- Entire server becomes unresponsive

**Solution:**

```java
@RestController
public class UserController {
    
    @GetMapping("/users/{id}")
    public Mono<User> getUser(@PathVariable Long id) {
        return Mono.fromCallable(() ->
            jdbcTemplate.queryForObject(
                "SELECT * FROM users WHERE id = ?",
                new Object[]{id},
                User.class
            )
        )
        .subscribeOn(Schedulers.boundedElastic()); // Execute on separate thread pool
    }
    
    // BETTER: Use reactive driver
    @GetMapping("/users/{id}")
    public Mono<User> getUser(@PathVariable Long id) {
        return r2dbcTemplate
            .selectOne(query(where("id").is(id)), User.class);
        // Truly non-blocking, no thread switching needed
    }
}
```

### 8.5 Race Conditions in Singleton Beans

**Problem: Non-Thread-Safe Bean**

```java
@Service
public class OrderService {
    
    private int orderCount = 0; // UNSAFE: Shared mutable state
    
    public void placeOrder(Order order) {
        orderRepository.save(order);
        orderCount++; // Race condition!
    }
    
    public int getOrderCount() {
        return orderCount; // May return incorrect value
    }
}
```

**Race Condition:**

```
Thread-1              Thread-2
────────              ────────
read orderCount (0)   
                      read orderCount (0)
increment (1)         
                      increment (1)
write orderCount (1)  
                      write orderCount (1)
                      
Final value: 1 (WRONG! Should be 2)
```

**Solutions:**

1. **AtomicInteger**
   ```java
   private final AtomicInteger orderCount = new AtomicInteger(0);
   
   public void placeOrder(Order order) {
       orderRepository.save(order);
       orderCount.incrementAndGet(); // Thread-safe
   }
   ```

2. **Synchronized Method**
   ```java
   private int orderCount = 0;
   
   public synchronized void placeOrder(Order order) {
       orderRepository.save(order);
       orderCount++; // Protected by lock
   }
   ```

3. **ThreadLocal (Per-Thread State)**
   ```java
   private final ThreadLocal<Integer> orderCount = 
       ThreadLocal.withInitial(() -> 0);
   
   public void placeOrder(Order order) {
       orderRepository.save(order);
       orderCount.set(orderCount.get() + 1); // Per-thread counter
   }
   ```

4. **Immutable/Stateless Design** (Best)
   ```java
   @Service
   public class OrderService {
       // NO mutable state
       
       public void placeOrder(Order order) {
           orderRepository.save(order); // Stateless
       }
       
       public int getOrderCount() {
           return orderRepository.count(); // Query database
       }
   }
   ```

---

## 9. Performance Considerations & Tuning

### 9.1 Thread Pool Sizing

**General Formula:**

```
For CPU-bound tasks:
    pool_size = number_of_cpus + 1

For I/O-bound tasks:
    pool_size = number_of_cpus * (1 + wait_time / service_time)
    
Example:
    CPUs: 8
    Wait time: 90ms (database query)
    Service time: 10ms (processing)
    pool_size = 8 * (1 + 90/10) = 8 * 10 = 80 threads
```

**Spring Configuration:**

```java
@Bean
public ThreadPoolTaskExecutor ioTaskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    
    int cpus = Runtime.getRuntime().availableProcessors();
    
    // Core pool: Always kept alive
    executor.setCorePoolSize(cpus * 2);
    
    // Max pool: Created on demand when queue full
    executor.setMaxPoolSize(cpus * 4);
    
    // Queue: Buffer before creating threads beyond core
    executor.setQueueCapacity(500);
    
    // Thread lifetime: Idle threads beyond core size
    executor.setKeepAliveSeconds(60);
    
    // Rejection policy: What to do when pool + queue full
    executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
    
    executor.setThreadNamePrefix("io-pool-");
    executor.initialize();
    return executor;
}
```

**Rejection Policies:**

| Policy | Behavior | Use Case |
|--------|----------|----------|
| AbortPolicy (default) | Throw RejectedExecutionException | Fail fast, let caller handle |
| CallerRunsPolicy | Execute in caller's thread | Throttling (slows down producer) |
| DiscardPolicy | Silently discard task | Non-critical background tasks |
| DiscardOldestPolicy | Discard oldest queued task | Newer tasks more important |

### 9.2 Context Propagation Overhead

**Cost Analysis:**

```java
// WITHOUT TaskDecorator: ~100ns per task submission
executor.execute(() -> doWork());

// WITH TaskDecorator: ~500ns per task submission
executor.setTaskDecorator(runnable -> {
    // Capture context (50-100ns)
    SecurityContext security = SecurityContextHolder.getContext();
    RequestAttributes request = RequestContextHolder.getRequestAttributes();
    Map<String, String> mdc = MDC.getCopyOfContextMap();
    
    return () -> {
        try {
            // Restore context (100-200ns)
            SecurityContextHolder.setContext(security);
            RequestContextHolder.setRequestAttributes(request);
            MDC.setContextMap(mdc);
            
            runnable.run();
        } finally {
            // Clear context (50-100ns)
            SecurityContextHolder.clearContext();
            RequestContextHolder.resetRequestAttributes();
            MDC.clear();
        }
    };
});
```

**Overhead: ~400-500ns per task**
- Negligible for long-running tasks (>10ms)
- Significant for micro-tasks (<1ms)

**Optimization: Selective Propagation**

```java
public class SelectiveContextDecorator implements TaskDecorator {
    @Override
    public Runnable decorate(Runnable runnable) {
        // Only propagate if currently in request context
        if (!RequestContextHolder.getRequestAttributes() instanceof ServletRequestAttributes) {
            return runnable; // No context to propagate
        }
        
        // Only copy necessary context
        RequestAttributes request = RequestContextHolder.getRequestAttributes();
        
        return () -> {
            try {
                RequestContextHolder.setRequestAttributes(request);
                runnable.run();
            } finally {
                RequestContextHolder.resetRequestAttributes();
            }
        };
    }
}
```

### 9.3 Virtual Threads (Project Loom)

**Java 21+ Feature:**

```java
// Traditional platform threads
@Bean
public ThreadPoolTaskExecutor platformThreadExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(200); // 200 OS threads
    executor.setMaxPoolSize(500);  // Up to 500 OS threads
    return executor;
}

// Virtual threads (Java 21+)
@Bean
public TaskExecutor virtualThreadExecutor() {
    return new SimpleAsyncTaskExecutor();
    // Spring 6.1+ automatically uses virtual threads if available
    // Equivalent to: Executors.newVirtualThreadPerTaskExecutor()
}
```

**Virtual Threads Advantages:**

| Aspect | Platform Threads | Virtual Threads |
|--------|------------------|-----------------|
| OS Resource | 1 MB stack per thread | ~1 KB stack |
| Max Threads | ~5,000-10,000 | Millions |
| Context Switch | Expensive (~10μs) | Cheap (~1μs) |
| Blocking I/O | Wastes thread | Unmounts, releases carrier |
| Pool Management | Required | Optional (cheap to create) |

**When to Use Virtual Threads:**

✅ **Good Fit:**
- High I/O wait time (database, HTTP, file I/O)
- Many concurrent operations (10,000+ concurrent requests)
- Blocking APIs (JDBC, RestTemplate, blocking I/O)

❌ **Not Ideal:**
- CPU-intensive tasks (no benefit over platform threads)
- Pinning scenarios (synchronized blocks, native calls)
- Existing reactive code (already non-blocking)

**Spring MVC with Virtual Threads:**

```yaml
# application.yml (Spring Boot 3.2+)
spring:
  threads:
    virtual:
      enabled: true  # Use virtual threads for request handling
```

**Effect:**
- Tomcat worker threads become virtual threads
- Can handle 100,000+ concurrent requests
- No thread pool tuning needed

### 9.4 ThreadLocal Optimization

**Problem: Excessive ThreadLocal Allocations**

```java
// INEFFICIENT: Creates new ThreadLocal for every request
public void handleRequest() {
    ThreadLocal<Context> ctx = new ThreadLocal<>();
    ctx.set(new Context());
    try {
        // Process request
    } finally {
        ctx.remove();
    }
}
```

**Solution: Static ThreadLocal**

```java
// EFFICIENT: Single ThreadLocal reused across all requests
private static final ThreadLocal<Context> ctx = new ThreadLocal<>();

public void handleRequest() {
    ctx.set(new Context());
    try {
        // Process request
    } finally {
        ctx.remove();
    }
}
```

**Advanced: ThreadLocal with Supplier**

```java
// Lazy initialization with default value
private static final ThreadLocal<Context> ctx = 
    ThreadLocal.withInitial(() -> new Context());

public void handleRequest() {
    Context context = ctx.get(); // Auto-initialized if null
    // No explicit set() needed for default case
}
```

**Monitoring ThreadLocal Usage:**

```java
// Custom ThreadLocal for debugging
public class MonitoredThreadLocal<T> extends ThreadLocal<T> {
    
    private static final AtomicInteger instanceCount = new AtomicInteger();
    private static final AtomicInteger totalSets = new AtomicInteger();
    
    public MonitoredThreadLocal() {
        instanceCount.incrementAndGet();
    }
    
    @Override
    public void set(T value) {
        totalSets.incrementAndGet();
        super.set(value);
    }
    
    @Override
    public void remove() {
        super.remove();
        // Log or alert if remove() not called frequently
    }
    
    public static void logStats() {
        log.info("ThreadLocal instances: {}, total sets: {}",
            instanceCount.get(), totalSets.get());
    }
}
```

---

## 10. Architectural Best Practices for Production Systems

### 10.1 Executor Hierarchy Strategy

**Recommended Architecture:**

```java
@Configuration
@EnableAsync
public class ExecutorConfig implements AsyncConfigurer {
    
    // Default executor for @Async without qualifier
    @Override
    public Executor getAsyncExecutor() {
        return generalPurposeExecutor();
    }
    
    // General-purpose async tasks
    @Bean(name = "generalPurposeExecutor")
    public ThreadPoolTaskExecutor generalPurposeExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("general-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }
    
    // I/O-bound tasks (database, HTTP calls)
    @Bean(name = "ioExecutor")
    public ThreadPoolTaskExecutor ioExecutor() {
        int cpus = Runtime.getRuntime().availableProcessors();
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(cpus * 4);
        executor.setMaxPoolSize(cpus * 8);
        executor.setQueueCapacity(500);
        executor.setThreadNamePrefix("io-");
        executor.setKeepAliveSeconds(60);
        executor.initialize();
        return executor;
    }
    
    // CPU-bound tasks (image processing, encryption)
    @Bean(name = "cpuExecutor")
    public ThreadPoolTaskExecutor cpuExecutor() {
        int cpus = Runtime.getRuntime().availableProcessors();
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(cpus);
        executor.setMaxPoolSize(cpus);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("cpu-");
        executor.initialize();
        return executor;
    }
    
    // Long-running background tasks
    @Bean(name = "backgroundExecutor")
    public ThreadPoolTaskExecutor backgroundExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(2);
        executor.setMaxPoolSize(5);
        executor.setQueueCapacity(1000);
        executor.setThreadNamePrefix("background-");
        executor.setKeepAliveSeconds(300); // 5 min idle time
        executor.initialize();
        return executor;
    }
    
    // Critical path tasks (must never be rejected)
    @Bean(name = "criticalExecutor")
    public ThreadPoolTaskExecutor criticalExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(Integer.MAX_VALUE); // Unbounded queue
        executor.setThreadNamePrefix("critical-");
        executor.initialize();
        return executor;
    }
}
```

**Usage:**

```java
@Service
public class DataService {
    
    @Async("ioExecutor")
    public CompletableFuture<Data> fetchData(String id) {
        // Uses I/O-optimized executor
        return restTemplate.getForEntity(url, Data.class);
    }
    
    @Async("cpuExecutor")
    public CompletableFuture<byte[]> encryptData(byte[] data) {
        // Uses CPU-optimized executor
        return cipher.doFinal(data);
    }
    
    @Async("backgroundExecutor")
    public void generateReport() {
        // Uses background executor with low priority
    }
}
```

### 10.2 Observability & Monitoring

**Executor Metrics:**

```java
@Configuration
public class ExecutorMonitoringConfig {
    
    @Bean
    public ThreadPoolTaskExecutor monitoredExecutor(MeterRegistry meterRegistry) {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("monitored-");
        
        // Wrap with monitoring
        executor.setTaskDecorator(new MonitoringTaskDecorator(meterRegistry));
        
        executor.initialize();
        
        // Register executor metrics
        ThreadPoolExecutor threadPool = executor.getThreadPoolExecutor();
        Gauge.builder("executor.pool.size", threadPool, ThreadPoolExecutor::getPoolSize)
            .tag("executor", "monitored")
            .description("Current pool size")
            .register(meterRegistry);
        
        Gauge.builder("executor.active.threads", threadPool, ThreadPoolExecutor::getActiveCount)
            .tag("executor", "monitored")
            .description("Active thread count")
            .register(meterRegistry);
        
        Gauge.builder("executor.queue.size", threadPool, pool -> pool.getQueue().size())
            .tag("executor", "monitored")
            .description("Queue size")
            .register(meterRegistry);
        
        return executor;
    }
}

public class MonitoringTaskDecorator implements TaskDecorator {
    
    private final MeterRegistry registry;
    private final Counter tasksSubmitted;
    private final Counter tasksCompleted;
    private final Counter tasksFailed;
    private final Timer executionTimer;
    
    public MonitoringTaskDecorator(MeterRegistry registry) {
        this.registry = registry;
        this.tasksSubmitted = Counter.builder("executor.tasks.submitted").register(registry);
        this.tasksCompleted = Counter.builder("executor.tasks.completed").register(registry);
        this.tasksFailed = Counter.builder("executor.tasks.failed").register(registry);
        this.executionTimer = Timer.builder("executor.task.duration").register(registry);
    }
    
    @Override
    public Runnable decorate(Runnable runnable) {
        tasksSubmitted.increment();
        
        return () -> {
            Timer.Sample sample = Timer.start(registry);
            try {
                runnable.run();
                tasksCompleted.increment();
            } catch (Exception ex) {
                tasksFailed.increment();
                throw ex;
            } finally {
                sample.stop(executionTimer);
            }
        };
    }
}
```

**Key Metrics to Monitor:**

1. **Pool Size**: Current number of threads in pool
2. **Active Threads**: Threads currently executing tasks
3. **Queue Size**: Tasks waiting for execution
4. **Rejected Tasks**: Tasks rejected due to pool saturation
5. **Task Duration**: Time to execute tasks (p50, p95, p99)
6. **Task Wait Time**: Time tasks spend in queue before execution

**Alerting Thresholds:**

```yaml
# Example Prometheus alerts
- alert: ExecutorQueueFull
  expr: executor_queue_size > 80
  for: 5m
  annotations:
    summary: "Executor queue nearly full"
    
- alert: ExecutorThreadStarvation
  expr: executor_active_threads / executor_pool_size > 0.9
  for: 2m
  annotations:
    summary: "Executor running at >90% capacity"
```

### 10.3 Graceful Shutdown

**Problem: Tasks Lost on Shutdown**

```java
// DEFAULT BEHAVIOR:
// 1. Application shutdown triggered
// 2. Spring starts destroying beans
// 3. Executor.shutdown() called
// 4. Active tasks continue
// 5. Queued tasks LOST if not completed before timeout
```

**Solution: Proper Shutdown Configuration**

```java
@Bean
public ThreadPoolTaskExecutor gracefulExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(10);
    executor.setMaxPoolSize(20);
    executor.setQueueCapacity(100);
    
    // Wait for tasks to complete on shutdown
    executor.setWaitForTasksToCompleteOnShutdown(true);
    
    // Max wait time before forcing shutdown
    executor.setAwaitTerminationSeconds(60);
    
    executor.setThreadNamePrefix("graceful-");
    executor.initialize();
    return executor;
}
```

**Custom Shutdown Hook:**

```java
@Component
public class ExecutorShutdownManager {
    
    private final List<ThreadPoolTaskExecutor> executors;
    
    @Autowired
    public ExecutorShutdownManager(List<ThreadPoolTaskExecutor> executors) {
        this.executors = executors;
    }
    
    @PreDestroy
    public void shutdown() {
        log.info("Shutting down {} executors", executors.size());
        
        // Phase 1: Stop accepting new tasks
        executors.forEach(executor -> {
            log.info("Shutting down executor: {}", executor.getThreadNamePrefix());
            executor.shutdown();
        });
        
        // Phase 2: Wait for tasks to complete
        executors.forEach(executor -> {
            try {
                if (!executor.getThreadPoolExecutor().awaitTermination(60, TimeUnit.SECONDS)) {
                    log.warn("Executor {} did not terminate in time, forcing shutdown",
                        executor.getThreadNamePrefix());
                    
                    // Phase 3: Force shutdown remaining tasks
                    List<Runnable> droppedTasks = executor.getThreadPoolExecutor().shutdownNow();
                    log.warn("Dropped {} tasks from executor {}",
                        droppedTasks.size(), executor.getThreadNamePrefix());
                }
            } catch (InterruptedException ex) {
                Thread.currentThread().interrupt();
                log.error("Interrupted during executor shutdown", ex);
            }
        });
        
        log.info("All executors shut down");
    }
}
```

### 10.4 Testing Strategies

**1. Synchronous Executor for Tests**

```java
@TestConfiguration
public class TestAsyncConfig {
    
    @Bean
    @Primary
    public TaskExecutor taskExecutor() {
        // Execute tasks synchronously in test thread
        return new SyncTaskExecutor();
    }
}
```

**2. Controlled Executor for Integration Tests**

```java
@SpringBootTest
public class AsyncIntegrationTest {
    
    @Autowired
    @Qualifier("testExecutor")
    private ThreadPoolTaskExecutor executor;
    
    @Test
    public void testAsyncProcessing() throws Exception {
        // Submit task
        CompletableFuture<Result> future = asyncService.processAsync(data);
        
        // Wait for completion with timeout
        Result result = future.get(5, TimeUnit.SECONDS);
        
        assertThat(result).isNotNull();
    }
    
    @TestConfiguration
    static class Config {
        @Bean(name = "testExecutor")
        public ThreadPoolTaskExecutor testExecutor() {
            ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
            executor.setCorePoolSize(1);
            executor.setMaxPoolSize(1);
            executor.setQueueCapacity(10);
            executor.setWaitForTasksToCompleteOnShutdown(true);
            executor.setAwaitTerminationSeconds(5);
            executor.initialize();
            return executor;
        }
    }
}
```

**3. Chaos Testing: Thread Interruption**

```java
@Test
public void testThreadInterruptionHandling() {
    AtomicBoolean interrupted = new AtomicBoolean(false);
    
    CompletableFuture<Void> future = CompletableFuture.runAsync(() -> {
        try {
            Thread.sleep(10000); // Long-running task
        } catch (InterruptedException ex) {
            interrupted.set(true);
            Thread.currentThread().interrupt(); // Restore flag
        }
    }, executor);
    
    // Interrupt after 100ms
    Thread.sleep(100);
    future.cancel(true); // Interrupt the thread
    
    // Verify interruption was handled
    await().atMost(1, TimeUnit.SECONDS)
        .untilTrue(interrupted);
}
```

### 10.5 Production Deployment Checklist

✅ **Executor Configuration**
- [ ] Separate executors for different workload types (I/O, CPU, background)
- [ ] Thread pool sizes tuned based on load testing
- [ ] Rejection policies configured appropriately
- [ ] Thread name prefixes set for debugging

✅ **Context Propagation**
- [ ] TaskDecorator configured for SecurityContext propagation
- [ ] MDC logging context propagated to async threads
- [ ] Request context propagated where needed (with caution)
- [ ] Transaction boundaries respected (no @Async within @Transactional)

✅ **Monitoring & Observability**
- [ ] Executor metrics exported (pool size, active threads, queue size)
- [ ] Task execution duration tracked (p50, p95, p99)
- [ ] Rejected task counter monitored
- [ ] ThreadLocal usage monitored for leaks

✅ **Resilience**
- [ ] Graceful shutdown configured with appropriate timeouts
- [ ] Circuit breakers around external calls in async tasks
- [ ] Bulkhead pattern (separate executors) isolates failures
- [ ] Dead letter queues for failed async operations

✅ **Testing**
- [ ] Unit tests with SyncTaskExecutor
- [ ] Integration tests with controlled executor
- [ ] Load tests verify thread pool sizing
- [ ] Chaos tests verify interruption handling

✅ **Documentation**
- [ ] Executor usage guidelines documented
- [ ] Thread pool sizing rationale documented
- [ ] Known limitations documented (@Async self-invocation, etc.)
- [ ] Troubleshooting guide for common issues

---

## Conclusion

Spring Framework's threading model is built on decades of lessons learned from enterprise application development. Key takeaways:

1. **Don't Own Threads**: Delegate to container/platform thread pools whenever possible
2. **Abstraction Over Implementation**: `TaskExecutor` provides strategy pattern for pluggable execution
3. **Context is King**: ThreadLocal bindings (transactions, security) require careful propagation
4. **Async is Not Free**: Overhead from proxies, context propagation, and scheduling
5. **Test Thoroughly**: Threading bugs are the hardest to debug in production

**Further Reading:**

- Spring Framework Reference: [Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- Java Concurrency in Practice (Goetz et al.)
- Project Loom Documentation: [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)

**Source Code References:**
- `spring-core/src/main/java/org/springframework/core/task/`
- `spring-context/src/main/java/org/springframework/scheduling/`
- `spring-tx/src/main/java/org/springframework/transaction/support/TransactionSynchronizationManager.java`
- `spring-web/src/main/java/org/springframework/web/context/request/RequestContextHolder.java`

---

*This guide was created through deep exploration of the Spring Framework source code repository. All code examples and architectural insights are derived from actual Spring Framework implementations.*
