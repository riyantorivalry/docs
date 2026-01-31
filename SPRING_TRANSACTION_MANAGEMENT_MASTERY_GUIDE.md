# Spring Transaction Management: A Staff Engineer's Deep Dive
## From ACID Guarantees to Distributed Sagas - A Principal Engineer's Reference

> *"A transaction is a promise. @Transactional is the contract. The database is the witness. And production failures are the judge."*

---

## Table of Contents
1. [Core Conceptual Model](#1-core-conceptual-model)
2. [Spring Transaction Architecture (Internals)](#2-spring-transaction-architecture-internals)
3. [Design Patterns & Principles](#3-design-patterns--principles)
4. [@Transactional Deep Dive](#4-transactional-deep-dive)
5. [Failure Modes & Edge Cases](#5-failure-modes--edge-cases)
6. [JPA, JDBC, and Data Access Integration](#6-jpa-jdbc-and-data-access-integration)
7. [Distributed & Modern Architecture Context](#7-distributed--modern-architecture-context)
8. [Performance & Scalability](#8-performance--scalability)
9. [Architectural Best Practices](#9-architectural-best-practices)
10. [Real-World Senior-Level Insights](#10-real-world-senior-level-insights)

---

## 1. CORE CONCEPTUAL MODEL

### The Fundamental Problem

Transactions exist to solve **concurrent state mutation** in the face of **partial failures**. In enterprise systems, you're fighting three demons simultaneously:

1. **Race conditions** - Two threads reading account balance, both subtract $100, last write wins → money appears from nowhere
2. **Partial failures** - Transfer debits account A, crashes before crediting account B → money disappears into void
3. **Visibility** - Thread 1 writes, Thread 2 reads stale data → inconsistent worldview

**The brutal truth**: ACID is a *local* guarantee. It only works within a single database transaction boundary. The moment you have:
- Multiple databases
- Multiple services (microservices)
- Asynchronous processing
- External systems (payment gateways, email)

...ACID becomes a comfortable lie.

### Programmatic vs Declarative: The Real Trade-off

**Programmatic** (using `TransactionTemplate`):
```java
transactionTemplate.execute(status -> {
    try {
        // Your logic
        return result;
    } catch (SpecificException e) {
        status.setRollbackOnly();
        throw e;
    }
});
```

**Pros**:
- Explicit control over transaction boundaries
- Can mix transactional and non-transactional code
- No proxy overhead (if done correctly)

**Cons**:
- Boilerplate pollution
- Easy to nest incorrectly
- Harder to enforce consistency across teams

**Declarative** (`@Transactional`):
```java
@Transactional
public void transferMoney(String from, String to, BigDecimal amount) {
    debit(from, amount);
    credit(to, amount);
}
```

**Pros**:
- Clean separation of concerns
- Easy to apply consistently
- Testable (can mock/stub the aspect)

**Cons**:
- Proxy-based (introduces magic and failure modes)
- Self-invocation doesn't work
- Harder to debug when things go wrong

**When Spring teams choose programmatic**: 
1. Fine-grained control needed within a single method
2. Dynamic transaction attribute selection
3. Legacy code migration where proxies break assumptions

**99% of the time, use declarative**. But know when to break the rule.

### ACID in Practice: Where It Breaks

**Atomicity**: Works great... until you call an external API mid-transaction:
```java
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);  // DB write
    paymentGateway.charge(order); // HTTP call - NOT atomic with DB
    
    // If this throws, DB rolls back, but payment already processed
    emailService.sendConfirmation(order);
}
```

**Reality**: Atomicity stops at the transaction boundary. External calls need **compensating actions**.

**Consistency**: Database enforces constraints... but your business rules live in code:
```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public void withdraw(String accountId, BigDecimal amount) {
    Account account = accountRepository.findById(accountId);
    
    // Thread 1 reads balance: $100
    // Thread 2 reads balance: $100 (no lock!)
    // Thread 1 withdraws $100 → balance = $0
    // Thread 2 withdraws $100 → balance = -$100 (overdraft!)
    
    if (account.getBalance().compareTo(amount) >= 0) {
        account.setBalance(account.getBalance().subtract(amount));
        accountRepository.save(account);
    }
}
```

**Reality**: Consistency requires **pessimistic locking** or **optimistic locking**, not just transactions.

**Isolation**: The database *tries* to isolate transactions, but:
- Default isolation (`READ_COMMITTED`) allows non-repeatable reads
- `REPEATABLE_READ` still allows phantom reads
- `SERIALIZABLE` kills performance
- Databases lie about isolation (PostgreSQL's "REPEATABLE_READ" is actually snapshot isolation)

**Durability**: Commit means "written to disk"... except:
- SSD caches lie
- RAID controllers lie
- Databases batch commits for performance
- Network partitions mean "committed" is relative

**The harsh lesson**: ACID is a **best-effort** guarantee, not a mathematical proof.

---

## 2. SPRING TRANSACTION ARCHITECTURE (INTERNALS)

### The Abstraction Layers

Spring's genius is **inverting the dependency** on transaction technology:

```
Application Code
       ↓ depends on
PlatformTransactionManager (interface)
       ↑ implemented by
[DataSourceTransactionManager, JpaTransactionManager, JtaTransactionManager, ...]
       ↓ delegates to
[JDBC Connection, JPA EntityManager, JTA TransactionManager]
```

**Key insight**: Your code depends on `PlatformTransactionManager`, an abstraction. Spring wires the concrete implementation at runtime. This is the **Strategy pattern** in action.

### PlatformTransactionManager: The Core Contract

```java
public interface PlatformTransactionManager {
    TransactionStatus getTransaction(TransactionDefinition definition);
    void commit(TransactionStatus status);
    void rollback(TransactionStatus status);
}
```

**That's it**. Three methods. Every transaction technology (JDBC, JPA, JTA, reactive, etc.) must implement this interface.

**Why this design?** Because Spring's transaction management is **resource-agnostic**. It doesn't care if you're using JDBC, JPA, or something else. The concrete manager handles the details.

### AbstractPlatformTransactionManager: The Template Method

Spring provides `AbstractPlatformTransactionManager`, which implements the **Template Method pattern**:

```java
public abstract class AbstractPlatformTransactionManager {
    
    public final TransactionStatus getTransaction(TransactionDefinition def) {
        // 1. Check for existing transaction
        Object transaction = doGetTransaction();
        
        // 2. Handle propagation behavior
        if (isExistingTransaction(transaction)) {
            return handleExistingTransaction(def, transaction);
        }
        
        // 3. Create new transaction
        doBegin(transaction, def);
        return prepareTransactionStatus(def, transaction, true);
    }
    
    // Subclasses implement these
    protected abstract Object doGetTransaction();
    protected abstract void doBegin(Object transaction, TransactionDefinition def);
    protected abstract void doCommit(DefaultTransactionStatus status);
    protected abstract void doRollback(DefaultTransactionStatus status);
}
```

**Example: DataSourceTransactionManager**:
```java
protected Object doGetTransaction() {
    DataSourceTransactionObject txObject = new DataSourceTransactionObject();
    
    // Check if there's already a Connection bound to this thread
    ConnectionHolder conHolder = (ConnectionHolder) 
        TransactionSynchronizationManager.getResource(dataSource);
    
    txObject.setConnectionHolder(conHolder, false);
    return txObject;
}

protected void doBegin(Object transaction, TransactionDefinition def) {
    DataSourceTransactionObject txObject = (DataSourceTransactionObject) transaction;
    
    Connection con = dataSource.getConnection();
    con.setAutoCommit(false); // Start transaction
    
    // Bind Connection to current thread
    TransactionSynchronizationManager.bindResource(dataSource, new ConnectionHolder(con));
}
```

**Critical insight**: Transactions are **thread-bound** via `TransactionSynchronizationManager`. This is a `ThreadLocal`-based registry.

### TransactionStatus: The Handle to Your Transaction

```java
public interface TransactionStatus extends SavepointManager {
    boolean isNewTransaction();
    boolean hasSavepoint();
    void setRollbackOnly();
    boolean isRollbackOnly();
    boolean isCompleted();
}
```

This is your **handle** to the active transaction. You use it to:
- Check if you're in a nested transaction
- Mark the transaction for rollback (without throwing an exception)
- Create savepoints (for `NESTED` propagation)

### TransactionDefinition: The Blueprint

```java
public interface TransactionDefinition {
    int getPropagationBehavior();
    int getIsolationLevel();
    int getTimeout();
    boolean isReadOnly();
    String getName();
}
```

This is the **blueprint** for a transaction. `@Transactional` attributes map to this interface:

```java
@Transactional(
    propagation = Propagation.REQUIRES_NEW,  // getPropagationBehavior()
    isolation = Isolation.REPEATABLE_READ,    // getIsolationLevel()
    timeout = 30,                             // getTimeout()
    readOnly = true                           // isReadOnly()
)
```

### The Transaction Lifecycle: Step-by-Step

Let's trace a transaction from method entry to commit:

```java
@Service
public class OrderService {
    
    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);
    }
}
```

**What actually happens:**

```
1. Client calls orderService.createOrder(order)
        ↓
2. Proxy intercepts (TransactionInterceptor)
        ↓
3. TransactionInterceptor.invoke()
        ↓
4. TransactionAspectSupport.invokeWithinTransaction()
        ↓
5. TransactionManager.getTransaction(definition)
        ↓
6. AbstractPlatformTransactionManager.getTransaction()
        ↓
7. Check ThreadLocal: Is there an existing transaction?
   - NO → doGetTransaction() creates new TransactionStatus
        ↓
8. doBegin() is called
   - DataSourceTransactionManager gets Connection from DataSource
   - Sets autoCommit=false
   - Binds Connection to ThreadLocal (TransactionSynchronizationManager)
        ↓
9. Method invocation: createOrder(order) executes
   - orderRepository.save(order) uses the bound Connection
        ↓
10. Method returns successfully
        ↓
11. TransactionAspectSupport catches return
        ↓
12. TransactionManager.commit(status)
        ↓
13. doCommit() is called
    - DataSourceTransactionManager calls Connection.commit()
        ↓
14. Cleanup: Unbind Connection from ThreadLocal
        ↓
15. Return result to client
```

**If exception is thrown at step 9:**
```
9. Method throws RuntimeException
        ↓
10. TransactionAspectSupport catches exception
        ↓
11. Check rollback rules: Should this exception trigger rollback?
    - RuntimeException → YES (default)
    - Checked exception → NO (default)
        ↓
12. TransactionManager.rollback(status)
        ↓
13. doRollback() is called
    - DataSourceTransactionManager calls Connection.rollback()
        ↓
14. Cleanup: Unbind Connection from ThreadLocal
        ↓
15. Rethrow exception to client
```

### Thread Binding: The Magic Sauce

Spring uses `TransactionSynchronizationManager` to bind resources to threads:

```java
public abstract class TransactionSynchronizationManager {
    
    private static final ThreadLocal<Map<Object, Object>> resources = 
        new NamedThreadLocal<>("Transactional resources");
    
    public static void bindResource(Object key, Object value) {
        Map<Object, Object> map = resources.get();
        if (map == null) {
            map = new HashMap<>();
            resources.set(map);
        }
        map.put(key, value);
    }
    
    public static Object getResource(Object key) {
        Map<Object, Object> map = resources.get();
        return map != null ? map.get(key) : null;
    }
}
```

**This is why**:
- Repository methods don't need to pass `Connection` around
- `@Transactional` "just works" without explicit resource management
- **Thread-per-request** model is assumed (breaks with virtual threads or reactive)

**When you call**:
```java
entityManager.persist(entity);
```

JPA looks up the `EntityManager` bound to the current thread. If there's an active transaction, it uses that. If not, it might create a temporary one (or throw an exception, depending on configuration).

---

## 3. DESIGN PATTERNS & PRINCIPLES

### Template Method Pattern

`AbstractPlatformTransactionManager` is a textbook example:

```java
// Template method (final - cannot override)
public final TransactionStatus getTransaction(TransactionDefinition def) {
    Object transaction = doGetTransaction();  // Hook
    
    if (isExistingTransaction(transaction)) {
        return handleExistingTransaction(def, transaction);
    }
    
    doBegin(transaction, def);  // Hook
    return prepareTransactionStatus(def, transaction, true);
}

// Subclasses implement hooks
protected abstract Object doGetTransaction();
protected abstract void doBegin(Object transaction, TransactionDefinition def);
```

**Why this pattern?**: 
- Common transaction logic (propagation, synchronization) lives in the base class
- Technology-specific logic (JDBC vs JPA) lives in subclasses
- **Open-closed principle**: Extend without modifying

### Strategy Pattern

`PlatformTransactionManager` is the **Strategy interface**. Different implementations provide different transaction strategies:

```java
// Strategy interface
PlatformTransactionManager txManager;

// Runtime selection of strategy
if (useJta) {
    txManager = new JtaTransactionManager();
} else if (useJpa) {
    txManager = new JpaTransactionManager();
} else {
    txManager = new DataSourceTransactionManager();
}
```

**Why this pattern?**: 
- Client code is decoupled from transaction technology
- Can swap implementations without changing application code
- Testability (mock the interface)

### Proxy Pattern (AOP)

`@Transactional` is implemented via **dynamic proxies**:

```java
OrderService proxy = (OrderService) Proxy.newProxyInstance(
    classLoader,
    new Class<?>[] { OrderService.class },
    new TransactionInterceptor(targetOrderService, txManager)
);
```

**The invocation chain**:
```
Client → Proxy → TransactionInterceptor → Target Object
```

**Why proxies instead of bytecode weaving?**

1. **No build-time dependency**: Proxies are created at runtime. No need for AspectJ compiler or agent.
2. **Simpler mental model**: Proxies are just objects implementing interfaces. Easier to reason about.
3. **Portability**: Works everywhere (IDE, tests, production) without special setup.

**The cost**:
- Only works for **interface methods** (JDK proxies) or **public methods** (CGLIB proxies)
- **Self-invocation doesn't work** (calling `this.method()` bypasses proxy)
- Slight performance overhead (negligible in practice)

**When bytecode weaving wins**:
- Need to intercept `private` methods
- Need to intercept `final` classes
- Self-invocation must work (though this is usually a design smell)

**AspectJ mode**:
```java
@EnableTransactionManagement(mode = AdviceMode.ASPECTJ)
```

Requires compile-time or load-time weaving. Rarely worth the complexity.

### Resource Synchronization Pattern

Spring's transaction synchronization is a **registration pattern**:

```java
TransactionSynchronizationManager.registerSynchronization(
    new TransactionSynchronizationAdapter() {
        @Override
        public void afterCommit() {
            // Custom logic after commit
        }
    }
);
```

This allows:
- JPA to flush the persistence context before commit
- Event listeners to fire after commit
- Resource cleanup after transaction completion

---

## 4. @TRANSACTIONAL DEEP DIVE

### How It Actually Works

**Annotation processing**:
```java
@Transactional
public void createOrder(Order order) { ... }
```

**Spring does this at startup**:
```
1. BeanPostProcessor scans for @Transactional
        ↓
2. Creates a proxy for the bean
        ↓
3. Proxy wraps target object
        ↓
4. TransactionInterceptor is configured as advice
```

**At runtime**:
```
1. Client calls proxy.createOrder(order)
        ↓
2. Proxy delegates to TransactionInterceptor
        ↓
3. Interceptor starts transaction
        ↓
4. Interceptor calls target.createOrder(order)
        ↓
5. Interceptor commits (or rolls back)
        ↓
6. Returns result to client
```

**The actual code** (simplified from `TransactionAspectSupport`):
```java
protected Object invokeWithinTransaction(Method method, Class<?> targetClass,
        final InvocationCallback invocation) {
    
    // Get transaction manager
    TransactionAttributeSource tas = getTransactionAttributeSource();
    TransactionAttribute txAttr = tas.getTransactionAttribute(method, targetClass);
    PlatformTransactionManager tm = determineTransactionManager(txAttr);
    
    // Get transaction info
    TransactionInfo txInfo = createTransactionIfNecessary(tm, txAttr, methodIdentification);
    
    Object retVal;
    try {
        // Execute the method
        retVal = invocation.proceedWithInvocation();
    } catch (Throwable ex) {
        // Rollback on exception
        completeTransactionAfterThrowing(txInfo, ex);
        throw ex;
    } finally {
        cleanupTransactionInfo(txInfo);
    }
    
    // Commit
    commitTransactionAfterReturning(txInfo);
    return retVal;
}
```

### Propagation Behaviors: Real-World Scenarios

**REQUIRED (default)** - Join existing transaction, or create new one:
```java
@Transactional
public void outer() {
    inner(); // Joins outer's transaction
}

@Transactional(propagation = Propagation.REQUIRED)
public void inner() {
    // Same transaction as outer
}
```

**Timeline**:
```
outer() enters → TX1 starts
    inner() enters → (sees TX1 exists, joins)
    inner() returns → (no commit yet)
outer() returns → TX1 commits
```

**Use case**: Standard nested service calls. Default for most scenarios.

**REQUIRES_NEW** - Always create a new transaction, suspend existing:
```java
@Transactional
public void outer() {
    inner(); // New transaction, independent of outer
}

@Transactional(propagation = Propagation.REQUIRES_NEW)
public void inner() {
    // Different transaction from outer
}
```

**Timeline**:
```
outer() enters → TX1 starts
    inner() enters → TX1 suspended, TX2 starts
    inner() returns → TX2 commits
    (TX1 resumes)
outer() returns → TX1 commits
```

**Critical behavior**: If `inner()` commits and `outer()` rolls back, `inner()`'s changes are **still persisted**.

**Use case**: Audit logging that must survive even if main transaction rolls back:
```java
@Transactional
public void processPayment(Payment payment) {
    try {
        paymentService.charge(payment);
    } catch (Exception e) {
        auditService.logFailure(payment, e); // Must persist even if rollback
        throw e;
    }
}

@Transactional(propagation = Propagation.REQUIRES_NEW)
public void logFailure(Payment payment, Exception e) {
    auditRepository.save(new AuditLog(payment, e));
}
```

**NESTED** - Create a savepoint within existing transaction:
```java
@Transactional
public void outer() {
    inner(); // Savepoint created
}

@Transactional(propagation = Propagation.NESTED)
public void inner() {
    // Can rollback to savepoint without affecting outer
}
```

**Timeline**:
```
outer() enters → TX1 starts
    inner() enters → Savepoint created
    inner() throws → Rollback to savepoint (TX1 continues)
outer() returns → TX1 commits (without inner's changes)
```

**Requirements**: Database must support savepoints (Postgres, Oracle yes; MySQL yes with InnoDB; H2 yes).

**Use case**: Batch processing where partial failures are acceptable:
```java
@Transactional
public void importOrders(List<Order> orders) {
    for (Order order : orders) {
        try {
            processOrder(order); // If this fails, skip it
        } catch (Exception e) {
            log.warn("Failed to import order {}", order.getId(), e);
        }
    }
}

@Transactional(propagation = Propagation.NESTED)
public void processOrder(Order order) {
    orderRepository.save(order);
}
```

**SUPPORTS** - Join transaction if exists, otherwise run without transaction:
```java
@Transactional(propagation = Propagation.SUPPORTS)
public Order findOrder(String id) {
    return orderRepository.findById(id); // Read-only, transaction optional
}
```

**Use case**: Read methods that don't require transactional guarantees but benefit from joining if already in one.

**NOT_SUPPORTED** - Suspend transaction, run without:
```java
@Transactional(propagation = Propagation.NOT_SUPPORTED)
public void sendEmail(String to, String body) {
    emailService.send(to, body); // Slow operation, don't hold transaction
}
```

**Use case**: Expensive operations (email, external APIs) that shouldn't hold database connections.

**NEVER** - Throw exception if transaction exists:
```java
@Transactional(propagation = Propagation.NEVER)
public void validateOrder(Order order) {
    // Pure validation, should never be in transaction
}
```

**Use case**: Enforcing architectural constraints (e.g., validation layer must not be transactional).

**MANDATORY** - Require transaction, throw exception if none exists:
```java
@Transactional(propagation = Propagation.MANDATORY)
public void updateInventory(String productId, int quantity) {
    // Must be called within transaction
}
```

**Use case**: Ensuring internal methods are only called from transactional context.

### Isolation Levels: Reality vs Theory

**READ_UNCOMMITTED** (dirty reads allowed):
```java
@Transactional(isolation = Isolation.READ_UNCOMMITTED)
```

**Almost never use this**. You can read uncommitted changes from other transactions. If they rollback, your data is garbage.

**READ_COMMITTED** (default for most databases):
```java
@Transactional(isolation = Isolation.READ_COMMITTED)
```

**Problem: Non-repeatable reads**:
```
TX1: SELECT balance FROM accounts WHERE id = 1; → 100
TX2: UPDATE accounts SET balance = 200 WHERE id = 1; COMMIT;
TX1: SELECT balance FROM accounts WHERE id = 1; → 200 (changed!)
```

**Use case**: Most read-modify-write patterns, where you're okay with data changing between reads.

**REPEATABLE_READ**:
```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
```

**Guarantees**: Same row read twice returns same value within transaction.

**Problem: Phantom reads** (in theory):
```
TX1: SELECT COUNT(*) FROM orders WHERE user_id = 5; → 10
TX2: INSERT INTO orders (user_id, ...) VALUES (5, ...); COMMIT;
TX1: SELECT COUNT(*) FROM orders WHERE user_id = 5; → 11 (new row appeared!)
```

**Reality**: Most databases implement **snapshot isolation** (Postgres, MySQL InnoDB), which prevents phantoms too.

**SERIALIZABLE**:
```java
@Transactional(isolation = Isolation.SERIALIZABLE)
```

**Strongest guarantee**: Transactions appear to execute serially.

**Cost**: Dramatically reduced concurrency. Databases use locks or multi-version concurrency control (MVCC), both have high overhead.

**Use case**: Financial calculations where absolute consistency is required (rare).

**Mapping to database isolation**:
```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
public void processOrder(Order order) { ... }
```

**What Spring does**:
```java
Connection con = dataSource.getConnection();
con.setTransactionIsolation(Connection.TRANSACTION_REPEATABLE_READ);
```

**Problem**: Database might not support that level:
- SQLite doesn't support isolation levels
- Some databases coerce to nearest supported level
- **Your annotation is a hint, not a guarantee**

### Rollback Rules: The Subtlety

**Default behavior**:
- `RuntimeException` and `Error` → rollback
- Checked exceptions → **commit**

**Why?** Spring assumes checked exceptions are **recoverable business conditions**, not errors.

```java
@Transactional
public void processOrder(Order order) throws OrderValidationException {
    if (!order.isValid()) {
        throw new OrderValidationException(); // COMMITS by default!
    }
    orderRepository.save(order);
}
```

**This is a trap**. If validation fails, transaction commits (probably with no changes, but still).

**Fix**:
```java
@Transactional(rollbackFor = OrderValidationException.class)
public void processOrder(Order order) throws OrderValidationException {
    if (!order.isValid()) {
        throw new OrderValidationException(); // Now rolls back
    }
    orderRepository.save(order);
}
```

**Or better, use unchecked exceptions**:
```java
public class OrderValidationException extends RuntimeException { }
```

**Advanced: Conditional rollback**:
```java
@Transactional
public void processOrder(Order order) {
    try {
        orderRepository.save(order);
    } catch (DataIntegrityViolationException e) {
        if (isDuplicateKey(e)) {
            // Duplicate is okay, don't rollback
            return;
        } else {
            // Other integrity issues, rollback
            throw e;
        }
    }
}
```

**Manual rollback**:
```java
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);
    
    if (someCondition) {
        TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
        return; // Transaction will rollback even though no exception
    }
}
```

---

## 5. FAILURE MODES & EDGE CASES

### The Self-Invocation Problem

**The broken code**:
```java
@Service
public class OrderService {
    
    public void createOrder(Order order) {
        validateOrder(order);    // No transaction here
        saveOrder(order);        // This LOOKS transactional but ISN'T
    }
    
    @Transactional
    private void saveOrder(Order order) {
        orderRepository.save(order);
    }
}
```

**Why it fails**:
```
Client → Proxy → createOrder() [no @Transactional]
                     ↓
                 this.saveOrder() [bypasses proxy!]
```

When `createOrder()` calls `this.saveOrder()`, it's calling the **target object directly**, not through the proxy. No transaction starts.

**Solutions**:

**Option 1: Put @Transactional on the public method**:
```java
@Transactional
public void createOrder(Order order) {
    validateOrder(order);
    saveOrder(order);
}

private void saveOrder(Order order) {
    orderRepository.save(order);
}
```

**Option 2: Self-inject**:
```java
@Service
public class OrderService {
    
    @Autowired
    private OrderService self; // Injects the proxy
    
    public void createOrder(Order order) {
        validateOrder(order);
        self.saveOrder(order); // Goes through proxy
    }
    
    @Transactional
    public void saveOrder(Order order) {
        orderRepository.save(order);
    }
}
```

**Option 3: Separate services** (best):
```java
@Service
public class OrderFacade {
    @Autowired private OrderValidator validator;
    @Autowired private OrderPersistence persistence;
    
    public void createOrder(Order order) {
        validator.validate(order);
        persistence.save(order);
    }
}

@Service
class OrderPersistence {
    @Transactional
    public void save(Order order) {
        orderRepository.save(order);
    }
}
```

### Transactions + Async Execution

**The broken code**:
```java
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);
    
    CompletableFuture.runAsync(() -> {
        emailService.sendConfirmation(order); // NO TRANSACTION HERE
    });
}
```

**Why it fails**: Transactions are **thread-bound** via `ThreadLocal`. The async task runs on a different thread, which has no transaction.

**Fix: Don't mix transactions and async**:
```java
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);
}

@Async
public void sendConfirmationAsync(Order order) {
    emailService.sendConfirmation(order);
}
```

**If you must access transaction context in async**:
```java
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);
    
    TransactionSynchronizationManager.registerSynchronization(
        new TransactionSynchronizationAdapter() {
            @Override
            public void afterCommit() {
                CompletableFuture.runAsync(() -> 
                    emailService.sendConfirmation(order)
                );
            }
        }
    );
}
```

This ensures email is sent **after** transaction commits, but on a separate thread.

### Transactions + Event Listeners

**Spring's transactional event listeners**:
```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onOrderCreated(OrderCreatedEvent event) {
    emailService.sendConfirmation(event.getOrder());
}
```

**Phases**:
- `BEFORE_COMMIT` - Listener runs before commit (still in transaction)
- `AFTER_COMMIT` - Listener runs after successful commit
- `AFTER_ROLLBACK` - Listener runs after rollback
- `AFTER_COMPLETION` - Listener runs after commit or rollback

**The trap**:
```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onOrderCreated(OrderCreatedEvent event) {
    Order order = orderRepository.findById(event.getOrderId());
    // NO TRANSACTION HERE - might get LazyInitializationException
}
```

**Fix**:
```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void onOrderCreated(OrderCreatedEvent event) {
    Order order = orderRepository.findById(event.getOrderId());
    // New transaction for listener
}
```

### Transactions + Retries

**The broken code**:
```java
@Transactional
@Retryable(maxAttempts = 3)
public void processOrder(Order order) {
    orderRepository.save(order);
    externalApi.notifyPartner(order); // Sometimes fails
}
```

**Problem**: If `externalApi` fails, retry logic runs, but transaction has already rolled back. Next attempt starts **new** transaction, tries to save same order → duplicate key violation.

**Fix: Retry outside transaction**:
```java
@Retryable(maxAttempts = 3)
public void processOrder(Order order) {
    processOrderTransactional(order);
}

@Transactional
private void processOrderTransactional(Order order) {
    orderRepository.save(order);
    externalApi.notifyPartner(order);
}
```

Now retry starts a fresh transaction each time.

**Better: Idempotent saves**:
```java
@Transactional
@Retryable(maxAttempts = 3)
public void processOrder(Order order) {
    // Use merge instead of save
    orderRepository.merge(order);
    externalApi.notifyPartner(order);
}
```

### Multi-Datasource: The Nightmare

**Setup**:
```java
@Bean
@Primary
public DataSource primaryDataSource() { ... }

@Bean
public DataSource secondaryDataSource() { ... }

@Bean
@Primary
public PlatformTransactionManager primaryTxManager(DataSource ds) {
    return new DataSourceTransactionManager(ds);
}

@Bean
public PlatformTransactionManager secondaryTxManager(DataSource ds) {
    return new DataSourceTransactionManager(ds);
}
```

**Usage**:
```java
@Transactional("primaryTxManager")
public void updatePrimary() { ... }

@Transactional("secondaryTxManager")
public void updateSecondary() { ... }
```

**The problem**:
```java
@Transactional("primaryTxManager")
public void transferData() {
    primaryRepository.save(entity);
    secondaryRepository.save(entity); // WRONG DATASOURCE
}
```

`secondaryRepository` uses `secondaryDataSource`, but there's no transaction for it. Either it fails, or it auto-commits immediately (before `primaryTxManager` commits).

**Fix: Separate transactions**:
```java
@Transactional("primaryTxManager")
public void saveToPrimary(Entity entity) {
    primaryRepository.save(entity);
}

@Transactional("secondaryTxManager")
public void saveToSecondary(Entity entity) {
    secondaryRepository.save(entity);
}

public void transferData(Entity entity) {
    saveToPrimary(entity);
    saveToSecondary(entity); // Two separate transactions
}
```

**But now**: If second transaction fails, first is already committed. Need **distributed transaction** (JTA) or **saga pattern**.

### Partial Commits

**Scenario**: Long-running transaction with multiple writes:
```java
@Transactional
public void importData(List<Data> dataList) {
    for (Data data : dataList) {
        dataRepository.save(data);
        
        if (dataList.indexOf(data) % 1000 == 0) {
            entityManager.flush(); // Flush to DB
        }
    }
}
```

**If exception occurs after 5000 items**: All 5000 writes are rolled back. But database might have **partial state** due to flush.

**Why?** `flush()` sends SQL to database, but doesn't commit. If transaction rolls back, database rolls back those writes. But **side effects** (like trigger executions, sequence increments) might have occurred.

**Fix: Use REQUIRES_NEW for batches**:
```java
public void importData(List<Data> dataList) {
    List<Data> batch = new ArrayList<>();
    
    for (Data data : dataList) {
        batch.add(data);
        
        if (batch.size() >= 1000) {
            importBatch(batch); // Separate transaction
            batch.clear();
        }
    }
    
    if (!batch.isEmpty()) {
        importBatch(batch);
    }
}

@Transactional(propagation = Propagation.REQUIRES_NEW)
private void importBatch(List<Data> batch) {
    dataRepository.saveAll(batch);
}
```

---

## 6. JPA, JDBC, AND DATA ACCESS INTEGRATION

### JDBC: Simple and Direct

**DataSourceTransactionManager**:
```java
@Transactional
public void updateAccount(String accountId, BigDecimal amount) {
    jdbcTemplate.update(
        "UPDATE accounts SET balance = balance + ? WHERE id = ?",
        amount, accountId
    );
}
```

**What happens**:
1. Transaction starts
2. `DataSourceTransactionManager` gets `Connection` from `DataSource`
3. Sets `autoCommit=false`
4. Binds `Connection` to thread
5. `JdbcTemplate` uses bound `Connection`
6. Transaction commits → `Connection.commit()`

**Simple model**: One transaction = one `Connection`. Commit writes to database immediately.

### JPA: The Persistence Context Dance

**JpaTransactionManager**:
```java
@Transactional
public void updateOrder(String orderId, OrderStatus status) {
    Order order = orderRepository.findById(orderId).get();
    order.setStatus(status);
    // No explicit save() needed
}
```

**What happens**:
1. Transaction starts
2. `JpaTransactionManager` gets `EntityManager`
3. Starts a persistence context
4. `findById()` loads entity into persistence context
5. `setStatus()` marks entity as dirty
6. **Before commit**: EntityManager automatically flushes changes to database
7. Transaction commits

**Key difference**: Changes are tracked in memory (persistence context), then flushed to database before commit.

### Persistence Context Lifecycle

**EntityManager lifecycle**:
```
Transaction starts
    ↓
Persistence context created (EntityManager)
    ↓
Entities loaded into persistence context
    ↓
Entities modified (dirty checking)
    ↓
Flush occurs (before commit)
    ↓
SQL statements sent to database
    ↓
Transaction commits
    ↓
Persistence context closes
```

**Flush vs Commit**:

**Flush**: Synchronize persistence context to database (send SQL). Transaction still open.
**Commit**: Make changes durable. Transaction closes.

```java
@Transactional
public void demonstrateFlush(Order order) {
    entityManager.persist(order);
    // Entity in persistence context, NOT in database yet
    
    entityManager.flush();
    // Now SQL INSERT sent to database (but not committed)
    
    Order sameOrder = jdbcTemplate.queryForObject(
        "SELECT * FROM orders WHERE id = ?", 
        new Object[]{order.getId()}, 
        orderRowMapper
    );
    // This works because flush sent SQL (within same transaction)
    
} // Transaction commits here
```

**Automatic flush triggers**:
1. Before transaction commit (always)
2. Before executing a JPQL query that might read uncommitted changes
3. Manual `entityManager.flush()`

### Lazy Loading Pitfalls

**Inside transaction (works)**:
```java
@Transactional
public void processOrder(String orderId) {
    Order order = orderRepository.findById(orderId).get();
    
    for (OrderItem item : order.getItems()) { // Lazy collection
        System.out.println(item.getProductName());
    }
}
```

`order.getItems()` triggers lazy load. Persistence context is still open, so it works.

**Outside transaction (fails)**:
```java
public void processOrder(String orderId) {
    Order order = orderRepository.findById(orderId).get();
    // Transaction closed here (repository method is transactional)
    
    for (OrderItem item : order.getItems()) { // LazyInitializationException
        System.out.println(item.getProductName());
    }
}
```

**Fixes**:

**Option 1: Fetch eagerly**:
```java
@Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.id = :id")
Order findByIdWithItems(@Param("id") String id);
```

**Option 2: Open Session in View** (anti-pattern):
```yaml
spring.jpa.open-in-view: true
```

Keeps persistence context open for entire HTTP request. **Avoid** - masks transaction boundaries and causes performance issues.

**Option 3: DTO projection**:
```java
public OrderDTO getOrder(String orderId) {
    return orderRepository.findById(orderId)
        .map(order -> new OrderDTO(order)) // DTO constructor fetches all needed data
        .get();
}

class OrderDTO {
    OrderDTO(Order order) {
        this.id = order.getId();
        this.items = order.getItems().stream()
            .map(ItemDTO::new)
            .collect(Collectors.toList());
    }
}
```

### MyBatis: Hybrid Model

MyBatis doesn't have a persistence context like JPA. It's closer to JDBC:

```java
@Transactional
public void updateOrder(String orderId, OrderStatus status) {
    orderMapper.updateStatus(orderId, status);
    // SQL executes immediately (no flush step)
}
```

**But**: MyBatis caches results within a session. If you query same entity twice in one transaction, second query might return cached result.

**Clearing cache**:
```java
@Transactional
public void updateAndRequery(String orderId) {
    orderMapper.updateStatus(orderId, OrderStatus.COMPLETED);
    
    sqlSession.clearCache();
    
    Order order = orderMapper.findById(orderId); // Fresh query
}
```

---

## 7. DISTRIBUTED & MODERN ARCHITECTURE CONTEXT

### Why Traditional Transactions Fail in Microservices

**Monolith**:
```java
@Transactional
public void placeOrder(Order order) {
    orderRepository.save(order);
    inventoryRepository.decreaseStock(order.getProductId());
    paymentRepository.recordCharge(order.getPaymentId());
}
```

Single database, single transaction. ACID guarantees hold.

**Microservices**:
```
Order Service (OrderDB)
Inventory Service (InventoryDB)
Payment Service (PaymentDB)
```

**Naive approach doesn't work**:
```java
@Transactional // Only covers local OrderDB
public void placeOrder(Order order) {
    orderRepository.save(order); // OrderDB
    inventoryClient.decreaseStock(order.getProductId()); // HTTP call, InventoryDB
    paymentClient.charge(order.getPaymentId()); // HTTP call, PaymentDB
}
```

**Problems**:
1. `@Transactional` only covers OrderDB, not remote services
2. If `inventoryClient` succeeds but `paymentClient` fails, inventory is already decreased
3. No distributed transaction coordinator

### Saga Pattern: Choreography

**Choreography**: Services communicate via events, each service listens and reacts.

```java
// Order Service
@Transactional
public void placeOrder(Order order) {
    order.setStatus(OrderStatus.PENDING);
    orderRepository.save(order);
    
    eventPublisher.publish(new OrderPlacedEvent(order.getId()));
}

@EventListener
@Transactional
public void onInventoryReserved(InventoryReservedEvent event) {
    Order order = orderRepository.findById(event.getOrderId()).get();
    order.setStatus(OrderStatus.INVENTORY_RESERVED);
    orderRepository.save(order);
    
    eventPublisher.publish(new ChargePaymentEvent(order.getId()));
}

@EventListener
@Transactional
public void onPaymentFailed(PaymentFailedEvent event) {
    Order order = orderRepository.findById(event.getOrderId()).get();
    order.setStatus(OrderStatus.FAILED);
    orderRepository.save(order);
    
    // Compensate
    eventPublisher.publish(new ReleaseInventoryEvent(event.getOrderId()));
}
```

**Pros**:
- No central coordinator
- Services are autonomous
- Scales horizontally

**Cons**:
- Hard to reason about state
- Debugging is difficult (events flying everywhere)
- No global transaction view

### Saga Pattern: Orchestration

**Orchestration**: Central orchestrator directs the saga.

```java
@Service
public class OrderSagaOrchestrator {
    
    @Transactional
    public void placeOrder(Order order) {
        SagaInstance saga = new SagaInstance(order.getId());
        
        try {
            // Step 1: Create order
            saga.execute(() -> orderService.createOrder(order),
                        () -> orderService.cancelOrder(order.getId()));
            
            // Step 2: Reserve inventory
            saga.execute(() -> inventoryService.reserve(order.getProductId()),
                        () -> inventoryService.release(order.getProductId()));
            
            // Step 3: Charge payment
            saga.execute(() -> paymentService.charge(order.getPaymentId()),
                        () -> paymentService.refund(order.getPaymentId()));
            
            saga.complete();
        } catch (Exception e) {
            saga.rollback(); // Executes compensations in reverse order
            throw e;
        }
    }
}

class SagaInstance {
    private final List<Runnable> compensations = new ArrayList<>();
    
    public void execute(Runnable action, Runnable compensation) {
        action.run();
        compensations.add(0, compensation); // Add at front for reverse order
    }
    
    public void rollback() {
        compensations.forEach(Runnable::run);
    }
}
```

**Pros**:
- Centralized logic (easier to understand)
- Clear compensation flow
- Easier to debug

**Cons**:
- Single point of failure (orchestrator)
- Orchestrator becomes complex
- Tight coupling

### Compensating Transactions

**Key principle**: You can't "undo" a committed transaction. You can only **compensate** with a new transaction.

```java
// Forward transaction
@Transactional
public void debitAccount(String accountId, BigDecimal amount) {
    Account account = accountRepository.findById(accountId).get();
    account.setBalance(account.getBalance().subtract(amount));
    accountRepository.save(account);
}

// Compensating transaction
@Transactional
public void creditAccount(String accountId, BigDecimal amount) {
    Account account = accountRepository.findById(accountId).get();
    account.setBalance(account.getBalance().add(amount));
    accountRepository.save(account);
}
```

**Not the same as rollback**:
- Rollback: Uncommitted changes are discarded
- Compensation: New transaction that semantically undoes previous transaction

**Design considerations**:
1. **Idempotency**: Compensations might be retried
2. **Order**: Compensations should execute in reverse order
3. **Partial failure**: What if compensation fails?
4. **Audit trail**: Must log compensations for debugging

### Eventual Consistency

**Traditional**: All services see same data at same time (strong consistency).

**Eventual consistency**: Services see stale data temporarily, but eventually converge.

```java
// Order Service writes
@Transactional
public void placeOrder(Order order) {
    order.setStatus(OrderStatus.PENDING);
    orderRepository.save(order);
    
    eventPublisher.publish(new OrderPlacedEvent(order));
}

// Inventory Service reads (eventually)
@EventListener
@Transactional
public void onOrderPlaced(OrderPlacedEvent event) {
    // This might execute seconds/minutes after order was placed
    inventoryRepository.decreaseStock(event.getProductId());
}
```

**Time window of inconsistency**:
```
T0: Order placed in OrderDB
T1: Event published
T2: Event delivered (network delay)
T3: Inventory decreased in InventoryDB

Between T0-T3: OrderDB and InventoryDB are inconsistent
```

**When to accept eventual consistency**:
- Read-heavy workloads (views, analytics)
- Asynchronous workflows (notifications, reporting)
- Systems where **availability > consistency** (AP in CAP theorem)

**When to avoid**:
- Financial transactions (need strong consistency)
- Inventory in high-demand scenarios (risk of overselling)
- Systems where users expect immediate consistency

### When NOT to Use @Transactional

**Don't use for read-only queries** (unless you need specific isolation):
```java
// Unnecessary transaction overhead
@Transactional(readOnly = true)
public List<Order> findAllOrders() {
    return orderRepository.findAll();
}

// Better (if repository method is already transactional)
public List<Order> findAllOrders() {
    return orderRepository.findAll();
}
```

Spring Data repositories have **implicit transactions** for read methods.

**Don't use for long-running operations**:
```java
// BAD: Holds database connection for minutes
@Transactional
public void processLargeFile(File file) {
    List<String> lines = Files.readAllLines(file.toPath());
    for (String line : lines) {
        processLine(line);
        repository.save(parse(line));
    }
}

// GOOD: Batch in smaller transactions
public void processLargeFile(File file) {
    List<String> lines = Files.readAllLines(file.toPath());
    List<String> batch = new ArrayList<>();
    
    for (String line : lines) {
        batch.add(line);
        if (batch.size() >= 1000) {
            processBatch(batch);
            batch.clear();
        }
    }
}

@Transactional
private void processBatch(List<String> batch) {
    batch.forEach(line -> repository.save(parse(line)));
}
```

**Don't use for external API calls**:
```java
// BAD: Transaction held open during HTTP call
@Transactional
public void processPayment(Payment payment) {
    paymentRepository.save(payment);
    externalPaymentGateway.charge(payment); // 1-5 seconds
}

// GOOD: Transact only database operations
public void processPayment(Payment payment) {
    savePayment(payment);
    externalPaymentGateway.charge(payment);
    updatePaymentStatus(payment.getId(), PaymentStatus.CHARGED);
}

@Transactional
private void savePayment(Payment payment) {
    paymentRepository.save(payment);
}

@Transactional
private void updatePaymentStatus(String paymentId, PaymentStatus status) {
    Payment payment = paymentRepository.findById(paymentId).get();
    payment.setStatus(status);
    paymentRepository.save(payment);
}
```

---

## 8. PERFORMANCE & SCALABILITY

### Cost of Transactions

**Every transaction has overhead**:

1. **Acquiring connection**: 1-5ms (from pool)
2. **Starting transaction**: `SET autocommit=0` → 0.1ms
3. **Commit**: Flush WAL, fsync → 1-10ms
4. **Releasing connection**: Return to pool → 0.1ms

**Total overhead: ~2-15ms per transaction**

For high-throughput systems (>1000 tx/sec), this matters.

**Optimization: Batch writes**:
```java
// Slow: 1000 transactions
for (Order order : orders) {
    saveOrder(order); // Separate transaction
}

@Transactional
private void saveOrder(Order order) {
    orderRepository.save(order);
}

// Fast: 1 transaction
@Transactional
public void saveOrders(List<Order> orders) {
    orderRepository.saveAll(orders);
}
```

**Throughput**: 100 tx/sec → 10,000 tx/sec (100x improvement).

### Locking Behavior

**Optimistic locking** (version-based):
```java
@Entity
public class Account {
    @Id
    private String id;
    
    private BigDecimal balance;
    
    @Version
    private Long version; // Managed by JPA
}

@Transactional
public void withdraw(String accountId, BigDecimal amount) {
    Account account = accountRepository.findById(accountId).get();
    account.setBalance(account.getBalance().subtract(amount));
    accountRepository.save(account);
    
    // If another transaction modified this account, OptimisticLockingFailureException
}
```

**How it works**:
```sql
-- Read
SELECT id, balance, version FROM accounts WHERE id = 1;
-- Returns: id=1, balance=100, version=5

-- Update
UPDATE accounts 
SET balance = 50, version = 6 
WHERE id = 1 AND version = 5;
-- If version doesn't match (someone else updated), update fails
```

**Pros**:
- No database locks held
- High concurrency

**Cons**:
- Must retry on conflict
- Not suitable for high-contention scenarios

**Pessimistic locking** (row-level locks):
```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT a FROM Account a WHERE a.id = :id")
Account findByIdWithLock(@Param("id") String id);

@Transactional
public void withdraw(String accountId, BigDecimal amount) {
    Account account = accountRepository.findByIdWithLock(accountId);
    // Row is locked, other transactions block
    
    account.setBalance(account.getBalance().subtract(amount));
    accountRepository.save(account);
    
    // Lock released on commit
}
```

**How it works**:
```sql
-- PostgreSQL
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;

-- MySQL
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;
```

**Pros**:
- No retry logic needed
- Suitable for high-contention

**Cons**:
- Serializes access (lower throughput)
- Risk of deadlocks
- Holds locks for entire transaction duration

**When to use which**:
- **Optimistic**: Low contention (e.g., updating user profile)
- **Pessimistic**: High contention (e.g., ticket booking, bank transfers)

### Impact on Throughput and Latency

**Throughput vs Latency trade-off**:

**Short transactions, high concurrency**:
```java
@Transactional
public void quickUpdate(String id) {
    Entity entity = repository.findById(id).get();
    entity.setValue(newValue);
    repository.save(entity);
}
// Latency: 5ms
// Throughput: 200 tx/sec per connection
// Concurrency: High
```

**Long transactions, low concurrency**:
```java
@Transactional
public void complexUpdate(String id) {
    Entity entity = repository.findById(id).get();
    
    // Complex computation
    performHeavyCalculation(entity);
    
    // Multiple related updates
    updateRelatedEntities(entity);
    
    repository.save(entity);
}
// Latency: 500ms
// Throughput: 2 tx/sec per connection
// Concurrency: Low (holding locks longer)
```

**Rule**: Keep transactions **short**. Move heavy computation outside transaction boundaries.

**Before optimization**:
```java
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);
    
    // Heavy computation inside transaction
    RecommendationEngine engine = new RecommendationEngine();
    List<Product> recommendations = engine.computeRecommendations(order);
    
    recommendationRepository.saveAll(recommendations);
}
```

**After optimization**:
```java
public void processOrder(Order order) {
    saveOrder(order);
    
    // Heavy computation outside transaction
    RecommendationEngine engine = new RecommendationEngine();
    List<Product> recommendations = engine.computeRecommendations(order);
    
    saveRecommendations(recommendations);
}

@Transactional
private void saveOrder(Order order) {
    orderRepository.save(order);
}

@Transactional
private void saveRecommendations(List<Product> recommendations) {
    recommendationRepository.saveAll(recommendations);
}
```

### Transaction Tuning Strategies

**1. Connection pool sizing**:
```yaml
spring.datasource.hikari.maximum-pool-size: 20
spring.datasource.hikari.minimum-idle: 5
```

**Formula**: `pool size ≈ (core_count * 2) + disk_spindles`

For cloud databases (SSD): `pool size ≈ core_count * 2`

**2. Transaction timeout**:
```java
@Transactional(timeout = 30) // 30 seconds
public void longRunningOperation() {
    // If exceeds 30s, transaction rolls back
}
```

Prevents runaway transactions from holding resources.

**3. Read-only optimization**:
```java
@Transactional(readOnly = true)
public List<Order> findOrders() {
    return orderRepository.findAll();
}
```

**What it does**:
- Hints to database (some DBs optimize read-only queries)
- Disables dirty checking in JPA (performance win)
- Allows read replicas to handle query

**4. Isolation level tuning**:
```java
// Default: READ_COMMITTED (allows non-repeatable reads)
@Transactional(isolation = Isolation.READ_COMMITTED)

// For reports (acceptable to read stale data)
@Transactional(isolation = Isolation.READ_UNCOMMITTED)

// For critical operations (serialize access)
@Transactional(isolation = Isolation.SERIALIZABLE)
```

Lower isolation = higher performance (but weaker guarantees).

### Monitoring and Debugging

**Key metrics**:

1. **Transaction rate**: tx/sec
2. **Transaction duration**: P50, P95, P99 latency
3. **Rollback rate**: % of transactions rolled back
4. **Lock wait time**: Time spent waiting for locks
5. **Deadlock count**: # of deadlocks

**Spring Boot Actuator + Micrometer**:
```java
@Component
public class TransactionMetrics {
    
    private final MeterRegistry registry;
    
    @Around("@annotation(transactional)")
    public Object measureTransaction(ProceedingJoinPoint pjp, Transactional transactional) throws Throwable {
        Timer.Sample sample = Timer.start(registry);
        
        try {
            Object result = pjp.proceed();
            
            sample.stop(Timer.builder("transaction.duration")
                .tag("method", pjp.getSignature().toShortString())
                .tag("status", "commit")
                .register(registry));
            
            return result;
        } catch (Exception e) {
            sample.stop(Timer.builder("transaction.duration")
                .tag("method", pjp.getSignature().toShortString())
                .tag("status", "rollback")
                .register(registry));
            
            registry.counter("transaction.rollback",
                "method", pjp.getSignature().toShortString(),
                "exception", e.getClass().getSimpleName()
            ).increment();
            
            throw e;
        }
    }
}
```

**Database-level monitoring**:

**PostgreSQL**:
```sql
-- Active transactions
SELECT * FROM pg_stat_activity WHERE state = 'active';

-- Lock contention
SELECT * FROM pg_locks;

-- Deadlocks
SELECT * FROM pg_stat_database;
```

**MySQL**:
```sql
-- Active transactions
SHOW ENGINE INNODB STATUS;

-- Lock waits
SELECT * FROM information_schema.INNODB_LOCKS;
```

**Production debugging checklist**:
1. Enable transaction logging: `logging.level.org.springframework.transaction=DEBUG`
2. Monitor connection pool: HikariCP metrics
3. Track slow transactions: Database slow query log
4. Identify lock contention: Database lock monitoring
5. Analyze rollback patterns: Application logs + metrics

---

## 9. ARCHITECTURAL BEST PRACTICES

### Transaction Boundary Placement

**Rule**: Transactions should live at the **service layer**, not repository or controller.

**Wrong** (transactions at repository):
```java
@Repository
public interface OrderRepository extends JpaRepository<Order, String> {
    
    @Transactional
    Order save(Order order); // NO! Repository shouldn't own transaction
}
```

**Wrong** (transactions at controller):
```java
@RestController
public class OrderController {
    
    @Transactional // NO! Controller shouldn't own transaction
    @PostMapping("/orders")
    public ResponseEntity<Order> createOrder(@RequestBody Order order) {
        orderRepository.save(order);
        return ResponseEntity.ok(order);
    }
}
```

**Right** (transactions at service):
```java
@Service
public class OrderService {
    
    @Transactional
    public Order createOrder(Order order) {
        Order saved = orderRepository.save(order);
        eventPublisher.publish(new OrderCreatedEvent(saved));
        return saved;
    }
}

@RestController
public class OrderController {
    
    @PostMapping("/orders")
    public ResponseEntity<Order> createOrder(@RequestBody Order order) {
        Order created = orderService.createOrder(order);
        return ResponseEntity.ok(created);
    }
}
```

**Why service layer?**
1. **Single responsibility**: Service orchestrates business logic, controller handles HTTP
2. **Reusability**: Service can be called from multiple controllers, scheduled jobs, etc.
3. **Testability**: Easy to test service without HTTP layer
4. **Clear boundaries**: Transaction = business operation

### Anti-Patterns to Avoid

**Anti-Pattern 1: Transaction-per-method**:
```java
@Service
public class OrderService {
    
    @Transactional
    public Order findOrder(String id) { ... }
    
    @Transactional
    public void updateOrder(Order order) { ... }
    
    @Transactional
    public void deleteOrder(String id) { ... }
}
```

**Problem**: Every method has `@Transactional`, even reads. Wastes resources.

**Fix**: Only transact writes:
```java
@Service
public class OrderService {
    
    // No @Transactional (repository handles read)
    public Order findOrder(String id) {
        return orderRepository.findById(id).orElseThrow();
    }
    
    @Transactional
    public void updateOrder(Order order) {
        orderRepository.save(order);
    }
    
    @Transactional
    public void deleteOrder(String id) {
        orderRepository.deleteById(id);
    }
}
```

**Anti-Pattern 2: Fat transactions**:
```java
@Transactional
public void processOrder(Order order) {
    // 1. Validate (30ms)
    validateOrder(order);
    
    // 2. Enrich (50ms - external API call)
    enrichOrderData(order);
    
    // 3. Save (5ms)
    orderRepository.save(order);
    
    // 4. Send email (200ms)
    emailService.sendConfirmation(order);
    
    // Transaction held open for 285ms!
}
```

**Problem**: Holding transaction during expensive operations.

**Fix**: Only transact the database write:
```java
public void processOrder(Order order) {
    validateOrder(order);
    enrichOrderData(order);
    
    Order saved = saveOrder(order);
    
    // After transaction
    emailService.sendConfirmation(saved);
}

@Transactional
private Order saveOrder(Order order) {
    return orderRepository.save(order);
}
```

**Anti-Pattern 3: Leaky abstractions**:
```java
@Service
public class OrderService {
    
    @Transactional
    public Order createOrder(Order order) {
        return orderRepository.save(order);
    }
}

@Service
public class OrderFacade {
    
    public void placeOrder(Order order) {
        Order created = orderService.createOrder(order); // Transaction commits here
        
        // Trying to access lazy-loaded collection
        created.getItems().forEach(item -> {
            // LazyInitializationException!
        });
    }
}
```

**Problem**: Transaction boundary leaks into caller.

**Fix**: Fetch everything needed before transaction closes:
```java
@Service
public class OrderService {
    
    @Transactional
    public Order createOrder(Order order) {
        Order saved = orderRepository.save(order);
        
        // Force lazy collections to load
        Hibernate.initialize(saved.getItems());
        
        return saved;
    }
}
```

Or use DTOs:
```java
@Service
public class OrderService {
    
    @Transactional
    public OrderDTO createOrder(Order order) {
        Order saved = orderRepository.save(order);
        return OrderDTO.from(saved); // DTO copies all needed data
    }
}
```

### Transaction-Safe Domain Logic

**Design principle**: Domain logic should be **independent** of transaction management.

**Wrong** (domain logic aware of transactions):
```java
@Entity
public class Order {
    
    @Transactional // NO! Entity shouldn't manage transactions
    public void complete() {
        this.status = OrderStatus.COMPLETED;
        this.completedAt = Instant.now();
    }
}
```

**Right** (domain logic is pure):
```java
@Entity
public class Order {
    
    // Pure domain logic, no transaction awareness
    public void complete() {
        if (this.status != OrderStatus.PENDING) {
            throw new IllegalStateException("Only pending orders can be completed");
        }
        this.status = OrderStatus.COMPLETED;
        this.completedAt = Instant.now();
    }
}

@Service
public class OrderService {
    
    @Transactional
    public void completeOrder(String orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        order.complete(); // Domain logic
        orderRepository.save(order); // Persistence
    }
}
```

**Benefits**:
1. **Testability**: Can test `Order.complete()` without database
2. **Reusability**: Domain logic can be used in different transactional contexts
3. **Clarity**: Clear separation between business rules and persistence

### Reasoning About Transactions in Design Reviews

**Key questions to ask**:

1. **What is the transaction boundary?**
   - Which operations are atomic?
   - What happens if halfway through the operation fails?

2. **What consistency guarantees do we need?**
   - Strong consistency (ACID)?
   - Eventual consistency (Saga)?

3. **What's the concurrency model?**
   - Optimistic locking (version-based)?
   - Pessimistic locking (row-level locks)?
   - No locking (last-write-wins)?

4. **What are the failure modes?**
   - Partial commit?
   - Timeout?
   - Deadlock?
   - Network partition?

5. **How do we test this?**
   - Can we simulate rollbacks?
   - Can we inject failures?
   - Can we verify idempotency?

**Example design review**:

**Proposal**: "We'll add `@Transactional` to the `processPayment` method."

**Questions**:
- What operations are included? (Creating order, charging payment, updating inventory)
- Can all operations be in one transaction? (Payment service is external - NO)
- What if payment succeeds but inventory update fails? (Need compensation)
- How long will transaction stay open? (If payment takes 5 seconds, too long)
- What isolation level? (Default READ_COMMITTED sufficient? Or need SERIALIZABLE?)

**Better design**: Use saga pattern with compensating actions.

---

## 10. REAL-WORLD SENIOR-LEVEL INSIGHTS

### Subtle Production Bugs

**Bug 1: The vanishing exception**:
```java
@Transactional
public void processOrder(Order order) {
    try {
        orderRepository.save(order);
        riskyOperation();
    } catch (Exception e) {
        log.error("Failed to process order", e);
        // Swallowing exception - transaction COMMITS!
    }
}
```

**What happens**: Exception caught, transaction commits (because no exception propagated). Order saved with incomplete processing.

**Fix**: Rethrow or mark rollback:
```java
@Transactional
public void processOrder(Order order) {
    try {
        orderRepository.save(order);
        riskyOperation();
    } catch (Exception e) {
        log.error("Failed to process order", e);
        TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
        throw e;
    }
}
```

**Bug 2: The premature commit**:
```java
@Service
public class OrderService {
    
    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);
    }
}

@Service
public class PaymentService {
    
    @Autowired private OrderService orderService;
    
    @Transactional
    public void processPayment(Payment payment) {
        orderService.createOrder(payment.getOrder()); // Transaction commits here
        
        // If this fails, order is already committed!
        externalPaymentGateway.charge(payment);
    }
}
```

**What happens**: `createOrder` completes, its transaction commits. If `charge` fails, order exists without payment.

**Fix**: Remove nested `@Transactional`:
```java
@Service
public class OrderService {
    
    // No @Transactional - let caller manage transaction
    public void createOrder(Order order) {
        orderRepository.save(order);
    }
}

@Service
public class PaymentService {
    
    @Transactional
    public void processPayment(Payment payment) {
        orderService.createOrder(payment.getOrder()); // Same transaction
        externalPaymentGateway.charge(payment);
    }
}
```

**Bug 3: The lazy loading landmine**:
```java
@RestController
public class OrderController {
    
    @GetMapping("/orders/{id}")
    public OrderDTO getOrder(@PathVariable String id) {
        Order order = orderService.findOrder(id); // Transaction ends here
        
        return OrderDTO.builder()
            .id(order.getId())
            .items(order.getItems().stream() // LazyInitializationException
                .map(ItemDTO::from)
                .collect(Collectors.toList()))
            .build();
    }
}
```

**Fix**: Fetch eagerly or use DTO projection in service:
```java
@Service
public class OrderService {
    
    @Transactional(readOnly = true)
    public OrderDTO findOrder(String id) {
        Order order = orderRepository.findByIdWithItems(id);
        return OrderDTO.from(order); // Converts inside transaction
    }
}
```

### Common Misuses of @Transactional

**Misuse 1: Transactional test methods**:
```java
@SpringBootTest
public class OrderServiceTest {
    
    @Test
    @Transactional // Test data rolls back after test
    public void testCreateOrder() {
        Order order = new Order();
        orderService.createOrder(order);
        
        // Assertion
    }
}
```

**Problem**: Test transaction behavior differs from production. Might hide lazy loading issues.

**Better**: Use `@Sql` for test data cleanup:
```java
@Test
@Sql(scripts = "/cleanup.sql", executionPhase = ExecutionPhase.AFTER_TEST_METHOD)
public void testCreateOrder() {
    Order order = new Order();
    orderService.createOrder(order);
}
```

**Misuse 2: @Transactional on interface**:
```java
public interface OrderService {
    
    @Transactional
    void createOrder(Order order);
}

@Service
public class OrderServiceImpl implements OrderService {
    
    @Override
    public void createOrder(Order order) {
        // Implementation
    }
}
```

**Problem**: Whether this works depends on proxy mode (JDK proxy vs CGLIB). Fragile.

**Better**: Put @Transactional on implementation:
```java
@Service
public class OrderServiceImpl implements OrderService {
    
    @Override
    @Transactional
    public void createOrder(Order order) {
        // Implementation
    }
}
```

**Misuse 3: Too many propagation types**:
```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void method1() { ... }

@Transactional(propagation = Propagation.NESTED)
public void method2() { ... }

@Transactional(propagation = Propagation.NOT_SUPPORTED)
public void method3() { ... }
```

**Problem**: Overly complex, hard to reason about transaction flow.

**Better**: Stick to REQUIRED (default) for 95% of cases. Use REQUIRES_NEW sparingly (e.g., audit logging).

### Rules of Thumb

**1. Default to REQUIRED propagation**
   - 95% of transactional methods should use default
   - Only deviate when you have a specific reason

**2. Keep transactions short**
   - No I/O operations inside transactions
   - No heavy computation
   - Target: <100ms transaction duration

**3. Prefer optimistic locking**
   - Use pessimistic only for high-contention scenarios
   - Implement retry logic for optimistic lock failures

**4. Transaction = business operation**
   - One transaction should map to one business operation
   - Don't split a single business operation across multiple transactions

**5. Test rollback behavior**
   - Explicitly test that exceptions trigger rollback
   - Test partial failure scenarios
   - Verify compensating actions

**6. Monitor transaction metrics**
   - Track transaction rate, duration, rollback rate
   - Alert on anomalies (high rollback rate, long duration)

**7. Document transaction boundaries**
   - Make it clear in code comments what's transactional
   - Use sequence diagrams for complex transaction flows

### Decision Framework

**Question: Should this method be @Transactional?**

```
START
  ↓
Does it modify data?
  ↓ NO → Does it need specific isolation level?
           ↓ NO → DON'T use @Transactional
           ↓ YES → Use @Transactional(readOnly=true, isolation=...)
  ↓ YES
  ↓
Are all operations local (same DB)?
  ↓ NO → Use Saga pattern, don't rely on @Transactional alone
  ↓ YES
  ↓
Is it a single operation?
  ↓ YES → Use @Transactional (default REQUIRED)
  ↓ NO
  ↓
Do you need all-or-nothing atomicity?
  ↓ YES → Use @Transactional (default REQUIRED)
  ↓ NO → Consider batch processing with separate transactions per item
```

**Question: Which propagation type?**

```
START
  ↓
Is this a top-level business operation?
  ↓ YES → Use REQUIRED (default)
  ↓ NO
  ↓
Must it succeed even if caller fails?
  ↓ YES → Use REQUIRES_NEW (e.g., audit logging)
  ↓ NO
  ↓
Is it optional (can be skipped if caller fails)?
  ↓ YES → Use NESTED (if DB supports savepoints)
  ↓ NO → Use REQUIRED (default)
```

**Question: Which isolation level?**

```
START
  ↓
Is this a financial transaction?
  ↓ YES → Use SERIALIZABLE (accept performance hit)
  ↓ NO
  ↓
Are you reading and writing same data?
  ↓ YES → Use REPEATABLE_READ or pessimistic locks
  ↓ NO
  ↓
Are you just reading?
  ↓ YES → Use READ_COMMITTED (default) or READ_UNCOMMITTED (if stale data OK)
  ↓ NO → Use READ_COMMITTED (default)
```

---

## Closing Thoughts

Spring transaction management is deceptively simple on the surface (`@Transactional` looks like magic), but profound in its implications. At the staff/principal level, your job isn't just to use transactions—it's to:

1. **Design systems** that gracefully handle transaction failures
2. **Reason about** distributed transaction semantics
3. **Communicate** transaction boundaries to your team
4. **Debug** production transaction issues at 3 AM
5. **Make trade-offs** between consistency, availability, and performance

The framework gives you powerful abstractions. But abstractions leak. Understanding what happens under the hood—from proxy creation to connection pooling to database commit protocols—is what separates senior engineers from staff engineers.

Every `@Transactional` annotation you write is a **promise** to your users about data consistency. Make sure you can keep that promise.

---

**Document Version**: 1.0  
**Last Updated**: January 28, 2026  
**Author**: Spring Framework Architecture Team
