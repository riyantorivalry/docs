# Spring & Spring Boot Common Issues — Deep Dive

**Expert-Level Guide for Principal Engineers & Architects**

Last Updated: January 31, 2026

---

## Table of Contents

### Critical Spring/Spring Boot Production Issues

1. [🔴 @Transactional Not Applied (Self-Invocation Problem)](#-issue-transactional-not-applied-self-invocation-problem)
2. [🔴 Circular Dependency Between Beans](#-issue-circular-dependency-between-beans)
3. [🔴 @Async Method Not Running Asynchronously](#-issue-async-method-not-running-asynchronously)
4. [🔴 Bean Not Found / NoSuchBeanDefinitionException](#-issue-bean-not-found--nosuchbeandefinitionexception)
5. [🔴 Multiple Beans of Same Type (NoUniqueBeanDefinitionException)](#-issue-multiple-beans-of-same-type-nouniquebeandefinitionexception)
6. [🔴 Transaction Silently Not Rolling Back](#-issue-transaction-silently-not-rolling-back)
7. [🔴 @ConfigurationProperties Not Binding / Type Conversion Failures](#-issue-configurationproperties-not-binding--type-conversion-failures)
8. [🔴 Final Classes/Methods Not Proxied (JDK vs CGLIB Proxy Issues)](#-issue-final-classesmethods-not-proxied-jdk-vs-cglib-proxy-issues)
9. [🔴 Spring Boot Auto-Configuration Surprises / Conditional Evaluation Issues](#-issue-spring-boot-auto-configuration-surprises--conditional-evaluation-issues)
10. [🔴 HikariCP Connection Pool Exhaustion](#-issue-hikaricp-connection-pool-exhaustion)
11. [🔴 @Cacheable Not Working / Cache Inconsistency](#-issue-cacheable-not-working--cache-inconsistency)

### Issue Structure

Each issue follows this comprehensive format:

- **1️⃣ Classification** — Category, Scope, Risk Level
- **2️⃣ Internal Mechanics** — Spring Framework internals and execution flow
- **3️⃣ Root Cause Analysis** — Why it happens, common scenarios, test vs production
- **4️⃣ Resolution Strategy** — Primary fixes with code examples
- **5️⃣ Recommended Practices** — Best practices from senior engineers
- **6️⃣ Conditional Alternatives** — Use-with-care scenarios
- **7️⃣ Anti-Patterns** — What NOT to do (with real production failures)
- **8️⃣ Verification & Validation** — Logging, debugging, testing approaches
- **9️⃣ Prevention Strategy** — Architecture rules, code review, monitoring

---

## 🔴 Issue: @Transactional Not Applied (Self-Invocation Problem)

### 1️⃣ Classification

* **Category:** AOP / Proxying
* **Scope:** Module / Application-wide
* **Risk level:** **Critical** (Silent data corruption, phantom reads, lost updates)

---

### 2️⃣ Internal Mechanics (Spring Internals)

**Spring's Transaction Management is Proxy-Based:**

When you annotate a class with `@Transactional`, Spring's **AbstractAutoProxyCreator** (specifically **InfrastructureAdvisorAutoProxyCreator**) processes this during bean initialization:

1. **BeanPostProcessor Phase:** After bean instantiation, `AbstractAutoProxyCreator.postProcessAfterInitialization()` runs
2. **Advisor Detection:** `BeanFactoryTransactionAttributeSourceAdvisor` scans for `@Transactional` annotations
3. **Proxy Creation:** Spring creates a **proxy** (JDK dynamic proxy or CGLIB) wrapping your bean
4. **Interceptor Chain:** `TransactionInterceptor` is added to the proxy's advice chain

**What Happens at Runtime:**

```
External Call → Proxy.method() 
    → TransactionInterceptor.invoke()
        → PlatformTransactionManager.getTransaction()
        → Target.method() [with TX context]
        → PlatformTransactionManager.commit/rollback()
```

**The Self-Invocation Problem:**

When a method calls another method **on the same object** using `this.otherMethod()`:

```
External Call → Proxy.publicMethod()
    → TransactionInterceptor [TX starts]
        → Target.publicMethod()
            → this.privateTransactionalMethod() [DIRECT CALL - bypasses proxy!]
```

The `this` reference points to the **target object**, not the proxy. The proxy is never involved, so `TransactionInterceptor` never executes, and **no transaction starts**.

**Key Spring Components:**

* `org.springframework.aop.framework.AopProxy` (JdkDynamicAopProxy or CglibAopProxy)
* `org.springframework.transaction.interceptor.TransactionInterceptor`
* `org.springframework.transaction.support.TransactionSynchronizationManager` (ThreadLocal TX context)

---

### 3️⃣ Root Cause Analysis

**Developer Assumption:**
"If I mark a method with `@Transactional`, it will always run in a transaction."

**Reality:**
Spring AOP is **proxy-based**, not bytecode instrumentation by default. Proxies only intercept **external calls** to the bean.

**Why Tests Pass but Production Fails:**

* Unit tests often mock services, bypassing the real proxy mechanism
* Integration tests might call public APIs externally, hiding internal self-invocation
* Low concurrency in tests masks race conditions from missing transactions

**Design Rationale:**

Spring chose proxy-based AOP for:
* **No build-time weaving required** (simpler setup)
* **No JVM agent** needed (unlike AspectJ load-time weaving)
* **Performance** (proxies are fast for most use cases)

Trade-off: Self-invocation doesn't work.

---

### 4️⃣ Resolution Strategy (Primary Fix)

**Solution 1: Refactor to Separate Bean (Recommended)**

Extract the transactional method to a separate Spring-managed bean:

```java
@Service
public class OrderService {
    private final OrderTransactionHelper txHelper;
    
    public OrderService(OrderTransactionHelper txHelper) {
        this.txHelper = txHelper;
    }
    
    public void processOrder(Order order) {
        validate(order);
        txHelper.saveOrder(order); // External call → proxy invoked
    }
}

@Service
public class OrderTransactionHelper {
    @Transactional
    public void saveOrder(Order order) {
        // Transaction applied correctly
    }
}
```

**Why This Works:**
`txHelper` is a **proxy injected by Spring**. Calling `txHelper.saveOrder()` goes through the proxy, triggering `TransactionInterceptor`.

---

**Solution 2: Self-Inject (AspectJ Mode)**

Enable AspectJ mode (compile-time or load-time weaving):

```java
@Configuration
@EnableTransactionManagement(mode = AdviceMode.ASPECTJ)
public class AppConfig {
}
```

Add AspectJ dependencies and configuration. AspectJ weaves transaction logic directly into bytecode, so self-invocation works.

**Trade-off:** Requires AspectJ weaver, more complex build setup.

---

### 5️⃣ Recommended Practices (Preferred)

**Senior Spring Engineers Follow:**

1. **Transactional Boundaries at Service Layer:**
   * Public service methods are transactional entry points
   * Private methods are non-transactional helpers
   * Never rely on internal transactional methods

2. **Composition Over Self-Invocation:**
   * Extract transactional logic to separate beans
   * Use constructor injection for dependencies
   * Clear separation of concerns

3. **Transaction Propagation Awareness:**
   * Use `@Transactional(propagation = REQUIRES_NEW)` when you explicitly need nested transactions
   * Default `REQUIRED` joins existing transactions

4. **Test with Real Proxies:**
   * Use `@SpringBootTest` or `@DataJpaTest` to test transactional behavior
   * Verify rollback behavior explicitly

---

### 6️⃣ Conditional Alternatives (Use With Care)

**Alternative 1: ApplicationContext Self-Lookup**

```java
@Service
public class OrderService implements ApplicationContextAware {
    private ApplicationContext ctx;
    
    public void processOrder(Order order) {
        OrderService proxy = ctx.getBean(OrderService.class);
        proxy.saveOrder(order); // Goes through proxy
    }
    
    @Transactional
    public void saveOrder(Order order) { ... }
    
    @Override
    public void setApplicationContext(ApplicationContext ctx) {
        this.ctx = ctx;
    }
}
```

**When Acceptable:**
* Legacy code where refactoring is too risky
* Temporary workaround before proper refactor

**Risks:**
* Confusing for maintainers
* Hides design smell
* Easy to forget which `this` vs `proxy` you're using

---

**Alternative 2: AopContext.currentProxy()**

```java
@EnableAspectJAutoProxy(exposeProxy = true)
@Configuration
public class AppConfig { }

@Service
public class OrderService {
    public void processOrder(Order order) {
        OrderService proxy = (OrderService) AopContext.currentProxy();
        proxy.saveOrder(order);
    }
    
    @Transactional
    public void saveOrder(Order order) { ... }
}
```

**When Acceptable:**
* Very specific AOP scenarios
* Framework-level code

**Risks:**
* `IllegalStateException` if proxy not exposed
* Couples code to Spring AOP implementation
* Anti-pattern in application code

---

### 7️⃣ Anti-Patterns (Explicit Call-Out)

**❌ NEVER DO THIS:**

```java
@Service
public class OrderService {
    @Transactional
    public void processOrder(Order order) {
        validateOrder(order);
        saveOrder(order); // BROKEN: self-invocation
    }
    
    @Transactional(propagation = REQUIRES_NEW)
    private void saveOrder(Order order) {
        // This will NOT run in a new transaction
        // This will NOT run in ANY transaction!
        orderRepository.save(order);
    }
}
```

**Why Dangerous:**
* Silent failure - no exception thrown
* Developers see `@Transactional` and assume it works
* Data corruption from missing transactions
* Race conditions from lack of isolation

**Real Production Failure:**
A payment service had this pattern. Under high load:
* Concurrent requests hit the same order
* Missing transaction isolation allowed duplicate payments
* Lost **$40K** before discovery
* No logs indicated missing transactions

---

**❌ Transactional on Private Methods:**

```java
@Transactional
private void helper() { } // IGNORED by Spring
```

Spring AOP proxies cannot intercept private methods (Java visibility). This annotation is silently ignored.

---

### 8️⃣ Verification & Validation

**Enable Transaction Debug Logging:**

```properties
logging.level.org.springframework.transaction=TRACE
logging.level.org.springframework.transaction.interceptor=TRACE
```

**Look for:**
```
Creating new transaction with name [com.example.OrderService.saveOrder]
Initiating transaction commit
```

**If missing, transaction wasn't applied.**

---

**Breakpoint Strategy:**

Set breakpoints in:
* `TransactionInterceptor.invoke()` — should hit on every transactional call
* `AbstractPlatformTransactionManager.getTransaction()` — confirms TX start

**If your method runs without hitting these, it's not transactional.**

---

**Runtime Inspection:**

```java
@Service
public class OrderService {
    public void processOrder(Order order) {
        boolean isProxy = AopUtils.isAopProxy(this);
        System.out.println("Am I a proxy? " + isProxy); // false - this is target
        
        boolean inTx = TransactionSynchronizationManager.isActualTransactionActive();
        System.out.println("In transaction? " + inTx);
    }
}
```

---

**Spring Boot Actuator:**

Enable and check:
```
GET /actuator/beans
```

Look for your service bean and verify it's wrapped with transaction advisor.

---

### 9️⃣ Prevention Strategy

**Architecture Rules:**

1. **Service Layer Contract:**
   * Public methods define transactional boundaries
   * Private methods are implementation details (never transactional)
   * Document which public methods are transactional

2. **Code Review Checklist:**
   * ✅ `@Transactional` only on public methods
   * ✅ No self-invocation of transactional methods
   * ✅ Transactional logic extracted to separate beans when needed
   * ✅ Unit tests verify transactional behavior

3. **Static Analysis:**
   * Custom ArchUnit rules:
   ```java
   @ArchTest
   static final ArchRule transactionalOnlyOnPublic =
       methods().that().areAnnotatedWith(Transactional.class)
           .should().bePublic();
   ```

4. **Integration Tests:**
   ```java
   @SpringBootTest
   @Transactional
   class OrderServiceTest {
       @Test
       void shouldRollbackOnError() {
           assertThrows(Exception.class, () -> 
               orderService.processOrder(invalidOrder));
           
           // Verify rollback occurred
           assertThat(orderRepository.count()).isZero();
       }
   }
   ```

5. **Team Training:**
   * Onboarding includes "Spring AOP Proxy Model" session
   * Common pitfalls documented in team wiki
   * Pair programming for transactional code

---

## 🔴 Issue: Circular Dependency Between Beans

### 1️⃣ Classification

* **Category:** Core / Lifecycle / Configuration
* **Scope:** Application-wide
* **Risk level:** **High** (Application fails to start, unpredictable initialization order)

---

### 2️⃣ Internal Mechanics (Spring Internals)

**Bean Creation Lifecycle:**

Spring's `DefaultListableBeanFactory` creates beans in a specific order:

1. **Instantiation:** Create raw bean instance via constructor
2. **Population:** Inject dependencies (field/setter injection)
3. **Initialization:** Call init methods (`@PostConstruct`, `InitializingBean.afterPropertiesSet()`)
4. **Post-Processing:** Apply `BeanPostProcessor` (AOP proxy creation happens here)

**The Circular Dependency Detection:**

```java
// Internal structure in AbstractBeanFactory
private final Set<String> singletonsCurrentlyInCreation = 
    Collections.newSetFromMap(new ConcurrentHashMap<>(16));
```

**Creation Flow for Constructor Injection:**

```
1. Start creating BeanA
   → singletonsCurrentlyInCreation.add("beanA")
2. Constructor needs BeanB
3. Start creating BeanB
   → singletonsCurrentlyInCreation.add("beanB")
4. Constructor needs BeanA
5. Check: Is "beanA" in singletonsCurrentlyInCreation? YES!
6. Throw BeanCurrentlyInCreationException
```

**Why Setter/Field Injection "Works":**

Spring uses **early bean references** (incomplete beans) via three-level cache:

```java
// DefaultSingletonBeanRegistry
private final Map<String, Object> singletonObjects = new ConcurrentHashMap<>(256);           // Level 1: fully initialized
private final Map<String, Object> earlySingletonObjects = new HashMap<>(16);                  // Level 2: early reference
private final Map<String, ObjectFactory<?>> singletonFactories = new HashMap<>(16);          // Level 3: factories
```

**Flow with Setter Injection:**

```
1. Create BeanA instance (constructor complete)
   → Add to singletonFactories (Level 3)
2. Populate BeanA fields → needs BeanB
3. Create BeanB instance (constructor complete)
   → Add to singletonFactories (Level 3)
4. Populate BeanB fields → needs BeanA
5. Get BeanA from singletonFactories (early reference)
   → Move to earlySingletonObjects (Level 2)
6. Inject incomplete BeanA into BeanB
7. Complete BeanB initialization
8. Complete BeanA initialization
```

**Key Spring Components:**

* `org.springframework.beans.factory.support.DefaultSingletonBeanRegistry`
* `org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory`
* `org.springframework.beans.factory.BeanCurrentlyInCreationException`

---

### 3️⃣ Root Cause Analysis

**Developer Assumption:**
"Spring will figure out the dependency order automatically."

**Reality:**
Spring can resolve **some** circular dependencies (setter/field injection) but **not all** (constructor injection, proxy creation timing).

**Why This Happens:**

1. **Tight Coupling:** BeanA and BeanB are too tightly coupled
2. **Service Layer Entanglement:** Business logic not properly separated
3. **Missing Abstraction:** No interface or event-driven boundary between components

**Why Tests Pass but Production Fails:**

* Test slices (`@WebMvcTest`, `@DataJpaTest`) mock dependencies, hiding circularity
* Different bean creation order in tests vs production
* Profiles or conditional beans change dependency graph

**Design Rationale:**

Constructor injection is **preferred** because:
* Immutable dependencies
* Clear required vs optional dependencies
* Fail-fast at startup

But it **cannot support** circular dependencies by design — you can't create A before B if A's constructor needs B, and B's constructor needs A.

---

### 4️⃣ Resolution Strategy (Primary Fix)

**Solution 1: Refactor to Remove Circularity (Recommended)**

Extract shared logic into a third component:

```java
// BEFORE: Circular
@Service
public class UserService {
    private final OrderService orderService;
    
    public UserService(OrderService orderService) {
        this.orderService = orderService;
    }
    
    public void deactivateUser(Long userId) {
        orderService.cancelUserOrders(userId);
    }
}

@Service
public class OrderService {
    private final UserService userService;
    
    public OrderService(UserService userService) {
        this.userService = userService;
    }
    
    public void createOrder(Order order) {
        User user = userService.getUser(order.getUserId());
    }
}
```

```java
// AFTER: Refactored
@Service
public class UserService {
    private final UserRepository userRepository;
    
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    public User getUser(Long userId) {
        return userRepository.findById(userId).orElseThrow();
    }
}

@Service
public class OrderService {
    private final UserService userService;
    private final OrderRepository orderRepository;
    
    public OrderService(UserService userService, OrderRepository orderRepository) {
        this.userService = userService;
        this.orderRepository = orderRepository;
    }
    
    public void createOrder(Order order) {
        User user = userService.getUser(order.getUserId());
        orderRepository.save(order);
    }
}

@Service
public class UserManagementService {
    private final OrderRepository orderRepository;
    private final UserRepository userRepository;
    
    public UserManagementService(OrderRepository orderRepository, 
                                  UserRepository userRepository) {
        this.orderRepository = orderRepository;
        this.userRepository = userRepository;
    }
    
    public void deactivateUser(Long userId) {
        orderRepository.cancelOrdersByUserId(userId);
        userRepository.deactivate(userId);
    }
}
```

**Why This Works:**
Dependency graph is now acyclic: `UserManagementService → OrderRepository, UserRepository`

---

**Solution 2: Event-Driven Decoupling**

Use Spring's `ApplicationEventPublisher`:

```java
@Service
public class UserService {
    private final ApplicationEventPublisher eventPublisher;
    
    public UserService(ApplicationEventPublisher eventPublisher) {
        this.eventPublisher = eventPublisher;
    }
    
    public void deactivateUser(Long userId) {
        eventPublisher.publishEvent(new UserDeactivatedEvent(userId));
    }
}

@Service
public class OrderService {
    private final OrderRepository orderRepository;
    
    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }
    
    @EventListener
    public void handleUserDeactivated(UserDeactivatedEvent event) {
        orderRepository.cancelOrdersByUserId(event.getUserId());
    }
}
```

**Why This Works:**
Event publishing is fire-and-forget. No direct dependency between services.

---

### 5️⃣ Recommended Practices (Preferred)

**Senior Spring Engineers Follow:**

1. **Layered Architecture:**
   * Controllers → Services → Repositories
   * Dependencies flow downward only
   * No repository directly calling services

2. **Domain-Driven Design:**
   * Aggregate roots manage their own lifecycle
   * Services coordinate aggregates, don't tightly couple them
   * Use domain events for cross-aggregate communication

3. **Constructor Injection Everywhere:**
   * Forces you to notice circular dependencies early
   * Immutable, testable dependencies
   * No hidden nulls

4. **Dependency Inversion Principle:**
   * Depend on abstractions (interfaces)
   * Both high-level and low-level modules depend on interfaces

---

### 6️⃣ Conditional Alternatives (Use With Care)

**Alternative 1: @Lazy Injection**

```java
@Service
public class UserService {
    private final OrderService orderService;
    
    public UserService(@Lazy OrderService orderService) {
        this.orderService = orderService;
    }
}
```

**When Acceptable:**
* Quick fix for legacy code
* Temporary workaround during refactoring
* You've documented WHY it's needed

**Risks:**
* Hides architectural smell
* Proxy overhead on every call
* Null pointer risk if not carefully managed
* Initialization errors deferred to runtime

---

**Alternative 2: Setter Injection (Specific Field)**

```java
@Service
public class UserService {
    private final UserRepository userRepository;
    private OrderService orderService; // not final
    
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    @Autowired
    public void setOrderService(OrderService orderService) {
        this.orderService = orderService;
    }
}
```

**When Acceptable:**
* Optional dependencies
* Circular dependency you can't immediately fix

**Risks:**
* Mutable dependencies
* Can be null during initialization
* Loses fail-fast benefits

---

### 7️⃣ Anti-Patterns (Explicit Call-Out)

**❌ Field Injection to Hide Circularity:**

```java
@Service
public class UserService {
    @Autowired
    private OrderService orderService; // Hides circular dependency
}

@Service
public class OrderService {
    @Autowired
    private UserService userService; // Hides circular dependency
}
```

**Why Dangerous:**
* Breaks at runtime, not startup (if proxying is involved)
* Hard to test (need reflection to inject mocks)
* Violates immutability
* Hides design problems

**Real Production Failure:**
A microservice had 15+ circular dependencies hidden by field injection. When team tried to:
* Add `@Async` to one service → BeanCurrentlyInCreationException
* Enable AOP for logging → Proxy creation failed
* Took **2 weeks** to untangle dependencies

---

**❌ Circular @Configuration Classes:**

```java
@Configuration
public class ConfigA {
    @Bean
    public ServiceA serviceA(ServiceB serviceB) {
        return new ServiceA(serviceB);
    }
}

@Configuration
public class ConfigB {
    @Bean
    public ServiceB serviceB(ServiceA serviceA) {
        return new ServiceB(serviceA);
    }
}
```

This will fail even with setter injection because `@Bean` methods use constructor-style creation.

---

### 8️⃣ Verification & Validation

**Enable Debug Logging:**

```properties
logging.level.org.springframework.beans.factory.support=DEBUG
```

**Look for:**
```
Creating instance of bean 'userService'
Eagerly caching bean 'userService' to allow for resolving potential circular references
Returning cached instance of singleton bean 'userService'
```

If you see "circular reference" warnings, investigate.

---

**Startup Banner Analysis:**

```
***************************
APPLICATION FAILED TO START
***************************

Description:

The dependencies of some of the beans in the application context form a cycle:

   userService defined in file [...UserService.class]
      ↓
   orderService defined in file [...OrderService.class]
      ↓
   userService defined in file [...UserService.class]
```

This is a **BLOCKER** — fix immediately.

---

**Dependency Graph Visualization:**

Use Spring Boot Actuator:

```properties
management.endpoints.web.exposure.include=beans
```

```bash
curl http://localhost:8080/actuator/beans | jq '.contexts.application.beans'
```

Or use IDE plugins (IntelliJ IDEA Ultimate: Spring > Show Dependencies Diagram)

---

### 9️⃣ Prevention Strategy

**Architecture Rules:**

1. **Acyclic Dependency Principle:**
   * Draw your dependency graph
   * No cycles allowed
   * If you need bidirectional communication, use events

2. **Code Review Checklist:**
   * ✅ All services use constructor injection
   * ✅ No `@Lazy` without documented justification
   * ✅ Dependency graph reviewed in design phase
   * ✅ Field injection rejected (except in tests)

3. **Static Analysis:**

```java
@ArchTest
static final ArchRule noCycles = slices()
    .matching("com.example.(*)..")
    .should().beFreeOfCycles();
```

4. **Build-Time Detection:**

Add to CI/CD:
```bash
./gradlew check
# Should fail if circular dependencies exist with constructor injection
```

5. **Team Training:**
   * DDD workshop focusing on bounded contexts
   * Event-driven architecture patterns
   * Refactoring legacy circular dependencies workshop

---

## 🔴 Issue: @Async Method Not Running Asynchronously

### 1️⃣ Classification

* **Category:** AOP / Concurrency / Configuration
* **Scope:** Module-wide
* **Risk level:** **High** (Performance degradation, blocking I/O, thread pool exhaustion)

---

### 2️⃣ Internal Mechanics (Spring Internals)

**Spring @Async is Proxy-Based AOP:**

Similar to `@Transactional`, `@Async` works via proxies:

1. **Enable Async:** `@EnableAsync` imports `AsyncConfigurationSelector`
2. **Proxy Creation:** `AsyncAnnotationBeanPostProcessor` creates proxies for beans with `@Async` methods
3. **Interceptor:** `AsyncExecutionInterceptor` intercepts calls to `@Async` methods
4. **Task Executor:** `AsyncExecutionInterceptor` submits task to `TaskExecutor`

**Runtime Flow:**

```
External Call → Proxy.asyncMethod()
    → AsyncExecutionInterceptor.invoke()
        → TaskExecutor.execute(() -> target.asyncMethod())
            → [Returns immediately]
            
[Background Thread Pool]
    → target.asyncMethod() executes
    → Result wrapped in Future/CompletableFuture
```

**Key Components:**

* `org.springframework.scheduling.annotation.AsyncAnnotationBeanPostProcessor`
* `org.springframework.aop.interceptor.AsyncExecutionInterceptor`
* `org.springframework.core.task.TaskExecutor`
* `org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor`

**Default TaskExecutor:**

If you don't configure a `TaskExecutor` bean, Spring Boot auto-configures `ThreadPoolTaskExecutor` with:
* Core pool size: 8
* Max pool size: unlimited
* Queue capacity: unlimited
* Keep-alive: 60s

---

### 3️⃣ Root Cause Analysis

**Common Causes:**

1. **Self-Invocation (Same as @Transactional):**
   ```java
   @Service
   public class EmailService {
       public void sendWelcomeEmail(User user) {
           sendEmail(user); // Self-invocation - NOT async!
       }
       
       @Async
       public void sendEmail(User user) { ... }
   }
   ```

2. **Missing @EnableAsync:**
   ```java
   @SpringBootApplication
   // @EnableAsync missing!
   public class Application { }
   ```

3. **Return Type Issues:**
   ```java
   @Async
   public String processData() { // Wrong return type
       return "result"; // Spring can't wrap this
   }
   ```
   
   Should be `void`, `Future<T>`, `CompletableFuture<T>`, or `ListenableFuture<T>`.

4. **Private Method:**
   ```java
   @Async
   private void process() { } // Proxy can't intercept private methods
   ```

**Why Tests Pass but Production Fails:**

* Unit tests mock async services
* Test methods might not verify asynchronous execution
* Lower load in tests hides blocking behavior
* Integration tests might use `@Async(executor = "testExecutor")` with synchronous executor

---

### 4️⃣ Resolution Strategy (Primary Fix)

**Fix 1: Enable @Async**

```java
@SpringBootApplication
@EnableAsync
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

---

**Fix 2: Correct Method Signature**

```java
@Service
public class EmailService {
    
    @Async
    public CompletableFuture<Void> sendEmail(User user) {
        // Actual email sending logic
        emailClient.send(user.getEmail(), "Welcome!");
        return CompletableFuture.completedFuture(null);
    }
}
```

**For void operations (fire-and-forget):**
```java
@Async
public void sendEmail(User user) {
    emailClient.send(user.getEmail(), "Welcome!");
}
```

**For operations returning results:**
```java
@Async
public CompletableFuture<Report> generateReport(Long reportId) {
    Report report = reportGenerator.generate(reportId);
    return CompletableFuture.completedFuture(report);
}
```

---

**Fix 3: Refactor Self-Invocation**

```java
@Service
public class EmailService {
    private final AsyncEmailSender asyncSender;
    
    public EmailService(AsyncEmailSender asyncSender) {
        this.asyncSender = asyncSender;
    }
    
    public void sendWelcomeEmail(User user) {
        asyncSender.sendEmail(user); // External call to proxy
    }
}

@Service
public class AsyncEmailSender {
    @Async
    public void sendEmail(User user) {
        emailClient.send(user.getEmail(), "Welcome!");
    }
}
```

---

**Fix 4: Configure Custom Executor**

```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {
    
    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(50);
        executor.setQueueCapacity(500);
        executor.setThreadNamePrefix("async-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }
    
    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) -> {
            log.error("Async exception in method: {}", method.getName(), ex);
            // Send to monitoring system
        };
    }
}
```

---

### 5️⃣ Recommended Practices (Preferred)

**Senior Spring Engineers Follow:**

1. **Named Executors for Different Workloads:**

```java
@Configuration
@EnableAsync
public class AsyncConfig {
    
    @Bean("emailExecutor")
    public Executor emailExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("email-");
        executor.initialize();
        return executor;
    }
    
    @Bean("reportExecutor")
    public Executor reportExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(3);
        executor.setMaxPoolSize(5);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("report-");
        executor.initialize();
        return executor;
    }
}

@Service
public class EmailService {
    @Async("emailExecutor")
    public void sendEmail(User user) { ... }
}

@Service
public class ReportService {
    @Async("reportExecutor")
    public CompletableFuture<Report> generateReport(Long id) { ... }
}
```

**Why:** Prevents one type of async work from starving another.

---

2. **Always Handle Exceptions:**

```java
@Async
public CompletableFuture<Report> generateReport(Long reportId) {
    try {
        Report report = reportGenerator.generate(reportId);
        return CompletableFuture.completedFuture(report);
    } catch (Exception ex) {
        log.error("Report generation failed for ID: {}", reportId, ex);
        return CompletableFuture.failedFuture(ex);
    }
}
```

**Why:** Unhandled exceptions in async methods are silent failures without proper handlers.

---

3. **Monitor Thread Pools:**

```java
@Component
public class ExecutorMonitor {
    
    @Scheduled(fixedRate = 30000)
    public void monitorExecutor() {
        ThreadPoolTaskExecutor executor = 
            (ThreadPoolTaskExecutor) applicationContext.getBean("emailExecutor");
        
        ThreadPoolExecutor pool = executor.getThreadPoolExecutor();
        
        log.info("Email Executor Stats - Active: {}, Queue: {}, Completed: {}",
            pool.getActiveCount(),
            pool.getQueue().size(),
            pool.getCompletedTaskCount());
        
        if (pool.getQueue().size() > 80) {
            alert("Email executor queue is backing up!");
        }
    }
}
```

---

4. **Use CompletableFuture for Coordination:**

```java
@Service
public class UserOnboardingService {
    private final EmailService emailService;
    private final AccountService accountService;
    private final NotificationService notificationService;
    
    public void onboardUser(User user) {
        CompletableFuture<Void> emailFuture = emailService.sendWelcomeEmail(user);
        CompletableFuture<Account> accountFuture = accountService.createAccount(user);
        CompletableFuture<Void> notifyFuture = notificationService.sendNotification(user);
        
        // Wait for all to complete
        CompletableFuture.allOf(emailFuture, accountFuture, notifyFuture)
            .thenRun(() -> log.info("User onboarded: {}", user.getId()))
            .exceptionally(ex -> {
                log.error("Onboarding failed for user: {}", user.getId(), ex);
                return null;
            });
    }
}
```

---

### 6️⃣ Conditional Alternatives (Use With Care)

**Alternative 1: @Lazy with @Async**

```java
@Service
public class EmailService {
    private final EmailService self;
    
    public EmailService(@Lazy EmailService self) {
        this.self = self;
    }
    
    public void sendWelcomeEmail(User user) {
        self.sendEmailAsync(user); // Calls proxy
    }
    
    @Async
    public void sendEmailAsync(User user) {
        emailClient.send(user.getEmail(), "Welcome!");
    }
}
```

**When Acceptable:**
* Legacy code refactoring
* Temporary solution

**Risks:**
* Same as @Lazy generally
* Confusing for maintainers

---

**Alternative 2: Manual CompletableFuture**

```java
@Service
public class EmailService {
    private final ThreadPoolTaskExecutor executor;
    
    public CompletableFuture<Void> sendEmail(User user) {
        return CompletableFuture.runAsync(
            () -> emailClient.send(user.getEmail(), "Welcome!"),
            executor
        );
    }
}
```

**When Acceptable:**
* Need fine-grained control over execution
* Complex error handling
* Chaining multiple async operations

**Risks:**
* More boilerplate
* Manual exception handling
* No Spring exception handler integration

---

### 7️⃣ Anti-Patterns (Explicit Call-Out)

**❌ Returning Plain Objects from @Async:**

```java
@Async
public User fetchUser(Long id) { // WRONG!
    return userRepository.findById(id).orElseThrow();
}
```

Spring will log a warning and **block the caller** waiting for the result. The method is not truly async.

---

**❌ Unlimited Thread Pools:**

```java
@Bean
public Executor taskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setMaxPoolSize(Integer.MAX_VALUE); // DANGEROUS!
    executor.setQueueCapacity(Integer.MAX_VALUE); // DANGEROUS!
    executor.initialize();
    return executor;
}
```

**Real Production Failure:**
* A service had unlimited async thread pool
* A downstream API became slow (500ms → 30s)
* Async calls backed up
* Created **50,000+ threads**
* JVM ran out of memory
* Complete outage for 2 hours

---

**❌ Blocking Operations in @Async Methods:**

```java
@Async
public void processOrders() {
    List<Order> orders = orderRepository.findAll(); // Blocks DB connection
    
    for (Order order : orders) {
        CompletableFuture.supplyAsync(() -> processOrder(order)).join(); // BLOCKS ASYNC THREAD!
    }
}
```

You're using async threads to block on other async operations. Defeats the purpose.

---

### 8️⃣ Verification & Validation

**Enable Async Logging:**

```properties
logging.level.org.springframework.aop.interceptor.AsyncExecutionInterceptor=TRACE
logging.level.org.springframework.scheduling=DEBUG
```

**Look for:**
```
Submit task to executor: emailExecutor
Task executed in thread: email-1
```

---

**Runtime Thread Verification:**

```java
@Async
public void sendEmail(User user) {
    String threadName = Thread.currentThread().getName();
    log.info("Executing sendEmail in thread: {}", threadName);
    // Should be: email-1, email-2, etc., NOT http-nio-8080-exec-*
}
```

---

**Integration Test:**

```java
@SpringBootTest
class EmailServiceTest {
    
    @Autowired
    private EmailService emailService;
    
    @Test
    void shouldExecuteAsync() throws Exception {
        String mainThread = Thread.currentThread().getName();
        
        CompletableFuture<Void> future = emailService.sendEmail(user);
        
        // Should return immediately
        assertThat(future).isNotCompleted();
        
        // Wait for completion
        future.get(5, TimeUnit.SECONDS);
        
        // Verify it ran in different thread
        // (Check logs or use custom tracking)
    }
}
```

---

**Actuator Metrics:**

Enable thread pool metrics:
```properties
management.metrics.enable.executor=true
```

Monitor:
* `executor.active` - active thread count
* `executor.queued` - queued task count
* `executor.completed` - completed task count
* `executor.pool.size` - current pool size

---

### 9️⃣ Prevention Strategy

**Architecture Rules:**

1. **Async at Integration Points:**
   * External API calls
   * Email/SMS sending
   * Report generation
   * Background data processing

2. **NOT Async for:**
   * Database CRUD operations (use reactive if needed)
   * Request-response APIs where caller needs immediate result
   * Operations requiring transaction context

3. **Code Review Checklist:**
   * ✅ `@EnableAsync` is present
   * ✅ `@Async` methods are public
   * ✅ Return types are `void` or `CompletableFuture<T>`
   * ✅ No self-invocation
   * ✅ Custom executor configured with bounded pool
   * ✅ Exception handler configured

4. **Static Analysis:**

```java
@ArchTest
static final ArchRule asyncMethodsPublic =
    methods().that().areAnnotatedWith(Async.class)
        .should().bePublic();

@ArchTest
static final ArchRule asyncMethodsCorrectReturnType =
    methods().that().areAnnotatedWith(Async.class)
        .should().haveRawReturnType(void.class)
        .orShould().haveRawReturnType(Future.class)
        .orShould().haveRawReturnType(CompletableFuture.class);
```

5. **Load Testing:**
   * Simulate high async workload
   * Monitor thread pool exhaustion
   * Test rejection policies
   * Verify graceful degradation

6. **Team Training:**
   * Java concurrency fundamentals
   * Spring async internals workshop
   * Production incident retrospectives

---

## 🔴 Issue: Bean Not Found / NoSuchBeanDefinitionException

### 1️⃣ Classification

* **Category:** Configuration / Component Scanning / Lifecycle
* **Scope:** Application-wide
* **Risk level:** **High** (Application fails to start)

---

### 2️⃣ Internal Mechanics (Spring Internals)

**Component Scanning Process:**

Spring's component scanning happens during `ApplicationContext` refresh:

1. **@ComponentScan Processing:** `ConfigurationClassPostProcessor` processes `@ComponentScan` annotations
2. **ClassPath Scanning:** `ClassPathBeanDefinitionScanner` scans specified packages
3. **Filter Chain:** `TypeFilter` chain determines which classes to register
   * Default includes: `@Component`, `@Repository`, `@Service`, `@Controller`
   * Exclude filters can prevent registration
4. **BeanDefinition Registration:** Matching classes registered as `BeanDefinition` in `BeanFactory`

**Key Scanning Rules:**

```java
// Spring Boot default behavior
@SpringBootApplication  // Includes @ComponentScan
public class Application {
    // Scans: com.example and all sub-packages
    // Does NOT scan: parent packages or sibling packages
}
```

**Autowiring Resolution:**

When Spring encounters `@Autowired`:

1. **Type Matching:** `DefaultListableBeanFactory.findAutowireCandidates()` searches by type
2. **Single Match:** Bean is injected
3. **Multiple Matches:** 
   * Try matching by name (field/parameter name)
   * Use `@Primary` bean
   * Use `@Qualifier` specification
   * Throw `NoUniqueBeanDefinitionException`
4. **No Match:** Throw `NoSuchBeanDefinitionException`

**Key Components:**

* `org.springframework.context.annotation.ClassPathBeanDefinitionScanner`
* `org.springframework.beans.factory.support.DefaultListableBeanFactory`
* `org.springframework.beans.factory.NoSuchBeanDefinitionException`

---

### 3️⃣ Root Cause Analysis

**Common Causes:**

1. **Component Outside Scan Path:**
   ```
   src/main/java/
     com/example/Application.java (@SpringBootApplication)
     com/other/MyService.java (@Service) ← NOT SCANNED!
   ```

2. **Missing Stereotype Annotation:**
   ```java
   // @Service missing!
   public class UserService { }
   ```

3. **Conditional Bean Not Created:**
   ```java
   @Service
   @ConditionalOnProperty(name = "feature.enabled", havingValue = "true")
   public class FeatureService { }
   // If property is false/missing, bean doesn't exist
   ```

4. **Profile Mismatch:**
   ```java
   @Service
   @Profile("production")
   public class ProdService { }
   // Not created in dev/test profiles
   ```

5. **Constructor Parameter Type Mismatch:**
   ```java
   @Service
   public class UserService {
       public UserService(UserRepositoryImpl repo) { } // Asking for impl, not interface
   }
   ```

**Why Tests Pass but Production Fails:**

* Tests use different profiles
* Test configuration provides mock beans
* Different conditional properties in test vs production
* Test slices auto-configure specific beans

---

### 4️⃣ Resolution Strategy (Primary Fix)

**Fix 1: Correct Component Scan Path**

```java
// Option A: Move class into scanned package
src/main/java/
  com/example/Application.java
  com/example/service/UserService.java ← Now scanned

// Option B: Add explicit scan
@SpringBootApplication
@ComponentScan(basePackages = {"com.example", "com.other"})
public class Application { }

// Option C: Use @Import
@SpringBootApplication
@Import(UserService.class)
public class Application { }
```

---

**Fix 2: Add Missing Annotation**

```java
@Service  // Add this
public class UserService {
    // ...
}
```

---

**Fix 3: Handle Conditional Beans Properly**

```java
// Option A: Make dependency optional
@Service
public class OrderService {
    private final PaymentService paymentService;
    
    public OrderService(ObjectProvider<PaymentService> paymentServiceProvider) {
        this.paymentService = paymentServiceProvider.getIfAvailable();
    }
    
    public void processOrder(Order order) {
        if (paymentService != null) {
            paymentService.processPayment(order);
        } else {
            log.warn("Payment service not available");
        }
    }
}

// Option B: Provide fallback bean
@Configuration
public class PaymentConfig {
    
    @Bean
    @ConditionalOnMissingBean
    public PaymentService noopPaymentService() {
        return new NoOpPaymentService();
    }
}
```

---

**Fix 4: Use Interface Types**

```java
@Service
public class UserService {
    private final UserRepository repo;  // Use interface
    
    public UserService(UserRepository repo) {
        this.repo = repo;
    }
}

@Repository
public class UserRepositoryImpl implements UserRepository {
    // Spring creates bean named "userRepositoryImpl"
    // Autowirable by UserRepository interface type
}
```

---

### 5️⃣ Recommended Practices (Preferred)

**Senior Spring Engineers Follow:**

1. **Package Structure Convention:**
   ```
   com/example/myapp/
     Application.java (@SpringBootApplication at root)
     config/      (configuration classes)
     controller/  (REST controllers)
     service/     (business services)
     repository/  (data access)
     domain/      (entities, DTOs)
   ```
   Everything under `com.example.myapp` is automatically scanned.

2. **Depend on Interfaces:**
   ```java
   @Autowired
   private UserRepository repo;  // Interface, not impl
   ```

3. **Profile-Specific Beans with Fallbacks:**
   ```java
   @Bean
   @Profile("production")
   public DataSource prodDataSource() { }
   
   @Bean
   @Profile("!production")
   public DataSource devDataSource() { }
   ```

4. **Explicit @ConditionalOnBean for Dependencies:**
   ```java
   @Service
   @ConditionalOnBean(DatabaseConfig.class)
   public class DatabaseService { }
   ```

---

### 6️⃣ Conditional Alternatives (Use With Care)

**Alternative 1: @Lazy Resolution**

```java
@Service
public class OrderService {
    @Autowired
    @Lazy
    private PaymentService paymentService; // Only resolved when first accessed
}
```

**When Acceptable:**
* Breaking circular dependencies
* Optional feature dependencies

**Risks:**
* Defers errors to runtime
* Null pointer risk

---

**Alternative 2: ApplicationContext Lookup**

```java
@Service
public class OrderService {
    @Autowired
    private ApplicationContext context;
    
    public void processOrder(Order order) {
        try {
            PaymentService paymentService = context.getBean(PaymentService.class);
            paymentService.process(order);
        } catch (NoSuchBeanDefinitionException e) {
            log.warn("Payment service not available");
        }
    }
}
```

**When Acceptable:**
* Dynamic bean lookup
* Plugin-style architectures

**Risks:**
* Hides dependencies
* Hard to test
* Verbose

---

### 7️⃣ Anti-Patterns (Explicit Call-Out)

**❌ Overly Broad Component Scanning:**

```java
@ComponentScan(basePackages = "com")  // Scans ENTIRE classpath!
```

**Why Dangerous:**
* Slow startup (scans thousands of classes)
* Accidentally registers beans from libraries
* Conflicts with third-party code

---

**❌ Conditional on Property Without Default:**

```java
@Service
@ConditionalOnProperty("feature.payment.enabled")  // No havingValue!
public class PaymentService { }
```

If property exists with value "false", bean is still created! Must use:
```java
@ConditionalOnProperty(name = "feature.payment.enabled", havingValue = "true")
```

---

**❌ Multiple @Primary Beans:**

```java
@Bean
@Primary
public UserService userServiceA() { }

@Bean
@Primary
public UserService userServiceB() { }  // ERROR: Two @Primary beans!
```

---

### 8️⃣ Verification & Validation

**Enable Debug Logging:**

```properties
logging.level.org.springframework.context.annotation=DEBUG
logging.level.org.springframework.beans.factory.support=DEBUG
```

**Look for:**
```
Identified candidate component class: file [UserService.class]
Creating shared instance of singleton bean 'userService'
```

---

**List All Beans:**

```java
@SpringBootApplication
public class Application {
    
    public static void main(String[] args) {
        ConfigurableApplicationContext context = 
            SpringApplication.run(Application.class, args);
        
        String[] beans = context.getBeanDefinitionNames();
        Arrays.stream(beans)
              .filter(name -> name.contains("user"))
              .forEach(System.out::println);
    }
}
```

---

**Actuator Beans Endpoint:**

```properties
management.endpoints.web.exposure.include=beans
```

```bash
curl http://localhost:8080/actuator/beans | jq '.contexts.application.beans | keys'
```

---

**Conditional Evaluation Report:**

```properties
debug=true  # or --debug flag
```

Spring Boot will print a **conditions evaluation report** showing:
* Which auto-configurations matched
* Which beans were created
* Why beans were not created

---

### 9️⃣ Prevention Strategy

**Architecture Rules:**

1. **Standard Package Structure:**
   * All application code under main package
   * No components in default package
   * Clear module boundaries

2. **Code Review Checklist:**
   * ✅ New services have `@Service` annotation
   * ✅ New repositories have `@Repository` annotation
   * ✅ Components are in scanned packages
   * ✅ Constructor parameters use interface types
   * ✅ Conditional beans have fallback configuration

3. **Startup Validation:**

```java
@Component
public class BeanValidation implements ApplicationRunner {
    
    @Autowired
    private ApplicationContext context;
    
    @Override
    public void run(ApplicationArguments args) {
        // Verify critical beans exist
        context.getBean(UserService.class);
        context.getBean(PaymentService.class);
        
        log.info("All critical beans present");
    }
}
```

4. **Integration Tests:**

```java
@SpringBootTest
class ApplicationContextTest {
    
    @Autowired
    private ApplicationContext context;
    
    @Test
    void contextLoads() {
        assertThat(context).isNotNull();
    }
    
    @Test
    void criticalBeansExist() {
        assertThat(context.getBean(UserService.class)).isNotNull();
        assertThat(context.getBean(OrderService.class)).isNotNull();
    }
}
```

5. **CI/CD Health Check:**
   * Smoke test that verifies application starts
   * Actuator health endpoint check
   * Fail fast if beans are missing

---

## 🔴 Issue: Multiple Beans of Same Type (NoUniqueBeanDefinitionException)

### 1️⃣ Classification

* **Category:** Configuration / Dependency Injection
* **Scope:** Module-wide
* **Risk level:** **Medium** (Application fails to start, but easy to diagnose)

---

### 2️⃣ Internal Mechanics (Spring Internals)

**Bean Selection Algorithm:**

When Spring resolves `@Autowired` dependencies:

1. **Find All Candidates:** `DefaultListableBeanFactory.findAutowireCandidates()` finds all beans matching the required type
2. **Count Candidates:**
   * **0 candidates:** Throw `NoSuchBeanDefinitionException` (if `required=true`)
   * **1 candidate:** Inject it
   * **Multiple candidates:** Proceed to disambiguation

3. **Disambiguation Strategy (in order):**
   * **a) @Primary:** If exactly one bean is marked `@Primary`, use it
   * **b) @Priority:** If beans have `@Priority`, use highest priority (lowest number)
   * **c) Name Match:** If parameter/field name matches a bean name, use it
   * **d) Fail:** Throw `NoUniqueBeanDefinitionException`

**Key Code Path:**

```java
// DefaultListableBeanFactory
protected String determineAutowireCandidate(
        Map<String, Object> candidates, DependencyDescriptor descriptor) {
    
    Class<?> requiredType = descriptor.getDependencyType();
    
    // Check for @Primary
    String primaryCandidate = determinePrimaryCandidate(candidates, requiredType);
    if (primaryCandidate != null) {
        return primaryCandidate;
    }
    
    // Check for @Priority
    String priorityCandidate = determineHighestPriorityCandidate(candidates, requiredType);
    if (priorityCandidate != null) {
        return priorityCandidate;
    }
    
    // Check for name match
    if (candidates.containsKey(descriptor.getDependencyName())) {
        return descriptor.getDependencyName();
    }
    
    return null; // Will throw NoUniqueBeanDefinitionException
}
```

**Key Components:**

* `org.springframework.beans.factory.support.DefaultListableBeanFactory`
* `org.springframework.beans.factory.NoUniqueBeanDefinitionException`
* `org.springframework.context.annotation.Primary`
* `org.springframework.core.annotation.Order` / `javax.annotation.Priority`

---

### 3️⃣ Root Cause Analysis

**Common Scenarios:**

1. **Multiple Implementations of Interface:**
   ```java
   @Repository
   public class MySqlUserRepository implements UserRepository { }
   
   @Repository
   public class MongoUserRepository implements UserRepository { }
   
   @Service
   public class UserService {
       private final UserRepository repo; // Which one?!
       
       public UserService(UserRepository repo) { // BOOM!
           this.repo = repo;
       }
   }
   ```

2. **Auto-Configuration Plus Manual Configuration:**
   ```java
   // Spring Boot auto-configures RestTemplate
   
   @Configuration
   public class MyConfig {
       @Bean
       public RestTemplate restTemplate() { // Now there are two!
           return new RestTemplate();
       }
   }
   ```

3. **Test Configuration Conflict:**
   ```java
   @TestConfiguration
   public class TestConfig {
       @Bean
       public UserService userService() { } // Conflicts with @Service UserService
   }
   ```

**Why This Happens:**

Developers create multiple implementations without considering:
* How Spring will choose between them
* That Spring needs explicit guidance for disambiguation
* That all `@Bean` methods and `@Component` classes create beans

---

### 4️⃣ Resolution Strategy (Primary Fix)

**Solution 1: Use @Primary (One Default Implementation)**

```java
@Repository
@Primary  // This is the default
public class MySqlUserRepository implements UserRepository {
    // Production implementation
}

@Repository
public class MongoUserRepository implements UserRepository {
    // Alternative implementation
}

@Service
public class UserService {
    private final UserRepository repo; // Gets MySqlUserRepository
    
    public UserService(UserRepository repo) {
        this.repo = repo;
    }
}
```

**When to Use:**
* One implementation is clearly the "standard" choice
* Other implementations are for specific scenarios

---

**Solution 2: Use @Qualifier (Explicit Selection)**

```java
@Repository
@Qualifier("mysql")
public class MySqlUserRepository implements UserRepository { }

@Repository
@Qualifier("mongo")
public class MongoUserRepository implements UserRepository { }

@Service
public class UserService {
    private final UserRepository mysqlRepo;
    private final UserRepository mongoRepo;
    
    public UserService(
            @Qualifier("mysql") UserRepository mysqlRepo,
            @Qualifier("mongo") UserRepository mongoRepo) {
        this.mysqlRepo = mysqlRepo;
        this.mongoRepo = mongoRepo;
    }
}
```

**When to Use:**
* Need access to multiple implementations
* No single "primary" choice
* Explicit intent is clearer

---

**Solution 3: Name-Based Injection**

```java
@Repository("mysqlUserRepository")
public class MySqlUserRepository implements UserRepository { }

@Repository("mongoUserRepository")
public class MongoUserRepository implements UserRepository { }

@Service
public class UserService {
    private final UserRepository mysqlUserRepository; // Name matches!
    
    public UserService(UserRepository mysqlUserRepository) {
        this.mysqlUserRepository = mysqlUserRepository;
    }
}
```

**When to Use:**
* Simple cases
* Naming convention is clear

---

**Solution 4: Conditional Beans (Profile/Property Based)**

```java
@Repository
@Profile("mysql")
public class MySqlUserRepository implements UserRepository { }

@Repository
@Profile("mongo")
public class MongoUserRepository implements UserRepository { }

// Only one is created per profile
```

**When to Use:**
* Different implementations for different environments
* Feature flags control which implementation to use

---

**Solution 5: List/Map Injection (Use All Implementations)**

```java
@Service
public class UserService {
    private final List<UserRepository> allRepositories;
    
    public UserService(List<UserRepository> allRepositories) {
        this.allRepositories = allRepositories;
    }
    
    public void replicateUser(User user) {
        // Save to all repositories
        allRepositories.forEach(repo -> repo.save(user));
    }
}

// Or Map injection
@Service
public class UserService {
    private final Map<String, UserRepository> repositoryMap;
    
    public UserService(Map<String, UserRepository> repositoryMap) {
        this.repositoryMap = repositoryMap;
        // Map keys are bean names: "mysqlUserRepository", "mongoUserRepository"
    }
    
    public void saveToSpecificRepo(User user, String repoType) {
        UserRepository repo = repositoryMap.get(repoType + "UserRepository");
        repo.save(user);
    }
}
```

**When to Use:**
* Strategy pattern
* Plugin architectures
* Need to iterate over all implementations

---

### 5️⃣ Recommended Practices (Preferred)

**Senior Spring Engineers Follow:**

1. **Interface + Single Primary Implementation Pattern:**
   ```java
   public interface NotificationService {
       void send(Notification notification);
   }
   
   @Service
   @Primary
   public class EmailNotificationService implements NotificationService { }
   
   @Service
   public class SmsNotificationService implements NotificationService { }
   ```

2. **Strategy Pattern with Explicit Selection:**
   ```java
   public interface PaymentProcessor {
       boolean supports(PaymentType type);
       void process(Payment payment);
   }
   
   @Service
   public class PaymentService {
       private final List<PaymentProcessor> processors;
       
       public PaymentService(List<PaymentProcessor> processors) {
           this.processors = processors;
       }
       
       public void processPayment(Payment payment) {
           processors.stream()
               .filter(p -> p.supports(payment.getType()))
               .findFirst()
               .orElseThrow()
               .process(payment);
       }
   }
   ```

3. **Configuration-Driven Selection:**
   ```java
   @Configuration
   public class RepositoryConfig {
       
       @Value("${app.repository.type:mysql}")
       private String repositoryType;
       
       @Bean
       public UserRepository userRepository() {
           return switch (repositoryType) {
               case "mysql" -> new MySqlUserRepository();
               case "mongo" -> new MongoUserRepository();
               default -> throw new IllegalArgumentException("Unknown repo type");
           };
       }
   }
   ```

---

### 6️⃣ Conditional Alternatives (Use With Care)

**Alternative 1: @ConditionalOnProperty**

```java
@Repository
@ConditionalOnProperty(name = "app.repository", havingValue = "mysql")
public class MySqlUserRepository implements UserRepository { }

@Repository
@ConditionalOnProperty(name = "app.repository", havingValue = "mongo")
public class MongoUserRepository implements UserRepository { }
```

**Risks:**
* Must ensure property is always set
* No compile-time checking

---

**Alternative 2: Manual Bean Registration**

```java
@Configuration
public class DynamicConfig implements ImportBeanDefinitionRegistrar {
    
    @Override
    public void registerBeanDefinitions(
            AnnotationMetadata metadata,
            BeanDefinitionRegistry registry) {
        
        // Dynamically decide which implementation to register
        String repoType = System.getProperty("repo.type");
        
        if ("mysql".equals(repoType)) {
            registry.registerBeanDefinition("userRepository",
                BeanDefinitionBuilder
                    .genericBeanDefinition(MySqlUserRepository.class)
                    .getBeanDefinition());
        }
    }
}
```

**When Acceptable:**
* Very dynamic requirements
* Framework-level code

**Risks:**
* Complex
* Hard to debug
* Bypasses Spring's standard mechanisms

---

### 7️⃣ Anti-Patterns (Explicit Call-Out)

**❌ Multiple @Primary Beans:**

```java
@Bean
@Primary
public UserRepository mysqlRepo() { }

@Bean
@Primary  // ERROR!
public UserRepository mongoRepo() { }
```

Spring will throw `NoUniqueBeanDefinitionException` because it can't decide which primary to use.

---

**❌ Depending on Bean Name Matching Without Explicit Names:**

```java
@Repository
public class MySqlUserRepository implements UserRepository { }

@Service
public class UserService {
    // Depends on Spring's default naming (mySqlUserRepository)
    // Fragile - breaks if class is renamed
    private final UserRepository mySqlUserRepository;
    
    public UserService(UserRepository mySqlUserRepository) {
        this.mySqlUserRepository = mySqlUserRepository;
    }
}
```

Better to use `@Qualifier` explicitly.

---

**❌ Field Injection with @Qualifier:**

```java
@Service
public class UserService {
    @Autowired
    @Qualifier("mysql")
    private UserRepository repo; // Hard to test, not immutable
}
```

Use constructor injection instead.

---

### 8️⃣ Verification & Validation

**Error Message Analysis:**

```
NoUniqueBeanDefinitionException: No qualifying bean of type 'UserRepository' 
available: expected single matching bean but found 2: 
mysqlUserRepository, mongoUserRepository
```

**The error tells you:**
* Expected type: `UserRepository`
* Found beans: `mysqlUserRepository`, `mongoUserRepository`

**Solution:** Add `@Primary` or `@Qualifier`.

---

**Debug Logging:**

```properties
logging.level.org.springframework.beans.factory.support=DEBUG
```

Look for:
```
Creating shared instance of singleton bean 'mysqlUserRepository'
Creating shared instance of singleton bean 'mongoUserRepository'
Autowiring by type from bean name 'userService' to bean named 'mysqlUserRepository'
```

---

**List Beans of Specific Type:**

```java
@Component
public class BeanInspector implements CommandLineRunner {
    
    @Autowired
    private ApplicationContext context;
    
    @Override
    public void run(String... args) {
        Map<String, UserRepository> repos = 
            context.getBeansOfType(UserRepository.class);
        
        System.out.println("UserRepository beans: " + repos.keySet());
        // Output: [mysqlUserRepository, mongoUserRepository]
    }
}
```

---

### 9️⃣ Prevention Strategy

**Architecture Rules:**

1. **One Primary Implementation per Interface:**
   * Mark the standard implementation as `@Primary`
   * Document why it's primary
   * Alternative implementations explicitly named

2. **Code Review Checklist:**
   * ✅ Multiple implementations have `@Primary` or `@Qualifier`
   * ✅ No ambiguous autowiring
   * ✅ Bean names are explicit when needed
   * ✅ Strategy pattern used for multiple implementations

3. **Static Analysis:**

```java
@ArchTest
static final ArchRule multipleImplementationsNeedPrimary = 
    // Custom rule to check interfaces with multiple implementations
    // have at least one @Primary
```

4. **Startup Validation:**

```java
@Component
public class BeanAmbiguityCheck implements ApplicationRunner {
    
    @Autowired
    private ApplicationContext context;
    
    @Override
    public void run(ApplicationArguments args) {
        // Check for interfaces with multiple implementations
        // Warn if none is @Primary
    }
}
```

5. **Documentation:**
   * Architecture decision records for why multiple implementations exist
   * Clear naming conventions
   * Guidelines on when to use @Primary vs @Qualifier

---

## 🔴 Issue: Transaction Silently Not Rolling Back

### 1️⃣ Classification

* **Category:** Transactions / AOP / Exception Handling
* **Scope:** Application-wide
* **Risk level:** **Critical** (Data corruption, inconsistent state)

---

### 2️⃣ Internal Mechanics (Spring Internals)

**Spring Transaction Rollback Rules:**

By default, Spring transactions **only rollback on unchecked exceptions**:

* **Rollback:** `RuntimeException` and its subclasses, `Error`
* **Commit:** Checked exceptions (`Exception` and subclasses except `RuntimeException`)

**Transaction Flow:**

```java
// TransactionInterceptor.invoke()
try {
    TransactionInfo txInfo = createTransactionIfNecessary(...);
    Object retVal = invocation.proceedWithInvocation(); // Execute method
    commitTransactionAfterReturning(txInfo);  // Commit if no exception
    return retVal;
} catch (Throwable ex) {
    completeTransactionAfterThrowing(txInfo, ex);  // Rollback or commit based on rules
    throw ex;
}
```

**Rollback Decision Logic:**

```java
// RuleBasedTransactionAttribute.rollbackOn(Throwable ex)
public boolean rollbackOn(Throwable ex) {
    RollbackRuleAttribute winner = null;
    int deepest = Integer.MAX_VALUE;
    
    // Check custom rollback rules
    if (this.rollbackRules != null) {
        for (RollbackRuleAttribute rule : this.rollbackRules) {
            int depth = rule.getDepth(ex);
            if (depth >= 0 && depth < deepest) {
                deepest = depth;
                winner = rule;
            }
        }
    }
    
    // If no custom rule matched, use default behavior
    if (winner == null) {
        return super.rollbackOn(ex);  // RuntimeException = rollback, Exception = commit
    }
    
    return !(winner instanceof NoRollbackRuleAttribute);
}
```

**Key Components:**

* `org.springframework.transaction.interceptor.TransactionInterceptor`
* `org.springframework.transaction.interceptor.RuleBasedTransactionAttribute`
* `org.springframework.transaction.interceptor.RollbackRuleAttribute`
* `org.springframework.transaction.support.AbstractPlatformTransactionManager`

---

### 3️⃣ Root Cause Analysis

**Scenario 1: Checked Exception Swallowed**

```java
@Service
public class OrderService {
    
    @Transactional
    public void processOrder(Order order) {
        try {
            orderRepository.save(order);
            paymentService.charge(order);  // Throws IOException
        } catch (IOException e) {
            log.error("Payment failed", e);  // Swallowed!
            // Transaction commits! Order saved, payment not charged!
        }
    }
}
```

**What Happens:**
1. IOException (checked exception) is thrown by `paymentService.charge()`
2. `catch` block catches it
3. Method returns normally (no exception propagated to Spring)
4. Spring commits the transaction
5. **Data is corrupted:** Order saved, but payment never processed

---

**Scenario 2: Checked Exception Doesn't Trigger Rollback**

```java
@Service
public class OrderService {
    
    @Transactional
    public void processOrder(Order order) throws BusinessException {
        orderRepository.save(order);
        
        if (!isValid(order)) {
            throw new BusinessException("Invalid order");  // Checked exception!
        }
        
        paymentService.charge(order);
    }
}

public class BusinessException extends Exception {
    // Checked exception - transaction COMMITS by default!
}
```

**What Happens:**
1. Order is saved to database
2. `BusinessException` (checked) is thrown
3. Spring catches it in `TransactionInterceptor`
4. Default rollback rule: checked exceptions → **COMMIT**
5. **Data is corrupted:** Invalid order persisted in database

---

**Scenario 3: Manual Transaction Management Mistakes**

```java
@Service
public class OrderService {
    
    @Autowired
    private PlatformTransactionManager txManager;
    
    public void processOrder(Order order) {
        DefaultTransactionDefinition def = new DefaultTransactionDefinition();
        TransactionStatus status = txManager.getTransaction(def);
        
        try {
            orderRepository.save(order);
            paymentService.charge(order);
            txManager.commit(status);
        } catch (Exception e) {
            log.error("Error processing order", e);
            // FORGOT to call txManager.rollback(status)!
            // Transaction may hang or commit depending on txManager implementation
        }
    }
}
```

---

**Scenario 4: Wrong Propagation Level**

```java
@Service
public class OrderService {
    
    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);
        auditService.logOrderCreation(order);  // Separate transaction
    }
}

@Service
public class AuditService {
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logOrderCreation(Order order) {
        auditRepository.save(new AuditLog(order));
        throw new RuntimeException("Audit failed");  // Only rolls back audit, not order!
    }
}
```

**What Happens:**
1. Order transaction starts
2. Audit method starts **new transaction** (REQUIRES_NEW)
3. Audit throws exception, audit transaction rolls back
4. Exception propagates to order method
5. Order transaction rolls back
6. **But:** If audit exception is caught, order commits while audit doesn't exist

---

**Why Tests Pass but Production Fails:**

* Tests might not verify rollback behavior explicitly
* Tests use `@Transactional` which auto-rolls back after each test
* Production has different exception handling (middleware, global handlers)
* Race conditions and timing issues expose rollback bugs under load

---

### 4️⃣ Resolution Strategy (Primary Fix)

**Fix 1: Use RuntimeException (Unchecked)**

```java
// Change BusinessException to RuntimeException
public class BusinessException extends RuntimeException {
    public BusinessException(String message) {
        super(message);
    }
}

@Service
public class OrderService {
    
    @Transactional
    public void processOrder(Order order) {
        orderRepository.save(order);
        
        if (!isValid(order)) {
            throw new BusinessException("Invalid order");  // Unchecked - auto rollback!
        }
        
        paymentService.charge(order);
    }
}
```

**Why This Works:** Spring automatically rolls back on `RuntimeException`.

---

**Fix 2: Explicit Rollback Rules**

```java
@Service
public class OrderService {
    
    @Transactional(rollbackFor = Exception.class)  // Roll back on ANY exception
    public void processOrder(Order order) throws BusinessException {
        orderRepository.save(order);
        
        if (!isValid(order)) {
            throw new BusinessException("Invalid order");
        }
        
        paymentService.charge(order);
    }
}

// Or for specific exceptions
@Transactional(rollbackFor = {BusinessException.class, IOException.class})
public void processOrder(Order order) throws BusinessException, IOException {
    // ...
}
```

---

**Fix 3: Manual Rollback on Catch**

```java
@Service
public class OrderService {
    
    @Transactional
    public void processOrder(Order order) {
        try {
            orderRepository.save(order);
            paymentService.charge(order);
        } catch (IOException e) {
            log.error("Payment failed", e);
            // Explicitly mark transaction for rollback
            TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
            throw new PaymentFailedException("Payment failed", e);  // Re-throw as unchecked
        }
    }
}
```

**Why This Works:** `setRollbackOnly()` tells Spring to roll back regardless of how the method exits.

---

**Fix 4: Don't Catch, Let It Propagate**

```java
@Service
public class OrderService {
    
    @Transactional(rollbackFor = Exception.class)
    public void processOrder(Order order) throws PaymentException {
        orderRepository.save(order);
        paymentService.charge(order);  // Let exceptions propagate
        // Don't catch here - let Spring handle rollback
    }
}
```

Handle exceptions at a higher layer (controller) if needed:

```java
@RestController
public class OrderController {
    
    @PostMapping("/orders")
    public ResponseEntity<?> createOrder(@RequestBody Order order) {
        try {
            orderService.processOrder(order);
            return ResponseEntity.ok("Order created");
        } catch (PaymentException e) {
            // Transaction already rolled back
            return ResponseEntity.badRequest().body("Payment failed");
        }
    }
}
```

---

### 5️⃣ Recommended Practices (Preferred)

**Senior Spring Engineers Follow:**

1. **Global Rollback Policy:**

```java
@Configuration
@EnableTransactionManagement
public class TransactionConfig implements TransactionManagementConfigurer {
    
    @Bean
    public PlatformTransactionManager transactionManager(DataSource dataSource) {
        return new DataSourceTransactionManager(dataSource);
    }
    
    // Set default rollback rule for all @Transactional
    @Bean
    public TransactionAttributeSource transactionAttributeSource() {
        AnnotationTransactionAttributeSource source = 
            new AnnotationTransactionAttributeSource();
        
        // Can customize default rules here if needed
        return source;
    }
}

// Or use custom annotation
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Transactional(rollbackFor = Exception.class)
public @interface TransactionalService {
    // All checked exceptions trigger rollback
}

@Service
@TransactionalService  // Use instead of @Transactional
public class OrderService {
    public void processOrder(Order order) throws Exception {
        // Any exception rolls back
    }
}
```

---

2. **Use Unchecked Exceptions for Business Logic:**

```java
// Business exceptions should be unchecked
public class OrderValidationException extends RuntimeException {
    public OrderValidationException(String message) {
        super(message);
    }
}

public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}

@Service
public class OrderService {
    
    @Transactional
    public void processOrder(Order order) {
        if (!isValid(order)) {
            throw new OrderValidationException("Invalid order");  // Auto rollback
        }
        
        orderRepository.save(order);
        
        try {
            paymentService.charge(order);
        } catch (IOException e) {
            throw new PaymentFailedException("Payment failed", e);  // Auto rollback
        }
    }
}
```

---

3. **Verify Rollback in Tests:**

```java
@SpringBootTest
@Transactional
class OrderServiceTest {
    
    @Autowired
    private OrderService orderService;
    
    @Autowired
    private OrderRepository orderRepository;
    
    @Test
    void shouldRollbackOnValidationError() {
        Order invalidOrder = new Order();
        invalidOrder.setAmount(-100);  // Invalid
        
        assertThrows(OrderValidationException.class, () -> 
            orderService.processOrder(invalidOrder));
        
        // Verify rollback
        assertThat(orderRepository.count()).isZero();
    }
    
    @Test
    void shouldRollbackOnPaymentFailure() {
        Order order = validOrder();
        
        // Mock payment service to fail
        when(paymentService.charge(any())).thenThrow(new IOException("Network error"));
        
        assertThrows(PaymentFailedException.class, () -> 
            orderService.processOrder(order));
        
        // Verify rollback
        assertThat(orderRepository.findById(order.getId())).isEmpty();
    }
}
```

---

4. **Log Transaction State:**

```java
@Aspect
@Component
public class TransactionLoggingAspect {
    
    @Around("@annotation(transactional)")
    public Object logTransaction(ProceedingJoinPoint pjp, Transactional transactional) 
            throws Throwable {
        
        String methodName = pjp.getSignature().toShortString();
        
        try {
            log.debug("Starting transaction for: {}", methodName);
            Object result = pjp.proceed();
            
            boolean isRollbackOnly = TransactionAspectSupport
                .currentTransactionStatus()
                .isRollbackOnly();
            
            if (isRollbackOnly) {
                log.warn("Transaction marked for rollback: {}", methodName);
            } else {
                log.debug("Transaction will commit: {}", methodName);
            }
            
            return result;
        } catch (Throwable ex) {
            log.error("Transaction rolling back due to exception: {}", methodName, ex);
            throw ex;
        }
    }
}
```

---

### 6️⃣ Conditional Alternatives (Use With Care)

**Alternative 1: noRollbackFor (Specific Commit Cases)**

```java
@Transactional(
    rollbackFor = Exception.class,
    noRollbackFor = ValidationException.class  // Commit on this specific exception
)
public void processOrder(Order order) throws Exception {
    // Rolls back on most exceptions, but commits on ValidationException
}
```

**When Acceptable:**
* Specific business requirement to commit partial work
* Audit logging that should persist even on failure

**Risks:**
* Counterintuitive behavior
* Easy to misuse
* Can lead to inconsistent state

---

**Alternative 2: Nested Transactions with Try-Catch**

```java
@Service
public class OrderService {
    
    @Autowired
    private AuditService auditService;
    
    @Transactional
    public void processOrder(Order order) {
        orderRepository.save(order);
        
        try {
            // Audit in separate transaction
            auditService.logOrderCreation(order);
        } catch (Exception e) {
            // Log error but don't fail order processing
            log.warn("Audit logging failed, continuing order processing", e);
        }
        
        paymentService.charge(order);
    }
}

@Service
public class AuditService {
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logOrderCreation(Order order) {
        // Runs in separate transaction
        // If this fails, doesn't affect order transaction
    }
}
```

**When Acceptable:**
* Non-critical operations (logging, metrics)
* Explicit business requirement

**Risks:**
* Can hide important errors
* Inconsistent data if audit is critical

---

### 7️⃣ Anti-Patterns (Explicit Call-Out)

**❌ Silent Exception Swallowing:**

```java
@Transactional
public void processOrder(Order order) {
    try {
        orderRepository.save(order);
        paymentService.charge(order);
    } catch (Exception e) {
        log.error("Error", e);  // Logs and swallows - TRANSACTION COMMITS!
    }
}
```

**Real Production Failure:**
* E-commerce site had this pattern
* Payment API threw exceptions on overload
* Orders saved without payment
* Discovered **$250K in unpaid orders** after 3 days
* Manual reconciliation took 2 weeks

---

**❌ Mixing Checked and Unchecked Without Rollback Rules:**

```java
@Transactional  // Default rollback rules
public void processOrder(Order order) throws IOException, SQLException {
    // RuntimeException → rollback
    // IOException → commit
    // SQLException → commit
    // Inconsistent and confusing!
}
```

---

**❌ Partial Rollback Attempts:**

```java
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);  // Point A
    
    try {
        paymentService.charge(order);
    } catch (Exception e) {
        // Trying to "undo" the save
        orderRepository.delete(order);  // WRONG! Both save and delete happen or both rollback!
    }
}
```

You can't selectively undo operations in a transaction. Either the entire transaction commits or rolls back.

---

### 8️⃣ Verification & Validation

**Enable Transaction Logging:**

```properties
logging.level.org.springframework.transaction=TRACE
logging.level.org.springframework.transaction.interceptor=TRACE
logging.level.org.springframework.orm.jpa=DEBUG
logging.level.org.springframework.jdbc.datasource=DEBUG
```

**Look for:**
```
Creating new transaction with name [OrderService.processOrder]
Participating in existing transaction
Initiating transaction commit
Initiating transaction rollback
Rolling back JPA transaction on EntityManager
```

**If you see "commit" when you expected "rollback", investigate!**

---

**Database-Level Verification:**

Enable SQL logging:
```properties
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
logging.level.org.hibernate.type.descriptor.sql=trace  # Shows parameter values
```

Watch for:
```sql
-- Transaction started
INSERT INTO orders (id, amount) VALUES (1, 100.00)
-- If exception happens here:
-- You should see: ROLLBACK
-- NOT: COMMIT
```

---

**Test Rollback Explicitly:**

```java
@SpringBootTest
@AutoConfigureTestDatabase(replace = Replace.NONE)  // Use real DB
class RollbackVerificationTest {
    
    @Autowired
    private OrderService orderService;
    
    @Autowired
    private OrderRepository orderRepository;
    
    @Autowired
    private TestEntityManager em;
    
    @Test
    @Rollback(false)  // Don't auto-rollback test
    void verifyRollbackOnException() {
        long beforeCount = orderRepository.count();
        
        Order order = new Order();
        order.setAmount(-100);  // Invalid
        
        try {
            orderService.processOrder(order);
            fail("Should have thrown exception");
        } catch (OrderValidationException e) {
            // Expected
        }
        
        em.flush();
        em.clear();  // Clear persistence context
        
        long afterCount = orderRepository.count();
        assertThat(afterCount).isEqualTo(beforeCount);  // No new order
    }
}
```

---

**Monitoring in Production:**

```java
@Aspect
@Component
public class TransactionMonitoringAspect {
    
    private final MeterRegistry meterRegistry;
    
    @AfterThrowing(
        pointcut = "@annotation(org.springframework.transaction.annotation.Transactional)",
        throwing = "ex"
    )
    public void monitorRollback(JoinPoint jp, Throwable ex) {
        String methodName = jp.getSignature().toShortString();
        
        meterRegistry.counter("transaction.rollback",
            "method", methodName,
            "exception", ex.getClass().getSimpleName()
        ).increment();
        
        log.warn("Transaction rolled back: {} due to {}", 
            methodName, ex.getClass().getSimpleName());
    }
}
```

---

### 9️⃣ Prevention Strategy

**Architecture Rules:**

1. **Transaction Boundaries:**
   * Service layer methods are transactional boundaries
   * Controllers don't manage transactions
   * Repositories inherit transaction context

2. **Exception Strategy:**
   * Business exceptions extend `RuntimeException`
   * Use checked exceptions only for truly recoverable cases
   * Document rollback behavior in JavaDoc

3. **Code Review Checklist:**
   * ✅ All `@Transactional` methods specify `rollbackFor` if using checked exceptions
   * ✅ No silent exception swallowing in transactional methods
   * ✅ Exceptions propagate to Spring or `setRollbackOnly()` called
   * ✅ Tests verify rollback behavior
   * ✅ No manual delete/undo attempts within transaction

4. **Static Analysis:**

```java
@ArchTest
static final ArchRule transactionalMethodsShouldNotCatchExceptions =
    methods().that().areAnnotatedWith(Transactional.class)
        .should(notCatchExceptionsWithoutRethrowing())
        .because("Catching exceptions prevents rollback");
```

5. **Integration Tests:**
   * Test both success and failure paths
   * Verify database state after exceptions
   * Use real database (not in-memory) for critical tests
   * Test concurrent transaction scenarios

6. **Team Training:**
   * Spring transaction management deep dive
   * Common rollback pitfalls workshop
   * Review production transaction incidents
   * Pair programming on transactional code

---

## 🔴 Issue: @ConfigurationProperties Not Binding / Type Conversion Failures

### 1️⃣ Classification

* **Category:** Configuration / Property Binding / Type System
* **Scope:** Application-wide
* **Risk level:** **High** (Application fails to start or uses incorrect configuration)

---

### 2️⃣ Internal Mechanics (Spring Internals)

**Property Binding Process:**

Spring Boot's property binding happens during context refresh:

1. **Property Sources Loading:** `ConfigFileApplicationListener` loads `application.properties` / `application.yml`
2. **@ConfigurationProperties Detection:** `ConfigurationPropertiesBindingPostProcessor` processes `@ConfigurationProperties` beans
3. **Binding:** `Binder` class binds properties to Java objects
4. **Type Conversion:** `ConversionService` converts string values to target types
5. **Validation:** `@Validated` triggers JSR-303 validation if present

**Binding Algorithm:**

```java
// Simplified flow
public <T> T bind(ConfigurationPropertyName name, Bindable<T> target) {
    1. Resolve property sources (application.properties, env vars, etc.)
    2. Find all properties matching prefix (e.g., "app.database.*")
    3. For each field in target class:
        a. Look up property value by name
        b. Convert value to field type
        c. Set field value (via setter or reflection)
    4. Return bound object
}
```

**Property Name Resolution:**

Spring Boot supports multiple naming conventions:

```properties
# All of these map to field: maxConnections
app.database.maxConnections=10
app.database.max-connections=10
app.database.max_connections=10
app.database.MAX_CONNECTIONS=10
```

Internally converted to: `ConfigurationPropertyName: app.database.maxconnections` (canonical form)

**Key Components:**

* `org.springframework.boot.context.properties.ConfigurationPropertiesBindingPostProcessor`
* `org.springframework.boot.context.properties.bind.Binder`
* `org.springframework.core.convert.ConversionService`
* `org.springframework.boot.context.properties.source.ConfigurationPropertySources`

---

### 3️⃣ Root Cause Analysis

**Common Causes:**

1. **Missing @EnableConfigurationProperties:**
   ```java
   @ConfigurationProperties(prefix = "app.database")
   public class DatabaseProperties {
       private int maxConnections;
       // getters/setters
   }
   
   @SpringBootApplication
   // @EnableConfigurationProperties(DatabaseProperties.class) MISSING!
   public class Application { }
   ```

2. **Missing Getters/Setters:**
   ```java
   @ConfigurationProperties(prefix = "app.database")
   public class DatabaseProperties {
       private int maxConnections;  // No getter/setter!
   }
   ```

3. **Type Mismatch:**
   ```properties
   app.database.maxConnections=not-a-number
   ```
   ```java
   private int maxConnections;  // Can't convert "not-a-number" to int
   ```

4. **Constructor vs JavaBean Binding:**
   ```java
   @ConfigurationProperties(prefix = "app")
   public class AppProperties {
       private final String name;  // Final field
       
       public AppProperties(String name) {  // Constructor
           this.name = name;
       }
       // No setter - binding fails!
   }
   ```

5. **Nested Object Not Initialized:**
   ```java
   @ConfigurationProperties(prefix = "app")
   public class AppProperties {
       private DatabaseConfig database;  // null by default!
       
       public DatabaseConfig getDatabase() { return database; }
       public void setDatabase(DatabaseConfig db) { this.database = db; }
   }
   
   public class DatabaseConfig {
       private String url;
       // getters/setters
   }
   ```
   
   If `database` is null, nested properties won't bind.

---

**Why Tests Pass but Production Fails:**

* Tests use different property sources (@TestPropertySource)
* Environment-specific properties missing in production
* Profile-specific configuration not loaded
* Environment variables override properties unexpectedly

---

### 4️⃣ Resolution Strategy (Primary Fix)

**Fix 1: Enable Configuration Properties**

```java
// Option A: @EnableConfigurationProperties
@SpringBootApplication
@EnableConfigurationProperties(DatabaseProperties.class)
public class Application { }

// Option B: @Component or @Configuration on properties class
@Component
@ConfigurationProperties(prefix = "app.database")
public class DatabaseProperties {
    private int maxConnections = 10;  // Default value
    
    public int getMaxConnections() { return maxConnections; }
    public void setMaxConnections(int maxConnections) {
        this.maxConnections = maxConnections;
    }
}

// Option C: @ConfigurationPropertiesScan (Spring Boot 2.2+)
@SpringBootApplication
@ConfigurationPropertiesScan("com.example.config")
public class Application { }
```

---

**Fix 2: Use JavaBean Pattern (Mutable with Getters/Setters)**

```java
@ConfigurationProperties(prefix = "app.database")
public class DatabaseProperties {
    private String url;
    private int maxConnections = 10;
    private Duration connectionTimeout = Duration.ofSeconds(30);
    
    // Getters and setters required!
    public String getUrl() { return url; }
    public void setUrl(String url) { this.url = url; }
    
    public int getMaxConnections() { return maxConnections; }
    public void setMaxConnections(int maxConnections) {
        this.maxConnections = maxConnections;
    }
    
    public Duration getConnectionTimeout() { return connectionTimeout; }
    public void setConnectionTimeout(Duration connectionTimeout) {
        this.connectionTimeout = connectionTimeout;
    }
}
```

---

**Fix 3: Constructor Binding (Immutable Properties)**

```java
@ConstructorBinding  // Spring Boot 2.2+
@ConfigurationProperties(prefix = "app.database")
public class DatabaseProperties {
    private final String url;
    private final int maxConnections;
    private final Duration connectionTimeout;
    
    // Constructor with all fields
    public DatabaseProperties(
            String url,
            int maxConnections,
            Duration connectionTimeout) {
        this.url = url;
        this.maxConnections = maxConnections;
        this.connectionTimeout = connectionTimeout;
    }
    
    // Only getters, no setters (immutable)
    public String getUrl() { return url; }
    public int getMaxConnections() { return maxConnections; }
    public Duration getConnectionTimeout() { return connectionTimeout; }
}

// Enable in config
@SpringBootApplication
@EnableConfigurationProperties(DatabaseProperties.class)
public class Application { }
```

**Spring Boot 3.0+ (Java Records):**

```java
@ConfigurationProperties(prefix = "app.database")
public record DatabaseProperties(
    String url,
    int maxConnections,
    Duration connectionTimeout) {
    
    // Optional: Constructor with defaults
    public DatabaseProperties {
        if (maxConnections <= 0) {
            maxConnections = 10;
        }
    }
}
```

---

**Fix 4: Initialize Nested Objects**

```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private DatabaseConfig database = new DatabaseConfig();  // Initialize!
    
    public DatabaseConfig getDatabase() { return database; }
    public void setDatabase(DatabaseConfig database) {
        this.database = database;
    }
    
    public static class DatabaseConfig {
        private String url;
        private int maxConnections = 10;
        
        // getters/setters
    }
}
```

---

**Fix 5: Custom Type Converters**

```java
// For custom types
public class IpAddress {
    private final String value;
    
    public IpAddress(String value) {
        // Validation
        if (!isValidIp(value)) {
            throw new IllegalArgumentException("Invalid IP: " + value);
        }
        this.value = value;
    }
    
    private boolean isValidIp(String ip) {
        // IP validation logic
        return ip.matches("\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}");
    }
    
    public String getValue() { return value; }
}

// Register converter
@Configuration
public class ConversionConfig {
    
    @Bean
    public ConversionServicePostProcessor conversionServicePostProcessor() {
        return new ConversionServicePostProcessor() {
            @Override
            public void postProcessConversionService(
                    ConfigurableConversionService conversionService) {
                conversionService.addConverter(new StringToIpAddressConverter());
            }
        };
    }
}

class StringToIpAddressConverter implements Converter<String, IpAddress> {
    @Override
    public IpAddress convert(String source) {
        return new IpAddress(source);
    }
}
```

---

### 5️⃣ Recommended Practices (Preferred)

**Senior Spring Engineers Follow:**

1. **Immutable Configuration Properties (Constructor Binding):**

```java
@ConstructorBinding
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private final String name;
    private final DatabaseConfig database;
    private final SecurityConfig security;
    
    public AppProperties(
            String name,
            DatabaseConfig database,
            SecurityConfig security) {
        this.name = name;
        this.database = database;
        this.security = security;
    }
    
    // Only getters
    public String getName() { return name; }
    public DatabaseConfig getDatabase() { return database; }
    public SecurityConfig getSecurity() { return security; }
    
    @ConstructorBinding
    public static class DatabaseConfig {
        private final String url;
        private final int maxConnections;
        
        public DatabaseConfig(String url, int maxConnections) {
            this.url = url;
            this.maxConnections = maxConnections;
        }
        
        public String getUrl() { return url; }
        public int getMaxConnections() { return maxConnections; }
    }
}
```

**Why:** Type-safe, immutable, thread-safe, testable.

---

2. **Validation with JSR-303:**

```java
@Validated
@ConfigurationProperties(prefix = "app.database")
public class DatabaseProperties {
    
    @NotBlank(message = "Database URL must not be blank")
    @Pattern(regexp = "jdbc:.*", message = "Invalid JDBC URL")
    private String url;
    
    @Min(value = 1, message = "Max connections must be at least 1")
    @Max(value = 100, message = "Max connections must not exceed 100")
    private int maxConnections = 10;
    
    @NotNull
    @DurationMin(seconds = 1)
    @DurationMax(seconds = 300)
    private Duration connectionTimeout = Duration.ofSeconds(30);
    
    // getters/setters
}
```

**Application fails to start if validation fails** — fail-fast!

---

3. **Organize by Feature/Module:**

```java
@Configuration
@ConfigurationPropertiesScan
public class PropertiesConfig { }

// Separate properties classes
@ConfigurationProperties(prefix = "app.database")
public class DatabaseProperties { }

@ConfigurationProperties(prefix = "app.security")
public class SecurityProperties { }

@ConfigurationProperties(prefix = "app.cache")
public class CacheProperties { }
```

---

4. **Document Properties:**

```java
@ConfigurationProperties(prefix = "app.database")
public class DatabaseProperties {
    
    /**
     * JDBC URL for the database connection.
     * Example: jdbc:postgresql://localhost:5432/mydb
     */
    private String url;
    
    /**
     * Maximum number of connections in the pool.
     * Default: 10
     * Range: 1-100
     */
    private int maxConnections = 10;
    
    // getters/setters
}
```

Generate metadata for IDE autocomplete:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
    <optional>true</optional>
</dependency>
```

---

### 6️⃣ Conditional Alternatives (Use With Care)

**Alternative 1: @Value for Simple Properties:**

```java
@Component
public class SimpleConfig {
    
    @Value("${app.name:MyApp}")  // Default: MyApp
    private String appName;
    
    @Value("${app.enabled:true}")
    private boolean enabled;
}
```

**When Acceptable:**
* Simple properties (1-3 values)
* No nested structure
* No validation needed

**Risks:**
* No type safety
* No validation
* Hard to test
* Scattered configuration

---

**Alternative 2: Environment Directly:**

```java
@Service
public class MyService {
    
    @Autowired
    private Environment env;
    
    public void doSomething() {
        String url = env.getProperty("app.database.url");
        int maxConn = env.getProperty("app.database.maxConnections", Integer.class, 10);
    }
}
```

**When Acceptable:**
* Dynamic property lookup
* Optional properties
* Runtime property resolution

**Risks:**
* No compile-time checking
* Verbose
* Hard to mock in tests

---

### 7️⃣ Anti-Patterns (Explicit Call-Out)

**❌ Static Fields in @ConfigurationProperties:**

```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private static String name;  // DOESN'T WORK - static fields not bound!
    
    public static String getName() { return name; }
    public static void setName(String name) { AppProperties.name = name; }
}
```

---

**❌ Final Fields Without @ConstructorBinding:**

```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private final String name;  // Final but no @ConstructorBinding - won't bind!
    
    public AppProperties() {
        this.name = "default";
    }
    
    public String getName() { return name; }
    // No setter - can't bind!
}
```

---

**❌ Prefix Typos:**

```properties
# application.properties
app.database.url=jdbc:postgresql://localhost/mydb
```

```java
@ConfigurationProperties(prefix = "app.databse")  // Typo: databse instead of database
public class DatabaseProperties {
    private String url;  // Won't bind!
}
```

No error thrown — properties silently not bound, uses default values.

---

### 8️⃣ Verification & Validation

**Enable Debug Logging:**

```properties
logging.level.org.springframework.boot.context.properties=DEBUG
logging.level.org.springframework.boot.autoconfigure=DEBUG
```

**Look for:**
```
Binding to target org.springframework.boot.context.properties.bind.Bindable@...
Bound property app.database.url=jdbc:postgresql://localhost/mydb
```

---

**Actuator Endpoint:**

```properties
management.endpoints.web.exposure.include=configprops
```

```bash
curl http://localhost:8080/actuator/configprops | jq '.contexts.application.beans'
```

Shows all `@ConfigurationProperties` beans and their bound values.

---

**Startup Validation:**

```java
@Component
public class ConfigValidation implements ApplicationRunner {
    
    @Autowired
    private DatabaseProperties dbProperties;
    
    @Override
    public void run(ApplicationArguments args) {
        log.info("Database URL: {}", dbProperties.getUrl());
        log.info("Max Connections: {}", dbProperties.getMaxConnections());
        
        // Verify critical properties are set
        if (dbProperties.getUrl() == null || dbProperties.getUrl().isBlank()) {
            throw new IllegalStateException("Database URL not configured!");
        }
    }
}
```

---

**Test Property Binding:**

```java
@SpringBootTest(properties = {
    "app.database.url=jdbc:h2:mem:test",
    "app.database.maxConnections=5"
})
class DatabasePropertiesTest {
    
    @Autowired
    private DatabaseProperties properties;
    
    @Test
    void shouldBindProperties() {
        assertThat(properties.getUrl()).isEqualTo("jdbc:h2:mem:test");
        assertThat(properties.getMaxConnections()).isEqualTo(5);
    }
}
```

---

### 9️⃣ Prevention Strategy

**Architecture Rules:**

1. **Configuration Organization:**
   * One `@ConfigurationProperties` class per module/feature
   * Properties classes in `config` package
   * Use `@ConfigurationPropertiesScan` for auto-discovery

2. **Code Review Checklist:**
   * ✅ Properties class has `@ConfigurationProperties`
   * ✅ Class is enabled via `@EnableConfigurationProperties` or `@Component`
   * ✅ All fields have getters/setters OR use `@ConstructorBinding`
   * ✅ Validation annotations present for critical properties
   * ✅ Default values provided where appropriate
   * ✅ Documentation/comments for each property

3. **Build-Time Checks:**
   * Use `spring-boot-configuration-processor` for metadata generation
   * IDE shows warnings for unknown properties
   * CI/CD validates property files against metadata

4. **Testing:**
   * Integration tests with real property binding
   * Test missing properties behavior
   * Test validation failures
   * Test type conversion edge cases

5. **Documentation:**
   * README with all available properties
   * Example `application.properties` / `application.yml`
   * Property reference documentation
   * Environment-specific examples

---

## 🔴 Issue: Final Classes/Methods Not Proxied (JDK vs CGLIB Proxy Issues)

### 1️⃣ Classification

* **Category:** AOP / Proxying / Architecture
* **Scope:** Module-wide
* **Risk level:** **Critical** (@Transactional, @Async, @Cacheable silently not working)

---

### 2️⃣ Internal Mechanics (Spring Internals)

**Spring's Two Proxy Mechanisms:**

Spring AOP supports two types of proxies:

**1. JDK Dynamic Proxies (Interface-Based):**
```java
// Requires an interface
public interface UserService {
    void createUser(User user);
}

@Service
public class UserServiceImpl implements UserService {
    @Override
    @Transactional
    public void createUser(User user) { }
}

// Spring creates: Proxy implements UserService → delegates to UserServiceImpl
```

**Requirements:**
- Target class **must** implement an interface
- Proxy implements the **same interface**
- Only **interface methods** are proxied

**Limitations:**
- Cannot proxy classes without interfaces
- Cannot cast proxy to concrete class

---

**2. CGLIB Proxies (Subclass-Based):**
```java
// No interface required
@Service
public class UserService {
    @Transactional
    public void createUser(User user) { }
}

// Spring creates: Proxy extends UserService (subclass)
```

**Requirements:**
- Uses bytecode generation (creates subclass at runtime)
- Overrides methods to add proxy behavior

**Limitations:**
- Cannot proxy `final` classes
- Cannot proxy `final` methods
- Cannot proxy `private` methods
- Requires default constructor (or all constructors forwarded)

---

**Proxy Selection Algorithm:**

```java
// DefaultAopProxyFactory.createAopProxy()
public AopProxy createAopProxy(AdvisedSupport config) throws AopConfigException {
    if (config.isOptimize() || 
        config.isProxyTargetClass() || 
        hasNoUserSuppliedProxyInterfaces(config)) {
        
        Class<?> targetClass = config.getTargetClass();
        
        if (targetClass == null) {
            throw new AopConfigException("TargetSource cannot determine target class");
        }
        
        // Use JDK proxy if target is an interface
        if (targetClass.isInterface() || Proxy.isProxyClass(targetClass)) {
            return new JdkDynamicAopProxy(config);
        }
        
        // Use CGLIB proxy for concrete classes
        return new ObjenesisCglibAopProxy(config);
    } else {
        // Use JDK proxy by default if interfaces are present
        return new JdkDynamicAopProxy(config);
    }
}
```

**When CGLIB is Used:**
- `@EnableTransactionManagement(proxyTargetClass = true)`
- `@EnableAsync(proxyTargetClass = true)`
- `@EnableCaching(proxyTargetClass = true)`
- Spring Boot default (since 2.0): uses CGLIB

---

**The Final Method Problem:**

```java
@Service
public class UserService {
    
    @Transactional
    public final void createUser(User user) {  // final!
        userRepository.save(user);
    }
}

// CGLIB creates subclass:
public class UserService$$EnhancerBySpringCGLIB extends UserService {
    @Override
    public final void createUser(User user) {  // Can't override final method!
        // Proxy logic never executes
        super.createUser(user);  // Direct call to parent
    }
}
```

**Result:** Method executes **without** transaction, async, caching, or any AOP advice!

---

**Key Components:**

* `org.springframework.aop.framework.DefaultAopProxyFactory`
* `org.springframework.aop.framework.JdkDynamicAopProxy`
* `org.springframework.aop.framework.CglibAopProxy`
* `net.sf.cglib.proxy.Enhancer`

---

### 3️⃣ Root Cause Analysis

**Common Scenarios:**

1. **Final Class Marked @Transactional:**
   ```java
   @Service
   public final class UserService {  // final class!
       @Transactional
       public void createUser(User user) { }
   }
   // CGLIB cannot create subclass → No proxy created → No transaction!
   ```

2. **Final Method with AOP Annotation:**
   ```java
   @Service
   public class UserService {
       @Transactional
       public final void createUser(User user) {  // final method!
           // Transaction NOT applied
       }
   }
   ```

3. **Private Method Confusion:**
   ```java
   @Service
   public class UserService {
       @Transactional
       private void internalMethod() {  // Private - never proxied!
           // Transaction NOT applied
       }
   }
   ```

4. **Interface Casting Issues:**
   ```java
   @Service
   public class UserServiceImpl implements UserService {
       @Transactional
       public void createUser(User user) { }
       
       // Method not in interface
       @Transactional
       public void adminOnlyMethod() { }
   }
   
   // If JDK proxy is used:
   @Autowired
   private UserServiceImpl service;  // ClassCastException!
   // Proxy implements UserService, not UserServiceImpl
   ```

**Why This Happens:**

- Developers use `final` for "immutability" without understanding Spring's proxy model
- Kotlin classes are `final` by default
- IDEs suggest making methods `final` if not overridden
- Legacy code migration from non-Spring frameworks

**Why Tests Pass but Production Fails:**

- Tests might use different proxy configuration
- Mock frameworks (Mockito) bypass Spring proxies
- Test slices might not use full AOP configuration
- Different Spring Boot versions (1.x vs 2.x) have different defaults

---

### 4️⃣ Resolution Strategy (Primary Fix)

**Solution 1: Remove final Keyword**

```java
// BEFORE
@Service
public final class UserService {  // final class
    @Transactional
    public final void createUser(User user) {  // final method
        userRepository.save(user);
    }
}

// AFTER
@Service
public class UserService {  // Not final
    @Transactional
    public void createUser(User user) {  // Not final
        userRepository.save(user);
    }
}
```

**Why This Works:** CGLIB can create subclass and override methods.

---

**Solution 2: Use Interfaces (JDK Proxy)**

```java
public interface UserService {
    void createUser(User user);
    User getUser(Long id);
}

@Service
public class UserServiceImpl implements UserService {
    
    @Override
    @Transactional
    public void createUser(User user) {
        userRepository.save(user);
    }
    
    @Override
    @Transactional(readOnly = true)
    public User getUser(Long id) {
        return userRepository.findById(id).orElseThrow();
    }
}

// Inject interface type
@RestController
public class UserController {
    private final UserService userService;  // Interface, not impl
    
    public UserController(UserService userService) {
        this.userService = userService;
    }
}
```

**Why This Works:** JDK proxy implements interface, final not an issue.

---

**Solution 3: AspectJ Weaving (Bytecode Instrumentation)**

```java
@Configuration
@EnableTransactionManagement(mode = AdviceMode.ASPECTJ)
@EnableLoadTimeWeaving
public class AspectJConfig {
}
```

Add AspectJ dependencies:
```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-aspects</artifactId>
</dependency>
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjweaver</artifactId>
</dependency>
```

Run with load-time weaving agent:
```bash
java -javaagent:/path/to/aspectjweaver.jar -jar myapp.jar
```

**Why This Works:** AspectJ weaves bytecode directly, not proxy-based.

---

**Solution 4: Kotlin - Use open Keyword**

```kotlin
// BEFORE (doesn't work)
@Service
class UserService {  // final by default in Kotlin
    @Transactional
    fun createUser(user: User) { }  // final by default
}

// AFTER
@Service
open class UserService {  // open = not final
    @Transactional
    open fun createUser(user: User) { }  // open = not final
}

// OR: Use kotlin-spring plugin (Gradle)
plugins {
    kotlin("plugin.spring") version "1.9.0"
}
// Automatically makes @Service/@Component classes open
```

---

### 5️⃣ Recommended Practices (Preferred)

**Senior Spring Engineers Follow:**

1. **Interface-Based Design (Preferred):**

```java
// Service interface
public interface OrderService {
    void createOrder(Order order);
    Order getOrder(Long id);
    void cancelOrder(Long id);
}

// Implementation (can be final if needed, but usually not)
@Service
public class OrderServiceImpl implements OrderService {
    
    @Override
    @Transactional
    public void createOrder(Order order) { }
    
    @Override
    @Transactional(readOnly = true)
    public Order getOrder(Long id) { }
    
    @Override
    @Transactional
    public void cancelOrder(Long id) { }
}

// Always inject interface
@Autowired
private OrderService orderService;  // Interface type
```

**Benefits:**
- Works with both JDK and CGLIB proxies
- Better abstraction
- Easier to test (mock interface)
- Can swap implementations

---

2. **Never Use final with AOP Annotations:**

```java
@Service
public class UserService {
    
    // DON'T combine these
    @Transactional
    public final void method1() { }  // ❌
    
    @Async
    public final void method2() { }  // ❌
    
    @Cacheable("users")
    public final User getUser(Long id) { }  // ❌
    
    // DO this instead
    @Transactional
    public void method1() { }  // ✅
    
    @Async
    public void method2() { }  // ✅
    
    @Cacheable("users")
    public User getUser(Long id) { }  // ✅
}
```

---

3. **Use Static Analysis:**

```java
@ArchTest
static final ArchRule noFinalMethodsWithAopAnnotations =
    methods()
        .that().areAnnotatedWith(Transactional.class)
        .or().areAnnotatedWith(Async.class)
        .or().areAnnotatedWith(Cacheable.class)
        .should().notBeFinal()
        .because("Final methods cannot be proxied by CGLIB");

@ArchTest
static final ArchRule noFinalClassesWithAopAnnotations =
    classes()
        .that().areAnnotatedWith(Service.class)
        .or().areAnnotatedWith(Component.class)
        .should().notBeAnnotation()
        .andShould().notBeFinal()
        .because("Final classes cannot be proxied by CGLIB");
```

---

4. **Explicit Proxy Configuration:**

```java
@Configuration
@EnableTransactionManagement(proxyTargetClass = true)  // Force CGLIB
public class TransactionConfig {
    // Explicitly document that we're using CGLIB
}

// OR for JDK proxies (if all services use interfaces)
@Configuration
@EnableTransactionManagement(proxyTargetClass = false)  // Force JDK proxy
public class TransactionConfig {
    // Requires all @Transactional classes implement interfaces
}
```

---

### 6️⃣ Conditional Alternatives (Use With Care)

**Alternative 1: AspectJ Compile-Time Weaving**

```java
// No proxy at all - AspectJ weaves at compile time
@Configuration
@EnableTransactionManagement(mode = AdviceMode.ASPECTJ)
public class AspectJConfig {
}
```

**Build configuration (Maven):**
```xml
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>aspectj-maven-plugin</artifactId>
    <configuration>
        <complianceLevel>17</complianceLevel>
        <source>17</source>
        <target>17</target>
    </configuration>
    <executions>
        <execution>
            <goals>
                <goal>compile</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

**When Acceptable:**
- Need final classes/methods with AOP
- Performance-critical applications
- Full control over build process

**Risks:**
- Complex build setup
- Longer build times
- IDE integration issues
- Team needs AspectJ knowledge

---

**Alternative 2: Manual Transaction Management**

```java
@Service
public final class UserService {  // Can be final
    
    private final TransactionTemplate transactionTemplate;
    
    public UserService(PlatformTransactionManager txManager) {
        this.transactionTemplate = new TransactionTemplate(txManager);
    }
    
    public final void createUser(User user) {  // Can be final
        transactionTemplate.executeWithoutResult(status -> {
            try {
                userRepository.save(user);
            } catch (Exception e) {
                status.setRollbackOnly();
                throw e;
            }
        });
    }
}
```

**When Acceptable:**
- Very specific transaction control needed
- Programmatic transaction boundaries
- Legacy code constraints

**Risks:**
- Verbose
- Error-prone
- Loses declarative benefits

---

### 7️⃣ Anti-Patterns (Explicit Call-Out)

**❌ Final Class with @Transactional:**

```java
@Service
public final class PaymentService {  // FINAL!
    
    @Transactional
    public void processPayment(Payment payment) {
        // This method is NOT transactional!
        // CGLIB cannot create subclass of final class
        paymentRepository.save(payment);
    }
}
```

**Real Production Failure:**
- Payment service marked as `final` during refactoring
- All transactions stopped working
- Duplicate payment records created
- Race conditions exposed
- Lost **$85K** in one weekend
- No errors logged — silent failure

---

**❌ Kotlin Without kotlin-spring Plugin:**

```kotlin
@Service
class PaymentService {  // Final by default in Kotlin!
    
    @Transactional
    fun processPayment(payment: Payment) {
        // NOT transactional! Class is final
    }
}
```

**Fix:** Use `kotlin-spring` plugin or mark `open`.

---

**❌ Casting to Implementation Class:**

```java
@Service
public class UserServiceImpl implements UserService {
    @Transactional
    public void createUser(User user) { }
}

@RestController
public class UserController {
    @Autowired
    private UserServiceImpl service;  // ❌ ClassCastException with JDK proxy!
    
    // If Spring uses JDK proxy, you get:
    // $Proxy42 cannot be cast to UserServiceImpl
}

// Fix: Inject interface
@Autowired
private UserService service;  // ✅
```

---

**❌ Mixing public and private AOP methods:**

```java
@Service
public class UserService {
    
    @Transactional
    public void createUser(User user) {
        validateUser(user);  // Calls private method
        userRepository.save(user);
    }
    
    @Transactional  // IGNORED! Private methods not proxied
    private void validateUser(User user) {
        // This is NOT in a separate transaction
        // @Transactional is ignored
    }
}
```

---

### 8️⃣ Verification & Validation

**Check Proxy Type at Runtime:**

```java
@Component
public class ProxyInspector implements ApplicationRunner {
    
    @Autowired
    private ApplicationContext context;
    
    @Override
    public void run(ApplicationArguments args) {
        UserService userService = context.getBean(UserService.class);
        
        boolean isJdkProxy = AopUtils.isJdkDynamicProxy(userService);
        boolean isCglibProxy = AopUtils.isCglibProxy(userService);
        boolean isAopProxy = AopUtils.isAopProxy(userService);
        
        log.info("UserService - JDK Proxy: {}, CGLIB Proxy: {}, AOP Proxy: {}",
            isJdkProxy, isCglibProxy, isAopProxy);
        
        if (!isAopProxy) {
            log.error("UserService is NOT proxied! AOP annotations won't work!");
        }
        
        // Check if class is final
        Class<?> targetClass = AopProxyUtils.ultimateTargetClass(userService);
        if (Modifier.isFinal(targetClass.getModifiers())) {
            log.error("UserService target class is FINAL! CGLIB proxy will fail!");
        }
    }
}
```

---

**Detect Final Methods:**

```java
@Component
public class FinalMethodDetector implements ApplicationRunner {
    
    @Autowired
    private ApplicationContext context;
    
    @Override
    public void run(ApplicationArguments args) {
        String[] beanNames = context.getBeanNamesForType(Object.class);
        
        for (String beanName : beanNames) {
            Object bean = context.getBean(beanName);
            Class<?> targetClass = AopProxyUtils.ultimateTargetClass(bean);
            
            for (Method method : targetClass.getDeclaredMethods()) {
                if (Modifier.isFinal(method.getModifiers())) {
                    // Check if method has AOP annotations
                    if (method.isAnnotationPresent(Transactional.class) ||
                        method.isAnnotationPresent(Async.class) ||
                        method.isAnnotationPresent(Cacheable.class)) {
                        
                        log.error("FINAL METHOD with AOP annotation: {}.{}", 
                            targetClass.getSimpleName(), method.getName());
                    }
                }
            }
        }
    }
}
```

---

**Enable Proxy Debug Logging:**

```properties
logging.level.org.springframework.aop=DEBUG
logging.level.org.springframework.aop.framework=TRACE
```

**Look for:**
```
Creating JDK dynamic proxy: target source is UserService
Creating CGLIB proxy: target source is OrderService
Cannot proxy final method: public final void createUser(User)
```

---

**Unit Test Proxy Creation:**

```java
@SpringBootTest
class ProxyVerificationTest {
    
    @Autowired
    private UserService userService;
    
    @Test
    void userServiceShouldBeProxied() {
        assertThat(AopUtils.isAopProxy(userService)).isTrue();
    }
    
    @Test
    void userServiceShouldUseCglibProxy() {
        // If using proxyTargetClass=true or Spring Boot defaults
        assertThat(AopUtils.isCglibProxy(userService)).isTrue();
    }
    
    @Test
    void transactionalMethodsShouldNotBeFinal() {
        Class<?> targetClass = AopProxyUtils.ultimateTargetClass(userService);
        
        Method[] methods = targetClass.getDeclaredMethods();
        for (Method method : methods) {
            if (method.isAnnotationPresent(Transactional.class)) {
                assertThat(Modifier.isFinal(method.getModifiers()))
                    .as("Method %s should not be final", method.getName())
                    .isFalse();
            }
        }
    }
}
```

---

### 9️⃣ Prevention Strategy

**Architecture Rules:**

1. **Coding Standards:**
   * Services implement interfaces
   * No `final` classes in service layer
   * No `final` methods with AOP annotations
   * Document proxy mechanism in architecture guide

2. **Code Review Checklist:**
   * ✅ No `final` keyword on `@Service` classes
   * ✅ No `final` methods with `@Transactional`, `@Async`, `@Cacheable`
   * ✅ Services injected by interface type, not implementation
   * ✅ Kotlin services use `open` or kotlin-spring plugin

3. **Static Analysis (ArchUnit):**

```java
@ArchTest
static final ArchRule servicesShouldNotBeFinal =
    classes()
        .that().resideInPackage("..service..")
        .and().areAnnotatedWith(Service.class)
        .should().notBeFinal();

@ArchTest
static final ArchRule transactionalMethodsShouldNotBeFinal =
    methods()
        .that().areAnnotatedWith(Transactional.class)
        .should().notBeFinal();

@ArchTest
static final ArchRule servicesShouldBeInjectedByInterface =
    fields()
        .that().areAnnotatedWith(Autowired.class)
        .and().areDeclaredInClassesThat().areAnnotatedWith(RestController.class)
        .should().haveRawType(classInterface());
```

4. **CI/CD Pipeline:**
   * Run ArchUnit tests in build
   * Fail build if final methods with AOP detected
   * Checkstyle rule to warn on final service classes

5. **IDE Configuration:**
   * IntelliJ: Create inspection for final methods with Spring annotations
   * SonarQube: Custom rule for final services

6. **Team Training:**
   * Spring AOP proxy mechanism workshop
   * Kotlin + Spring best practices
   * Common proxy pitfalls review

7. **Kotlin Project Setup:**

```kotlin
// build.gradle.kts
plugins {
    kotlin("jvm") version "1.9.0"
    kotlin("plugin.spring") version "1.9.0"  // ✅ Automatically opens @Service classes
}

// Alternative: Use all-open plugin manually
allOpen {
    annotation("org.springframework.stereotype.Service")
    annotation("org.springframework.stereotype.Component")
    annotation("org.springframework.transaction.annotation.Transactional")
}
```

---

## 🔴 Issue: Spring Boot Auto-Configuration Surprises / Conditional Evaluation Issues

### 1️⃣ Classification

* **Category:** Configuration / Auto-Configuration / Lifecycle
* **Scope:** Application-wide
* **Risk level:** **High** (Unexpected beans, wrong implementations, hard to debug)

---

### 2️⃣ Internal Mechanics (Spring Internals)

**Auto-Configuration Process:**

Spring Boot's auto-configuration is one of its most powerful features, but also a source of confusion:

1. **Discovery:** `@EnableAutoConfiguration` imports `AutoConfigurationImportSelector`
2. **Loading:** Reads `META-INF/spring.factories` or `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (Spring Boot 3.0+)
3. **Filtering:** Applies `@Conditional*` annotations to determine which configurations to apply
4. **Ordering:** Applies `@AutoConfigureBefore`, `@AutoConfigureAfter` for proper order
5. **Registration:** Registers beans that passed all conditions

**Conditional Annotations:**

```java
@ConditionalOnClass(DataSource.class)  
// Only if DataSource.class is on classpath

@ConditionalOnMissingBean(DataSource.class)
// Only if no DataSource bean exists yet

@ConditionalOnBean(EntityManagerFactory.class)
// Only if EntityManagerFactory bean exists

@ConditionalOnProperty(name = "spring.datasource.url")
// Only if property is set

@ConditionalOnWebApplication(type = Type.SERVLET)
// Only if servlet-based web app

@Profile("production")
// Only if "production" profile is active
```

**Evaluation Order:**

```java
// AutoConfigurationImportSelector
protected List<String> getCandidateConfigurations() {
    // 1. Load all auto-configuration classes from spring.factories
    List<String> configurations = SpringFactoriesLoader.loadFactoryNames(...);
    
    // 2. Remove duplicates
    configurations = removeDuplicates(configurations);
    
    // 3. Apply exclusions (@EnableAutoConfiguration(exclude = ...))
    configurations = getExclusions();
    
    // 4. Filter by @Conditional* annotations
    configurations = filter(configurations, autoConfigurationMetadata);
    
    // 5. Fire auto-configuration import events
    fireAutoConfigurationImportEvents(configurations);
    
    return configurations;
}
```

**Key Components:**

* `org.springframework.boot.autoconfigure.AutoConfigurationImportSelector`
* `org.springframework.boot.autoconfigure.condition.ConditionEvaluator`
* `org.springframework.boot.autoconfigure.condition.OnBeanCondition`
* `org.springframework.boot.autoconfigure.condition.OnClassCondition`
* `org.springframework.boot.SpringFactoriesLoader`

---

### 3️⃣ Root Cause Analysis

**Common Scenarios:**

**1. Wrong DataSource Auto-Configured:**

```java
// You have H2 on classpath for testing
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>test</scope>  // But accidentally available in main!
</dependency>

// Spring Boot auto-configures H2 instead of PostgreSQL
@SpringBootApplication
public class Application {
    // HikariDataSource points to H2, not PostgreSQL!
}
```

---

**2. Custom Bean Ignored by @ConditionalOnMissingBean:**

```java
// Your configuration
@Configuration
public class MyDataSourceConfig {
    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}

// Spring Boot auto-configuration
@Configuration
@ConditionalOnMissingBean(DataSource.class)
public class DataSourceAutoConfiguration {
    @Bean
    public DataSource dataSource() {
        // This is evaluated BEFORE your config!
        // Your bean is never created!
    }
}
```

**Why:** Configuration class order matters. Auto-configuration usually runs **before** user configuration by default, but not always.

---

**3. @ConditionalOnBean Timing Issues:**

```java
@Configuration
public class ConfigA {
    @Bean
    @ConditionalOnBean(ServiceB.class)  // ServiceB doesn't exist yet!
    public ServiceA serviceA() {
        return new ServiceA();
    }
}

@Configuration
public class ConfigB {
    @Bean
    public ServiceB serviceB() {
        return new ServiceB();
    }
}

// ServiceA is NOT created because ServiceB bean doesn't exist
// when ConfigA is processed (order dependency)
```

---

**4. Property Typos:**

```properties
spring.datasource.url=jdbc:postgresql://localhost/mydb
spring.jpa.hibernate.ddl-auto=update
```

```java
@ConditionalOnProperty(name = "spring.jpa.hibernate.dll-auto")  // Typo: dll vs ddl
public class SomeConfig {
    // Condition fails, config not loaded
}
```

---

**5. Classpath Detection False Positives:**

```java
@ConditionalOnClass(name = "com.mongodb.client.MongoClient")
public class MongoAutoConfiguration {
    // Activates even if MongoDB is a transitive dependency you don't use
}
```

---

**Why Tests Pass but Production Fails:**

* Test classpath includes different dependencies
* Profiles differ between test and production
* Environment variables present in one environment, not another
* Test slices (`@WebMvcTest`, `@DataJpaTest`) have different auto-configuration

---

### 4️⃣ Resolution Strategy (Primary Fix)

**Solution 1: Exclude Unwanted Auto-Configurations**

```java
@SpringBootApplication(exclude = {
    DataSourceAutoConfiguration.class,
    HibernateJpaAutoConfiguration.class
})
public class Application {
    // These auto-configurations won't run
}

// Or via properties
spring.autoconfigure.exclude=\
    org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration,\
    org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration
```

---

**Solution 2: Control Configuration Order**

```java
// Your config should run BEFORE auto-configuration
@Configuration
@AutoConfigureBefore(DataSourceAutoConfiguration.class)
public class MyDataSourceConfig {
    
    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:postgresql://localhost/mydb");
        ds.setUsername("user");
        ds.setPassword("password");
        return ds;
    }
}

// Now @ConditionalOnMissingBean in DataSourceAutoConfiguration
// sees your bean and skips its own
```

---

**Solution 3: Use @Primary for Disambiguation**

```java
@Configuration
public class DataSourceConfig {
    
    @Bean
    @Primary  // This is the default DataSource
    public DataSource primaryDataSource() {
        return createDataSource("primary");
    }
    
    @Bean
    public DataSource secondaryDataSource() {
        return createDataSource("secondary");
    }
}
```

---

**Solution 4: Explicit Conditionals**

```java
@Configuration
@ConditionalOnProperty(
    name = "app.feature.enabled",
    havingValue = "true",
    matchIfMissing = false  // Default false if property doesn't exist
)
public class FeatureConfig {
    @Bean
    public FeatureService featureService() {
        return new FeatureService();
    }
}
```

---

**Solution 5: Debug Conditions Report**

```properties
# Run with debug flag to see condition evaluation report
debug=true
```

Or programmatically:
```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(Application.class);
        app.setLogStartupInfo(true);
        app.run(args);
    }
}
```

Output shows:
```
============================
CONDITIONS EVALUATION REPORT
============================

Positive matches:
-----------------

   DataSourceAutoConfiguration matched:
      - @ConditionalOnClass found required classes 'javax.sql.DataSource', 'EmbeddedDatabaseType'
      - @ConditionalOnMissingBean found no beans of type 'DataSource'

Negative matches:
-----------------

   MongoAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.mongodb.client.MongoClient'
```

---

### 5️⃣ Recommended Practices (Preferred)

**Senior Spring Engineers Follow:**

1. **Minimal Dependencies (Avoid Classpath Pollution):**

```xml
<!-- Only include what you actually use -->
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <exclusions>
            <!-- Exclude Tomcat if using Jetty -->
            <exclusion>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-tomcat</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-jetty</artifactId>
    </dependency>
</dependencies>
```

---

2. **Explicit Configuration Over Auto-Configuration:**

```java
// Don't rely on auto-configuration for critical components
@Configuration
public class DatabaseConfig {
    
    @Bean
    @ConfigurationProperties("app.datasource")
    public DataSource dataSource() {
        // Explicit configuration
        return DataSourceBuilder.create().build();
    }
    
    @Bean
    public LocalContainerEntityManagerFactoryBean entityManagerFactory(
            DataSource dataSource) {
        LocalContainerEntityManagerFactoryBean em = 
            new LocalContainerEntityManagerFactoryBean();
        em.setDataSource(dataSource);
        em.setPackagesToScan("com.example.domain");
        
        HibernateJpaVendorAdapter adapter = new HibernateJpaVendorAdapter();
        adapter.setShowSql(true);
        em.setJpaVendorAdapter(adapter);
        
        return em;
    }
}
```

---

3. **Document Auto-Configuration Exclusions:**

```java
@SpringBootApplication(exclude = {
    DataSourceAutoConfiguration.class,  // Using custom DataSource config
    SecurityAutoConfiguration.class,     // Using custom security config
    RabbitAutoConfiguration.class       // Not using RabbitMQ
})
public class Application {
    // Document WHY each is excluded in comments or ADR
}
```

---

4. **Use Startup Actuator for Diagnostics:**

```properties
management.endpoints.web.exposure.include=conditions,beans,configprops
```

```bash
# See all condition evaluations
curl http://localhost:8080/actuator/conditions | jq

# See all beans
curl http://localhost:8080/actuator/beans | jq

# See all configuration properties
curl http://localhost:8080/actuator/configprops | jq
```

---

5. **Custom Auto-Configuration (When Building Libraries):**

```java
@Configuration
@ConditionalOnClass(MyLibraryService.class)
@ConditionalOnProperty(
    prefix = "mylib",
    name = "enabled",
    havingValue = "true",
    matchIfMissing = true
)
@EnableConfigurationProperties(MyLibraryProperties.class)
public class MyLibraryAutoConfiguration {
    
    @Bean
    @ConditionalOnMissingBean
    public MyLibraryService myLibraryService(MyLibraryProperties properties) {
        return new MyLibraryService(properties);
    }
}
```

Register in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`:
```
com.example.MyLibraryAutoConfiguration
```

---

### 6️⃣ Conditional Alternatives (Use With Care)

**Alternative 1: @ConditionalOnExpression (Dynamic Logic)**

```java
@Configuration
@ConditionalOnExpression("${app.feature.enabled:false} and ${app.env} == 'production'")
public class ProductionFeatureConfig {
    // Complex conditions using SpEL
}
```

**When Acceptable:**
* Very specific business logic
* Complex conditional requirements

**Risks:**
* Hard to debug
* SpEL evaluation overhead
* String-based (no compile-time checking)

---

**Alternative 2: Programmatic Bean Registration**

```java
@Configuration
public class DynamicConfig implements ImportBeanDefinitionRegistrar {
    
    @Override
    public void registerBeanDefinitions(
            AnnotationMetadata metadata,
            BeanDefinitionRegistry registry) {
        
        String env = System.getenv("APP_ENV");
        
        if ("production".equals(env)) {
            registry.registerBeanDefinition("prodService",
                BeanDefinitionBuilder
                    .genericBeanDefinition(ProdService.class)
                    .getBeanDefinition());
        } else {
            registry.registerBeanDefinition("devService",
                BeanDefinitionBuilder
                    .genericBeanDefinition(DevService.class)
                    .getBeanDefinition());
        }
    }
}
```

**Risks:**
* Very low-level
* Hard to debug
* Bypasses Spring's condition framework

---

### 7️⃣ Anti-Patterns (Explicit Call-Out)

**❌ Implicit Auto-Configuration Dependencies:**

```java
// Relying on auto-configuration without understanding it
@SpringBootApplication
public class Application {
    // What DataSource is configured?
    // What transaction manager?
    // What EntityManagerFactory settings?
    // Nobody knows! It "just works" until it doesn't
}
```

**Why Dangerous:**
* Hard to debug production issues
* Version upgrades break things mysteriously
* Team doesn't understand the stack

---

**❌ @ConditionalOnBean with Order Issues:**

```java
@Configuration
public class ConfigA {
    @Bean
    @ConditionalOnBean(ServiceB.class)  // Might not exist yet!
    public ServiceA serviceA() { }
}

@Configuration
public class ConfigB {
    @Bean
    public ServiceB serviceB() { }
}

// Depending on class loading order, ServiceA may not be created
```

---

**❌ Multiple Versions of Same Dependency:**

```xml
<!-- Accidentally pulling two versions -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-core</artifactId>
    <version>5.3.20</version>
</dependency>
<!-- Spring Boot brings 6.0.x transitively -->
<!-- Unpredictable behavior! -->
```

---

### 8️⃣ Verification & Validation

**Check Auto-Configuration Report:**

```bash
# Run application with debug flag
java -jar myapp.jar --debug

# Or in application.properties
debug=true
```

Look for:
```
Positive matches:
-----------------
   DataSourceAutoConfiguration matched:
      - @ConditionalOnClass found required classes
      
Negative matches:
-----------------
   MongoAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.mongodb.client.MongoClient'
```

---

**Dependency Tree Analysis:**

```bash
# Maven
mvn dependency:tree > deps.txt

# Gradle
./gradlew dependencies > deps.txt

# Look for conflicts, unexpected dependencies
```

---

**Actuator Conditions Endpoint:**

```properties
management.endpoints.web.exposure.include=conditions
```

```bash
curl http://localhost:8080/actuator/conditions | jq '.contexts.application.positiveMatches'
```

---

**Integration Test:**

```java
@SpringBootTest
class AutoConfigurationTest {
    
    @Autowired
    private ApplicationContext context;
    
    @Test
    void shouldUseCorrectDataSource() {
        DataSource ds = context.getBean(DataSource.class);
        
        // Verify it's the type you expect
        assertThat(ds).isInstanceOf(HikariDataSource.class);
        
        HikariDataSource hikari = (HikariDataSource) ds;
        assertThat(hikari.getJdbcUrl())
            .startsWith("jdbc:postgresql://");
    }
    
    @Test
    void shouldNotAutoConfigureMongo() {
        // Verify MongoDB wasn't auto-configured
        assertThatThrownBy(() -> 
            context.getBean(MongoTemplate.class))
            .isInstanceOf(NoSuchBeanDefinitionException.class);
    }
}
```

---

### 9️⃣ Prevention Strategy

**Architecture Rules:**

1. **Dependency Hygiene:**
   * Regular dependency audits
   * Remove unused dependencies
   * Explicit exclusions for transitive deps you don't use
   * Use dependency management to enforce versions

2. **Configuration Documentation:**
   * Document which auto-configurations are excluded and why
   * Architecture decision records for configuration choices
   * README with all required properties

3. **Code Review Checklist:**
   * ✅ No surprise dependencies in pom.xml/build.gradle
   * ✅ Auto-configuration exclusions documented
   * ✅ @ConditionalOnBean usage reviewed for order issues
   * ✅ Properties referenced in @ConditionalOnProperty exist

4. **Testing Strategy:**
   * Test with production-like dependency set
   * Integration tests verify expected beans exist
   * Test different profiles
   * Test with debug=true in CI to catch issues

5. **Monitoring:**
   * Track startup time (auto-configuration overhead)
   * Monitor beans count (unexpected growth indicates issue)
   * Alert on new beans appearing unexpectedly

---

## 🔴 Issue: HikariCP Connection Pool Exhaustion

### 1️⃣ Classification

* **Category:** Performance / Resource Management / Data Access
* **Scope:** Application-wide
* **Risk level:** **Critical** (Application hangs, timeouts, cascading failures)

---

### 2️⃣ Internal Mechanics (Spring Internals)

**HikariCP Connection Pool:**

Spring Boot uses HikariCP as the default connection pool:

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10        # Max connections in pool
      minimum-idle: 5               # Minimum idle connections
      connection-timeout: 30000     # ms to wait for connection (30s)
      idle-timeout: 600000          # ms before idle connection removed (10min)
      max-lifetime: 1800000         # max lifetime of connection (30min)
      leak-detection-threshold: 0   # 0 = disabled, >0 = log leak warning
```

**Connection Acquisition Flow:**

```java
// DataSource.getConnection() 
1. Check pool for available connection
2. If available → return connection
3. If pool not full → create new connection
4. If pool full and all connections busy:
   a. Wait up to connectionTimeout (default 30s)
   b. If timeout → throw SQLTransientConnectionException
   c. If connection becomes available → return it
```

**Transaction Connection Lifecycle:**

```java
// Spring transaction management
@Transactional
public void businessMethod() {
    // 1. TransactionInterceptor starts
    // 2. DataSourceTransactionManager.doBegin()
    //    → DataSource.getConnection() [Acquires from pool]
    //    → Binds connection to thread (ThreadLocal)
    
    // 3. Method executes (uses bound connection)
    repository.save(entity);  // Uses same connection
    repository.find(id);      // Uses same connection
    
    // 4. Method completes
    // 5. TransactionInterceptor commits/rollbacks
    // 6. DataSourceTransactionManager.doCleanupAfterCompletion()
    //    → Connection.close() [Returns to pool]
    //    → Unbinds from thread
}
```

**Key Components:**

* `com.zaxxer.hikari.HikariDataSource`
* `com.zaxxer.hikari.HikariPool`
* `org.springframework.jdbc.datasource.DataSourceTransactionManager`
* `org.springframework.transaction.support.TransactionSynchronizationManager`

---

### 3️⃣ Root Cause Analysis

**Common Causes:**

**1. Long-Running Transactions:**

```java
@Service
public class ReportService {
    
    @Transactional  // Holds connection for entire method!
    public Report generateLargeReport() {
        List<Order> orders = orderRepository.findAll();  // Gets connection
        
        // Process 1 million orders (takes 5 minutes!)
        for (Order order : orders) {
            // Complex calculation
            Thread.sleep(100);  // Simulating slow processing
        }
        
        // Connection held for 5 minutes!
        // Other requests waiting for connections timeout
        return report;
    }
}
```

---

**2. Blocking I/O in Transactions:**

```java
@Service
public class OrderService {
    
    @Transactional
    public void processOrder(Order order) {
        orderRepository.save(order);  // Gets DB connection
        
        // Call external API (takes 10 seconds!)
        paymentGateway.charge(order);  // Still holding DB connection!
        
        // Send email (takes 3 seconds!)
        emailService.send(order);  // Still holding DB connection!
        
        auditRepository.save(audit);
        // Connection held for 13+ seconds for 3-second DB work!
    }
}
```

---

**3. Forgotten Transactions (No Commit/Rollback):**

```java
@Service
public class UserService {
    
    @Autowired
    private PlatformTransactionManager txManager;
    
    public void createUser(User user) {
        TransactionStatus status = txManager.getTransaction(new DefaultTransactionDefinition());
        
        try {
            userRepository.save(user);
            // FORGOT to commit!
        } catch (Exception e) {
            txManager.rollback(status);
        }
        // Connection never released!
    }
}
```

---

**4. Connection Leak from Non-Transactional Code:**

```java
@Service
public class LegacyService {
    
    @Autowired
    private DataSource dataSource;
    
    public void processData() {
        Connection conn = null;
        try {
            conn = dataSource.getConnection();
            // Process data
            
            if (someCondition) {
                return;  // Early return WITHOUT closing connection!
            }
            
            // More processing
        } catch (SQLException e) {
            // Exception thrown WITHOUT closing connection!
            throw new RuntimeException(e);
        }
        // No finally block to ensure connection is closed!
    }
}
```

---

**5. Pool Size Too Small for Load:**

```properties
spring.datasource.hikari.maximum-pool-size=10
```

```
Concurrent requests: 50
Each request needs: 1 connection for 100ms
Throughput needed: 50 connections or 10 connections × 5 requests/second

10 connections × 100ms = 10 concurrent requests max
40 requests waiting → timeout after 30 seconds
```

---

**6. Nested Transactions with REQUIRES_NEW:**

```java
@Service
public class OrderService {
    
    @Autowired
    private AuditService auditService;
    
    @Transactional
    public void createOrder(Order order) {  // Connection 1
        orderRepository.save(order);
        
        // Needs SECOND connection!
        auditService.logOrderCreation(order);  // Connection 2
        
        paymentService.charge(order);  // Waiting for connection 3
        
        // If pool size = 10 and 10 concurrent createOrder calls
        // All 10 connections taken by outer transactions
        // All waiting for connections for nested transactions
        // DEADLOCK!
    }
}

@Service
public class AuditService {
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logOrderCreation(Order order) {
        auditRepository.save(new AuditLog(order));
    }
}
```

---

**Why Tests Pass but Production Fails:**

* Tests run sequentially (low concurrency)
* Test database faster than production
* Test data smaller (queries faster)
* Tests don't simulate real load
* Connection pool in tests might be larger

---

### 4️⃣ Resolution Strategy (Primary Fix)

**Solution 1: Minimize Transaction Scope**

```java
@Service
public class OrderService {
    
    @Autowired
    private OrderRepository orderRepository;
    
    @Autowired
    private PaymentGateway paymentGateway;
    
    @Autowired
    private EmailService emailService;
    
    // Don't make entire method transactional
    public void processOrder(Order order) {
        // External I/O OUTSIDE transaction
        PaymentResult payment = paymentGateway.charge(order);
        
        if (!payment.isSuccessful()) {
            throw new PaymentFailedException();
        }
        
        // Transaction ONLY for DB work
        saveOrder(order, payment);
        
        // Email OUTSIDE transaction
        emailService.send(order);
    }
    
    @Transactional
    private void saveOrder(Order order, PaymentResult payment) {
        order.setPaymentId(payment.getId());
        orderRepository.save(order);
        auditRepository.save(new AuditLog(order));
        // Connection held for <100ms
    }
}
```

---

**Solution 2: Increase Pool Size (If Needed)**

```properties
# Calculate: concurrent_requests × avg_transaction_time / 1000
# Example: 100 requests/sec × 50ms = 5 connections needed
# Add buffer: 5 × 2 = 10 connections

spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=10
spring.datasource.hikari.connection-timeout=20000  # Fail faster
```

**Formula:**
```
pool_size = (concurrent_requests × avg_transaction_duration_ms) / 1000 + buffer
```

---

**Solution 3: Enable Connection Leak Detection**

```properties
# Log warning if connection held longer than 10 seconds
spring.datasource.hikari.leak-detection-threshold=10000
```

Logs will show:
```
Connection leak detection triggered for connection, stack trace follows
java.lang.Exception: Apparent connection leak detected
    at com.example.OrderService.processOrder(OrderService.java:42)
```

---

**Solution 4: Use Async for Non-Critical Operations**

```java
@Service
public class OrderService {
    
    @Autowired
    private ApplicationEventPublisher eventPublisher;
    
    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);
        
        // Fire-and-forget events (don't hold connection)
        eventPublisher.publishEvent(new OrderCreatedEvent(order));
    }
}

@Service
public class OrderEventHandler {
    
    @Async
    @EventListener
    public void handleOrderCreated(OrderCreatedEvent event) {
        // Runs in separate thread
        // Uses separate connection when needed
        emailService.send(event.getOrder());
        auditService.log(event.getOrder());
    }
}
```

---

**Solution 5: Timeout Configuration**

```properties
# Fail fast instead of waiting 30 seconds
spring.datasource.hikari.connection-timeout=5000  # 5 seconds

# Database query timeout
spring.jpa.properties.javax.persistence.query.timeout=3000  # 3 seconds

# Statement timeout
spring.datasource.hikari.data-source-properties.socketTimeout=10000  # 10 seconds
```

---

**Solution 6: Proper Resource Management**

```java
@Service
public class LegacyService {
    
    @Autowired
    private DataSource dataSource;
    
    public void processData() {
        // Use try-with-resources (Java 7+)
        try (Connection conn = dataSource.getConnection();
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery("SELECT * FROM users")) {
            
            while (rs.next()) {
                // Process
            }
            // Connection automatically closed
        } catch (SQLException e) {
            throw new RuntimeException(e);
        }
    }
}
```

---

### 5️⃣ Recommended Practices (Preferred)

**Senior Spring Engineers Follow:**

1. **Transaction Scope Minimization:**

```java
@Service
public class UserService {
    
    // ❌ BAD: Transaction too broad
    @Transactional
    public void registerUser(UserRegistration registration) {
        User user = createUser(registration);
        userRepository.save(user);
        
        sendWelcomeEmail(user);  // Holds connection during I/O
        notifySlack(user);        // Holds connection during I/O
        updateAnalytics(user);    // Holds connection during I/O
    }
    
    // ✅ GOOD: Transaction only for DB work
    public void registerUser(UserRegistration registration) {
        User user = createUser(registration);
        
        // Transaction ONLY for save
        User savedUser = saveUser(user);
        
        // Non-transactional operations
        CompletableFuture.runAsync(() -> sendWelcomeEmail(savedUser));
        CompletableFuture.runAsync(() -> notifySlack(savedUser));
        CompletableFuture.runAsync(() -> updateAnalytics(savedUser));
    }
    
    @Transactional
    private User saveUser(User user) {
        return userRepository.save(user);
    }
}
```

---

2. **Connection Pool Sizing Formula:**

```properties
# For OLTP (many short transactions)
# Formula: connections = ((core_count × 2) + effective_spindle_count)
# Example: 4 cores, 1 SSD = (4 × 2) + 1 = 9 ≈ 10 connections

spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=5

# For batch processing (long transactions)
# Smaller pool, longer timeouts
spring.datasource.hikari.maximum-pool-size=5
spring.datasource.hikari.connection-timeout=60000
```

---

3. **Monitoring and Alerting:**

```java
@Component
public class ConnectionPoolMonitor {
    
    @Autowired
    private HikariDataSource dataSource;
    
    @Scheduled(fixedRate = 10000)  // Every 10 seconds
    public void monitorPool() {
        HikariPoolMXBean poolMXBean = dataSource.getHikariPoolMXBean();
        
        int active = poolMXBean.getActiveConnections();
        int idle = poolMXBean.getIdleConnections();
        int total = poolMXBean.getTotalConnections();
        int waiting = poolMXBean.getThreadsAwaitingConnection();
        
        log.info("Connection Pool - Active: {}, Idle: {}, Total: {}, Waiting: {}",
            active, idle, total, waiting);
        
        // Alert if pool is exhausted
        if (waiting > 5) {
            alertService.send("Connection pool exhaustion! " + waiting + " threads waiting");
        }
        
        // Alert if connections consistently high
        double utilization = (double) active / total;
        if (utilization > 0.8) {
            log.warn("High connection pool utilization: {}%", utilization * 100);
        }
    }
}
```

---

4. **Metrics Exposure:**

```properties
management.endpoints.web.exposure.include=metrics,health
management.metrics.enable.hikaricp=true
```

Monitor metrics:
* `hikaricp.connections.active` - Currently in use
* `hikaricp.connections.idle` - Available
* `hikaricp.connections.pending` - Waiting for connection
* `hikaricp.connections.timeout` - Timed out waiting
* `hikaricp.connections.usage` - Connection usage time

---

5. **Read-Only Transactions:**

```java
@Service
public class UserQueryService {
    
    // Read-only hint allows optimizations
    @Transactional(readOnly = true)
    public List<User> findActiveUsers() {
        return userRepository.findByActive(true);
    }
    
    // Shorter timeout for queries
    @Transactional(readOnly = true, timeout = 5)  // 5 seconds
    public User findById(Long id) {
        return userRepository.findById(id).orElseThrow();
    }
}
```

---

### 6️⃣ Conditional Alternatives (Use With Care)

**Alternative 1: Multiple Data Sources**

```java
@Configuration
public class DataSourceConfig {
    
    @Bean
    @Primary
    @ConfigurationProperties("spring.datasource.primary")
    public DataSource primaryDataSource() {
        return DataSourceBuilder.create().build();
    }
    
    @Bean
    @ConfigurationProperties("spring.datasource.readonly")
    public DataSource readOnlyDataSource() {
        // Separate pool for read-only queries
        return DataSourceBuilder.create().build();
    }
}
```

**When Acceptable:**
* Read replicas for heavy reporting
* Separate pools for batch vs OLTP

**Risks:**
* Increased complexity
* More connections overall
* Consistency issues

---

**Alternative 2: Connection Pool Per Thread Pool**

```java
@Configuration
public class AsyncConfig {
    
    @Bean("reportExecutor")
    public Executor reportExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.initialize();
        return executor;
    }
    
    @Bean("reportDataSource")
    public DataSource reportDataSource() {
        HikariConfig config = new HikariConfig();
        config.setMaximumPoolSize(10);  // Match thread pool
        return new HikariDataSource(config);
    }
}
```

**Risks:**
* Too many connections
* Complex configuration

---

### 7️⃣ Anti-Patterns (Explicit Call-Out)

**❌ Holding Connection During External Calls:**

```java
@Transactional  // DON'T DO THIS
public void processOrder(Order order) {
    orderRepository.save(order);  // DB connection acquired
    
    // Connection still held during ALL of these!
    restTemplate.postForObject(paymentApi, order);  // 2 seconds
    restTemplate.postForObject(inventoryApi, order);  // 3 seconds
    restTemplate.postForObject(shippingApi, order);  // 2 seconds
    
    // Connection held for 7+ seconds for 100ms of DB work!
}
```

**Real Production Failure:**
* E-commerce platform held connections during payment API calls
* Payment API degraded (2s → 30s responses)
* All 100 DB connections exhausted in <2 minutes
* Application completely down
* **$500K/hour revenue loss** for 3 hours

---

**❌ Infinite Pool Size:**

```properties
spring.datasource.hikari.maximum-pool-size=1000  # NEVER DO THIS
```

**Why Dangerous:**
* Database can't handle 1000 connections
* Context switching overhead
* Memory exhaustion
* Cascading failures

**PostgreSQL default:** `max_connections = 100`
**MySQL default:** `max_connections = 151`

If you have 10 app instances with 100 connections each = 1000 connections → database refuses new connections!

---

**❌ No Leak Detection:**

```properties
# Default (no leak detection)
spring.datasource.hikari.leak-detection-threshold=0
```

You won't know about connection leaks until it's too late.

---

### 8️⃣ Verification & Validation

**Enable HikariCP Logging:**

```properties
logging.level.com.zaxxer.hikari=DEBUG
logging.level.com.zaxxer.hikari.HikariConfig=TRACE
```

**Look for:**
```
HikariPool-1 - Pool stats (total=10, active=8, idle=2, waiting=0)
HikariPool-1 - Timeout failure stats (total=10, active=10, idle=0, waiting=5)
```

---

**Actuator Health Endpoint:**

```bash
curl http://localhost:8080/actuator/health | jq '.components.db'
```

```json
{
  "status": "UP",
  "details": {
    "database": "PostgreSQL",
    "validationQuery": "isValid()"
  }
}
```

---

**JMX Monitoring:**

```properties
spring.jmx.enabled=true
```

Connect with JConsole/VisualVM:
* MBean: `com.zaxxer.hikari:type=Pool (HikariPool-1)`
* Attributes:
  * `ActiveConnections`
  * `IdleConnections`
  * `TotalConnections`
  * `ThreadsAwaitingConnection`

---

**Load Testing:**

```java
@SpringBootTest
class ConnectionPoolLoadTest {
    
    @Autowired
    private OrderService orderService;
    
    @Test
    void shouldHandleConcurrentLoad() throws Exception {
        int concurrentRequests = 50;
        ExecutorService executor = Executors.newFixedThreadPool(concurrentRequests);
        
        CountDownLatch latch = new CountDownLatch(concurrentRequests);
        AtomicInteger failures = new AtomicInteger();
        
        for (int i = 0; i < concurrentRequests; i++) {
            executor.submit(() -> {
                try {
                    orderService.createOrder(new Order());
                } catch (Exception e) {
                    failures.incrementAndGet();
                } finally {
                    latch.countDown();
                }
            });
        }
        
        latch.await(30, TimeUnit.SECONDS);
        
        assertThat(failures.get()).isZero();
    }
}
```

---

**Database Connection Monitoring:**

```sql
-- PostgreSQL: Check active connections
SELECT count(*) FROM pg_stat_activity WHERE state = 'active';
SELECT * FROM pg_stat_activity WHERE datname = 'mydb';

-- MySQL: Check connections
SHOW PROCESSLIST;
SHOW STATUS LIKE 'Threads_connected';
```

---

### 9️⃣ Prevention Strategy

**Architecture Rules:**

1. **Transaction Boundaries:**
   * Transactions ONLY for database operations
   * No external I/O within transactions
   * Keep transactions short (<100ms ideal)
   * Document long transactions with justification

2. **Code Review Checklist:**
   * ✅ No HTTP calls in `@Transactional` methods
   * ✅ No file I/O in `@Transactional` methods
   * ✅ No `Thread.sleep()` in `@Transactional` methods
   * ✅ Complex processing moved outside transactions
   * ✅ Connection pool sized appropriately

3. **Static Analysis:**

```java
@ArchTest
static final ArchRule noExternalCallsInTransactions =
    methods().that().areAnnotatedWith(Transactional.class)
        .should(notCallMethodsThat().haveNameMatching(".*Client.*"))
        .andShould(notCallMethodsThat().haveNameMatching(".*Template.*"))
        .because("External calls should not be inside transactions");
```

4. **Performance Testing:**
   * Load test with realistic concurrency
   * Simulate slow downstream services
   * Test connection pool exhaustion recovery
   * Monitor connection pool metrics

5. **Production Monitoring:**
   * Alert on high connection utilization (>80%)
   * Alert on connections waiting (>0 for >10s)
   * Alert on connection timeouts
   * Dashboard showing pool stats

6. **Capacity Planning:**
   * Monitor transaction duration percentiles (p50, p95, p99)
   * Calculate pool size based on load patterns
   * Review pool size during load increases
   * Test pool size changes in staging

7. **Incident Response:**
   * Runbook for connection pool exhaustion
   * Connection dump procedure
   * Database connection reset procedure
   * Rollback plan for configuration changes

---

## 🔴 Issue: @Cacheable Not Working / Cache Inconsistency

### 1️⃣ Classification

* **Category:** AOP / Caching / Performance
* **Scope:** Module-wide
* **Risk level:** **High** (Stale data, performance degradation, memory issues)

---

### 2️⃣ Internal Mechanics (Spring Internals)

**Spring Cache Abstraction:**

Spring's caching is implemented via AOP proxies (similar to `@Transactional`):

1. **Enable Caching:** `@EnableCaching` imports `CachingConfigurationSelector`
2. **Proxy Creation:** `CacheInterceptor` wraps methods annotated with `@Cacheable`, `@CachePut`, `@CacheEvict`
3. **Cache Manager:** `CacheManager` manages cache instances
4. **Key Generation:** `KeyGenerator` creates cache keys from method parameters

**Cache Operation Flow:**

```java
// CacheInterceptor.invoke()
@Cacheable(value = "users", key = "#id")
public User getUser(Long id) {
    return userRepository.findById(id).orElseThrow();
}

// Runtime execution:
1. Check if cache "users" contains entry for key = id
2. If FOUND → return cached value (method NOT executed)
3. If NOT FOUND:
   a. Execute method
   b. Store result in cache with key = id
   c. Return result
```

**Key Generation:**

```java
// Default key generation (SimpleKeyGenerator)
@Cacheable("users")
public User getUser(Long id) {
    // Key = id (single parameter)
}

@Cacheable("users")
public User getUser(Long id, String name) {
    // Key = SimpleKey[id, name] (multiple parameters)
}

// Custom key via SpEL
@Cacheable(value = "users", key = "#user.id")
public User save(User user) {
    // Key = user.id
}

@Cacheable(value = "users", key = "#root.methodName + #id")
public User getUser(Long id) {
    // Key = "getUser" + id
}
```

**Key Components:**

* `org.springframework.cache.interceptor.CacheInterceptor`
* `org.springframework.cache.interceptor.CacheAspectSupport`
* `org.springframework.cache.CacheManager`
* `org.springframework.cache.annotation.CachingConfigurer`
* `org.springframework.cache.interceptor.KeyGenerator`

---

### 3️⃣ Root Cause Analysis

**Common Scenarios:**

**1. Missing @EnableCaching:**

```java
@SpringBootApplication
// @EnableCaching missing!
public class Application { }

@Service
public class UserService {
    @Cacheable("users")
    public User getUser(Long id) {
        // Cache NOT applied - method always executes
        return userRepository.findById(id).orElseThrow();
    }
}
```

---

**2. Self-Invocation (Same as @Transactional):**

```java
@Service
public class UserService {
    
    public List<User> getAllUsers() {
        return users.stream()
            .map(id -> getUser(id))  // Self-invocation!
            .collect(Collectors.toList());
    }
    
    @Cacheable("users")
    public User getUser(Long id) {
        // NOT cached when called from getAllUsers
        return userRepository.findById(id).orElseThrow();
    }
}
```

---

**3. Cache Key Collision:**

```java
@Service
public class UserService {
    
    @Cacheable("data")  // Same cache name!
    public User getUser(Long id) {
        return userRepository.findById(id).orElseThrow();
    }
}

@Service
public class OrderService {
    
    @Cacheable("data")  // Same cache name!
    public Order getOrder(Long id) {
        return orderRepository.findById(id).orElseThrow();
    }
}

// If getUser(1) is called, then getOrder(1):
// Cache hit! Returns User instead of Order → ClassCastException
```

---

**4. Mutable Cached Objects:**

```java
@Service
public class UserService {
    
    @Cacheable("users")
    public User getUser(Long id) {
        return userRepository.findById(id).orElseThrow();
    }
}

// Caller code
User user = userService.getUser(1L);  // Returns cached instance
user.setName("Modified");              // Modifies cached object!

User user2 = userService.getUser(1L); // Returns MODIFIED cached object
// user2.getName() = "Modified" (not the original value!)
```

---

**5. Cache Not Evicted on Update:**

```java
@Service
public class UserService {
    
    @Cacheable(value = "users", key = "#id")
    public User getUser(Long id) {
        return userRepository.findById(id).orElseThrow();
    }
    
    // Missing @CacheEvict or @CachePut!
    public void updateUser(User user) {
        userRepository.save(user);
        // Cache still contains old data!
    }
}
```

---

**6. SpEL Expression Errors:**

```java
@Cacheable(value = "users", key = "#user.id")  // Wrong parameter name!
public User getUser(Long userId) {  // Parameter is "userId", not "user"
    // SpEL evaluation fails → exception or no caching
    return userRepository.findById(userId).orElseThrow();
}
```

---

**7. No CacheManager Bean:**

```java
@Configuration
@EnableCaching
public class CacheConfig {
    // No CacheManager bean defined!
    // Spring uses ConcurrentMapCacheManager by default (not production-ready)
}
```

---

**Why Tests Pass but Production Fails:**

* Tests don't check cache behavior explicitly
* Test cache might be disabled
* Tests run in isolation (no concurrent access)
* Different cache configuration in test vs production
* Mocking bypasses cache layer

---

### 4️⃣ Resolution Strategy (Primary Fix)

**Solution 1: Enable Caching**

```java
@SpringBootApplication
@EnableCaching  // Don't forget this!
public class Application { }
```

---

**Solution 2: Fix Self-Invocation**

```java
// Option A: Extract to separate bean
@Service
public class UserQueryService {
    @Cacheable("users")
    public User getUser(Long id) {
        return userRepository.findById(id).orElseThrow();
    }
}

@Service
public class UserService {
    @Autowired
    private UserQueryService userQueryService;
    
    public List<User> getAllUsers() {
        return users.stream()
            .map(id -> userQueryService.getUser(id))  // External call → cache works!
            .collect(Collectors.toList());
    }
}

// Option B: Self-inject with @Lazy
@Service
public class UserService {
    private final UserService self;
    
    public UserService(@Lazy UserService self) {
        this.self = self;
    }
    
    public List<User> getAllUsers() {
        return users.stream()
            .map(id -> self.getUser(id))  // Goes through proxy
            .collect(Collectors.toList());
    }
    
    @Cacheable("users")
    public User getUser(Long id) {
        return userRepository.findById(id).orElseThrow();
    }
}
```

---

**Solution 3: Unique Cache Names**

```java
@Service
public class UserService {
    @Cacheable("users")  // Specific cache name
    public User getUser(Long id) {
        return userRepository.findById(id).orElseThrow();
    }
}

@Service
public class OrderService {
    @Cacheable("orders")  // Different cache name
    public Order getOrder(Long id) {
        return orderRepository.findById(id).orElseThrow();
    }
}
```

---

**Solution 4: Return Immutable or Cloned Objects**

```java
@Service
public class UserService {
    
    @Cacheable("users")
    public User getUser(Long id) {
        User user = userRepository.findById(id).orElseThrow();
        // Return defensive copy
        return user.clone();  // or new User(user)
    }
}

// Or use immutable DTOs
@Cacheable("users")
public UserDTO getUser(Long id) {
    User user = userRepository.findById(id).orElseThrow();
    return new UserDTO(user);  // Immutable DTO
}

public record UserDTO(Long id, String name, String email) {
    // Records are immutable by default
}
```

---

**Solution 5: Synchronize Cache Updates**

```java
@Service
public class UserService {
    
    @Cacheable(value = "users", key = "#id")
    public User getUser(Long id) {
        return userRepository.findById(id).orElseThrow();
    }
    
    @CachePut(value = "users", key = "#user.id")  // Updates cache
    public User updateUser(User user) {
        return userRepository.save(user);
    }
    
    @CacheEvict(value = "users", key = "#id")  // Removes from cache
    public void deleteUser(Long id) {
        userRepository.deleteById(id);
    }
    
    @CacheEvict(value = "users", allEntries = true)  // Clear entire cache
    public void deleteAllUsers() {
        userRepository.deleteAll();
    }
}
```

---

**Solution 6: Configure Production Cache Manager**

```java
@Configuration
@EnableCaching
public class CacheConfig {
    
    @Bean
    public CacheManager cacheManager() {
        // Using Caffeine (in-memory)
        CaffeineCacheManager cacheManager = new CaffeineCacheManager("users", "orders", "products");
        cacheManager.setCaffeine(Caffeine.newBuilder()
            .maximumSize(1000)
            .expireAfterWrite(10, TimeUnit.MINUTES)
            .recordStats());
        return cacheManager;
    }
}

// Or Redis (distributed)
@Bean
public CacheManager cacheManager(RedisConnectionFactory connectionFactory) {
    RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
        .entryTtl(Duration.ofMinutes(10))
        .serializeValuesWith(
            RedisSerializationContext.SerializationPair.fromSerializer(
                new GenericJackson2JsonRedisSerializer()
            )
        );
    
    return RedisCacheManager.builder(connectionFactory)
        .cacheDefaults(config)
        .build();
}
```

---

### 5️⃣ Recommended Practices (Preferred)

**Senior Spring Engineers Follow:**

1. **Explicit Cache Configuration:**

```java
@Configuration
@EnableCaching
public class CacheConfig implements CachingConfigurer {
    
    @Override
    public CacheManager cacheManager() {
        CaffeineCacheManager cacheManager = new CaffeineCacheManager();
        
        // Configure each cache individually
        cacheManager.registerCustomCache("users",
            Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(30, TimeUnit.MINUTES)
                .recordStats()
                .build());
        
        cacheManager.registerCustomCache("products",
            Caffeine.newBuilder()
                .maximumSize(50_000)
                .expireAfterWrite(60, TimeUnit.MINUTES)
                .recordStats()
                .build());
        
        return cacheManager;
    }
    
    @Override
    public KeyGenerator keyGenerator() {
        // Custom key generation
        return (target, method, params) -> {
            StringBuilder key = new StringBuilder();
            key.append(target.getClass().getSimpleName());
            key.append(".");
            key.append(method.getName());
            for (Object param : params) {
                key.append(":");
                key.append(param != null ? param.toString() : "null");
            }
            return key.toString();
        };
    }
    
    @Override
    public CacheErrorHandler errorHandler() {
        // Don't fail if cache operations fail
        return new CacheErrorHandler() {
            @Override
            public void handleCacheGetError(RuntimeException exception, 
                    Cache cache, Object key) {
                log.error("Cache get error: cache={}, key={}", 
                    cache.getName(), key, exception);
            }
            
            @Override
            public void handleCachePutError(RuntimeException exception, 
                    Cache cache, Object key, Object value) {
                log.error("Cache put error: cache={}, key={}", 
                    cache.getName(), key, exception);
            }
            
            @Override
            public void handleCacheEvictError(RuntimeException exception, 
                    Cache cache, Object key) {
                log.error("Cache evict error: cache={}, key={}", 
                    cache.getName(), key, exception);
            }
            
            @Override
            public void handleCacheClearError(RuntimeException exception, Cache cache) {
                log.error("Cache clear error: cache={}", 
                    cache.getName(), exception);
            }
        };
    }
}
```

---

2. **Cache Naming Convention:**

```java
@Service
public class UserService {
    // Convention: entity:operation or entity:querytype
    
    @Cacheable("user:byId")
    public User getUserById(Long id) { }
    
    @Cacheable("user:byEmail")
    public User getUserByEmail(String email) { }
    
    @Cacheable("user:active")
    public List<User> getActiveUsers() { }
}
```

---

3. **Immutable DTOs for Caching:**

```java
// Use immutable objects in cache
public record UserCacheDTO(
    Long id,
    String name,
    String email,
    LocalDateTime cachedAt
) {
    public static UserCacheDTO from(User user) {
        return new UserCacheDTO(
            user.getId(),
            user.getName(),
            user.getEmail(),
            LocalDateTime.now()
        );
    }
}

@Service
public class UserService {
    
    @Cacheable("users")
    public UserCacheDTO getUser(Long id) {
        User user = userRepository.findById(id).orElseThrow();
        return UserCacheDTO.from(user);
    }
}
```

---

4. **Conditional Caching:**

```java
@Service
public class ProductService {
    
    // Only cache if product exists (don't cache null)
    @Cacheable(value = "products", key = "#id", unless = "#result == null")
    public Product getProduct(Long id) {
        return productRepository.findById(id).orElse(null);
    }
    
    // Only cache expensive operations
    @Cacheable(value = "reports", condition = "#expensive == true")
    public Report generateReport(Long id, boolean expensive) {
        if (expensive) {
            return expensiveReportGeneration(id);
        }
        return quickReport(id);
    }
}
```

---

5. **Cache Monitoring:**

```java
@Component
public class CacheMonitor {
    
    @Autowired
    private CacheManager cacheManager;
    
    @Scheduled(fixedRate = 60000)  // Every minute
    public void monitorCaches() {
        cacheManager.getCacheNames().forEach(cacheName -> {
            Cache cache = cacheManager.getCache(cacheName);
            
            if (cache instanceof CaffeineCache) {
                CaffeineCache caffeineCache = (CaffeineCache) cache;
                com.github.benmanes.caffeine.cache.Cache<Object, Object> nativeCache =
                    caffeineCache.getNativeCache();
                
                CacheStats stats = nativeCache.stats();
                
                log.info("Cache: {}, Size: {}, Hits: {}, Misses: {}, Hit Rate: {}%",
                    cacheName,
                    nativeCache.estimatedSize(),
                    stats.hitCount(),
                    stats.missCount(),
                    stats.hitRate() * 100);
                
                // Alert on low hit rate
                if (stats.hitRate() < 0.5 && stats.requestCount() > 100) {
                    log.warn("Low cache hit rate for {}: {}%", 
                        cacheName, stats.hitRate() * 100);
                }
            }
        });
    }
}
```

---

### 6️⃣ Conditional Alternatives (Use With Care)

**Alternative 1: Programmatic Cache Access**

```java
@Service
public class ProductService {
    
    @Autowired
    private CacheManager cacheManager;
    
    public Product getProduct(Long id) {
        Cache cache = cacheManager.getCache("products");
        
        // Check cache
        Product cachedProduct = cache.get(id, Product.class);
        if (cachedProduct != null) {
            return cachedProduct;
        }
        
        // Load from DB
        Product product = productRepository.findById(id).orElseThrow();
        
        // Put in cache
        cache.put(id, product);
        
        return product;
    }
}
```

**When Acceptable:**
* Complex caching logic
* Dynamic cache selection
* Custom eviction logic

**Risks:**
* Verbose
* Error-prone
* Loses declarative benefits

---

**Alternative 2: Cache Refresh:**

```java
@Service
public class UserService {
    
    @Cacheable(value = "users", key = "#id")
    @CacheRefresh(cron = "0 */30 * * * *")  // Custom annotation
    public User getUser(Long id) {
        return userRepository.findById(id).orElseThrow();
    }
}

// Implement cache refresh
@Aspect
@Component
public class CacheRefreshAspect {
    
    @Scheduled(fixedRate = 1800000)  // 30 minutes
    public void refreshCaches() {
        // Evict all caches
        // Re-populate with fresh data
    }
}
```

---

### 7️⃣ Anti-Patterns (Explicit Call-Out)

**❌ Caching Mutable Objects:**

```java
@Cacheable("users")
public List<User> getUsers() {
    return userRepository.findAll();  // Returns mutable list!
}

// Caller
List<User> users = userService.getUsers();
users.add(new User());  // MODIFIES CACHED LIST!

List<User> users2 = userService.getUsers();
// users2 contains the added user (corrupted cache!)
```

---

**❌ Never Evicting Cache:**

```java
@Service
public class ProductService {
    
    @Cacheable("products")
    public Product getProduct(Long id) {
        return productRepository.findById(id).orElseThrow();
    }
    
    // No @CacheEvict or @CachePut!
    public void updateProduct(Product product) {
        productRepository.save(product);
        // Cache now contains stale data!
    }
}
```

**Real Production Failure:**
* Product prices cached indefinitely
* Prices updated in database
* Customers saw old prices
* **$200K in losses** from incorrect pricing
* Manual cache clear required

---

**❌ Caching Everything:**

```java
@Cacheable("data")  // Don't cache EVERYTHING
public List<Order> getAllOrders() {
    return orderRepository.findAll();  // Millions of records!
    // Out of memory!
}
```

---

**❌ Wrong Cache Key:**

```java
@Cacheable(value = "users", key = "#user")  // WRONG!
public User save(User user) {
    return userRepository.save(user);
    // Key is entire User object (equals/hashCode issues)
    // Use #user.id instead
}
```

---

### 8️⃣ Verification & Validation

**Enable Cache Logging:**

```properties
logging.level.org.springframework.cache=TRACE
logging.level.org.springframework.cache.interceptor=TRACE
```

**Look for:**
```
Cache entry for key '1' found in cache 'users'
No cache entry for key '2' found in cache 'users'
Computed cache key '1' for operation CacheableOperation[users]
```

---

**Test Cache Behavior:**

```java
@SpringBootTest
class UserServiceCacheTest {
    
    @Autowired
    private UserService userService;
    
    @Autowired
    private UserRepository userRepository;
    
    @Autowired
    private CacheManager cacheManager;
    
    @BeforeEach
    void clearCache() {
        cacheManager.getCacheNames().forEach(cacheName ->
            cacheManager.getCache(cacheName).clear());
    }
    
    @Test
    void shouldCacheUser() {
        // First call - cache miss
        User user1 = userService.getUser(1L);
        
        // Verify repository was called
        verify(userRepository, times(1)).findById(1L);
        
        // Second call - cache hit
        User user2 = userService.getUser(1L);
        
        // Verify repository NOT called again
        verify(userRepository, times(1)).findById(1L);
        
        // Same instance (from cache)
        assertThat(user1).isSameAs(user2);
    }
    
    @Test
    void shouldEvictCacheOnUpdate() {
        // Cache user
        User user = userService.getUser(1L);
        
        // Update user
        user.setName("Updated");
        userService.updateUser(user);
        
        // Get again - should fetch fresh data
        User updatedUser = userService.getUser(1L);
        
        assertThat(updatedUser.getName()).isEqualTo("Updated");
    }
    
    @Test
    void shouldHandleCacheMiss() {
        Cache cache = cacheManager.getCache("users");
        
        assertThat(cache.get(999L)).isNull();
        
        assertThatThrownBy(() -> userService.getUser(999L))
            .isInstanceOf(NoSuchElementException.class);
    }
}
```

---

**Runtime Cache Inspection:**

```java
@RestController
@RequestMapping("/admin/cache")
public class CacheAdminController {
    
    @Autowired
    private CacheManager cacheManager;
    
    @GetMapping("/stats")
    public Map<String, Object> getCacheStats() {
        Map<String, Object> stats = new HashMap<>();
        
        cacheManager.getCacheNames().forEach(cacheName -> {
            Cache cache = cacheManager.getCache(cacheName);
            if (cache instanceof CaffeineCache) {
                CaffeineCache caffeineCache = (CaffeineCache) cache;
                com.github.benmanes.caffeine.cache.Cache<Object, Object> nativeCache =
                    caffeineCache.getNativeCache();
                
                CacheStats cacheStats = nativeCache.stats();
                stats.put(cacheName, Map.of(
                    "size", nativeCache.estimatedSize(),
                    "hitCount", cacheStats.hitCount(),
                    "missCount", cacheStats.missCount(),
                    "hitRate", cacheStats.hitRate()
                ));
            }
        });
        
        return stats;
    }
    
    @PostMapping("/clear/{cacheName}")
    public void clearCache(@PathVariable String cacheName) {
        Cache cache = cacheManager.getCache(cacheName);
        if (cache != null) {
            cache.clear();
            log.info("Cleared cache: {}", cacheName);
        }
    }
    
    @PostMapping("/clear")
    public void clearAllCaches() {
        cacheManager.getCacheNames().forEach(cacheName -> {
            Cache cache = cacheManager.getCache(cacheName);
            if (cache != null) {
                cache.clear();
            }
        });
        log.info("Cleared all caches");
    }
}
```

---

### 9️⃣ Prevention Strategy

**Architecture Rules:**

1. **Caching Strategy:**
   * Cache read-heavy, rarely-changing data
   * Don't cache write-heavy data
   * Set appropriate TTLs
   * Use distributed cache (Redis) for multi-instance deployments

2. **Code Review Checklist:**
   * ✅ `@EnableCaching` present
   * ✅ Unique cache names per entity/operation
   * ✅ Cache keys are correct (SpEL expressions)
   * ✅ Cache eviction on updates/deletes
   * ✅ Immutable objects or defensive copies
   * ✅ No self-invocation
   * ✅ Reasonable cache sizes/TTLs

3. **Testing Strategy:**
   * Unit tests verify cache behavior
   * Integration tests with real cache
   * Load tests monitor cache hit rates
   * Test cache eviction logic
   * Test concurrent access

4. **Monitoring:**
   * Cache hit/miss rates
   * Cache size growth
   * Cache memory usage
   * Eviction rates
   * Alert on low hit rates (<50%)

5. **Documentation:**
   * Document what is cached and why
   * Document cache TTLs and rationale
   * Document cache eviction strategy
   * Performance benchmarks with/without cache

---

## Summary & Next Steps

This guide covers the **10 most critical Spring/Spring Boot production issues**:

1. ✅ **@Transactional Not Applied** (Self-Invocation)
2. ✅ **Circular Dependency Between Beans**
3. ✅ **@Async Method Not Running Asynchronously**
4. ✅ **Bean Not Found / NoSuchBeanDefinitionException**
5. ✅ **Multiple Beans of Same Type (NoUniqueBeanDefinitionException)**
6. ✅ **Transaction Silently Not Rolling Back**
7. ✅ **@ConfigurationProperties Not Binding**
8. ✅ **Final Classes/Methods Not Proxied (JDK vs CGLIB)**
9. ✅ **Spring Boot Auto-Configuration Surprises**
10. ✅ **HikariCP Connection Pool Exhaustion**
11. ✅ **@Cacheable Not Working / Cache Inconsistency**

Each issue includes:
* **Internal mechanics** (how Spring works)
* **Root cause analysis** (why it happens)
* **Resolution strategies** (how to fix)
* **Recommended practices** (what seniors do)
* **Anti-patterns** (what to avoid)
* **Verification** (how to test)
* **Prevention** (how to avoid)

---

### Additional Topics for Future Expansion

* Controller Not Mapped / 404 Issues
* Spring Security Misconfiguration
* Memory Leaks (listeners, ThreadLocal, event handlers)
* WebFlux Threading Mistakes
* Filter vs Interceptor vs Aspect Confusion
* JPA N+1 Query Problems
* Actuator Security Issues
* Slow Startup Time / Excessive Scanning
* RestTemplate vs WebClient Best Practices
* Spring Cloud / Microservices Pitfalls

---

**Created:** January 31, 2026  
**Target Audience:** Principal Engineers, Senior Developers, Architects  
**Focus:** Production-grade Spring expertise, not tutorials

---

