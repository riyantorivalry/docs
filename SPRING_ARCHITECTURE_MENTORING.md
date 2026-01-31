# Spring Framework Architecture - Mentoring Guide

**Welcome, Future Architect!** 

This document will guide you through the internal architecture of the Spring Framework, one of the most influential Java frameworks ever created. We'll explore the design patterns, architectural principles, and implementation details that make Spring both powerful and elegant.

---

## Table of Contents

1. [Overview - What Makes Spring Special](#1-overview---what-makes-spring-special)
2. [Core Architecture - The Foundation](#2-core-architecture---the-foundation)
3. [The IoC Container - Heart of Spring](#3-the-ioc-container---heart-of-spring)
4. [Bean Lifecycle & Extension Points](#4-bean-lifecycle--extension-points)
5. [Aspect-Oriented Programming (AOP)](#5-aspect-oriented-programming-aop)
6. [Design Patterns in Spring](#6-design-patterns-in-spring)
7. [Advanced Architectural Concepts](#7-advanced-architectural-concepts)
8. [Best Practices & Lessons Learned](#8-best-practices--lessons-learned)

---

## 1. Overview - What Makes Spring Special

### The Big Picture

Spring Framework is fundamentally about **Inversion of Control (IoC)** and **Dependency Injection (DI)**. Instead of your objects controlling their dependencies, Spring manages the lifecycle and dependencies of your objects. This is a profound shift in how we design applications.

```
Traditional Approach:          Spring Approach:
┌──────────────┐              ┌──────────────┐
│ Your Object  │              │   Spring     │
│   creates    │              │  Container   │
│ dependencies │              │   creates    │
│   itself     │              │ dependencies │
└──────────────┘              └──────┬───────┘
                                     │
                              ┌──────▼───────┐
                              │ Your Object  │
                              │  (receives)  │
                              └──────────────┘
```

### Key Architectural Principles

1. **Open/Closed Principle**: Spring is open for extension, closed for modification
2. **Interface-Based Design**: Program to interfaces, not implementations
3. **Layered Architecture**: Clean separation between modules
4. **Non-Invasive**: Your code doesn't need to extend Spring classes

---

## 2. Core Architecture - The Foundation

### Module Structure

Spring is organized into distinct modules, each with a specific purpose:

```
┌─────────────────────────────────────────────────────┐
│                  Application Layer                   │
├─────────────────────────────────────────────────────┤
│  spring-web  │  spring-webmvc  │  spring-webflux   │
├──────────────┼──────────────────┼───────────────────┤
│    spring-context    │    spring-context-support    │
├──────────────────────┼──────────────────────────────┤
│    spring-aop        │    spring-aspects            │
├──────────────────────┴──────────────────────────────┤
│              spring-beans (Bean Factory)             │
├──────────────────────────────────────────────────────┤
│              spring-core (Utilities, I/O)            │
└──────────────────────────────────────────────────────┘
```

### The Dependency Flow

- **spring-core**: Foundation utilities, resource loading, type conversion
- **spring-beans**: Bean factory, dependency injection mechanisms
- **spring-context**: ApplicationContext (enterprise features)
- **spring-aop**: Aspect-oriented programming support
- **spring-web/webmvc/webflux**: Web application support

---

## 3. The IoC Container - Heart of Spring

### The Container Hierarchy

Spring has two main container types:

```java
/**
 * BeanFactory - The root interface for accessing a Spring bean container
 * 
 * This is the BASIC client view of a container. It provides:
 * - Bean instantiation and wiring
 * - Singleton management
 * - Prototype creation
 * - Bean lifecycle callbacks
 */
public interface BeanFactory {
    Object getBean(String name) throws BeansException;
    <T> T getBean(String name, Class<T> requiredType) throws BeansException;
    <T> T getBean(Class<T> requiredType) throws BeansException;
    // ... more getBean variants
}
```

```java
/**
 * ApplicationContext - Central interface providing configuration
 * 
 * This extends BeanFactory with ENTERPRISE features:
 * - Message resource handling (i18n)
 * - Event publication
 * - Resource loading
 * - Application-layer specific contexts
 */
public interface ApplicationContext extends 
    EnvironmentCapable,        // Environment abstraction
    ListableBeanFactory,        // List all beans
    HierarchicalBeanFactory,    // Parent-child hierarchy
    MessageSource,              // i18n support
    ApplicationEventPublisher,  // Event publishing
    ResourcePatternResolver {   // Resource loading
    
    String getId();
    String getApplicationName();
    ApplicationContext getParent();
    // ... enterprise features
}
```

### Why Two Levels?

**BeanFactory** is the low-level container:
- Minimal overhead
- Suitable for resource-constrained environments
- Used internally by ApplicationContext

**ApplicationContext** is the high-level container:
- Built on top of BeanFactory
- Adds enterprise features
- Automatically detects and registers special beans
- **This is what you should use in applications**

### Key Implementation: GenericApplicationContext

```java
public class GenericApplicationContext extends AbstractApplicationContext 
        implements BeanDefinitionRegistry {
    
    // Composition over Inheritance!
    private final DefaultListableBeanFactory beanFactory;
    
    public GenericApplicationContext() {
        this.beanFactory = new DefaultListableBeanFactory();
    }
    
    @Override
    public final ConfigurableListableBeanFactory getBeanFactory() {
        return this.beanFactory;
    }
}
```

**Architectural Lesson**: GenericApplicationContext uses **composition** to wrap a BeanFactory rather than extending it directly. This is a key design pattern in Spring.

---

## 4. Bean Lifecycle & Extension Points

### The Complete Bean Lifecycle

Understanding the bean lifecycle is crucial for Spring mastery:

```
┌─────────────────────────────────────────────────────────────┐
│ 1. Bean Definition Loaded                                    │
│    (from XML, annotations, Java config, etc.)                │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│ 2. BeanFactoryPostProcessor Invoked                          │
│    - Modify bean definitions BEFORE beans are created        │
│    - Example: PropertyPlaceholderConfigurer                  │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│ 3. Bean Instantiation                                        │
│    - Constructor called                                      │
│    - Object created in memory                                │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│ 4. Dependency Injection                                      │
│    - Properties set                                          │
│    - Dependencies injected                                   │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│ 5. Aware Interfaces Called (in order)                       │
│    - BeanNameAware.setBeanName()                            │
│    - BeanFactoryAware.setBeanFactory()                      │
│    - ApplicationContextAware.setApplicationContext()        │
│    - ResourceLoaderAware, MessageSourceAware, etc.          │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│ 6. BeanPostProcessor.postProcessBeforeInitialization()      │
│    - Pre-initialization callbacks                           │
│    - Example: @PostConstruct processing                     │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│ 7. InitializingBean.afterPropertiesSet()                    │
│    - Bean initialization callback                           │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│ 8. Custom init-method                                        │
│    - @Bean(initMethod="init")                               │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│ 9. BeanPostProcessor.postProcessAfterInitialization()       │
│    - Post-initialization callbacks                          │
│    - AOP proxies are created HERE!                          │
└────────────────────────┬────────────────────────────────────┘
                         │
                    ┌────▼────┐
                    │  READY  │ ← Bean is now fully initialized
                    └────┬────┘
                         │
                         │ (Application runs...)
                         │
┌────────────────────────▼────────────────────────────────────┐
│ 10. Container Shutdown                                       │
│     - @PreDestroy                                            │
│     - DisposableBean.destroy()                              │
│     - Custom destroy-method                                  │
└─────────────────────────────────────────────────────────────┘
```

### Extension Points Deep Dive

#### 1. BeanFactoryPostProcessor

**Purpose**: Modify bean **definitions** before any beans are created.

```java
@FunctionalInterface
public interface BeanFactoryPostProcessor {
    /**
     * Modify the application context's internal bean factory after its
     * standard initialization. All bean definitions will have been loaded,
     * but no beans will have been instantiated yet.
     */
    void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) 
            throws BeansException;
}
```

**Use Cases**:
- Replace property placeholders (`${property}`)
- Modify bean scopes
- Add new bean definitions programmatically

**Example**:
```java
@Component
public class CustomBeanFactoryPostProcessor implements BeanFactoryPostProcessor {
    
    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) {
        // Modify bean definition before instantiation
        BeanDefinition bd = beanFactory.getBeanDefinition("myBean");
        bd.setScope(BeanDefinition.SCOPE_PROTOTYPE);
    }
}
```

#### 2. BeanPostProcessor

**Purpose**: Intercept and modify bean **instances** after creation.

```java
public interface BeanPostProcessor {
    
    /**
     * Called BEFORE initialization callbacks
     * (before InitializingBean.afterPropertiesSet or custom init-method)
     */
    default Object postProcessBeforeInitialization(Object bean, String beanName) 
            throws BeansException {
        return bean;
    }
    
    /**
     * Called AFTER initialization callbacks
     * This is where AOP proxies are created!
     */
    default Object postProcessAfterInitialization(Object bean, String beanName) 
            throws BeansException {
        return bean;
    }
}
```

**Use Cases**:
- Create AOP proxies
- Process annotations (@Autowired, @Value, @PostConstruct)
- Wrap beans with decorators

**Example - This is how Spring creates proxies**:
```java
public class AutoProxyCreator implements BeanPostProcessor {
    
    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        // Check if bean needs to be proxied
        if (shouldProxy(bean)) {
            return createProxy(bean);
        }
        return bean;
    }
}
```

### Architectural Insight: Template Method Pattern

The bean lifecycle follows the **Template Method Pattern**:

```java
public abstract class AbstractAutowireCapableBeanFactory {
    
    // Template method - defines the algorithm
    protected Object doCreateBean(String beanName, RootBeanDefinition mbd) {
        // 1. Instantiate
        Object bean = createBeanInstance(beanName, mbd);
        
        // 2. Populate properties
        populateBean(beanName, mbd, bean);
        
        // 3. Initialize - THIS IS THE TEMPLATE METHOD
        bean = initializeBean(beanName, bean, mbd);
        
        return bean;
    }
    
    protected Object initializeBean(String beanName, Object bean, RootBeanDefinition mbd) {
        // Step 1: Invoke Aware interfaces
        invokeAwareMethods(beanName, bean);
        
        // Step 2: BeanPostProcessor BEFORE
        Object wrappedBean = applyBeanPostProcessorsBeforeInitialization(bean, beanName);
        
        // Step 3: InitializingBean callback
        invokeInitMethods(beanName, wrappedBean, mbd);
        
        // Step 4: BeanPostProcessor AFTER (creates proxies!)
        wrappedBean = applyBeanPostProcessorsAfterInitialization(wrappedBean, beanName);
        
        return wrappedBean;
    }
}
```

---

## 5. Aspect-Oriented Programming (AOP)

### What is AOP?

AOP allows you to modularize **cross-cutting concerns** - functionality that spans multiple parts of your application:

```
Without AOP:                    With AOP:
┌──────────────┐               ┌──────────────┐
│  Business    │               │  Business    │
│  Logic       │               │  Logic       │
│  + Logging   │               │  (pure)      │
│  + Security  │               └──────────────┘
│  + TX mgmt   │                      ↑
└──────────────┘                      │
                                ┌─────┴──────┐
                                │   Aspects   │
                                │  - Logging  │
                                │  - Security │
                                │  - TX mgmt  │
                                └────────────┘
```

### Key AOP Concepts

1. **Aspect**: A modularization of a cross-cutting concern
2. **Join Point**: A point during program execution (method call, exception thrown)
3. **Advice**: Action taken at a join point (before, after, around)
4. **Pointcut**: Expression that matches join points
5. **Weaving**: Process of applying aspects to target objects

### Spring AOP Architecture

Spring uses **dynamic proxies** to implement AOP:

```
┌───────────────────────────────────────────────────┐
│              Spring AOP Proxy                      │
│  ┌────────────────────────────────────────────┐  │
│  │  Proxy (generated at runtime)              │  │
│  │  - Intercepts method calls                 │  │
│  │  - Applies advice                          │  │
│  │  - Delegates to target                     │  │
│  └─────────────────┬──────────────────────────┘  │
│                    │                              │
│         ┌──────────▼──────────┐                  │
│         │   Advice Chain      │                  │
│         │  1. Before Advice   │                  │
│         │  2. Around Advice   │                  │
│         │  3. After Advice    │                  │
│         └──────────┬──────────┘                  │
│                    │                              │
│         ┌──────────▼──────────┐                  │
│         │   Target Object     │                  │
│         │  (your actual bean) │                  │
│         └─────────────────────┘                  │
└───────────────────────────────────────────────────┘
```

### Proxy Types: JDK vs CGLIB

Spring can create proxies in two ways:

#### 1. JDK Dynamic Proxy (Interface-based)

```java
/**
 * JDK dynamic proxies require an interface
 * They use java.lang.reflect.Proxy
 */
public class JdkDynamicAopProxy implements AopProxy, InvocationHandler {
    
    private final AdvisedSupport advised;
    
    @Override
    public Object getProxy() {
        // Create proxy using JDK mechanism
        return Proxy.newProxyInstance(
            classLoader,
            proxiedInterfaces,  // Must implement interfaces
            this                // InvocationHandler
        );
    }
    
    @Override
    public Object invoke(Object proxy, Method method, Object[] args) {
        // Get the advice chain for this method
        List<Object> chain = this.advised.getInterceptorsAndDynamicInterceptionAdvice(method);
        
        if (chain.isEmpty()) {
            // No advice, invoke target directly
            return method.invoke(target, args);
        } else {
            // Execute advice chain
            MethodInvocation invocation = new ReflectiveMethodInvocation(
                proxy, target, method, args, targetClass, chain);
            return invocation.proceed();
        }
    }
}
```

#### 2. CGLIB Proxy (Subclass-based)

```java
/**
 * CGLIB proxies create a subclass of the target
 * They can proxy classes without interfaces
 */
class CglibAopProxy implements AopProxy {
    
    @Override
    public Object getProxy() {
        // Create proxy using CGLIB
        Enhancer enhancer = new Enhancer();
        enhancer.setSuperclass(targetClass);  // Subclass the target!
        enhancer.setCallbacks(new Callback[] {
            new DynamicAdvisedInterceptor(this.advised)
        });
        return enhancer.create();
    }
    
    private static class DynamicAdvisedInterceptor implements MethodInterceptor {
        
        @Override
        public Object intercept(Object proxy, Method method, Object[] args, 
                               MethodProxy methodProxy) {
            // Get advice chain
            List<Object> chain = this.advised.getInterceptorsAndDynamicInterceptionAdvice(method);
            
            if (chain.isEmpty()) {
                // Invoke via CGLIB's fast method proxy
                return methodProxy.invoke(target, args);
            } else {
                // Execute advice chain
                return new CglibMethodInvocation(proxy, target, method, args, 
                    targetClass, chain, methodProxy).proceed();
            }
        }
    }
}
```

### Choosing Between JDK and CGLIB

```java
public class DefaultAopProxyFactory implements AopProxyFactory {
    
    @Override
    public AopProxy createAopProxy(AdvisedSupport config) {
        if (config.isProxyTargetClass()  // Force CGLIB
            || config.getProxiedInterfaces().length == 0  // No interfaces
            || hasOnlySpringInternalInterfaces(config)) {
            
            return new CglibAopProxy(config);  // Use CGLIB
        } else {
            return new JdkDynamicAopProxy(config);  // Use JDK proxy
        }
    }
}
```

**Decision Tree**:
- Has interfaces + not forced → JDK Dynamic Proxy ✓
- No interfaces OR forced → CGLIB Proxy ✓

### Advice Types

```java
// Before Advice - executes before method
@Before("execution(* com.example.service.*.*(..))")
public void logBefore(JoinPoint joinPoint) {
    System.out.println("Before: " + joinPoint.getSignature().getName());
}

// After Returning - executes after successful method return
@AfterReturning(pointcut = "execution(* com.example.service.*.*(..))", 
                returning = "result")
public void logAfterReturning(JoinPoint joinPoint, Object result) {
    System.out.println("After returning: " + result);
}

// After Throwing - executes if method throws exception
@AfterThrowing(pointcut = "execution(* com.example.service.*.*(..))", 
               throwing = "error")
public void logAfterThrowing(JoinPoint joinPoint, Throwable error) {
    System.out.println("Exception: " + error);
}

// After (Finally) - executes after method (success or failure)
@After("execution(* com.example.service.*.*(..))")
public void logAfter(JoinPoint joinPoint) {
    System.out.println("After: " + joinPoint.getSignature().getName());
}

// Around Advice - wraps method execution
@Around("execution(* com.example.service.*.*(..))")
public Object logAround(ProceedingJoinPoint joinPoint) throws Throwable {
    System.out.println("Around before: " + joinPoint.getSignature().getName());
    Object result = joinPoint.proceed();  // Invoke the method
    System.out.println("Around after: " + result);
    return result;
}
```

---

## 6. Design Patterns in Spring

Spring is a masterclass in design patterns. Let's explore the key ones:

### 6.1 Factory Pattern

**Used extensively for bean creation**

```java
// BeanFactory - Abstract Factory pattern
public interface BeanFactory {
    Object getBean(String name);
    <T> T getBean(Class<T> requiredType);
}

// FactoryBean - Factory Method pattern
public interface FactoryBean<T> {
    T getObject() throws Exception;
    Class<?> getObjectType();
    default boolean isSingleton() { return true; }
}
```

**Usage Example**:
```java
// Define a complex object that needs special creation logic
@Component
public class ConnectionFactoryBean implements FactoryBean<Connection> {
    
    @Override
    public Connection getObject() throws Exception {
        // Complex connection setup
        Connection conn = DriverManager.getConnection(url, username, password);
        // Configure connection...
        return conn;
    }
    
    @Override
    public Class<?> getObjectType() {
        return Connection.class;
    }
}

// Spring will automatically detect FactoryBean and call getObject()
@Autowired
private Connection connection;  // Gets the Connection, not the factory!
```

### 6.2 Singleton Pattern

**Spring manages singletons better than traditional Singleton pattern**

```java
// Traditional Singleton (BAD - hard to test, tight coupling)
public class LegacySingleton {
    private static LegacySingleton INSTANCE;
    
    private LegacySingleton() {}
    
    public static LegacySingleton getInstance() {
        if (INSTANCE == null) {
            INSTANCE = new LegacySingleton();
        }
        return INSTANCE;
    }
}

// Spring Singleton (GOOD - testable, loosely coupled)
@Component  // Default scope is singleton
public class SpringManagedBean {
    // No special singleton code needed!
    // Spring manages lifecycle
}
```

**Advantages of Spring Singleton**:
1. Easier to test (can be mocked)
2. Lazy vs Eager initialization controlled externally
3. Thread-safe by default
4. Lifecycle management (init/destroy)

### 6.3 Proxy Pattern

**Core to Spring AOP**

```java
// Static Proxy (manual)
public interface Service {
    void doSomething();
}

public class ServiceImpl implements Service {
    public void doSomething() {
        System.out.println("Doing something");
    }
}

public class ServiceProxy implements Service {
    private Service target;
    
    public void doSomething() {
        // Before
        System.out.println("Before");
        target.doSomething();
        // After
        System.out.println("After");
    }
}

// Dynamic Proxy (Spring AOP)
@Service
public class ServiceImpl implements Service {
    public void doSomething() {
        System.out.println("Doing something");
    }
}

@Aspect
@Component
public class LoggingAspect {
    @Around("execution(* com.example.Service.*(..))")
    public Object logAround(ProceedingJoinPoint pjp) throws Throwable {
        System.out.println("Before");
        Object result = pjp.proceed();  // Call actual method
        System.out.println("After");
        return result;
    }
}
// Spring creates proxy automatically!
```

### 6.4 Template Method Pattern

**Used throughout Spring**

```java
// Abstract class defines algorithm structure
public abstract class JdbcTemplate {
    
    // Template method - defines the algorithm
    public <T> T query(String sql, ResultSetExtractor<T> rse) {
        Connection con = null;
        Statement stmt = null;
        ResultSet rs = null;
        try {
            con = getConnection();      // Step 1
            stmt = con.createStatement();
            rs = stmt.executeQuery(sql); // Step 2
            return rse.extractData(rs);  // Step 3 - customization point!
        } catch (SQLException ex) {
            handleException(ex);         // Step 4
            throw translateException(ex);
        } finally {
            closeResources(rs, stmt, con); // Step 5
        }
    }
    
    // Hook methods - subclasses can override
    protected abstract Connection getConnection();
    protected abstract void handleException(SQLException ex);
    protected abstract RuntimeException translateException(SQLException ex);
}

// Usage
List<User> users = jdbcTemplate.query("SELECT * FROM users", 
    rs -> {
        List<User> result = new ArrayList<>();
        while (rs.next()) {
            result.add(new User(rs.getString("name")));
        }
        return result;
    }
);
```

### 6.5 Strategy Pattern

**Choosing behavior at runtime**

```java
// Strategy interface
public interface InstantiationStrategy {
    Object instantiate(RootBeanDefinition bd, String beanName, BeanFactory owner);
}

// Concrete strategies
public class SimpleInstantiationStrategy implements InstantiationStrategy {
    public Object instantiate(RootBeanDefinition bd, String beanName, BeanFactory owner) {
        // Simple constructor invocation
        Constructor<?> ctor = bd.getConstructor();
        return BeanUtils.instantiateClass(ctor);
    }
}

public class CglibSubclassingInstantiationStrategy implements InstantiationStrategy {
    public Object instantiate(RootBeanDefinition bd, String beanName, BeanFactory owner) {
        // CGLIB-based instantiation for method injection
        if (bd.hasMethodOverrides()) {
            return instantiateWithMethodInjection(bd, beanName, owner);
        }
        return super.instantiate(bd, beanName, owner);
    }
}

// Context uses strategy
public class BeanFactory {
    private InstantiationStrategy instantiationStrategy;
    
    public Object createBean(BeanDefinition bd) {
        return instantiationStrategy.instantiate(bd, name, this);
    }
}
```

### 6.6 Observer Pattern

**Event-driven architecture**

```java
// Event
public class UserRegisteredEvent extends ApplicationEvent {
    private final User user;
    
    public UserRegisteredEvent(Object source, User user) {
        super(source);
        this.user = user;
    }
}

// Publisher
@Service
public class UserService {
    
    @Autowired
    private ApplicationEventPublisher eventPublisher;
    
    public void registerUser(User user) {
        // Business logic
        saveUser(user);
        
        // Publish event
        eventPublisher.publishEvent(new UserRegisteredEvent(this, user));
    }
}

// Observers
@Component
public class EmailNotificationListener {
    
    @EventListener
    public void handleUserRegistered(UserRegisteredEvent event) {
        sendWelcomeEmail(event.getUser());
    }
}

@Component
public class AuditLogListener {
    
    @EventListener
    public void handleUserRegistered(UserRegisteredEvent event) {
        logUserRegistration(event.getUser());
    }
}
```

### 6.7 Adapter Pattern

**Making incompatible interfaces work together**

```java
// Target interface (what Spring expects)
public interface HandlerAdapter {
    boolean supports(Object handler);
    ModelAndView handle(HttpServletRequest request, 
                       HttpServletResponse response, 
                       Object handler);
}

// Adaptee (Controller methods)
@Controller
public class UserController {
    @RequestMapping("/users")
    public String listUsers(Model model) {
        // ...
    }
}

// Adapter (adapts controllers to HandlerAdapter interface)
public class RequestMappingHandlerAdapter implements HandlerAdapter {
    
    @Override
    public boolean supports(Object handler) {
        return handler instanceof HandlerMethod;
    }
    
    @Override
    public ModelAndView handle(HttpServletRequest request, 
                              HttpServletResponse response,
                              Object handler) {
        HandlerMethod handlerMethod = (HandlerMethod) handler;
        // Convert request → method arguments
        Object[] args = resolveArguments(request);
        // Invoke controller method
        Object returnValue = handlerMethod.invoke(args);
        // Convert return value → ModelAndView
        return convertToModelAndView(returnValue);
    }
}
```

### 6.8 Decorator Pattern

**Adding behavior without modifying code**

```java
// Component interface
public interface DataSource {
    Connection getConnection();
}

// Concrete component
public class BasicDataSource implements DataSource {
    public Connection getConnection() {
        return DriverManager.getConnection(url);
    }
}

// Decorator
public class TransactionAwareDataSourceProxy implements DataSource {
    private final DataSource targetDataSource;
    
    public Connection getConnection() {
        // Check if there's a transactional connection
        Connection con = TransactionSynchronizationManager.getResource(targetDataSource);
        if (con != null) {
            return con;  // Reuse transactional connection
        }
        // Get new connection
        return targetDataSource.getConnection();
    }
}
```

---

## 7. Advanced Architectural Concepts

### 7.1 Inversion of Control (IoC) Deep Dive

**Hollywood Principle: "Don't call us, we'll call you"**

```java
// Traditional Control Flow
public class TraditionalService {
    private Repository repository;
    
    public TraditionalService() {
        // YOU control object creation
        this.repository = new JdbcRepository();  // Hard-coded dependency!
    }
    
    public void doSomething() {
        repository.save(...);
    }
}

// Problems:
// 1. Tight coupling - can't change repository implementation
// 2. Hard to test - can't mock repository
// 3. Configuration scattered across codebase

// IoC/DI Approach
@Service
public class ModernService {
    private final Repository repository;
    
    // SPRING controls object creation and injection
    @Autowired
    public ModernService(Repository repository) {
        this.repository = repository;  // Injected by Spring!
    }
    
    public void doSomething() {
        repository.save(...);
    }
}

// Benefits:
// 1. Loose coupling - repository can be changed in configuration
// 2. Easy to test - repository can be mocked
// 3. Centralized configuration
```

### 7.2 Dependency Injection Types

#### Constructor Injection (Recommended)
```java
@Service
public class OrderService {
    private final PaymentService paymentService;
    private final InventoryService inventoryService;
    
    // All dependencies injected through constructor
    @Autowired
    public OrderService(PaymentService paymentService, 
                       InventoryService inventoryService) {
        this.paymentService = paymentService;
        this.inventoryService = inventoryService;
    }
}
```

**Advantages**:
- Immutability (final fields)
- All dependencies required
- Easy to test (no reflection needed)
- Prevents circular dependencies

#### Setter Injection
```java
@Service
public class OrderService {
    private PaymentService paymentService;
    
    @Autowired
    public void setPaymentService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

**Use When**:
- Optional dependencies
- Legacy code compatibility

#### Field Injection (Not Recommended)
```java
@Service
public class OrderService {
    @Autowired
    private PaymentService paymentService;  // Don't do this in new code!
}
```

**Why Avoid**:
- Can't make fields final
- Hard to test (requires reflection)
- Hides dependencies
- Can lead to circular dependencies

### 7.3 Bean Scopes

```java
// Singleton (default) - One instance per container
@Component
@Scope("singleton")
public class SingletonBean {
    // Shared state across all requests - be careful!
}

// Prototype - New instance every time
@Component
@Scope("prototype")
public class PrototypeBean {
    // Separate instance for each injection
}

// Request - One instance per HTTP request (web apps)
@Component
@Scope("request")
public class RequestScopedBean {
    // New instance for each HTTP request
}

// Session - One instance per HTTP session (web apps)
@Component
@Scope("session")
public class SessionScopedBean {
    // Shared across requests in same HTTP session
}

// Application - One instance per ServletContext (web apps)
@Component
@Scope("application")
public class ApplicationScopedBean {
    // Shared across entire web application
}
```

### 7.4 Circular Dependencies

**Problem**:
```java
@Service
public class ServiceA {
    @Autowired
    private ServiceB serviceB;  // A depends on B
}

@Service
public class ServiceB {
    @Autowired
    private ServiceA serviceA;  // B depends on A - CIRCULAR!
}
```

**Spring's Solution** (for setter injection):
```
1. Create ServiceA instance (uninitialized)
2. Expose early reference to ServiceA
3. Create ServiceB instance
4. Inject early ServiceA reference into ServiceB
5. Complete ServiceA initialization
6. Inject ServiceB into ServiceA
```

**Better Solution** - Break the cycle:
```java
@Service
public class ServiceA {
    private final ServiceB serviceB;
    
    @Autowired
    public ServiceA(ServiceB serviceB) {
        this.serviceB = serviceB;
    }
}

@Service
public class ServiceB {
    // Break circular dependency with event-driven approach
    @Autowired
    private ApplicationEventPublisher eventPublisher;
    
    public void notifyServiceA() {
        eventPublisher.publishEvent(new SomeEvent());
    }
}
```

---

## 8. Best Practices & Lessons Learned

### 8.1 Architectural Best Practices

#### 1. Program to Interfaces
```java
// GOOD
@Service
public class OrderService {
    private final PaymentProcessor paymentProcessor;  // Interface
    
    @Autowired
    public OrderService(PaymentProcessor paymentProcessor) {
        this.paymentProcessor = paymentProcessor;
    }
}

// BAD
@Service
public class OrderService {
    private final StripePaymentProcessor paymentProcessor;  // Concrete class
    
    @Autowired
    public OrderService(StripePaymentProcessor paymentProcessor) {
        this.paymentProcessor = paymentProcessor;
    }
}
```

#### 2. Favor Constructor Injection
```java
// GOOD - Immutable, testable
@Service
public class UserService {
    private final UserRepository repository;
    
    @Autowired
    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}

// BAD - Mutable, hard to test
@Service
public class UserService {
    @Autowired
    private UserRepository repository;
}
```

#### 3. Use @Configuration for Complex Setup
```java
@Configuration
public class DataSourceConfig {
    
    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl(jdbcUrl);
        ds.setUsername(username);
        ds.setPassword(password);
        // Complex configuration...
        return ds;
    }
    
    @Bean
    public PlatformTransactionManager transactionManager(DataSource dataSource) {
        return new DataSourceTransactionManager(dataSource);
    }
}
```

#### 4. Separate Concerns with Aspects
```java
// GOOD - Cross-cutting concerns in aspect
@Aspect
@Component
public class LoggingAspect {
    @Around("@annotation(Timed)")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = joinPoint.proceed();
        long duration = System.currentTimeMillis() - start;
        logger.info("{} took {} ms", joinPoint.getSignature(), duration);
        return result;
    }
}

@Service
public class UserService {
    @Timed  // Clean, declarative
    public User findUser(Long id) {
        return userRepository.findById(id);
    }
}

// BAD - Mixed concerns
@Service
public class UserService {
    public User findUser(Long id) {
        long start = System.currentTimeMillis();  // Logging mixed with business logic
        try {
            return userRepository.findById(id);
        } finally {
            long duration = System.currentTimeMillis() - start;
            logger.info("findUser took {} ms", duration);
        }
    }
}
```

### 8.2 Common Pitfalls

#### 1. Singleton Beans with Prototype Dependencies
```java
// PROBLEM
@Component  // Singleton by default
public class SingletonService {
    @Autowired
    private PrototypeBean prototypeBean;  // Only injected once!
}

// SOLUTION 1: Use ObjectFactory
@Component
public class SingletonService {
    @Autowired
    private ObjectFactory<PrototypeBean> prototypeBeanFactory;
    
    public void doSomething() {
        PrototypeBean bean = prototypeBeanFactory.getObject();  // New instance!
        // ...
    }
}

// SOLUTION 2: Use @Lookup
@Component
public abstract class SingletonService {
    
    @Lookup  // Spring implements this method
    protected abstract PrototypeBean getPrototypeBean();
    
    public void doSomething() {
        PrototypeBean bean = getPrototypeBean();  // New instance!
        // ...
    }
}
```

#### 2. Overusing @Autowired
```java
// BAD - Too many dependencies indicates design smell
@Service
public class GodService {
    @Autowired private ServiceA serviceA;
    @Autowired private ServiceB serviceB;
    @Autowired private ServiceC serviceC;
    // ... 15 more dependencies ...
}

// GOOD - Split into smaller, focused services
@Service
public class UserService {
    private final UserRepository repository;
    
    @Autowired
    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

### 8.3 Performance Considerations

#### 1. Lazy Initialization
```java
// Eager loading (default) - all beans created at startup
@Component
public class ExpensiveService {
    // Created even if never used
}

// Lazy loading - bean created on first use
@Component
@Lazy
public class ExpensiveService {
    // Only created when first requested
}
```

#### 2. Prototype Scope Performance
```java
// Singletons are fast - created once
@Component  // Singleton
public class FastService {
}

// Prototypes are slower - created every time
@Component
@Scope("prototype")
public class SlowerService {
    // Don't use prototype unless you need it!
}
```

---

## Key Takeaways for Architects

### 1. **Design Principles**
   - **Separation of Concerns**: Spring separates infrastructure from business logic
   - **Open/Closed Principle**: Extend through configuration, not modification
   - **Dependency Inversion**: Depend on abstractions, not concretions

### 2. **Extension Points**
   - **BeanFactoryPostProcessor**: Modify bean definitions
   - **BeanPostProcessor**: Modify bean instances
   - **ApplicationListener**: React to events
   - **HandlerInterceptor**: Intercept web requests

### 3. **When to Use What**
   - **Constructor Injection**: Always, unless...
   - **Setter Injection**: Optional dependencies
   - **Field Injection**: Never (except in tests)

### 4. **AOP Decisions**
   - **Use JDK Proxy**: When target implements interfaces
   - **Use CGLIB**: When target is a class
   - **Around Advice**: Most flexible, but most expensive
   - **Before/After Advice**: Simpler, faster

### 5. **Architecture Patterns**
   - **Layered Architecture**: Controller → Service → Repository
   - **Event-Driven**: Decouple components with events
   - **Configuration Classes**: Centralize bean creation
   - **Aspect-Oriented**: Modularize cross-cutting concerns

---

## Final Thoughts

Spring Framework is more than just a library - it's an **architecture philosophy**. The principles you learn from Spring apply far beyond Java:

1. **Inversion of Control** - Let the framework manage lifecycle
2. **Dependency Injection** - Compose systems from loosely coupled parts
3. **Aspect-Oriented Programming** - Modularize cross-cutting concerns
4. **Interface-Based Design** - Program to contracts, not implementations

As you grow as an architect, remember: **Spring's power comes not from what it does FOR you, but from what it lets YOU do**. It provides the infrastructure so you can focus on business logic.

Keep learning, keep building, and most importantly - **understand WHY Spring is designed the way it is**. That understanding will make you a better architect, regardless of the technology you use.

---

## Further Exploration

To deepen your understanding, explore these Spring Framework modules:

1. **spring-core** - Type conversion, resource loading
2. **spring-beans** - Bean factory implementation
3. **spring-context** - ApplicationContext implementation
4. **spring-aop** - AOP proxy creation
5. **spring-web** - Web infrastructure

Read the source code! Spring is open source for a reason. Understanding the implementation will make you a master architect.

**Remember**: *Great architects don't just use frameworks - they understand them.*

---

*Document created with ❤️ for aspiring architects*
