# Spring JMS Mastery Guide
## A Staff Engineer's Deep Dive into Implementation, Architecture, and Production Excellence

> *"The difference between a senior and staff engineer is understanding not just how the abstraction works, but when it fails—and having the scars to prove it."*

---

## Table of Contents
1. [Core JMS & Spring JMS Foundations](#1-core-jms--spring-jms-foundations)
2. [Spring JMS Architecture & Internals](#2-spring-jms-architecture--internals)
3. [Design Patterns Used in Spring JMS](#3-design-patterns-used-in-spring-jms)
4. [Transactional Messaging](#4-transactional-messaging)
5. [Reliability, Resilience & Error Handling](#5-reliability-resilience--error-handling)
6. [Performance & Scalability](#6-performance--scalability)
7. [Enterprise & System Design Perspective](#7-enterprise--system-design-perspective)
8. [Testing & Maintainability](#8-testing--maintainability)

---

## 1. Core JMS & Spring JMS Foundations

### 1.1 JMS Core Concepts: The Foundation You Think You Know

Most engineers understand the JMS API surface, but few understand the **resource management implications** at scale.

#### The JMS Resource Hierarchy
```
ConnectionFactory (thread-safe, expensive to create)
    ↓
Connection (thread-safe, expensive to create)
    ↓
Session (NOT thread-safe, cheap to create)
    ↓
MessageProducer/Consumer (NOT thread-safe, cheap to create)
    ↓
Message (NOT thread-safe, cheap to create)
```

**Critical Insight**: The thread-safety boundary is at the `Connection` level. Everything below is thread-local or requires external synchronization. This is why connection pooling is mandatory, but session pooling is often counterproductive.

#### JMS 1.1 vs 2.0: The Simplification Nobody Uses

**JMS 1.1** (what you're actually running in production):
```java
ConnectionFactory cf = ...;
Connection conn = cf.createConnection();
Session session = conn.createSession(false, Session.AUTO_ACKNOWLEDGE);
MessageProducer producer = session.createProducer(destination);
TextMessage msg = session.createTextMessage("payload");
producer.send(msg);
// Resource cleanup nightmare
```

**JMS 2.0** (what the spec authors wished for):
```java
try (JMSContext context = cf.createContext()) {
    context.createProducer().send(destination, "payload");
}
```

**Why You're Not Using JMS 2.0**:
1. **JEE 7+ requirement** - Your WebSphere/JBoss is still on JEE 6
2. **Broker compatibility** - ActiveMQ Classic doesn't fully support it
3. **Spring's abstraction** - `JmsTemplate` already solved this problem better
4. **Transaction integration** - JMS 2.0's simplified API doesn't play well with JTA

**Spring's Position**: Spring JMS supports both, but internally converts JMS 2.0 calls to JMS 1.1 equivalents for consistency. The abstraction layer is at `JmsOperations`, which provides a broker-agnostic interface.

### 1.2 JmsTemplate: The Template Method Pattern in Action

#### Why JmsTemplate Exists

Before Spring JMS, every team wrote this error-prone code:
```java
Connection conn = null;
Session session = null;
MessageProducer producer = null;
try {
    conn = cf.createConnection();
    conn.start();
    session = conn.createSession(false, Session.AUTO_ACKNOWLEDGE);
    producer = session.createProducer(destination);
    Message msg = session.createTextMessage(payload);
    producer.send(msg);
} catch (JMSException e) {
    // Translate 47 different vendor-specific exceptions
} finally {
    // Close resources in reverse order
    // Handle exceptions during close
    // Log failures
}
```

**JmsTemplate reduces this to**:
```java
jmsTemplate.convertAndSend("queue.name", payload);
```

#### JmsTemplate Internals: What Happens Under the Hood

```
JmsTemplate.convertAndSend()
    ↓
1. Acquire Connection from ConnectionFactory
    ↓
2. Create Session (transacted if TX active)
    ↓
3. Create MessageProducer
    ↓
4. Invoke MessageConverter (Object → Message)
    ↓
5. Send Message
    ↓
6. Close Producer
    ↓
7. Close Session
    ↓
8. Return Connection (if cached/pooled)
    ↓
9. Translate JMSException → Spring DataAccessException
```

**The Hidden Cost**: By default, `JmsTemplate` creates and destroys a `Session` and `MessageProducer` **per message**. This is acceptable for low-throughput use cases but catastrophic for high-volume systems.

**Production Fix**:
```java
@Bean
public JmsTemplate jmsTemplate(ConnectionFactory cf) {
    JmsTemplate template = new JmsTemplate(cf);
    template.setSessionTransacted(true); // Reuse session in transaction
    return template;
}
```

Or use `CachingConnectionFactory`:
```java
@Bean
public CachingConnectionFactory cachingConnectionFactory(
        ConnectionFactory targetCf) {
    CachingConnectionFactory ccf = new CachingConnectionFactory(targetCf);
    ccf.setSessionCacheSize(10); // Cache sessions
    return ccf;
}
```

### 1.3 DefaultMessageListenerContainer: The Workhorse

`DefaultMessageListenerContainer` (DMLC) is Spring's answer to the question: *"How do we consume messages at scale without manually managing threads?"*

#### Lifecycle States
```
CREATED → INITIALIZED → STARTING → RUNNING → STOPPING → STOPPED → DESTROYED
```

**Each state transition is synchronized**, which means:
- Starting/stopping containers during deployment can block
- Health checks that probe container state can cause thread contention
- Incorrect shutdown order can leak connections

#### Concurrency Model

```java
@Bean
public DefaultMessageListenerContainer container(ConnectionFactory cf) {
    DefaultMessageListenerContainer container = new DefaultMessageListenerContainer();
    container.setConnectionFactory(cf);
    container.setDestinationName("queue.orders");
    container.setConcurrentConsumers(5);  // Initial threads
    container.setMaxConcurrentConsumers(10); // Max scale-up
    container.setMaxMessagesPerTask(10); // Messages per consumer loop
    return container;
}
```

**What Actually Happens**:
1. Container creates `concurrentConsumers` threads
2. Each thread:
   - Gets a `Connection` (shared if `cacheLevel=CONNECTION`)
   - Creates its own `Session`
   - Creates its own `MessageConsumer`
   - Loops: `receive()` → `processMessage()` → repeat
3. If message rate increases, container spawns threads up to `maxConcurrentConsumers`
4. If message rate decreases, container idles extra threads (doesn't kill them)

**Critical Gotcha**: `maxMessagesPerTask` is a **DoS protection** mechanism. After processing N messages, the consumer thread:
- Closes its Session
- Closes its MessageConsumer
- Creates new ones

This prevents:
- Memory leaks in buggy broker implementations
- Connection staleness
- Session-level resource exhaustion

**But it also means**: High `maxMessagesPerTask` (e.g., `-1` = infinite) is dangerous if your `MessageListener` leaks memory.

### 1.4 @JmsListener: Annotation-Driven Magic

```java
@JmsListener(destination = "queue.orders", concurrency = "5-10")
public void handleOrder(Order order) {
    // Your business logic
}
```

**What Spring Does Behind the Scenes**:

1. `JmsListenerAnnotationBeanPostProcessor` scans for `@JmsListener`
2. Creates a `MethodJmsListenerEndpoint` wrapping your method
3. Creates a `MessageListenerContainer` (DMLC by default)
4. Registers an adapter: `MessagingMessageListenerAdapter`
5. Wires message conversion, transaction management, error handling

**The Adapter Chain**:
```
JMS Message arrives
    ↓
MessageListenerContainer receives it
    ↓
MessagingMessageListenerAdapter.onMessage()
    ↓
HandlerMethodArgumentResolver converts to method parameters
    ↓
Your @JmsListener method executes
    ↓
(Optional) Convert return value to reply message
    ↓
(Optional) Send reply to replyTo destination
```

**Why This Matters**: When debugging, you're not directly debugging your method—you're debugging a proxy chain. Use:
```java
@JmsListener(destination = "queue.orders")
public void handle(Message rawMessage, @Payload Order order, 
                   @Header("JMSMessageID") String msgId,
                   Session session) {
    // Full JMS context available if needed
}
```

---

## 2. Spring JMS Architecture & Internals

### 2.1 Integration with Spring Core

Spring JMS isn't a standalone library—it's a **first-class citizen** of the Spring ecosystem, deeply integrated with:

#### 2.1.1 Dependency Injection

**Problem**: JMS APIs require manual factory hierarchies. Spring inverts this.

```java
// Without Spring
ConnectionFactory cf = new ActiveMQConnectionFactory("tcp://localhost:61616");
Connection conn = cf.createConnection("user", "password");
conn.setExceptionListener(new MyExceptionListener());
conn.start();

// With Spring
@Bean
public ConnectionFactory connectionFactory() {
    ActiveMQConnectionFactory factory = new ActiveMQConnectionFactory();
    factory.setBrokerURL("tcp://localhost:61616");
    factory.setUserName("user");
    factory.setPassword("password");
    return factory;
}

@Bean
public JmsTemplate jmsTemplate(ConnectionFactory cf) {
    return new JmsTemplate(cf); // DI handles lifecycle
}
```

**Deeper Insight**: Spring's `SingleConnectionFactory` wraps the raw `ConnectionFactory` and shares a single `Connection` across all threads. This is **safe** because:
- JMS Connections are thread-safe
- Sessions are created per-thread
- Spring synchronizes `Session.commit()` and `Session.rollback()`

But `SingleConnectionFactory` has a fatal flaw: **no reconnection logic**. If the broker restarts, your app is dead. Use `CachingConnectionFactory` instead.

#### 2.1.2 Transaction Management Integration

This is where Spring JMS shines—and where most engineers get it wrong.

**Scenario**: You want to process a JMS message and update a database atomically.

```java
@Transactional
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    orderRepository.save(order); // JDBC operation
    // If this throws, should the message be rolled back?
}
```

**What Happens**:

1. **No `@Transactional`**: 
   - Message is acknowledged immediately after `processOrder()` returns
   - DB rollback doesn't affect JMS

2. **`@Transactional` + JTA (XA transactions)**:
   - Spring enlists both JMS and JDBC in a 2-phase commit
   - Message is rolled back if DB update fails
   - **Requires JTA transaction manager** (Atomikos, Bitronix, or app server)

3. **`@Transactional` + Local transactions (Most Common)**:
   - Spring creates a JDBC transaction
   - JMS message acknowledgment is **deferred** until after method returns
   - If method throws exception:
     - DB transaction rolls back
     - JMS transaction rolls back
     - Message is redelivered
   - **This is NOT XA** - there's a race condition window

**The Race Condition**:
```
Time    Thread          JDBC            JMS
T0      Begin TX        BEGIN           (none)
T1      Save order      INSERT          (none)
T2      Commit          COMMIT          (none)
T3      Acknowledge     -               ACK
        ↑
        If crash happens here, message is lost
```

**Best Practice for Non-XA**:
```java
@Transactional(propagation = Propagation.REQUIRED)
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    try {
        orderRepository.save(order);
        // Commit happens here
    } catch (Exception e) {
        // JMS message rolls back
        throw e; // Propagate to trigger JMS rollback
    }
}
```

But even this isn't perfect. For true idempotency:
```java
@Transactional
@JmsListener(destination = "queue.orders")
public void processOrder(Order order, @Header("JMSMessageID") String msgId) {
    if (messageIdempotencyService.wasProcessed(msgId)) {
        log.info("Duplicate message {}, skipping", msgId);
        return; // Acknowledge without processing
    }
    
    orderRepository.save(order);
    messageIdempotencyService.markProcessed(msgId);
    // Both operations in same DB transaction
}
```

#### 2.1.3 AOP Integration

Spring JMS leverages AOP for cross-cutting concerns:

**@Transactional Aspect**:
```
JmsListener method invocation
    ↓
TransactionInterceptor (if @Transactional present)
    ↓
Begin transaction
    ↓
Invoke actual listener method
    ↓
Commit/Rollback based on outcome
    ↓
Acknowledge JMS message (deferred to after commit)
```

**Error Handling Aspect**:
```java
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    // Your code
}

// Spring wraps this with:
try {
    processOrder(order);
    session.commit(); // If transacted
} catch (Exception e) {
    session.rollback();
    errorHandler.handleError(e); // Configurable
}
```

**Custom Aspects Work Too**:
```java
@Aspect
@Component
public class MessageProcessingAspect {
    
    @Around("@annotation(org.springframework.jms.annotation.JmsListener)")
    public Object logMessageProcessing(ProceedingJoinPoint pjp) throws Throwable {
        String destination = extractDestination(pjp);
        Stopwatch timer = Stopwatch.createStarted();
        try {
            Object result = pjp.proceed();
            log.info("Processed message from {} in {}", destination, timer);
            return result;
        } catch (Exception e) {
            log.error("Failed to process message from {}", destination, e);
            throw e;
        }
    }
}
```

### 2.2 Listener Container Lifecycle Deep Dive

Understanding the lifecycle is critical for:
- Graceful shutdowns
- Zero-downtime deployments
- Debugging stuck containers

#### Phase 1: Initialization
```java
DefaultMessageListenerContainer container = new DefaultMessageListenerContainer();
container.setConnectionFactory(cf);
container.setDestinationName("queue.orders");
container.setMessageListener(listener);
container.afterPropertiesSet(); // Validates configuration
```

**What `afterPropertiesSet()` does**:
- Validates required properties (ConnectionFactory, Destination, Listener)
- Resolves destination names to actual `Destination` objects (if needed)
- Initializes shared resources (if any)
- **Does NOT start consuming** yet

#### Phase 2: Starting
```java
container.start();
```

**Execution Flow**:
```
start()
    ↓
doStart()
    ↓
Set state to STARTING
    ↓
For each concurrentConsumer (1..N):
    ↓
    Create AsyncMessageListenerInvoker (Runnable)
        ↓
        Schedule on TaskExecutor (default: SimpleAsyncTaskExecutor)
            ↓
            invokeListener() loop begins
```

**Each `AsyncMessageListenerInvoker` thread**:
```java
while (isActive()) {
    try {
        Connection conn = getConnection();
        Session session = createSession(conn);
        MessageConsumer consumer = createConsumer(session);
        
        for (int i = 0; i < maxMessagesPerTask; i++) {
            Message msg = consumer.receive(receiveTimeout);
            if (msg != null) {
                invokeListener(session, msg);
            }
        }
        
        closeConsumer(consumer);
        closeSession(session);
    } catch (JMSException e) {
        handleListenerException(e);
    }
}
```

**Key Parameters**:
- `receiveTimeout`: How long `receive()` blocks (default: 1000ms)
  - Too high → Slow shutdown
  - Too low → CPU waste
- `maxMessagesPerTask`: Messages before Session refresh (default: unlimited)
  - Unlimited → Memory leaks possible
  - Too low → Overhead from Session churn

#### Phase 3: Running

Container monitors:
- Active consumer count
- Message backlog (if broker supports it)
- Idle time per consumer

**Dynamic Scaling**:
```java
container.setConcurrentConsumers(5);
container.setMaxConcurrentConsumers(20);
container.setIdleConsumerLimit(10);
container.setIdleTaskExecutionLimit(10);
```

**Scaling Logic**:
```
If (messages waiting) AND (active consumers < max):
    Spawn new consumer thread
    
If (no messages for idleTaskExecutionLimit polls) AND (active consumers > min):
    Mark consumer for shutdown
    Wait for current message to finish
    Close consumer resources
```

**Gotcha**: Scaling up is instant. Scaling down is **lazy**—threads finish their current task before exiting.

#### Phase 4: Stopping

```java
container.stop();
```

**Graceful Shutdown Sequence**:
```
stop()
    ↓
Set state to STOPPING
    ↓
Signal all consumer threads to stop
    ↓
Wait for each thread:
    ↓
    Current message finishes processing
    ↓
    Session.commit() or rollback()
    ↓
    Close MessageConsumer
    ↓
    Close Session
    ↓
    (Connection returned to pool or closed)
    ↓
Set state to STOPPED
```

**Timeout Handling**:
```java
container.setReceiveTimeout(1000); // Consumer polling timeout
// Spring Boot default shutdown timeout: 30 seconds

// If message processing takes > 30 seconds during shutdown:
// 1. Spring forcibly interrupts the thread
// 2. Session.rollback() is called
// 3. Message is redelivered
```

**Production-Grade Shutdown**:
```java
@Configuration
public class JmsShutdownConfig {
    
    @Bean
    public DefaultMessageListenerContainer container(ConnectionFactory cf) {
        DefaultMessageListenerContainer container = new DefaultMessageListenerContainer();
        container.setConnectionFactory(cf);
        container.setDestinationName("queue.orders");
        container.setReceiveTimeout(500); // Fast polling for quick shutdown
        container.setAcceptMessagesWhileStopping(false); // Don't accept new messages
        return container;
    }
    
    @PreDestroy
    public void shutdown() {
        log.info("Initiating graceful shutdown of JMS containers");
        container.stop();
        log.info("All JMS consumers stopped");
    }
}
```

### 2.3 Message Conversion Architecture

Spring's `MessageConverter` abstraction is **bidirectional**:
```
Domain Object ←→ JMS Message
```

#### Built-in Converters

**1. SimpleMessageConverter (Default)**
```java
String → TextMessage
byte[] → BytesMessage
Map → MapMessage
Serializable → ObjectMessage
```

**The ObjectMessage Trap**: Java serialization is:
- Version-fragile (class changes break compatibility)
- Security risk (deserialization attacks)
- Slow (compared to JSON/Protobuf)

**Never use ObjectMessage in production** unless you're in a homogeneous Java-only system with perfect version control.

**2. MappingJackson2MessageConverter**
```java
@Bean
public MessageConverter messageConverter() {
    MappingJackson2MessageConverter converter = 
        new MappingJackson2MessageConverter();
    converter.setTargetType(MessageType.TEXT);
    converter.setTypeIdPropertyName("_type"); // Type hints
    return converter;
}

// Usage
@JmsListener(destination = "queue.orders")
public void handle(Order order) {
    // Spring deserializes TextMessage body as Order
}
```

**Type Handling**:
```
Producer:
Object → JSON string → TextMessage.setText()
         → Set property "_type" = "com.example.Order"

Consumer:
TextMessage.getText() → JSON string → Read "_type" property
                                    → Deserialize to Order.class
```

**Schema Evolution Problem**:
```java
// Version 1
public class Order {
    private String id;
    private BigDecimal amount;
}

// Version 2 (added field)
public class Order {
    private String id;
    private BigDecimal amount;
    private String currency; // New field
}
```

**What Happens**:
- Old producer → New consumer: `currency` is `null` (safe)
- New producer → Old consumer: `currency` is **ignored** (safe if using Jackson defaults)
- But if you use `@JsonProperty(required=true)` or constructor-based deserialization, it breaks

**Solution**: Use schema registry or protocol buffers for versioned messages.

**3. MarshallingMessageConverter** (XML via JAXB)

Rarely used today, but required for SOAP/legacy integrations.

#### Custom Converters

**When to Write One**:
- Binary protocols (Protobuf, Avro, Thrift)
- Custom compression
- Encryption at message level
- Legacy format compatibility

```java
public class ProtobufMessageConverter implements MessageConverter {
    
    @Override
    public Message toMessage(Object object, Session session) 
            throws JMSException, MessageConversionException {
        if (!(object instanceof GeneratedMessageV3)) {
            throw new MessageConversionException("Not a Protobuf message");
        }
        
        byte[] bytes = ((GeneratedMessageV3) object).toByteArray();
        BytesMessage message = session.createBytesMessage();
        message.writeBytes(bytes);
        message.setStringProperty("_protobuf_type", 
            object.getClass().getName());
        return message;
    }
    
    @Override
    public Object fromMessage(Message message) 
            throws JMSException, MessageConversionException {
        if (!(message instanceof BytesMessage)) {
            throw new MessageConversionException("Expected BytesMessage");
        }
        
        String typeName = message.getStringProperty("_protobuf_type");
        Class<?> clazz = Class.forName(typeName);
        Method parseFrom = clazz.getMethod("parseFrom", byte[].class);
        
        BytesMessage bytesMsg = (BytesMessage) message;
        byte[] bytes = new byte[(int) bytesMsg.getBodyLength()];
        bytesMsg.readBytes(bytes);
        
        return parseFrom.invoke(null, bytes);
    }
}
```

**Performance Note**: Protobuf is **5-10x faster** than Jackson for serialization and **3-5x smaller** in size. Critical for high-throughput systems.

### 2.4 Error Handling Flow

Spring JMS has **three layers** of error handling:

#### Layer 1: Session-Level (Immediate)

```java
try {
    Message msg = consumer.receive();
    listener.onMessage(msg);
    session.commit();
} catch (JMSException e) {
    session.rollback(); // Message goes back to queue
    // Rethrow or handle
}
```

**Redelivery Behavior**:
- Message's `JMSRedelivered` flag is set to `true`
- Broker increments redelivery count
- After max redeliveries (broker-configured), message → DLQ

#### Layer 2: Container-Level (ErrorHandler)

```java
@Bean
public DefaultMessageListenerContainer container(ConnectionFactory cf) {
    DefaultMessageListenerContainer container = new DefaultMessageListenerContainer();
    container.setErrorHandler(new ErrorHandler() {
        @Override
        public void handleError(Throwable t) {
            log.error("Message processing failed", t);
            // Alert PagerDuty, increment metrics, etc.
        }
    });
    return container;
}
```

**When This Fires**:
- After Session rollback
- For exceptions that escape the listener
- **Does NOT** affect message redelivery (that's already happened)

**Use Cases**:
- Logging
- Metrics
- Alerting
- Dead letter queue management

#### Layer 3: Application-Level (@JmsListener)

```java
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    try {
        orderService.process(order);
    } catch (TemporaryException e) {
        // Transient error - rollback and retry
        throw new JmsException("Retry later", e);
    } catch (PermanentException e) {
        // Permanent error - don't retry
        log.error("Cannot process order {}", order.getId(), e);
        deadLetterService.sendToDLQ(order, e);
        // Don't throw - message will be acknowledged
    }
}
```

**Advanced: Conditional Rollback**

```java
@Component
public class SmartErrorHandler implements ErrorHandler {
    
    @Override
    public void handleError(Throwable t) {
        if (isRetryable(t)) {
            // Let Spring rollback and redeliver
            throw new JmsException("Retryable error", t);
        } else {
            // Log and swallow - message will be ACKed
            log.error("Non-retryable error", t);
            alertingService.alert(t);
        }
    }
    
    private boolean isRetryable(Throwable t) {
        return t instanceof TransientDataAccessException
            || t instanceof TimeoutException
            || t.getCause() instanceof SocketException;
    }
}
```

---

## 3. Design Patterns Used in Spring JMS

Understanding these patterns helps you extend Spring JMS and design your own messaging abstractions.

### 3.1 Template Method Pattern

**Where**: `JmsTemplate`, `JmsAccessor`, `JmsDestinationAccessor`

**Intent**: Define the skeleton of an algorithm, letting subclasses override specific steps.

**Implementation**:
```java
public abstract class JmsAccessor {
    
    // Template method
    public Connection getConnection() throws JMSException {
        ConnectionFactory cf = getConnectionFactory();
        return createConnection(cf);
    }
    
    // Hook method (can be overridden)
    protected Connection createConnection(ConnectionFactory cf) 
            throws JMSException {
        return cf.createConnection();
    }
    
    // Abstract method (must be implemented)
    public abstract ConnectionFactory getConnectionFactory();
}

public class JmsTemplate extends JmsAccessor {
    
    // Template method
    public void send(String destination, MessageCreator creator) {
        execute(session -> {
            Destination dest = resolveDestinationName(session, destination);
            doSend(session, dest, creator);
            return null;
        });
    }
    
    // Primitive operations
    protected abstract void doSend(Session session, Destination dest, 
                                   MessageCreator creator);
}
```

**Why This Matters**:
- You can override `createConnection()` to add connection pooling
- You can override `resolveDestinationName()` to implement custom routing
- You can override `doSend()` to add interceptors

**Example Extension**:
```java
public class MonitoredJmsTemplate extends JmsTemplate {
    
    private final MeterRegistry metrics;
    
    @Override
    protected void doSend(Session session, Destination dest, 
                          MessageCreator creator) throws JMSException {
        Timer.Sample sample = Timer.start(metrics);
        try {
            super.doSend(session, dest, creator);
            sample.stop(Timer.builder("jms.send.success")
                .tag("destination", dest.toString())
                .register(metrics));
        } catch (JMSException e) {
            sample.stop(Timer.builder("jms.send.failure")
                .tag("destination", dest.toString())
                .register(metrics));
            throw e;
        }
    }
}
```

### 3.2 Message-Driven Architecture

**Where**: Entire Spring JMS listener infrastructure

**Intent**: Decouple message receipt from message processing, enable async, event-driven systems.

**Core Components**:
```
Message Producer (independent system)
    ↓
JMS Broker (buffer)
    ↓
Message Listener Container (polling)
    ↓
Message Listener (your code)
```

**Why It Works**:
1. **Temporal Decoupling**: Producer and consumer don't need to be online simultaneously
2. **Load Leveling**: Broker buffers spikes
3. **Failure Isolation**: Consumer crash doesn't affect producer
4. **Scalability**: Add more consumers independently

**Anti-Pattern**: Using JMS for synchronous request/reply
```java
// BAD: Defeats the purpose of messaging
public Order placeOrder(OrderRequest request) {
    String correlationId = UUID.randomUUID().toString();
    jmsTemplate.convertAndSend("queue.orders", request, msg -> {
        msg.setJMSCorrelationID(correlationId);
        return msg;
    });
    
    // Block waiting for reply (kills throughput)
    return jmsTemplate.receiveSelectedAndConvert("queue.replies",
        "JMSCorrelationID = '" + correlationId + "'", 30_000);
}
```

**Better Approach**: Full async with callbacks
```java
public CompletableFuture<Order> placeOrderAsync(OrderRequest request) {
    CompletableFuture<Order> future = new CompletableFuture<>();
    String correlationId = UUID.randomUUID().toString();
    
    pendingRequests.put(correlationId, future);
    
    jmsTemplate.convertAndSend("queue.orders", request, msg -> {
        msg.setJMSCorrelationID(correlationId);
        msg.setJMSReplyTo(replyQueue);
        return msg;
    });
    
    return future;
}

@JmsListener(destination = "queue.replies")
public void handleReply(@Payload Order order, 
                        @Header("JMSCorrelationID") String correlationId) {
    CompletableFuture<Order> future = pendingRequests.remove(correlationId);
    if (future != null) {
        future.complete(order);
    }
}
```

### 3.3 Listener / Observer Pattern

**Where**: `MessageListener`, `@JmsListener`

**Intent**: Define one-to-many dependency so when one object changes state, dependents are notified.

**Implementation**:
```
Broker (Subject)
    ↓
notifies
    ↓
MessageListenerContainer (Observer)
    ↓
delegates to
    ↓
MessageListener (ConcreteObserver)
```

**Key Insight**: The container acts as an **adapter** between the JMS pull model (`receive()`) and the observer push model (`onMessage()`).

**Advanced Usage**: Multiple listeners on same destination
```java
@JmsListener(destination = "topic.events", subscription = "audit-service")
public void auditListener(Event event) {
    auditService.log(event);
}

@JmsListener(destination = "topic.events", subscription = "analytics-service")
public void analyticsListener(Event event) {
    analyticsService.track(event);
}
```

**Subscriber Durability**:
- `subscription` parameter creates a **durable subscriber**
- If `analytics-service` is down, broker retains messages
- When it reconnects, it receives all missed messages
- Without `subscription`, messages are lost

### 3.4 Adapter Pattern

**Where**: `MessageListenerAdapter`

**Intent**: Convert `@JmsListener` methods into `MessageListener` interface.

**Problem**: JMS API requires:
```java
public interface MessageListener {
    void onMessage(Message message);
}
```

But you want:
```java
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) { ... }
```

**Solution**: `MessagingMessageListenerAdapter`
```
JMS Message
    ↓
MessagingMessageListenerAdapter
    ↓
1. Convert Message → Object (via MessageConverter)
    ↓
2. Extract headers → @Header parameters
    ↓
3. Resolve destination → @Destination parameters
    ↓
4. Invoke method via reflection
    ↓
5. (Optional) Convert return value → Reply message
```

**Why Reflection Isn't a Problem**:
- Method handle is cached after first invocation
- JVM JIT optimizes hot paths
- Overhead is < 1% of typical business logic

**Custom Adapter**:
```java
public class ValidatingMessageListenerAdapter extends MessageListenerAdapter {
    
    private final Validator validator;
    
    @Override
    protected Object extractMessage(Message message) throws JMSException {
        Object payload = super.extractMessage(message);
        
        Set<ConstraintViolation<Object>> violations = 
            validator.validate(payload);
        
        if (!violations.isEmpty()) {
            throw new ValidationException("Invalid message: " + violations);
        }
        
        return payload;
    }
}
```

### 3.5 Factory Pattern

**Where**: `ConnectionFactory`, `DestinationResolver`

**Intent**: Define an interface for creating objects, let subclasses decide which class to instantiate.

**Abstraction Layers**:
```
JmsTemplate (client)
    ↓ uses
ConnectionFactory (abstract factory)
    ↓ implementations
[ActiveMQConnectionFactory, ArtemisConnectionFactory, IBMMQConnectionFactory, ...]
```

**Why This Matters**: You can swap brokers without changing application code:
```java
// Development
@Profile("dev")
@Bean
public ConnectionFactory connectionFactory() {
    return new ActiveMQConnectionFactory("vm://localhost");
}

// Production
@Profile("prod")
@Bean
public ConnectionFactory connectionFactory() {
    return new IBMMQXAConnectionFactory();
}
```

**Advanced: Multi-Broker Setup**
```java
@Configuration
public class MultiBrokerConfig {
    
    @Bean
    @Qualifier("ordersCF")
    public ConnectionFactory ordersConnectionFactory() {
        return new ActiveMQConnectionFactory("tcp://orders-broker:61616");
    }
    
    @Bean
    @Qualifier("paymentsCF")
    public ConnectionFactory paymentsConnectionFactory() {
        return new ActiveMQConnectionFactory("tcp://payments-broker:61616");
    }
    
    @Bean
    public JmsTemplate ordersJmsTemplate(@Qualifier("ordersCF") ConnectionFactory cf) {
        return new JmsTemplate(cf);
    }
    
    @Bean
    public JmsTemplate paymentsJmsTemplate(@Qualifier("paymentsCF") ConnectionFactory cf) {
        return new JmsTemplate(cf);
    }
}

// Usage
@Service
public class OrderService {
    @Autowired @Qualifier("ordersJmsTemplate")
    private JmsTemplate ordersTemplate;
    
    @Autowired @Qualifier("paymentsJmsTemplate")
    private JmsTemplate paymentsTemplate;
}
```

### 3.6 Strategy Pattern

**Where**: `MessageConverter`, `DestinationResolver`, `TaskExecutor`

**Intent**: Define a family of algorithms, encapsulate each, make them interchangeable.

**Example: DestinationResolver Strategy**
```java
public interface DestinationResolver {
    Destination resolveDestinationName(Session session, String name, 
                                       boolean pubSubDomain) throws JMSException;
}

// Strategy 1: Static resolution
public class BeanFactoryDestinationResolver implements DestinationResolver {
    // Looks up destinations as Spring beans
}

// Strategy 2: Dynamic resolution
public class DynamicDestinationResolver implements DestinationResolver {
    public Destination resolveDestinationName(Session session, String name, 
                                              boolean pubSubDomain) {
        return pubSubDomain ? session.createTopic(name) 
                            : session.createQueue(name);
    }
}

// Strategy 3: Custom routing
public class TenantAwareDestinationResolver implements DestinationResolver {
    public Destination resolveDestinationName(Session session, String name, 
                                              boolean pubSubDomain) {
        String tenantId = TenantContext.getCurrentTenantId();
        String actualName = name + "." + tenantId; // queue.orders.tenant1
        return session.createQueue(actualName);
    }
}
```

**Configuration**:
```java
@Bean
public JmsTemplate jmsTemplate(ConnectionFactory cf) {
    JmsTemplate template = new JmsTemplate(cf);
    template.setDestinationResolver(new TenantAwareDestinationResolver());
    return template;
}
```

**Real-World Use Case**: Multi-tenancy with queue isolation
```java
// Single codebase
jmsTemplate.convertAndSend("orders", order);

// Runtime behavior:
// Tenant A → queue.orders.tenantA
// Tenant B → queue.orders.tenantB
```

---

## 4. Transactional Messaging

This is where theory meets brutal reality. Get this wrong, and you'll face data corruption at 3 AM.

### 4.1 Transaction Models

#### Model 1: Auto-Acknowledge (No Transactions)
```java
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    orderService.save(order); // JDBC
    // Message is ACKed before this method returns
}
```

**Timeline**:
```
T0: Receive message
T1: Invoke listener
T2: Save to DB
T3: Return from listener
T4: ACK message
```

**Problem**: If crash happens between T2 and T4:
- DB has the order
- Message is redelivered
- Duplicate processing

**When to Use**: Idempotent operations where duplicates are acceptable.

#### Model 2: JMS-Only Transactions
```java
@Bean
public DefaultMessageListenerContainer container(ConnectionFactory cf) {
    DefaultMessageListenerContainer container = new DefaultMessageListenerContainer();
    container.setConnectionFactory(cf);
    container.setSessionTransacted(true); // JMS transaction
    return container;
}

@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    orderService.save(order); // JDBC - NOT in JMS transaction
    // If this throws, JMS message rolls back
}
```

**Timeline**:
```
T0: Begin JMS transaction
T1: Receive message
T2: Invoke listener
T3: Save to DB (separate JDBC transaction)
T4: Return from listener
T5: Commit JMS transaction → ACK message
```

**Problem**: DB commit at T3 is **independent** of JMS commit at T5.

**Failure Scenarios**:
```
Scenario 1: DB save fails
- JMS transaction rolls back
- Message is redelivered
- ✅ Consistent

Scenario 2: Listener returns, but JMS commit fails
- DB already has the order
- Message is redelivered
- ❌ Duplicate

Scenario 3: Crash between T3 and T5
- DB has the order
- Message is redelivered
- ❌ Duplicate
```

**When to Use**: Single-resource transactions (JMS-only or DB-only).

#### Model 3: Spring-Managed Transactions (Common)
```java
@Configuration
@EnableTransactionManagement
public class TxConfig {
    
    @Bean
    public PlatformTransactionManager transactionManager(DataSource ds) {
        return new DataSourceTransactionManager(ds);
    }
}

@Transactional
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    orderService.save(order); // JDBC
}
```

**What Spring Does**:
1. Container creates JMS session with `sessionTransacted=true`
2. `@Transactional` starts a JDBC transaction
3. Both transactions commit/rollback together (best-effort)

**Timeline**:
```
T0: Begin JDBC transaction
T1: Begin JMS transaction (deferred)
T2: Receive message
T3: Invoke listener
T4: Save to DB
T5: Commit JDBC transaction
T6: Commit JMS transaction
```

**Critical Gap**: Between T5 and T6, if crash occurs:
- DB committed
- JMS not ACKed
- Message redelivered
- ❌ Duplicate

**When to Use**: Most applications, with idempotency safeguards.

#### Model 4: XA (Distributed) Transactions
```java
@Bean
public JtaTransactionManager transactionManager() {
    return new JtaTransactionManager();
}

@Bean
public ConnectionFactory connectionFactory() {
    ActiveMQXAConnectionFactory xaFactory = new ActiveMQXAConnectionFactory();
    xaFactory.setBrokerURL("tcp://localhost:61616");
    return xaFactory; // XA-capable
}

@Bean
public DataSource dataSource() {
    PGXADataSource xaDs = new PGXADataSource();
    xaDs.setURL("jdbc:postgresql://localhost/db");
    return xaDs; // XA-capable
}

@Transactional
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    orderService.save(order); // Enlisted in XA transaction
    // Both JMS and JDBC commit atomically via 2-phase commit
}
```

**Two-Phase Commit (2PC)**:
```
Phase 1: PREPARE
    ↓
JMS Resource Manager: "Can you commit?"
    ↓ YES
JDBC Resource Manager: "Can you commit?"
    ↓ YES
Transaction Manager: "All resources ready"

Phase 2: COMMIT
    ↓
JMS Resource Manager: COMMIT
    ↓
JDBC Resource Manager: COMMIT
    ↓
Transaction Manager: "All committed"
```

**Failure Handling**:
```
If ANY resource says NO in Phase 1:
    → All resources ROLLBACK
    
If Phase 2 fails (e.g., network partition):
    → Transaction Manager retries
    → Resources hold locks until resolved
    → This is the "in-doubt transaction" problem
```

**When to Use**: 
- Financial systems
- Healthcare
- Any scenario where duplicates are unacceptable

**Costs of XA**:
1. **Performance**: 2PC adds 2-4x latency
2. **Complexity**: Requires transaction manager (Atomikos, Bitronix, Narayana)
3. **Operational**: In-doubt transactions require manual intervention
4. **Failure Modes**: More complex error scenarios

### 4.2 Exactly-Once vs At-Least-Once Delivery

**Industry Secret**: *"Exactly-once delivery is a lie."*

**What Brokers Guarantee**:
- **At-most-once**: Fire and forget (AUTO_ACKNOWLEDGE)
- **At-least-once**: Message is delivered 1+ times (default)
- **"Exactly-once"**: Marketing term (requires idempotency at app level)

**Why Exactly-Once Is Impossible** (in distributed systems):
```
Producer:
1. Send message to broker
2. Broker writes to disk
3. Broker ACKs to producer
4. ❌ ACK packet lost (network failure)
5. Producer retries (duplicate!)

Consumer:
1. Receive message
2. Process message
3. Commit DB
4. ❌ Crash before JMS ACK
5. Message redelivered (duplicate!)
```

**The Only Solution: Idempotency**

#### Pattern 1: Database-Level Idempotency
```java
@Entity
public class ProcessedMessage {
    @Id
    private String messageId;
    private Instant processedAt;
    // Composite unique constraint on business key
}

@Transactional
@JmsListener(destination = "queue.orders")
public void processOrder(Order order, @Header("JMSMessageID") String msgId) {
    // Check if already processed (in same transaction as business logic)
    if (messageRepository.existsByMessageId(msgId)) {
        log.info("Duplicate message {}, skipping", msgId);
        return;
    }
    
    // Process order
    orderService.save(order);
    
    // Mark as processed
    messageRepository.save(new ProcessedMessage(msgId, Instant.now()));
    
    // Both operations commit atomically
}
```

**Database Support for Idempotency**:
```sql
-- PostgreSQL
CREATE TABLE orders (
    order_id VARCHAR PRIMARY KEY,
    amount NUMERIC,
    -- ... other fields
);

-- Idempotency: INSERT ... ON CONFLICT DO NOTHING
INSERT INTO orders (order_id, amount) 
VALUES (?, ?) 
ON CONFLICT (order_id) DO NOTHING;

-- Or use UPSERT for updates
INSERT INTO orders (order_id, amount) 
VALUES (?, ?) 
ON CONFLICT (order_id) DO UPDATE 
SET amount = EXCLUDED.amount;
```

#### Pattern 2: Idempotency via Business Logic
```java
@Transactional
@JmsListener(destination = "queue.payments")
public void processPayment(PaymentEvent event) {
    Payment existing = paymentRepository
        .findByExternalTransactionId(event.getTransactionId());
    
    if (existing != null) {
        if (existing.getStatus() == COMPLETED) {
            // Already processed
            return;
        } else if (existing.getStatus() == PENDING) {
            // Retry in progress
            retryPayment(existing);
        }
    } else {
        // First attempt
        createPayment(event);
    }
}
```

#### Pattern 3: Distributed Idempotency (Redis)
```java
@JmsListener(destination = "queue.orders")
public void processOrder(Order order, @Header("JMSMessageID") String msgId) {
    // Try to acquire distributed lock
    String lockKey = "msg:lock:" + msgId;
    boolean acquired = redisTemplate.opsForValue()
        .setIfAbsent(lockKey, "processing", Duration.ofMinutes(5));
    
    if (!acquired) {
        log.info("Message {} already being processed", msgId);
        return;
    }
    
    try {
        orderService.save(order);
        
        // Mark as completed
        redisTemplate.opsForValue()
            .set("msg:processed:" + msgId, "done", Duration.ofDays(7));
    } finally {
        redisTemplate.delete(lockKey);
    }
}
```

**Trade-off**: Redis adds latency (~1-5ms) but works across multiple databases.

### 4.3 Transaction Isolation Levels (JMS Context)

JMS doesn't have SQL isolation levels, but has **similar concerns**:

#### Queue Ordering
```java
// Thread 1
jmsTemplate.convertAndSend("queue.orders", order1);
jmsTemplate.convertAndSend("queue.orders", order2);

// Consumer: Will receive in order?
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) { ... }
```

**Answer**: **Maybe**
- Single producer, single consumer: **Ordered**
- Single producer, multiple consumers: **Unordered**
- Multiple producers, single consumer: **Unordered**

**Why**: Message ordering is NOT guaranteed across threads or sessions.

**Solution for Ordered Processing**:
```java
@Bean
public DefaultMessageListenerContainer container(ConnectionFactory cf) {
    DefaultMessageListenerContainer container = new DefaultMessageListenerContainer();
    container.setConnectionFactory(cf);
    container.setDestinationName("queue.orders");
    container.setConcurrentConsumers(1); // Single consumer
    container.setMaxConcurrentConsumers(1); // No scaling
    return container;
}
```

But this **kills throughput**. Better approach:

**Partition by Key**:
```java
// Producer
public void sendOrder(Order order) {
    String routingKey = order.getCustomerId();
    int partition = Math.abs(routingKey.hashCode() % NUM_PARTITIONS);
    String destination = "queue.orders." + partition;
    jmsTemplate.convertAndSend(destination, order);
}

// Consumer (one per partition)
@JmsListener(destination = "queue.orders.0", concurrency = "1")
public void processPartition0(Order order) { ... }

@JmsListener(destination = "queue.orders.1", concurrency = "1")
public void processPartition1(Order order) { ... }
```

Now:
- Same customer's orders → Same partition → Ordered
- Different customers → Different partitions → Parallel processing

---

## 5. Reliability, Resilience & Error Handling

Production systems fail. Your job is to fail gracefully.

### 5.1 Redelivery Strategies

#### Broker-Side Redelivery

**ActiveMQ Configuration**:
```xml
<redeliveryPlugin>
    <redeliveryPolicy>
        <initialRedeliveryDelay>5000</initialRedeliveryDelay>
        <redeliveryDelay>10000</redeliveryDelay>
        <maximumRedeliveries>5</maximumRedeliveries>
        <useExponentialBackOff>true</useExponentialBackOff>
        <backOffMultiplier>2.0</backOffMultiplier>
    </redeliveryPolicy>
</redeliveryPlugin>
```

**Redelivery Sequence**:
```
Attempt 1: Immediate
Attempt 2: +5s
Attempt 3: +10s
Attempt 4: +20s
Attempt 5: +40s
Attempt 6: +80s
After 6 attempts: Move to DLQ
```

**Spring JMS Detection**:
```java
@JmsListener(destination = "queue.orders")
public void processOrder(Order order, Message message) throws JMSException {
    if (message.getJMSRedelivered()) {
        int redeliveryCount = message.getIntProperty("JMSXDeliveryCount");
        log.warn("Processing redelivered message, attempt {}", redeliveryCount);
        
        if (redeliveryCount >= 3) {
            // Fallback logic for repeated failures
            orderService.processWithDegradedMode(order);
            return;
        }
    }
    
    orderService.process(order);
}
```

#### Application-Side Retry

**Spring Retry Integration**:
```java
@Configuration
@EnableRetry
public class RetryConfig {
    
    @Bean
    public RetryTemplate retryTemplate() {
        RetryTemplate template = new RetryTemplate();
        
        ExponentialBackOffPolicy backOffPolicy = new ExponentialBackOffPolicy();
        backOffPolicy.setInitialInterval(1000);
        backOffPolicy.setMultiplier(2.0);
        backOffPolicy.setMaxInterval(30000);
        template.setBackOffPolicy(backOffPolicy);
        
        SimpleRetryPolicy retryPolicy = new SimpleRetryPolicy();
        retryPolicy.setMaxAttempts(3);
        template.setRetryPolicy(retryPolicy);
        
        return template;
    }
}

@Service
public class OrderService {
    
    @Retryable(
        value = {TransientException.class},
        maxAttempts = 3,
        backoff = @Backoff(delay = 1000, multiplier = 2)
    )
    public void processOrder(Order order) {
        // Transient failures (DB connection, timeout) will retry
        externalApi.submit(order);
    }
    
    @Recover
    public void recoverProcessOrder(TransientException e, Order order) {
        // After all retries exhausted
        log.error("Failed to process order {} after retries", order.getId(), e);
        dlqService.send(order, e);
    }
}
```

**Key Decision**: Broker retry vs Application retry

| Aspect | Broker Retry | Application Retry |
|--------|-------------|-------------------|
| **Visibility** | Limited (broker logs) | Full (app logs, metrics) |
| **Control** | Coarse-grained | Fine-grained (per-exception) |
| **Backoff** | Fixed/exponential | Custom (e.g., jittered) |
| **Circuit Breaking** | No | Yes (via Resilience4j) |
| **Message Ordering** | Blocks queue | Can skip and retry later |
| **Resource Usage** | Message stays in broker memory | Message stays in app memory |

**Recommendation**: 
- Use **broker retry** for infrastructure failures (network, broker issues)
- Use **application retry** for transient business logic failures

### 5.2 Dead Letter Queue (DLQ) Patterns

DLQ is your **last line of defense** against message loss.

#### Pattern 1: Default DLQ (Broker-Managed)

**ActiveMQ**: Failed messages automatically go to `ActiveMQ.DLQ`

**Problem**: All failed messages mixed together
```
ActiveMQ.DLQ:
- Failed order from queue.orders
- Failed payment from queue.payments  
- Failed notification from queue.notifications
```

**Solution**: Individual DLQs per queue
```xml
<individualDeadLetterStrategy>
    <policyEntry queue="queue.orders" deadLetterStrategy="queue.orders.DLQ"/>
    <policyEntry queue="queue.payments" deadLetterStrategy="queue.payments.DLQ"/>
</individualDeadLetterStrategy>
```

#### Pattern 2: Application-Managed DLQ

```java
@JmsListener(destination = "queue.orders")
public void processOrder(Order order, 
                        @Header("JMSMessageID") String msgId,
                        @Header(value = "redeliveryCount", required = false) Integer redeliveryCount) {
    try {
        orderService.process(order);
    } catch (Exception e) {
        int count = (redeliveryCount == null) ? 0 : redeliveryCount;
        
        if (count >= MAX_RETRIES) {
            // Send to DLQ with context
            sendToDLQ(order, msgId, e);
            // Don't throw - acknowledge the message
            return;
        } else {
            // Retry logic
            jmsTemplate.convertAndSend("queue.orders", order, msg -> {
                msg.setIntProperty("redeliveryCount", count + 1);
                return msg;
            });
        }
    }
}

private void sendToDLQ(Order order, String originalMsgId, Exception error) {
    DLQMessage dlqMsg = new DLQMessage();
    dlqMsg.setOriginalMessageId(originalMsgId);
    dlqMsg.setOriginalDestination("queue.orders");
    dlqMsg.setPayload(order);
    dlqMsg.setErrorMessage(error.getMessage());
    dlqMsg.setStackTrace(ExceptionUtils.getStackTrace(error));
    dlqMsg.setTimestamp(Instant.now());
    
    jmsTemplate.convertAndSend("queue.orders.DLQ", dlqMsg);
    
    log.error("Sent order {} to DLQ after {} retries", 
        order.getId(), MAX_RETRIES, error);
}
```

#### Pattern 3: DLQ with Replay

**DLQ Consumer** (manual review and replay):
```java
@JmsListener(destination = "queue.orders.DLQ")
public void handleDLQ(DLQMessage dlqMsg) {
    // Store in database for manual review
    dlqRepository.save(dlqMsg);
    
    // Alert on-call engineer
    alertService.sendAlert("DLQ message received: " + dlqMsg.getOriginalMessageId());
}

// Admin API for replay
@RestController
public class DLQController {
    
    @PostMapping("/dlq/{id}/replay")
    public void replayMessage(@PathVariable Long id) {
        DLQMessage dlqMsg = dlqRepository.findById(id)
            .orElseThrow(() -> new NotFoundException());
        
        // Replay to original queue
        jmsTemplate.convertAndSend(
            dlqMsg.getOriginalDestination(), 
            dlqMsg.getPayload()
        );
        
        dlqRepository.delete(dlqMsg);
    }
}
```

#### Pattern 4: Automatic DLQ Draining (Scheduled)

```java
@Scheduled(fixedDelay = 300000) // Every 5 minutes
public void drainDLQ() {
    int processed = 0;
    
    while (processed < 100) { // Batch limit
        Message msg = jmsTemplate.receive("queue.orders.DLQ");
        if (msg == null) break;
        
        try {
            // Try to reprocess
            Order order = (Order) converter.fromMessage(msg);
            orderService.process(order);
            processed++;
        } catch (Exception e) {
            // Still failing, put back in DLQ
            jmsTemplate.send("queue.orders.DLQ", session -> msg);
            break; // Don't drain more if still failing
        }
    }
    
    if (processed > 0) {
        log.info("Successfully reprocessed {} messages from DLQ", processed);
    }
}
```

### 5.3 Poison Message Handling

**Poison Message**: A message that consistently causes consumer to crash/rollback.

**Symptoms**:
- Same message redelivered infinitely
- Consumer thread stuck
- Queue stalled (if concurrency=1)

**Detection**:
```java
@Component
public class PoisonMessageDetector implements ErrorHandler {
    
    private final ConcurrentHashMap<String, Integer> failureCounts = 
        new ConcurrentHashMap<>();
    
    @Override
    public void handleError(Throwable t) {
        if (t instanceof JmsException) {
            JmsException jmsEx = (JmsException) t;
            Message msg = jmsEx.getCause().getMessage(); // Broker-specific
            
            if (msg != null) {
                String msgId = msg.getJMSMessageID();
                int count = failureCounts.merge(msgId, 1, Integer::sum);
                
                if (count > 3) {
                    log.error("Poison message detected: {}", msgId);
                    quarantineMessage(msg);
                    failureCounts.remove(msgId);
                }
            }
        }
    }
    
    private void quarantineMessage(Message msg) {
        jmsTemplate.send("queue.quarantine", session -> msg);
    }
}
```

**Prevention**:
1. **Schema Validation**: Reject malformed messages at producer
2. **Message TTL**: Set expiration on messages
```java
jmsTemplate.convertAndSend("queue.orders", order, msg -> {
    msg.setJMSExpiration(System.currentTimeMillis() + 3600_000); // 1 hour
    return msg;
});
```
3. **Selective Acknowledgment**: ACK poison messages without processing
```java
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    if (!isValid(order)) {
        log.warn("Invalid order, sending to quarantine");
        jmsTemplate.convertAndSend("queue.quarantine", order);
        return; // ACK without processing
    }
    orderService.process(order);
}
```

### 5.4 Message Ordering Guarantees

**JMS Spec**: Messages sent by a single session are ordered. Messages sent by multiple sessions are NOT.

**Real-World Scenario**:
```java
// Thread 1
jmsTemplate.convertAndSend("queue.orders", order1);
jmsTemplate.convertAndSend("queue.orders", order2);

// Thread 2 (different session)
jmsTemplate.convertAndSend("queue.orders", order3);

// Consumer may receive: order3, order1, order2 (non-deterministic)
```

**When Ordering Breaks**:
1. **Multiple Producers**: Different threads/processes
2. **Multiple Consumers**: Parallel processing
3. **Redelivery**: Failed message redelivered out of order
4. **Priority**: High-priority messages jump queue

**Solutions**:

#### Solution 1: Message Groups (Broker Feature)
```java
jmsTemplate.convertAndSend("queue.orders", order, msg -> {
    msg.setStringProperty("JMSXGroupID", order.getCustomerId());
    msg.setIntProperty("JMSXGroupSeq", order.getSequenceNumber());
    return msg;
});
```

**ActiveMQ**: Routes all messages with same `JMSXGroupID` to same consumer.

#### Solution 2: Single-Threaded Consumer
```java
@Bean
public DefaultMessageListenerContainer container(ConnectionFactory cf) {
    DefaultMessageListenerContainer container = new DefaultMessageListenerContainer();
    container.setConcurrentConsumers(1);
    container.setMaxConcurrentConsumers(1);
    return container;
}
```

**Downside**: No parallelism.

#### Solution 3: Application-Level Sequencing
```java
@Service
public class SequentialOrderProcessor {
    
    private final ConcurrentHashMap<String, BlockingQueue<Order>> customerQueues = 
        new ConcurrentHashMap<>();
    
    @JmsListener(destination = "queue.orders", concurrency = "10")
    public void receiveOrder(Order order) {
        String customerId = order.getCustomerId();
        BlockingQueue<Order> queue = customerQueues
            .computeIfAbsent(customerId, k -> new LinkedBlockingQueue<>());
        
        queue.offer(order);
        processQueue(customerId);
    }
    
    private synchronized void processQueue(String customerId) {
        BlockingQueue<Order> queue = customerQueues.get(customerId);
        Order order;
        while ((order = queue.poll()) != null) {
            try {
                orderService.process(order);
            } catch (Exception e) {
                // Put back at front
                ((LinkedBlockingQueue<Order>) queue).offerFirst(order);
                break;
            }
        }
    }
}
```

**Trade-off**: Ordering per customer ID, but parallel across customers.

### 5.5 Partial Failure Handling

**Scenario**: Processing a message requires calling 3 external services.

```java
@Transactional
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    orderService.save(order);           // DB write
    inventoryService.reserve(order);    // HTTP call
    paymentService.charge(order);       // HTTP call
    shippingService.schedule(order);    // HTTP call
}
```

**Failure Points**:
```
✅ DB write succeeds
✅ Inventory reserved
❌ Payment fails (card declined)
   ↓
   What happens to inventory reservation?
```

**Anti-Pattern**: Rollback everything
```java
@Transactional(rollbackFor = Exception.class)
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    try {
        orderService.save(order);
        inventoryService.reserve(order);
        paymentService.charge(order);
    } catch (PaymentException e) {
        // Rollback DB, but inventory is NOT rolled back (external system)
        throw e;
    }
}
```

**Result**: Inventory leaked.

**Solution 1: Saga Pattern (Choreography)**
```java
@JmsListener(destination = "queue.orders")
public void handleOrder(Order order) {
    // Save order in PENDING state
    orderService.save(order);
    
    // Publish event
    jmsTemplate.convertAndSend("topic.order-created", order);
}

@JmsListener(destination = "topic.order-created")
public void reserveInventory(Order order) {
    try {
        inventoryService.reserve(order);
        jmsTemplate.convertAndSend("topic.inventory-reserved", order);
    } catch (Exception e) {
        jmsTemplate.convertAndSend("topic.inventory-reservation-failed", order);
    }
}

@JmsListener(destination = "topic.inventory-reserved")
public void chargePayment(Order order) {
    try {
        paymentService.charge(order);
        jmsTemplate.convertAndSend("topic.payment-charged", order);
    } catch (Exception e) {
        // Compensate inventory
        inventoryService.release(order);
        jmsTemplate.convertAndSend("topic.payment-failed", order);
    }
}
```

**Pros**: No central coordinator, each service autonomous
**Cons**: Hard to reason about state, complex to debug

**Solution 2: Saga Pattern (Orchestration)**
```java
@Component
public class OrderSagaOrchestrator {
    
    @JmsListener(destination = "queue.orders")
    public void processOrder(Order order) {
        SagaContext ctx = new SagaContext(order);
        
        try {
            // Step 1
            ctx.execute(() -> orderService.save(order), 
                       () -> orderService.delete(order));
            
            // Step 2
            ctx.execute(() -> inventoryService.reserve(order),
                       () -> inventoryService.release(order));
            
            // Step 3
            ctx.execute(() -> paymentService.charge(order),
                       () -> paymentService.refund(order));
            
            // Step 4
            ctx.execute(() -> shippingService.schedule(order),
                       () -> shippingService.cancel(order));
            
            ctx.complete();
        } catch (Exception e) {
            ctx.rollback(); // Executes compensations in reverse order
            throw e;
        }
    }
}

class SagaContext {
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

**Pros**: Centralized logic, easier to understand
**Cons**: Single point of failure (orchestrator)

---

## 6. Performance & Scalability

### 6.1 Concurrency Tuning

**Key Parameters**:
```java
@Bean
public DefaultMessageListenerContainer container(ConnectionFactory cf) {
    DefaultMessageListenerContainer container = new DefaultMessageListenerContainer();
    container.setConcurrentConsumers(5);      // Initial consumers
    container.setMaxConcurrentConsumers(20);  // Max scale-up
    container.setMaxMessagesPerTask(100);     // Messages per session
    container.setReceiveTimeout(1000);        // Polling timeout (ms)
    container.setIdleConsumerLimit(5);        // Idle polls before scale-down
    container.setIdleTaskExecutionLimit(10);  // Empty receives before idle
    return container;
}
```

**How to Tune**:

1. **Start Conservative**: `concurrentConsumers = CPU_CORES / 2`
2. **Profile Under Load**: Use JMX or metrics to monitor:
   - Message backlog
   - Consumer utilization
   - Thread pool stats
3. **Scale Up If**:
   - Message backlog consistently > 1000
   - Consumers are 100% busy
   - Latency increases
4. **Scale Down If**:
   - Consumers frequently idle
   - CPU usage < 50%

**Real-World Example**:
```
Scenario: 1000 msg/sec incoming, avg processing time 50ms

Math:
- 1 consumer handles: 1000ms / 50ms = 20 msg/sec
- Need: 1000 / 20 = 50 consumers

Set: concurrentConsumers=50, maxConcurrentConsumers=100
```

**But**: CPU-bound vs I/O-bound matters

**CPU-bound** (heavy computation):
```java
@JmsListener(destination = "queue.analytics", concurrency = "4-8")
public void processAnalytics(Event event) {
    // CPU-intensive: image processing, ML inference
    heavyComputation(event);
}
```
**Rule**: `concurrency = CPU_CORES`

**I/O-bound** (network calls):
```java
@JmsListener(destination = "queue.orders", concurrency = "50-200")
public void processOrder(Order order) {
    // I/O-bound: HTTP calls, DB queries
    externalApi.submit(order);
}
```
**Rule**: `concurrency = 10 * CPU_CORES` (or higher)

### 6.2 Acknowledgment Modes

| Mode | Description | Use Case | Throughput | Reliability |
|------|-------------|----------|------------|-------------|
| `AUTO_ACKNOWLEDGE` | ACK immediately after receive | Fire-and-forget | Highest | Lowest |
| `CLIENT_ACKNOWLEDGE` | ACK manually when ready | Custom batching | High | Medium |
| `DUPS_OK_ACKNOWLEDGE` | Lazy ACK (batched) | Idempotent processing | High | Medium |
| `SESSION_TRANSACTED` | ACK on commit | Transactional processing | Medium | Highest |

**Performance Impact**:
```
AUTO_ACKNOWLEDGE: 10,000 msg/sec
DUPS_OK_ACKNOWLEDGE: 9,500 msg/sec
CLIENT_ACKNOWLEDGE: 8,000 msg/sec (manual ACK overhead)
SESSION_TRANSACTED: 6,000 msg/sec (commit overhead)
```

**When to Use Each**:

**AUTO_ACKNOWLEDGE**:
```java
@JmsListener(destination = "queue.notifications")
public void sendNotification(Notification notif) {
    emailService.send(notif); // Idempotent, duplicates OK
}
```

**DUPS_OK_ACKNOWLEDGE**:
```java
@Bean
public DefaultMessageListenerContainer container(ConnectionFactory cf) {
    DefaultMessageListenerContainer container = new DefaultMessageListenerContainer();
    container.setSessionAcknowledgeMode(Session.DUPS_OK_ACKNOWLEDGE);
    return container;
}

@JmsListener(destination = "queue.logs")
public void processLog(LogEntry log) {
    // Duplicate logs are acceptable
    logStorage.append(log);
}
```

**CLIENT_ACKNOWLEDGE** (batching):
```java
@JmsListener(destination = "queue.events")
public void processEvents(Event event, Session session) throws JMSException {
    eventBuffer.add(event);
    
    if (eventBuffer.size() >= 100) {
        // Batch process
        eventRepository.saveAll(eventBuffer);
        
        // ACK all at once
        session.commit();
        eventBuffer.clear();
    }
}
```

**SESSION_TRANSACTED**:
```java
@Transactional
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    orderService.save(order); // Must not lose messages
}
```

### 6.3 Prefetch and Throttling

**Prefetch**: Number of messages broker sends to consumer before waiting for ACK.

**ActiveMQ Default**: `prefetch=1000` (queues), `prefetch=unlimited` (topics)

**Impact**:
```
High Prefetch (1000):
✅ Pros: High throughput, fewer broker round-trips
❌ Cons: Memory usage, unfair distribution, slow rebalancing

Low Prefetch (1):
✅ Pros: Fair distribution, fast rebalancing, low memory
❌ Cons: Low throughput, many broker round-trips
```

**Configuration**:
```java
@Bean
public ConnectionFactory connectionFactory() {
    ActiveMQConnectionFactory factory = new ActiveMQConnectionFactory();
    factory.setBrokerURL("tcp://localhost:61616?jms.prefetchPolicy.queuePrefetch=10");
    return factory;
}
```

**Tuning Guidelines**:
- **Fast consumers**: High prefetch (100-1000)
- **Slow consumers**: Low prefetch (1-10)
- **Variable processing time**: Medium prefetch (10-50)

**Real-World Example**:
```
Scenario: 2 consumers, prefetch=1000, 1 consumer is slow

Result:
- Consumer 1: Receives 1000 messages, processes slowly
- Consumer 2: Sits idle until Consumer 1 ACKs

Fix: Reduce prefetch=10
- Consumer 1: Receives 10 messages
- Consumer 2: Receives 10 messages
- Fair distribution
```

### 6.4 Throughput vs Latency Trade-offs

**Batching for Throughput**:
```java
@JmsListener(destination = "queue.events")
public void processEvents(Event event) {
    eventBuffer.add(event);
    
    if (eventBuffer.size() >= 100 || elapsed > 5_seconds) {
        // Batch insert
        eventRepository.batchInsert(eventBuffer);
        eventBuffer.clear();
    }
}
```

**Throughput**: ✅ 10x improvement (batch inserts)
**Latency**: ❌ P99 latency increases to 5 seconds

**Individual Processing for Latency**:
```java
@JmsListener(destination = "queue.events", concurrency = "20")
public void processEvent(Event event) {
    eventRepository.save(event); // Immediate processing
}
```

**Throughput**: ❌ Lower (individual inserts)
**Latency**: ✅ P99 latency < 100ms

**Hybrid Approach**:
```java
@JmsListener(destination = "queue.events")
public void processEvent(Event event) {
    if (event.isPriority()) {
        // Fast path
        eventRepository.save(event);
    } else {
        // Batch path
        batchBuffer.add(event);
    }
}
```

### 6.5 Back-Pressure Handling

**Problem**: Producer faster than consumer → message backlog → memory exhaustion → broker crash

**Detection**:
```java
@Scheduled(fixedDelay = 10000)
public void monitorQueueDepth() {
    long depth = jmxClient.getQueueDepth("queue.orders");
    
    if (depth > 10_000) {
        log.warn("Queue depth high: {}", depth);
        alertService.alert("JMS back-pressure detected");
    }
    
    if (depth > 100_000) {
        log.error("Queue depth critical: {}", depth);
        // Throttle producers
        circuitBreaker.open();
    }
}
```

**Solution 1: Producer Throttling**
```java
@Service
public class ThrottledProducer {
    
    private final RateLimiter rateLimiter = 
        RateLimiter.create(1000.0); // 1000 msg/sec
    
    public void sendOrder(Order order) {
        rateLimiter.acquire(); // Blocks if rate exceeded
        jmsTemplate.convertAndSend("queue.orders", order);
    }
}
```

**Solution 2: Flow Control (Producer-Broker)**
```xml
<destinationPolicy>
    <policyEntry queue="queue.orders" producerFlowControl="true">
        <systemUsage>
            <memoryUsage>
                <memoryUsage limit="100mb"/>
            </memoryUsage>
        </systemUsage>
    </policyEntry>
</destinationPolicy>
```

When memory limit reached, broker **blocks** producers.

**Solution 3: Consumer Scale-Out**
```java
@Bean
public DefaultMessageListenerContainer container(ConnectionFactory cf) {
    DefaultMessageListenerContainer container = new DefaultMessageListenerContainer();
    container.setConcurrentConsumers(10);
    container.setMaxConcurrentConsumers(50); // Auto-scale up
    return container;
}
```

**Solution 4: Message Expiration**
```java
jmsTemplate.convertAndSend("queue.orders", order, msg -> {
    msg.setJMSExpiration(System.currentTimeMillis() + 60_000); // 1 min TTL
    return msg;
});
```

Old messages expire → free up memory.

### 6.6 Monitoring & Metrics

**Key Metrics to Track**:

1. **Queue Depth**
```java
@ManagedResource
public class JmsMetrics {
    
    @ManagedMetric
    public long getQueueDepth() {
        return jmxClient.getAttribute("queue.orders", "QueueSize");
    }
}
```

2. **Message Rate**
```java
@Component
public class MessageRateTracker {
    
    private final MeterRegistry registry;
    
    @JmsListener(destination = "queue.orders")
    public void track(Order order) {
        registry.counter("jms.messages.received", 
            "destination", "queue.orders").increment();
        
        orderService.process(order);
        
        registry.counter("jms.messages.processed",
            "destination", "queue.orders").increment();
    }
}
```

3. **Processing Time**
```java
@Around("@annotation(org.springframework.jms.annotation.JmsListener)")
public Object measureProcessingTime(ProceedingJoinPoint pjp) throws Throwable {
    Timer.Sample sample = Timer.start(registry);
    try {
        Object result = pjp.proceed();
        sample.stop(Timer.builder("jms.processing.time")
            .tag("destination", extractDestination(pjp))
            .tag("status", "success")
            .register(registry));
        return result;
    } catch (Exception e) {
        sample.stop(Timer.builder("jms.processing.time")
            .tag("destination", extractDestination(pjp))
            .tag("status", "failure")
            .register(registry));
        throw e;
    }
}
```

4. **Consumer Lag**
```
Lag = Enqueue Rate - Dequeue Rate

If Lag > 0: Consumers can't keep up
If Lag < 0: Consumers are idle
```

**Dashboard Layout**:
```
┌─────────────────────────────────────────────┐
│ Queue Depth (last 1h)                       │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│           ╱╲                                │
│         ╱    ╲        Current: 1,234        │
│       ╱        ╲                            │
│     ╱            ╲                          │
│   ╱                ╲                        │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│ Message Throughput                          │
│ Enqueue: 1,500 msg/sec                      │
│ Dequeue: 1,450 msg/sec                      │
│ Lag: +50 msg/sec ⚠️                         │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│ Processing Time Percentiles                 │
│ P50: 25ms                                   │
│ P95: 120ms                                  │
│ P99: 350ms ⚠️                               │
└─────────────────────────────────────────────┘
```

---

## 7. Enterprise & System Design Perspective

### 7.1 JMS vs Kafka vs RabbitMQ

| Feature | JMS (ActiveMQ) | Kafka | RabbitMQ |
|---------|---------------|-------|----------|
| **Paradigm** | Queue + Topic | Log-based stream | Queue + Exchange |
| **Message Retention** | Until consumed | Configurable (days/GB) | Until consumed |
| **Ordering** | Per queue | Per partition | Per queue |
| **Throughput** | 10K-50K msg/sec | 100K-1M msg/sec | 20K-100K msg/sec |
| **Latency** | 5-50ms | 5-10ms | 1-5ms |
| **Replay** | No | Yes | No |
| **Consumer Groups** | No (queue = group) | Yes | Yes (via exchanges) |
| **Protocol** | JMS API (Java) | TCP binary | AMQP |
| **Maturity** | 20+ years | 10+ years | 15+ years |

**When to Use JMS**:
- ✅ Java-only ecosystem
- ✅ Strong transactional guarantees needed (XA)
- ✅ Legacy integration (IBM MQ, WebSphere)
- ✅ Moderate throughput (<50K msg/sec)
- ✅ Point-to-point messaging

**When to Use Kafka**:
- ✅ Event sourcing / Event-driven architecture
- ✅ High throughput (>100K msg/sec)
- ✅ Message replay required
- ✅ Stream processing (Kafka Streams, ksqlDB)
- ✅ Multi-consumer groups (fan-out)
- ❌ Not great for: Low-latency (<5ms), Request-reply patterns

**When to Use RabbitMQ**:
- ✅ Complex routing (topic, headers, fanout exchanges)
- ✅ Low latency requirements
- ✅ Priority queues
- ✅ Multi-protocol support (AMQP, MQTT, STOMP)
- ❌ Not great for: Very high throughput, Long message retention

### 7.2 Event-Driven vs Message-Driven

**Message-Driven** (Command):
```java
// Command: "Do this"
public class ProcessOrderCommand {
    private String orderId;
    private String action; // "process", "cancel", "refund"
}

@JmsListener(destination = "queue.order-commands")
public void handleCommand(ProcessOrderCommand cmd) {
    switch (cmd.getAction()) {
        case "process":
            orderService.process(cmd.getOrderId());
            break;
        case "cancel":
            orderService.cancel(cmd.getOrderId());
            break;
    }
}
```

**Characteristics**:
- Single consumer (queue)
- Imperative: "Do X"
- Consumer owns the logic
- Tightly coupled

**Event-Driven** (Event):
```java
// Event: "This happened"
public class OrderPlacedEvent {
    private String orderId;
    private Instant timestamp;
    private Customer customer;
    // Immutable, past-tense
}

@JmsListener(destination = "topic.order-events")
public void onOrderPlaced(OrderPlacedEvent event) {
    // Inventory service reacts
    inventoryService.reserve(event.getOrderId());
}

@JmsListener(destination = "topic.order-events")
public void onOrderPlaced(OrderPlacedEvent event) {
    // Email service reacts
    emailService.sendConfirmation(event.getCustomer());
}
```

**Characteristics**:
- Multiple consumers (topic)
- Declarative: "X happened"
- Consumers decide how to react
- Loosely coupled

**Hybrid Example**:
```java
// Event (broadcast)
@JmsListener(destination = "topic.order-placed")
public void onOrderPlaced(OrderPlacedEvent event) {
    // Each service reacts independently
}

// Command (direct)
@JmsListener(destination = "queue.process-payment")
public void processPayment(ProcessPaymentCommand cmd) {
    // Single payment service executes
}
```

### 7.3 Anti-Patterns

#### Anti-Pattern 1: Using JMS as a Database
```java
// ❌ BAD: Storing state in messages
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    // Process
    orderService.process(order);
    
    // Send entire order history back to queue
    Order updatedOrder = orderService.get(order.getId());
    jmsTemplate.convertAndSend("queue.order-history", updatedOrder);
}
```

**Why Bad**:
- Messages should be **events**, not **state**
- Bloats queue with redundant data
- Hard to query historical data

**Fix**: Store in database, send event
```java
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    orderService.process(order); // Saves to DB
    
    // Send lightweight event
    OrderProcessedEvent event = new OrderProcessedEvent(order.getId());
    jmsTemplate.convertAndSend("topic.order-processed", event);
}
```

#### Anti-Pattern 2: Synchronous Request-Reply
```java
// ❌ BAD: Blocking for reply
public OrderStatus getOrderStatus(String orderId) {
    jmsTemplate.convertAndSend("queue.status-request", orderId);
    
    // Block waiting for reply (defeats async nature)
    Message reply = jmsTemplate.receive("queue.status-reply");
    return (OrderStatus) converter.fromMessage(reply);
}
```

**Why Bad**:
- Wastes thread (blocking)
- Adds latency (2x network round-trip)
- JMS is not designed for RPC

**Fix**: Use HTTP for request-reply
```java
// ✅ GOOD: HTTP for synchronous calls
@GetMapping("/orders/{id}/status")
public OrderStatus getOrderStatus(@PathVariable String id) {
    return orderService.getStatus(id);
}
```

#### Anti-Pattern 3: Fat Messages
```java
// ❌ BAD: Sending entire object graph
public class OrderCreatedEvent {
    private Order order; // Contains 50 fields
    private Customer customer; // Contains 30 fields
    private List<Product> products; // Contains 100+ fields each
    private List<HistoricalOrder> history; // Last 5 years of orders
}
```

**Why Bad**:
- Large message size → slow serialization
- Consumer may not need all data
- Schema evolution nightmare

**Fix**: Send minimal event, let consumers fetch details
```java
// ✅ GOOD: Thin event with reference
public class OrderCreatedEvent {
    private String orderId;
    private String customerId;
    private Instant timestamp;
}

@JmsListener(destination = "topic.order-created")
public void onOrderCreated(OrderCreatedEvent event) {
    // Fetch full details only if needed
    if (needsFullDetails()) {
        Order order = orderService.getById(event.getOrderId());
    }
}
```

#### Anti-Pattern 4: No Error Handling
```java
// ❌ BAD: Swallowing exceptions
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    try {
        orderService.process(order);
    } catch (Exception e) {
        log.error("Failed to process order", e);
        // Message is ACKed, lost forever
    }
}
```

**Why Bad**:
- Silent data loss
- No alerting
- Hard to debug

**Fix**: Explicit error handling
```java
@JmsListener(destination = "queue.orders")
public void processOrder(Order order) {
    try {
        orderService.process(order);
    } catch (RetryableException e) {
        log.warn("Transient failure, will retry", e);
        throw e; // Rollback, message redelivered
    } catch (PermanentException e) {
        log.error("Permanent failure, sending to DLQ", e);
        dlqService.send(order, e);
        // Don't throw, ACK the message
    }
}
```

### 7.4 Schema Evolution

**Problem**: Consumer deployed before producer updates schema.

**Scenario**:
```java
// v1 (deployed)
public class Order {
    private String id;
    private BigDecimal amount;
}

// v2 (new deployment)
public class Order {
    private String id;
    private BigDecimal amount;
    private String currency; // NEW FIELD
}
```

**What Happens**:
- Old consumer receives v2 message → Jackson ignores `currency` → ✅ Works
- New consumer receives v1 message → `currency` is `null` → ⚠️ May fail

**Strategies**:

#### Strategy 1: Backward Compatibility (Default)
```java
public class Order {
    private String id;
    private BigDecimal amount;
    
    @JsonProperty(defaultValue = "USD")
    private String currency = "USD"; // Provide default
}
```

#### Strategy 2: Versioned Messages
```java
@JmsListener(destination = "queue.orders")
public void handleOrder(Message message, @Payload String payload) {
    int version = message.getIntProperty("schema_version");
    
    switch (version) {
        case 1:
            OrderV1 orderV1 = objectMapper.readValue(payload, OrderV1.class);
            process(orderV1);
            break;
        case 2:
            OrderV2 orderV2 = objectMapper.readValue(payload, OrderV2.class);
            process(orderV2);
            break;
    }
}
```

#### Strategy 3: Schema Registry (Best Practice)
```java
// Producer
public void sendOrder(Order order) {
    String schemaId = schemaRegistry.register(Order.class);
    
    jmsTemplate.convertAndSend("queue.orders", order, msg -> {
        msg.setStringProperty("schema_id", schemaId);
        return msg;
    });
}

// Consumer
@JmsListener(destination = "queue.orders")
public void handleOrder(@Header("schema_id") String schemaId, 
                        @Payload byte[] payload) {
    Class<?> clazz = schemaRegistry.getClass(schemaId);
    Object order = objectMapper.readValue(payload, clazz);
    // Process with correct schema
}
```

### 7.5 Migration Strategies

**Scenario**: Migrating from ActiveMQ to Kafka (or vice versa).

#### Phase 1: Dual Write
```java
@Service
public class DualWriteProducer {
    
    @Autowired private JmsTemplate jmsTemplate;
    @Autowired private KafkaTemplate<String, Order> kafkaTemplate;
    
    public void sendOrder(Order order) {
        // Write to both
        jmsTemplate.convertAndSend("queue.orders", order);
        kafkaTemplate.send("orders", order.getId(), order);
    }
}
```

#### Phase 2: Dual Read
```java
// Old consumer (ActiveMQ)
@JmsListener(destination = "queue.orders")
public void handleOrderJms(Order order) {
    orderService.process(order);
}

// New consumer (Kafka)
@KafkaListener(topics = "orders")
public void handleOrderKafka(Order order) {
    orderService.process(order); // Same logic
}
```

**Idempotency Ensures No Duplicates**:
```java
@Transactional
public void process(Order order) {
    if (alreadyProcessed(order.getId())) {
        return;
    }
    // Process
}
```

#### Phase 3: Switch Producers
```java
@Service
public class Producer {
    
    @Value("${messaging.mode}") // "jms" or "kafka"
    private String mode;
    
    public void sendOrder(Order order) {
        if ("kafka".equals(mode)) {
            kafkaTemplate.send("orders", order.getId(), order);
        } else {
            jmsTemplate.convertAndSend("queue.orders", order);
        }
    }
}
```

#### Phase 4: Decommission Old System
```java
// Remove JMS consumer after verifying Kafka consumer works
// @JmsListener(destination = "queue.orders") // DELETED
```

**Timeline**: 3-6 months for large systems, with extensive monitoring.

---

## 8. Testing & Maintainability

### 8.1 Unit Testing

**Testing JMS Producer**:
```java
@SpringBootTest
public class OrderProducerTest {
    
    @Autowired
    private JmsTemplate jmsTemplate;
    
    @MockBean
    private ConnectionFactory connectionFactory;
    
    @Test
    public void shouldSendOrder() throws JMSException {
        // Arrange
        Connection mockConn = mock(Connection.class);
        Session mockSession = mock(Session.class);
        MessageProducer mockProducer = mock(MessageProducer.class);
        
        when(connectionFactory.createConnection()).thenReturn(mockConn);
        when(mockConn.createSession(anyBoolean(), anyInt())).thenReturn(mockSession);
        when(mockSession.createProducer(any())).thenReturn(mockProducer);
        
        Order order = new Order("123", BigDecimal.valueOf(100));
        
        // Act
        jmsTemplate.convertAndSend("queue.orders", order);
        
        // Assert
        verify(mockProducer).send(any(Message.class));
    }
}
```

**Better: Use Test Doubles**:
```java
@SpringBootTest
@DirtiesContext
public class OrderProducerTest {
    
    @Autowired
    private JmsTemplate jmsTemplate;
    
    @TestConfiguration
    static class TestConfig {
        @Bean
        public ConnectionFactory connectionFactory() {
            // In-memory broker for testing
            return new ActiveMQConnectionFactory("vm://localhost?broker.persistent=false");
        }
    }
    
    @Test
    public void shouldSendOrder() throws JMSException {
        Order order = new Order("123", BigDecimal.valueOf(100));
        
        jmsTemplate.convertAndSend("queue.orders", order);
        
        Message msg = jmsTemplate.receive("queue.orders");
        assertNotNull(msg);
    }
}
```

**Testing JMS Consumer**:
```java
@SpringBootTest
public class OrderConsumerTest {
    
    @Autowired
    private JmsTemplate jmsTemplate;
    
    @Autowired
    private OrderService orderService; // Real or mock
    
    @Test
    public void shouldProcessOrder() throws Exception {
        // Arrange
        Order order = new Order("123", BigDecimal.valueOf(100));
        
        // Act
        jmsTemplate.convertAndSend("queue.orders", order);
        
        // Wait for async processing
        await().atMost(5, SECONDS).until(() -> 
            orderService.exists("123")
        );
        
        // Assert
        Order saved = orderService.getById("123");
        assertEquals(BigDecimal.valueOf(100), saved.getAmount());
    }
}
```

### 8.2 Integration Testing

**Embedded ActiveMQ**:
```java
@SpringBootTest
@TestPropertySource(properties = {
    "spring.artemis.mode=embedded",
    "spring.artemis.embedded.enabled=true"
})
public class JmsIntegrationTest {
    
    @Autowired
    private JmsTemplate jmsTemplate;
    
    @Test
    public void endToEndTest() {
        // Full integration test with embedded broker
    }
}
```

**Testcontainers (Production-like)**:
```java
@SpringBootTest
@Testcontainers
public class JmsIntegrationTest {
    
    @Container
    static GenericContainer<?> activemq = new GenericContainer<>("rmohr/activemq:latest")
        .withExposedPorts(61616);
    
    @DynamicPropertySource
    static void configureActiveMQ(DynamicPropertyRegistry registry) {
        registry.add("spring.activemq.broker-url", () -> 
            "tcp://localhost:" + activemq.getMappedPort(61616)
        );
    }
    
    @Test
    public void shouldWorkWithRealBroker() {
        // Test against actual ActiveMQ instance
    }
}
```

### 8.3 Contract Testing

**Consumer Contract**:
```java
@SpringBootTest
public class OrderConsumerContractTest {
    
    @Test
    public void shouldHandleOrderV1Format() {
        String json = """
            {
                "id": "123",
                "amount": 100.00
            }
        """;
        
        Order order = objectMapper.readValue(json, Order.class);
        orderConsumer.handle(order); // Should not throw
    }
    
    @Test
    public void shouldHandleOrderV2Format() {
        String json = """
            {
                "id": "123",
                "amount": 100.00,
                "currency": "USD"
            }
        """;
        
        Order order = objectMapper.readValue(json, Order.class);
        orderConsumer.handle(order); // Should not throw
    }
}
```

**Producer Contract**:
```java
@Test
public void shouldProduceValidOrderFormat() {
    Order order = new Order("123", BigDecimal.valueOf(100));
    
    String json = objectMapper.writeValueAsString(order);
    
    // Validate against JSON schema
    JsonSchema schema = JsonSchemaFactory.getInstance().getSchema(
        getClass().getResourceAsStream("/schemas/order-v2.json")
    );
    
    Set<ValidationMessage> errors = schema.validate(objectMapper.readTree(json));
    assertTrue(errors.isEmpty(), "Produced message violates schema");
}
```

### 8.4 Observability Best Practices

**Structured Logging**:
```java
@Component
public class ObservableJmsListener {
    
    @JmsListener(destination = "queue.orders")
    public void handleOrder(@Payload Order order,
                           @Header("JMSMessageID") String msgId,
                           @Header("JMSTimestamp") long timestamp) {
        MDC.put("messageId", msgId);
        MDC.put("orderId", order.getId());
        MDC.put("destination", "queue.orders");
        
        long latency = System.currentTimeMillis() - timestamp;
        
        try {
            log.info("Processing order", kv("latency_ms", latency));
            
            orderService.process(order);
            
            log.info("Order processed successfully");
            
        } catch (Exception e) {
            log.error("Order processing failed", e);
            throw e;
        } finally {
            MDC.clear();
        }
    }
}
```

**Distributed Tracing**:
```java
@Component
public class TracingJmsListener {
    
    private final Tracer tracer;
    
    @JmsListener(destination = "queue.orders")
    public void handleOrder(Order order, Message message) throws JMSException {
        // Extract trace context from message headers
        SpanContext parentContext = tracer.extract(
            Format.Builtin.TEXT_MAP,
            new JmsHeadersExtractor(message)
        );
        
        Span span = tracer.buildSpan("process-order")
            .asChildOf(parentContext)
            .withTag("order.id", order.getId())
            .withTag("messaging.destination", "queue.orders")
            .start();
        
        try (Scope scope = tracer.activateSpan(span)) {
            orderService.process(order);
        } catch (Exception e) {
            span.setTag("error", true);
            span.log(ImmutableMap.of("event", "error", "message", e.getMessage()));
            throw e;
        } finally {
            span.finish();
        }
    }
}

class JmsHeadersExtractor implements TextMap {
    private final Message message;
    
    @Override
    public Iterator<Map.Entry<String, String>> iterator() {
        // Extract headers from JMS message
    }
}
```

**Health Checks**:
```java
@Component
public class JmsHealthIndicator implements HealthIndicator {
    
    private final ConnectionFactory connectionFactory;
    
    @Override
    public Health health() {
        try {
            Connection conn = connectionFactory.createConnection();
            conn.start();
            conn.close();
            
            return Health.up()
                .withDetail("broker", "connected")
                .build();
        } catch (Exception e) {
            return Health.down()
                .withDetail("broker", "disconnected")
                .withException(e)
                .build();
        }
    }
}
```

---

## Conclusion: The Staff Engineer's Perspective

Mastering Spring JMS isn't about memorizing APIs—it's about understanding:

1. **Failure Modes**: Every abstraction has failure modes. Know yours.
2. **Trade-offs**: There are no perfect solutions, only trade-offs.
3. **Production Reality**: What works in dev may fail at scale.
4. **System Thinking**: JMS is one component in a distributed system. Understand the whole.

**Key Principles**:
- ✅ **Idempotency**: Assume every message will be delivered at least once
- ✅ **Observability**: If you can't measure it, you can't fix it
- ✅ **Simplicity**: Complex systems fail in complex ways
- ✅ **Graceful Degradation**: Fail in a way that minimizes impact

**Final Advice**: 
Run a production JMS system for 6 months. Experience:
- A broker crash
- A network partition
- A poison message
- A memory leak
- A redelivery storm

These scars will teach you more than any guide.

---

*"In theory, theory and practice are the same. In practice, they are not."* — Yogi Berra

---

## Further Reading

- [JMS 2.0 Specification](https://jcp.org/en/jsr/detail?id=343)
- [Spring Framework Reference - JMS](https://docs.spring.io/spring-framework/docs/current/reference/html/integration.html#jms)
- [Designing Data-Intensive Applications](https://dataintensive.net/) - Martin Kleppmann
- [Release It!](https://pragprog.com/titles/mnee2/release-it-second-edition/) - Michael Nygard
- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/) - Gregor Hohpe

---

**Document Version**: 1.0  
**Last Updated**: January 28, 2026  
**Author**: Spring Framework Internals Team
