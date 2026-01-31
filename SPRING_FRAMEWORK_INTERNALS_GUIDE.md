# Spring Framework Internals: A Comprehensive Deep Dive

**Author**: Senior Spring Framework Core Contributor and JVM Architect  
**Date**: January 28, 2026  
**Audience**: Java developers who want to understand Spring as if they were contributing to the framework

---

## Table of Contents

1. [Spring Core Container](#1-spring-core-container)
2. [Dependency Injection Internals](#2-dependency-injection-internals)
3. [Spring Bean Lifecycle (Deep Dive)](#3-spring-bean-lifecycle-deep-dive)
4. [Spring AOP Internals](#4-spring-aop-internals)
5. [Transaction Management](#5-transaction-management)
6. [Spring MVC Internals](#6-spring-mvc-internals)
7. [Spring Boot Internals](#7-spring-boot-internals)
8. [Classpath Scanning & Reflection](#8-classpath-scanning--reflection)
9. [Event System](#9-event-system)
10. [Design Philosophy & Comparisons](#10-design-philosophy--comparisons)
11. [End-to-End Walkthrough](#11-end-to-end-walkthrough)
12. [Mental Model Summary](#mental-model-summary)

---

## Introduction

This guide explains Spring Framework from the perspective of a **core contributor**, not an end-user. We'll examine the actual implementation, design decisions, and internal workflows by referencing the real source code.

**Goal**: Understand Spring internally — not just how to use it, but how it works under the hood, the architecture, internal components, lifecycle, and design decisions.

---

## 1. Spring Core Container

### 1.1 The Problem Spring Solves

**The fundamental problem**: Object creation and dependency wiring in large Java applications becomes unmaintainable when done manually. Objects need to know how to construct their dependencies, leading to tight coupling and difficulty testing.

**Spring's solution**: Inversion of Control (IoC) - the framework takes control of object lifecycle and dependency resolution.

### 1.2 BeanFactory vs ApplicationContext

#### Core Interfaces

**BeanFactory** ([spring-beans/src/main/java/org/springframework/beans/factory/BeanFactory.java](spring-beans/src/main/java/org/springframework/beans/factory/BeanFactory.java)):
- Root interface for accessing a Spring bean container
- Basic client view of a bean factory
- Provides fundamental methods: `getBean()`, `containsBean()`, `isSingleton()`, etc.

**Interface Hierarchy**:
```
org.springframework.beans.factory.BeanFactory
  ↓
org.springframework.beans.factory.HierarchicalBeanFactory (parent hierarchy)
  ↓
org.springframework.beans.factory.ListableBeanFactory (query capabilities)
  ↓
org.springframework.beans.factory.config.ConfigurableBeanFactory (configuration)
  ↓
org.springframework.beans.factory.config.ConfigurableListableBeanFactory
```

**ApplicationContext** ([spring-context/src/main/java/org/springframework/context/ApplicationContext.java](spring-context/src/main/java/org/springframework/context/ApplicationContext.java)):
```java
public interface ApplicationContext extends EnvironmentCapable, ListableBeanFactory, 
        HierarchicalBeanFactory, MessageSource, ApplicationEventPublisher, 
        ResourcePatternResolver
```

#### Key Differences

| Feature | BeanFactory | ApplicationContext |
|---------|-------------|-------------------|
| Bean instantiation | Lazy (on demand) | Eager (on startup for singletons) |
| BeanPostProcessor | Manual registration | Automatic detection |
| Event publication | Not supported | Supported |
| Message source | Not supported | i18n support |
| AOP | Manual setup | Automatic proxy creation |

#### Implementation Architecture

The actual implementation hierarchy:
```
DefaultSingletonBeanRegistry (singleton cache)
  ↓
FactoryBeanRegistrySupport (FactoryBean support)
  ↓
AbstractBeanFactory (template methods, bean creation orchestration)
  ↓
AbstractAutowireCapableBeanFactory (autowiring, lifecycle callbacks)
  ↓
DefaultListableBeanFactory (complete BeanFactory implementation)
  ↓
AbstractApplicationContext (ApplicationContext template)
  ↓
GenericApplicationContext, AnnotationConfigApplicationContext, etc.
```

### 1.3 BeanDefinition: The Blueprint

**Package**: `org.springframework.beans.factory.config`

**BeanDefinition** is Spring's internal metadata representation of a bean. It's NOT the actual bean instance.

**Key properties**:
```java
public interface BeanDefinition extends AttributeAccessor, BeanMetadataElement {
    String getBeanClassName();
    String getScope(); // singleton, prototype, request, session
    boolean isLazyInit();
    String[] getDependsOn();
    boolean isAutowireCandidate();
    boolean isPrimary();
    String getFactoryBeanName();
    String getFactoryMethodName();
    ConstructorArgumentValues getConstructorArgumentValues();
    MutablePropertyValues getPropertyValues();
    String getInitMethodName();
    String getDestroyMethodName();
}
```

**Implementations**:
- `RootBeanDefinition`: Standalone or merged definition
- `ChildBeanDefinition`: Inherits from parent (deprecated in favor of RootBeanDefinition)
- `GenericBeanDefinition`: Standard definition used by readers
- `ScannedGenericBeanDefinition`: From component scanning
- `AnnotatedGenericBeanDefinition`: From @Bean methods

### 1.4 Bean Lifecycle: Creation to Destruction

Let's trace the **complete** internal flow when you call `applicationContext.getBean("myBean")`:

#### Phase 1: Bean Retrieval (AbstractBeanFactory.doGetBean)

From [spring-beans/src/main/java/org/springframework/beans/factory/support/AbstractBeanFactory.java](spring-beans/src/main/java/org/springframework/beans/factory/support/AbstractBeanFactory.java#L236):

```java
protected <T> T doGetBean(
        String name, @Nullable Class<T> requiredType, 
        @Nullable Object[] args, boolean typeCheckOnly) throws BeansException {
    
    String beanName = transformedBeanName(name); // Remove & prefix, resolve aliases
    Object beanInstance;

    // Step 1: Check singleton cache (three-level cache)
    Object sharedInstance = getSingleton(beanName);
    if (sharedInstance != null && args == null) {
        // Bean found in cache
        beanInstance = getObjectForBeanInstance(sharedInstance, name, beanName, null);
    }
    else {
        // Step 2: Check if currently in creation (circular dependency detection)
        if (isPrototypeCurrentlyInCreation(beanName)) {
            throw new BeanCurrentlyInCreationException(beanName);
        }

        // Step 3: Check parent factory if exists
        BeanFactory parentBeanFactory = getParentBeanFactory();
        if (parentBeanFactory != null && !containsBeanDefinition(beanName)) {
            return parentBeanFactory.getBean(nameToLookup, requiredType, args);
        }

        // Step 4: Get merged bean definition
        RootBeanDefinition mbd = getMergedLocalBeanDefinition(beanName);

        // Step 5: Create dependencies first (depends-on)
        String[] dependsOn = mbd.getDependsOn();
        if (dependsOn != null) {
            for (String dep : dependsOn) {
                getBean(dep); // Recursive call
            }
        }

        // Step 6: Create bean based on scope
        if (mbd.isSingleton()) {
            sharedInstance = getSingleton(beanName, () -> {
                return createBean(beanName, mbd, args);
            });
            beanInstance = getObjectForBeanInstance(sharedInstance, name, beanName, mbd);
        }
        else if (mbd.isPrototype()) {
            Object prototypeInstance = createBean(beanName, mbd, args);
            beanInstance = getObjectForBeanInstance(prototypeInstance, name, beanName, mbd);
        }
        else {
            // Custom scope (request, session, etc.)
            Scope scope = this.scopes.get(scopeName);
            Object scopedInstance = scope.get(beanName, () -> {
                return createBean(beanName, mbd, args);
            });
            beanInstance = getObjectForBeanInstance(scopedInstance, name, beanName, mbd);
        }
    }

    // Step 7: Type conversion if needed
    return adaptBeanInstance(name, beanInstance, requiredType);
}
```

#### Phase 2: Bean Creation (AbstractAutowireCapableBeanFactory.doCreateBean)

From [spring-beans/src/main/java/org/springframework/beans/factory/support/AbstractAutowireCapableBeanFactory.java](spring-beans/src/main/java/org/springframework/beans/factory/support/AbstractAutowireCapableBeanFactory.java#L577):

```java
protected Object doCreateBean(String beanName, RootBeanDefinition mbd, @Nullable Object[] args) {
    BeanWrapper instanceWrapper = null;

    // STEP 1: INSTANTIATION
    if (mbd.isSingleton()) {
        instanceWrapper = this.factoryBeanInstanceCache.remove(beanName);
    }
    if (instanceWrapper == null) {
        // Create bean instance via: Constructor, Factory method, or default constructor
        instanceWrapper = createBeanInstance(beanName, mbd, args);
    }
    Object bean = instanceWrapper.getWrappedInstance();

    // STEP 2: POST-PROCESS MERGED BEAN DEFINITION
    applyMergedBeanDefinitionPostProcessors(mbd, beanType, beanName);

    // STEP 3: EARLY SINGLETON EXPOSURE (for circular dependency)
    boolean earlySingletonExposure = (mbd.isSingleton() && 
        this.allowCircularReferences && isSingletonCurrentlyInCreation(beanName));
    if (earlySingletonExposure) {
        addSingletonFactory(beanName, () -> getEarlyBeanReference(beanName, mbd, bean));
    }

    // STEP 4: POPULATE PROPERTIES (Dependency Injection)
    Object exposedObject = bean;
    populateBean(beanName, mbd, instanceWrapper);

    // STEP 5: INITIALIZATION
    exposedObject = initializeBean(beanName, exposedObject, mbd);

    // STEP 6: REGISTER FOR DESTRUCTION
    registerDisposableBeanIfNecessary(beanName, bean, mbd);

    return exposedObject;
}
```

#### Detailed Lifecycle Stages

**Stage 1: Instantiation**
```
InstantiationAwareBeanPostProcessor.postProcessBeforeInstantiation()
    ↓
Bean instantiation (Constructor/Factory method)
    ↓
InstantiationAwareBeanPostProcessor.postProcessAfterInstantiation()
```

**Stage 2: Property Population**
```
InstantiationAwareBeanPostProcessor.postProcessProperties()
    ↓
Dependency resolution and injection
    ↓
Property values applied
```

**Stage 3: Initialization**
```
BeanNameAware.setBeanName()
BeanClassLoaderAware.setBeanClassLoader()
BeanFactoryAware.setBeanFactory()
    ↓
ApplicationContextAware.setApplicationContext() (if ApplicationContext)
    ↓
BeanPostProcessor.postProcessBeforeInitialization()
    ↓
@PostConstruct methods (via InitDestroyAnnotationBeanPostProcessor)
    ↓
InitializingBean.afterPropertiesSet()
    ↓
Custom init-method
    ↓
BeanPostProcessor.postProcessAfterInitialization()
```

**Stage 4: Ready for Use**

**Stage 5: Destruction**
```
@PreDestroy methods
    ↓
DisposableBean.destroy()
    ↓
Custom destroy-method
```

### 1.5 Scope Handling

**Singleton** (default):
- One instance per container
- Stored in `DefaultSingletonBeanRegistry.singletonObjects` (ConcurrentHashMap)
- Lifecycle managed by container

**Prototype**:
- New instance on each `getBean()` call
- Container does NOT manage lifecycle after creation
- No destruction callbacks

**Web Scopes** (Request, Session, Application):
- Implemented via `Scope` interface
- Backed by servlet request/session attributes
- Cleanup via `RequestContextListener`

### 1.6 FactoryBean: The Factory Pattern

**Purpose**: Provide complex bean creation logic

**Key methods**:
```java
public interface FactoryBean<T> {
    T getObject() throws Exception;  // Returns the actual bean
    Class<?> getObjectType();        // Type of bean produced
    default boolean isSingleton() { return true; }
}
```

**Internal handling**:
- Bean name `"myBean"` → returns product of FactoryBean
- Bean name `"&myBean"` → returns FactoryBean itself
- Special marker: `BeanFactory.FACTORY_BEAN_PREFIX = "&"`

---

## 2. Dependency Injection Internals

### 2.1 The Problem: Dependency Resolution

When Spring sees:
```java
@Service
public class UserService {
    @Autowired
    private UserRepository repository;
}
```

It must:
1. Find candidates for `UserRepository` type
2. Resolve ambiguity (multiple candidates)
3. Handle circular dependencies
4. Inject the dependency

### 2.2 Autowiring Resolution Algorithm

**Entry point**: `DefaultListableBeanFactory.resolveDependency()`

```ascii
resolveDependency(DependencyDescriptor descriptor)
    ↓
1. Check for @Value shortcut
    ↓
2. Check for @Lazy (create proxy)
    ↓
3. Find candidate beans by type
    ↓
   ┌─────────────────────────┐
   │ doResolveDependency()   │
   └─────────────────────────┘
    ↓
4. Find autowire candidates
   findAutowireCandidates(type)
    ↓
5. Determine primary candidate
   determinePrimaryCandidate()
    ↓
6. Determine highest priority
   determineHighestPriorityCandidate()
    ↓
7. If still ambiguous → throw NoUniqueBeanDefinitionException
    ↓
8. Create instance and return
```

**Code flow** (from DefaultListableBeanFactory):

```java
public Object resolveDependency(DependencyDescriptor descriptor, 
        String requestingBeanName, Set<String> autowiredBeanNames) {
    
    // Special case: Optional<T>, Provider<T>, ObjectFactory<T>
    if (Optional.class == descriptor.getDependencyType()) {
        return createOptionalDependency(descriptor);
    }
    
    // Main resolution
    Object result = doResolveDependency(descriptor, requestingBeanName, 
        autowiredBeanNames, null);
    return result;
}

public Object doResolveDependency(...) {
    // 1. Find all beans matching the type
    Map<String, Object> matchingBeans = findAutowireCandidates(
        beanName, type, descriptor);
    
    if (matchingBeans.isEmpty()) {
        if (isRequired(descriptor)) {
            raiseNoMatchingBeanFound(type, descriptor);
        }
        return null;
    }
    
    // 2. Multiple candidates - need to resolve
    if (matchingBeans.size() > 1) {
        String autowiredBeanName = determineAutowireCandidate(
            matchingBeans, descriptor);
        if (autowiredBeanName == null) {
            throw new NoUniqueBeanDefinitionException(type, matchingBeans.keySet());
        }
        return matchingBeans.get(autowiredBeanName);
    }
    
    // 3. Single candidate - use it
    Entry<String, Object> entry = matchingBeans.entrySet().iterator().next();
    return entry.getValue();
}
```

### 2.3 Qualifiers and Primary Resolution

**Resolution order**:
1. **@Primary** beans take precedence
2. **@Priority** / **@Order** (highest priority wins)
3. **@Qualifier** match by name
4. Match by bean name (field name)
5. If still ambiguous → Exception

**Actual implementation** (DefaultListableBeanFactory):

```java
protected String determineAutowireCandidate(Map<String, Object> candidates, 
        DependencyDescriptor descriptor) {
    
    // 1. Check for @Primary
    String primaryCandidate = determinePrimaryCandidate(candidates, descriptor.getDependencyType());
    if (primaryCandidate != null) {
        return primaryCandidate;
    }
    
    // 2. Check for @Priority
    String priorityCandidate = determineHighestPriorityCandidate(candidates, 
        descriptor.getDependencyType());
    if (priorityCandidate != null) {
        return priorityCandidate;
    }
    
    // 3. Fallback to bean name matching
    for (Map.Entry<String, Object> entry : candidates.entrySet()) {
        if (matchesBeanName(entry.getKey(), descriptor.getDependencyName())) {
            return entry.getKey();
        }
    }
    
    return null;
}
```

### 2.4 Constructor vs Setter vs Field Injection

**Internal differences**:

#### Constructor Injection
- Happens during **instantiation** (`createBeanInstance`)
- Uses `ConstructorResolver.autowireConstructor()`
- Candidates resolved via `SmartInstantiationAwareBeanPostProcessor.determineCandidateConstructors()`
- Supports circular dependencies via early bean reference

#### Field Injection
- Happens during **property population** (`populateBean`)
- Uses reflection: `Field.set(bean, dependency)`
- Processed by `AutowiredAnnotationBeanPostProcessor`
- More efficient (no proxy needed for circular refs in most cases)

#### Setter Injection
- Also during **property population**
- Uses `Method.invoke(bean, dependency)`
- Can be mixed with XML configuration

**Performance implications**:
- Constructor: Slightly slower (constructor resolution overhead)
- Field: Fastest (direct field access)
- Setter: Medium (method invocation)

### 2.5 Circular Dependency Handling: The Three-Level Cache

This is **critical** Spring internals. From [spring-beans/src/main/java/org/springframework/beans/factory/support/DefaultSingletonBeanRegistry.java](spring-beans/src/main/java/org/springframework/beans/factory/support/DefaultSingletonBeanRegistry.java#L78):

```java
public class DefaultSingletonBeanRegistry {
    // Level 1: Fully initialized singletons
    private final Map<String, Object> singletonObjects = 
        new ConcurrentHashMap<>(256);
    
    // Level 2: Early singleton objects (not fully initialized)
    private final Map<String, Object> earlySingletonObjects = 
        new ConcurrentHashMap<>(16);
    
    // Level 3: Singleton factories (for lazy creation of early references)
    private final Map<String, ObjectFactory<?>> singletonFactories = 
        new ConcurrentHashMap<>(16);
    
    // Currently in creation
    private final Set<String> singletonsCurrentlyInCreation = 
        Collections.synchronizedSet(new LinkedHashSet<>(16));
}
```

**The Resolution Flow**:

```ascii
Scenario: A → B → A (circular dependency)

1. Creating bean A:
   - Mark A as "currently in creation"
   - Instantiate A (not fully initialized)
   - Add A to singletonFactories (Level 3)
   - Start populating A's properties
   
2. A needs B:
   - Start creating B
   - Mark B as "currently in creation"
   - Instantiate B
   - Add B to singletonFactories (Level 3)
   - Start populating B's properties
   
3. B needs A:
   - Call getSingleton("A")
   - Check singletonObjects (Level 1) → not found
   - Check earlySingletonObjects (Level 2) → not found
   - Check singletonFactories (Level 3) → found!
   - Call singletonFactory.getObject() → returns early reference of A
   - Move A from singletonFactories to earlySingletonObjects (Level 2)
   - Inject early reference of A into B
   
4. B completes initialization:
   - Move B from Level 3/2 to singletonObjects (Level 1)
   - Remove B from "currently in creation"
   
5. A completes initialization:
   - A now has fully initialized B
   - Move A to singletonObjects (Level 1)
   - Remove A from earlySingletonObjects (Level 2)
```

**Code implementation**:

```java
protected Object getSingleton(String beanName, boolean allowEarlyReference) {
    // Quick check (Level 1)
    Object singletonObject = this.singletonObjects.get(beanName);
    
    if (singletonObject == null && isSingletonCurrentlyInCreation(beanName)) {
        // Level 2 check
        singletonObject = this.earlySingletonObjects.get(beanName);
        
        if (singletonObject == null && allowEarlyReference) {
            synchronized (this.singletonObjects) {
                singletonObject = this.singletonObjects.get(beanName);
                if (singletonObject == null) {
                    singletonObject = this.earlySingletonObjects.get(beanName);
                    if (singletonObject == null) {
                        // Level 3 - create early reference
                        ObjectFactory<?> singletonFactory = 
                            this.singletonFactories.get(beanName);
                        if (singletonFactory != null) {
                            singletonObject = singletonFactory.getObject();
                            // Promote to Level 2
                            this.earlySingletonObjects.put(beanName, singletonObject);
                            this.singletonFactories.remove(beanName);
                        }
                    }
                }
            }
        }
    }
    return singletonObject;
}
```

**Limitations**:
- Only works for **singleton** beans
- Doesn't work with **constructor injection** when both beans depend on each other
- Prototype circular dependencies are not supported (throws exception)

---

## 3. Spring Bean Lifecycle (Deep Dive)

### 3.1 BeanPostProcessor: The Extension Point

**Purpose**: Intercept and customize bean creation

From [spring-beans/src/main/java/org/springframework/beans/factory/config/BeanPostProcessor.java](spring-beans/src/main/java/org/springframework/beans/factory/config/BeanPostProcessor.java):

```java
public interface BeanPostProcessor {
    // Called BEFORE initialization (@PostConstruct, afterPropertiesSet, init-method)
    @Nullable
    default Object postProcessBeforeInitialization(Object bean, String beanName) {
        return bean;
    }
    
    // Called AFTER initialization
    @Nullable
    default Object postProcessAfterInitialization(Object bean, String beanName) {
        return bean;
    }
}
```

**Key implementations**:
- `AutowiredAnnotationBeanPostProcessor` - Handles @Autowired
- `CommonAnnotationBeanPostProcessor` - Handles @Resource, @PostConstruct, @PreDestroy
- `ApplicationContextAwareProcessor` - Injects ApplicationContext
- `AbstractAutoProxyCreator` - Creates AOP proxies

### 3.2 InstantiationAwareBeanPostProcessor

**More powerful** - can prevent bean instantiation entirely:

```java
public interface InstantiationAwareBeanPostProcessor extends BeanPostProcessor {
    // Called BEFORE instantiation - can return proxy instead
    @Nullable
    default Object postProcessBeforeInstantiation(Class<?> beanClass, String beanName) {
        return null;
    }
    
    // Called AFTER instantiation, BEFORE property population
    default boolean postProcessAfterInstantiation(Object bean, String beanName) {
        return true;
    }
    
    // Can modify properties before they're set
    @Nullable
    default PropertyValues postProcessProperties(PropertyValues pvs, 
            Object bean, String beanName) {
        return pvs;
    }
}
```

**When Spring calls these**:

```java
// In AbstractAutowireCapableBeanFactory
protected Object createBean(String beanName, RootBeanDefinition mbd) {
    // Give BPPs a chance to return a proxy instead of the target bean
    Object bean = resolveBeforeInstantiation(beanName, mbd);
    if (bean != null) {
        return bean; // Short-circuit!
    }
    
    // Continue with normal creation
    Object beanInstance = doCreateBean(beanName, mbd, args);
    return beanInstance;
}

protected Object resolveBeforeInstantiation(...) {
    bean = applyBeanPostProcessorsBeforeInstantiation(targetType, beanName);
    if (bean != null) {
        bean = applyBeanPostProcessorsAfterInitialization(bean, beanName);
    }
    return bean;
}
```

This is how Spring AOP works - `AbstractAutoProxyCreator` returns a proxy in `postProcessAfterInitialization`.

### 3.3 The Complete Bean Lifecycle (with Code References)

**Let me show you the ACTUAL order** from `AbstractAutowireCapableBeanFactory.initializeBean()`:

```java
protected Object initializeBean(String beanName, Object bean, RootBeanDefinition mbd) {
    // 1. Invoke Aware interfaces
    invokeAwareMethods(beanName, bean);
    
    // 2. BeanPostProcessors - BEFORE
    Object wrappedBean = bean;
    wrappedBean = applyBeanPostProcessorsBeforeInitialization(wrappedBean, beanName);
    
    // 3. InitializingBean + init-method
    invokeInitMethods(beanName, wrappedBean, mbd);
    
    // 4. BeanPostProcessors - AFTER
    wrappedBean = applyBeanPostProcessorsAfterInitialization(wrappedBean, beanName);
    
    return wrappedBean;
}

private void invokeAwareMethods(String beanName, Object bean) {
    if (bean instanceof BeanNameAware) {
        ((BeanNameAware) bean).setBeanName(beanName);
    }
    if (bean instanceof BeanClassLoaderAware) {
        ((BeanClassLoaderAware) bean).setBeanClassLoader(getBeanClassLoader());
    }
    if (bean instanceof BeanFactoryAware) {
        ((BeanFactoryAware) bean).setBeanFactory(this);
    }
}

protected void invokeInitMethods(String beanName, Object bean, RootBeanDefinition mbd) {
    boolean isInitializingBean = (bean instanceof InitializingBean);
    if (isInitializingBean) {
        ((InitializingBean) bean).afterPropertiesSet();
    }
    
    if (mbd != null && bean.getClass() != NullBean.class) {
        String initMethodName = mbd.getInitMethodName();
        if (StringUtils.hasLength(initMethodName)) {
            invokeCustomInitMethod(beanName, bean, mbd);
        }
    }
}
```

---

## 4. Spring AOP Internals

### 4.1 The Problem: Cross-Cutting Concerns

Without AOP, you'd need to add logging/security/transactions manually:
```java
public void transfer(Account from, Account to, Money amount) {
    log.info("Starting transfer");
    checkSecurity();
    beginTransaction();
    try {
        // actual business logic
        commitTransaction();
    } catch (Exception e) {
        rollbackTransaction();
        throw e;
    }
    log.info("Transfer complete");
}
```

AOP separates these concerns.

### 4.2 Spring AOP Architecture: Proxy-Based

**Critical distinction**: Spring AOP is NOT full AspectJ. It's **proxy-based** with limitations.

**Core concepts**:
- **Advice**: Action to take (before, after, around)
- **Pointcut**: Where to apply advice (method patterns)
- **Advisor**: Advice + Pointcut
- **Proxy**: Wrapper around target object

**Package**: `org.springframework.aop`

### 4.3 JDK Dynamic Proxy vs CGLIB

**JDK Dynamic Proxy** (Java's built-in):
```java
Object proxy = Proxy.newProxyInstance(
    classLoader,
    interfaces,  // Must have interfaces!
    invocationHandler
);
```

**Limitations**:
- Requires interface
- Only proxies interface methods
- Cannot proxy final methods

**CGLIB** (Code Generation Library):
- Creates subclass of target
- Can proxy classes without interfaces
- Cannot proxy final classes or methods
- Slower creation, faster invocation

**Spring's decision logic** (DefaultAopProxyFactory):
```java
public AopProxy createAopProxy(AdvisedSupport config) {
    if (config.isOptimize() || config.isProxyTargetClass() 
            || hasNoUserSuppliedProxyInterfaces(config)) {
        Class<?> targetClass = config.getTargetClass();
        if (targetClass.isInterface()) {
            return new JdkDynamicAopProxy(config);
        }
        return new ObjenesisCglibAopProxy(config);  // CGLIB
    }
    else {
        return new JdkDynamicAopProxy(config);
    }
}
```

### 4.4 Proxy Creation Flow

**Entry point**: `AbstractAutoProxyCreator.postProcessAfterInitialization()`

```ascii
Bean creation
    ↓
initializeBean()
    ↓
postProcessAfterInitialization()
    ↓
AbstractAutoProxyCreator.wrapIfNecessary()
    ↓
getAdvicesAndAdvisorsForBean()  // Find matching advisors
    ↓
createProxy()
    ↓
ProxyFactory.getProxy()
    ↓
  ┌─────────────────┐
  │ Has interface?  │
  └─────────────────┘
    ↓             ↓
  YES            NO
    ↓             ↓
JdkDynamicProxy  CglibProxy
```

**Actual proxy invocation** (JdkDynamicAopProxy):

```java
public Object invoke(Object proxy, Method method, Object[] args) {
    TargetSource targetSource = this.advised.getTargetSource();
    Object target = targetSource.getTarget();
    
    // Get interceptor chain for this method
    List<Object> chain = this.advised.getInterceptorsAndDynamicInterceptionAdvice(
        method, targetClass);
    
    if (chain.isEmpty()) {
        // No advice - invoke directly
        Object retVal = AopUtils.invokeJoinpointUsingReflection(target, method, args);
        return retVal;
    }
    else {
        // Create invocation and proceed through chain
        MethodInvocation invocation = new ReflectiveMethodInvocation(
            proxy, target, method, args, targetClass, chain);
        retVal = invocation.proceed();
        return retVal;
    }
}
```

### 4.5 Advice Types and Execution Order

```java
@Around  // Wraps the entire execution
  → @Before
     → Method execution
  → @AfterReturning (if success)
  → @AfterThrowing (if exception)
  → @After (finally)
```

**Implementation** (from interceptor chain):
```
ExposeInvocationInterceptor
    ↓
AspectJAroundAdvice
    ↓
AspectJAfterThrowingAdvice
    ↓
AfterReturningAdviceInterceptor
    ↓
AspectJAfterAdvice
    ↓
MethodBeforeAdviceInterceptor
    ↓
Target method invocation
```

### 4.6 Why Spring AOP is NOT Full AOP

**Limitations**:
1. **Only method-level** - Cannot advise field access, constructor calls, static methods
2. **Only Spring-managed beans** - Cannot advise objects created with `new`
3. **No self-invocation** - Calling another method in the same class bypasses proxy
4. **Performance overhead** - Proxy creation and method interception

**Example of self-invocation problem**:
```java
@Service
public class UserService {
    @Transactional
    public void publicMethod() {
        this.internalMethod();  // NOT transactional!
    }
    
    @Transactional
    private void internalMethod() {
        // This won't run in a transaction when called from publicMethod
    }
}
```

**Why**: `this.internalMethod()` bypasses the proxy. Solution: Inject self or use AspectJ.

---

## 5. Transaction Management

### 5.1 The Problem

Manual transaction management is error-prone:
```java
Connection conn = dataSource.getConnection();
try {
    conn.setAutoCommit(false);
    // business logic
    conn.commit();
} catch (Exception e) {
    conn.rollback();
    throw e;
} finally {
    conn.close();
}
```

Spring abstracts this with `@Transactional`.

### 5.2 PlatformTransactionManager

**Package**: `org.springframework.transaction`

```java
public interface PlatformTransactionManager {
    TransactionStatus getTransaction(TransactionDefinition definition);
    void commit(TransactionStatus status);
    void rollback(TransactionStatus status);
}
```

**Implementations**:
- `DataSourceTransactionManager` - JDBC
- `JpaTransactionManager` - JPA
- `HibernateTransactionManager` - Hibernate
- `JtaTransactionManager` - JTA (distributed)

### 5.3 Transaction Propagation

**REQUIRED** (default): Join existing or create new
```
ServiceA.method1() [TX1]
  → ServiceB.method2()  // Joins TX1
```

**REQUIRES_NEW**: Always create new (suspend current)
```
ServiceA.method1() [TX1]
  → ServiceB.method2() [TX2]  // New transaction, TX1 suspended
```

**NESTED**: Savepoint-based nested transaction
```
TX1
  → Savepoint
     → Nested TX
  → Rollback to savepoint if nested fails
```

**Implementation** (AbstractPlatformTransactionManager):

```java
public final TransactionStatus getTransaction(TransactionDefinition definition) {
    Object transaction = doGetTransaction();
    
    if (isExistingTransaction(transaction)) {
        // Existing transaction found
        return handleExistingTransaction(definition, transaction);
    }
    
    // Check propagation
    if (definition.getPropagationBehavior() == PROPAGATION_MANDATORY) {
        throw new IllegalTransactionStateException("No existing transaction found");
    }
    else if (definition.getPropagationBehavior() == PROPAGATION_REQUIRED ||
             definition.getPropagationBehavior() == PROPAGATION_REQUIRES_NEW) {
        // Create new transaction
        return startTransaction(definition, transaction);
    }
    
    // Execute non-transactionally
    return prepareTransactionStatus(definition, null, true, ...);
}
```

### 5.4 @Transactional Processing

**How it works**:
1. `TransactionInterceptor` (AOP advice) wraps method
2. Creates `TransactionInfo` with transaction state
3. Delegates to `PlatformTransactionManager`
4. Commits or rolls back based on outcome

**Code flow** (TransactionInterceptor.invoke):

```java
public Object invoke(MethodInvocation invocation) {
    Class<?> targetClass = invocation.getThis().getClass();
    
    return invokeWithinTransaction(
        invocation.getMethod(), 
        targetClass,
        invocation::proceed
    );
}

protected Object invokeWithinTransaction(...) {
    TransactionAttributeSource tas = getTransactionAttributeSource();
    TransactionAttribute txAttr = tas.getTransactionAttribute(method, targetClass);
    
    PlatformTransactionManager ptm = determineTransactionManager(txAttr);
    String joinpointIdentification = methodIdentification(...);
    
    // Create transaction if needed
    TransactionInfo txInfo = createTransactionIfNecessary(ptm, txAttr, joinpointIdentification);
    
    Object retVal;
    try {
        // Invoke the method
        retVal = invocation.proceedWithInvocation();
    }
    catch (Throwable ex) {
        // Rollback on exception
        completeTransactionAfterThrowing(txInfo, ex);
        throw ex;
    }
    finally {
        cleanupTransactionInfo(txInfo);
    }
    
    // Commit
    commitTransactionAfterReturning(txInfo);
    return retVal;
}
```

### 5.5 Rollback Rules

**Default behavior**:
- Rollback on **unchecked exceptions** (RuntimeException, Error)
- Commit on **checked exceptions**

**Why**: Business logic exceptions (checked) may be expected; programming errors (unchecked) should roll back.

**Customization**:
```java
@Transactional(rollbackFor = Exception.class,  // Rollback on any exception
               noRollbackFor = NotFoundException.class)  // Except this
```

**Implementation**:
```java
protected void completeTransactionAfterThrowing(TransactionInfo txInfo, Throwable ex) {
    if (txInfo.transactionAttribute != null && 
        txInfo.transactionAttribute.rollbackOn(ex)) {
        try {
            txInfo.getTransactionManager().rollback(txInfo.getTransactionStatus());
        }
        catch (TransactionSystemException ex2) {
            logger.error("Application exception overridden by rollback exception", ex);
            throw ex2;
        }
    }
    else {
        // Commit even after exception
        try {
            txInfo.getTransactionManager().commit(txInfo.getTransactionStatus());
        }
        catch (TransactionSystemException ex2) {
            throw ex2;
        }
    }
}
```

---

## 6. Spring MVC Internals

### 6.1 DispatcherServlet: The Front Controller

**Architecture**:
```
HTTP Request
    ↓
DispatcherServlet.doService()
    ↓
doDispatch()
    ↓
  ┌─────────────────────────┐
  │ 1. Determine Handler    │  (HandlerMapping)
  │ 2. Get HandlerAdapter   │  (HandlerAdapter)
  │ 3. Execute Handler      │  (Controller method)
  │ 4. Process Result       │  (ViewResolver)
  │ 5. Render View          │  (View)
  └─────────────────────────┘
    ↓
HTTP Response
```

**Code flow** (DispatcherServlet.doDispatch):

```java
protected void doDispatch(HttpServletRequest request, HttpServletResponse response) {
    HttpServletRequest processedRequest = request;
    HandlerExecutionChain mappedHandler = null;
    ModelAndView mv = null;
    Exception dispatchException = null;
    
    try {
        processedRequest = checkMultipart(request);
        
        // 1. Determine handler (controller method)
        mappedHandler = getHandler(processedRequest);
        if (mappedHandler == null) {
            noHandlerFound(processedRequest, response);
            return;
        }
        
        // 2. Determine adapter
        HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler());
        
        // 3. Apply interceptors - preHandle
        if (!mappedHandler.applyPreHandle(processedRequest, response)) {
            return;
        }
        
        // 4. Actually invoke the handler
        mv = ha.handle(processedRequest, response, mappedHandler.getHandler());
        
        // 5. Apply interceptors - postHandle
        mappedHandler.applyPostHandle(processedRequest, response, mv);
    }
    catch (Exception ex) {
        dispatchException = ex;
    }
    
    // 6. Process dispatch result
    processDispatchResult(processedRequest, response, mappedHandler, mv, dispatchException);
}
```

### 6.2 HandlerMapping

**Purpose**: Map request to handler (controller method)

**Implementations**:
- `RequestMappingHandlerMapping` - @RequestMapping annotations
- `BeanNameUrlHandlerMapping` - Bean name as URL
- `SimpleUrlHandlerMapping` - Explicit URL mappings

**How @RequestMapping works**:

1. **Startup**: `RequestMappingHandlerMapping.afterPropertiesSet()`
```java
public void afterPropertiesSet() {
    initHandlerMethods();
}

protected void initHandlerMethods() {
    String[] beanNames = obtainApplicationContext().getBeanNamesForType(Object.class);
    for (String beanName : beanNames) {
        if (!beanName.startsWith(SCOPED_TARGET_NAME_PREFIX)) {
            processCandidateBean(beanName);
        }
    }
}

protected void processCandidateBean(String beanName) {
    Class<?> beanType = obtainApplicationContext().getType(beanName);
    if (beanType != null && isHandler(beanType)) {
        detectHandlerMethods(beanName);
    }
}

protected void detectHandlerMethods(Object handler) {
    Class<?> handlerType = handler.getClass();
    Map<Method, T> methods = MethodIntrospector.selectMethods(handlerType,
        (Method method) -> getMappingForMethod(method, handlerType));
    
    methods.forEach((method, mapping) -> {
        registerHandlerMethod(handler, method, mapping);
    });
}
```

2. **Runtime**: Match request to handler
```java
protected HandlerMethod getHandlerInternal(HttpServletRequest request) {
    String lookupPath = getUrlPathHelper().getLookupPathForRequest(request);
    
    HandlerMethod handlerMethod = lookupHandlerMethod(lookupPath, request);
    return (handlerMethod != null ? handlerMethod.createWithResolvedBean() : null);
}
```

### 6.3 HandlerAdapter

**Purpose**: Execute the handler in a uniform way

**For @RequestMapping**:
- `RequestMappingHandlerAdapter` handles methods
- Resolves method arguments
- Invokes method
- Processes return value

**Method invocation**:
```java
public ModelAndView handle(HttpServletRequest request, 
        HttpServletResponse response, Object handler) {
    return handleInternal(request, response, (HandlerMethod) handler);
}

protected ModelAndView handleInternal(..., HandlerMethod handlerMethod) {
    ModelAndView mav;
    
    // Invoke the method
    mav = invokeHandlerMethod(request, response, handlerMethod);
    
    return mav;
}

protected ModelAndView invokeHandlerMethod(..., HandlerMethod handlerMethod) {
    ServletInvocableHandlerMethod invocableMethod = 
        createInvocableHandlerMethod(handlerMethod);
    
    // Set argument resolvers
    invocableMethod.setHandlerMethodArgumentResolvers(this.argumentResolvers);
    
    // Set return value handlers
    invocableMethod.setHandlerMethodReturnValueHandlers(this.returnValueHandlers);
    
    // Invoke!
    invocableMethod.invokeAndHandle(webRequest, mavContainer);
    
    return getModelAndView(mavContainer, modelFactory, webRequest);
}
```

### 6.4 Argument Resolvers

**Problem**: How to convert HTTP request into method parameters?

```java
@GetMapping("/users/{id}")
public User getUser(
    @PathVariable Long id,
    @RequestParam String name,
    @RequestHeader String auth,
    HttpServletRequest request
) { ... }
```

**Solution**: `HandlerMethodArgumentResolver` implementations:
- `PathVariableMethodArgumentResolver` - @PathVariable
- `RequestParamMethodArgumentResolver` - @RequestParam
- `RequestHeaderMethodArgumentResolver` - @RequestHeader
- `ServletRequestMethodArgumentResolver` - HttpServletRequest
- `RequestResponseBodyMethodProcessor` - @RequestBody

**Resolution process**:
```java
private Object[] getMethodArgumentValues(NativeWebRequest request, 
        ModelAndViewContainer mavContainer, Object... providedArgs) {
    
    MethodParameter[] parameters = getMethodParameters();
    Object[] args = new Object[parameters.length];
    
    for (int i = 0; i < parameters.length; i++) {
        MethodParameter parameter = parameters[i];
        
        // Find resolver for this parameter
        HandlerMethodArgumentResolver resolver = 
            this.resolvers.getArgumentResolver(parameter);
        
        if (resolver == null) {
            throw new IllegalStateException("No suitable resolver");
        }
        
        // Resolve argument
        args[i] = resolver.resolveArgument(parameter, mavContainer, 
            request, this.dataBinderFactory);
    }
    
    return args;
}
```

### 6.5 Exception Handling

**Hierarchy**:
```
Exception thrown in controller
    ↓
HandlerExceptionResolver chain
    ↓
1. ExceptionHandlerExceptionResolver (@ExceptionHandler)
2. ResponseStatusExceptionResolver (@ResponseStatus)
3. DefaultHandlerExceptionResolver (Spring exceptions)
```

**@ExceptionHandler mechanism**:

```java
@ControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<?> handleUserNotFound(UserNotFoundException ex) {
        return ResponseEntity.status(404).body(ex.getMessage());
    }
}
```

**Internal processing** (ExceptionHandlerExceptionResolver):
```java
protected ModelAndView doResolveHandlerMethodException(..., Exception ex) {
    ServletInvocableHandlerMethod exceptionHandlerMethod = 
        getExceptionHandlerMethod(handlerMethod, exception);
    
    if (exceptionHandlerMethod == null) {
        return null;
    }
    
    // Invoke @ExceptionHandler method
    exceptionHandlerMethod.invokeAndHandle(webRequest, mavContainer, exception);
    
    return getModelAndView(mavContainer, modelFactory, webRequest);
}
```

---

## 7. Spring Boot Internals

### 7.1 @SpringBootApplication Breakdown

```java
@SpringBootApplication
=
@SpringBootConfiguration  (=== @Configuration)
+
@EnableAutoConfiguration  (Magic happens here)
+
@ComponentScan
```

### 7.2 Auto-Configuration Mechanism

**The problem**: Too much boilerplate configuration

**The solution**: Conditional auto-configuration

**Key file**: `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`

Example (modern Spring Boot 3.x):
```
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration
org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration
```

**How it works**:

1. **@EnableAutoConfiguration** imports `AutoConfigurationImportSelector`
2. `AutoConfigurationImportSelector.selectImports()` reads imports file
3. Each configuration class is evaluated for `@Conditional` annotations
4. Matching configurations are loaded

**Code** (AutoConfigurationImportSelector):

```java
public String[] selectImports(AnnotationMetadata annotationMetadata) {
    if (!isEnabled(annotationMetadata)) {
        return NO_IMPORTS;
    }
    
    // Load auto-configuration metadata
    AutoConfigurationEntry autoConfigurationEntry = 
        getAutoConfigurationEntry(annotationMetadata);
    
    return StringUtils.toStringArray(autoConfigurationEntry.getConfigurations());
}

protected AutoConfigurationEntry getAutoConfigurationEntry(...) {
    // Load from META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
    List<String> configurations = getCandidateConfigurations(annotationMetadata, attributes);
    
    // Remove duplicates
    configurations = removeDuplicates(configurations);
    
    // Apply exclusions
    Set<String> exclusions = getExclusions(annotationMetadata, attributes);
    configurations.removeAll(exclusions);
    
    // Filter based on @Conditional
    configurations = getConfigurationClassFilter().filter(configurations);
    
    return new AutoConfigurationEntry(configurations, exclusions);
}
```

### 7.3 Conditional Annotations

**@ConditionalOnClass**: Only if class is present
```java
@Configuration
@ConditionalOnClass(DataSource.class)
public class DataSourceAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
```

**Implementation** (OnClassCondition):
```java
public ConditionOutcome getMatchOutcome(...) {
    ClassNameFilter filter = new ClassNameFilter(classLoader);
    List<String> missing = filter.filter(requiredClasses);
    
    if (!missing.isEmpty()) {
        return ConditionOutcome.noMatch("Classes not found: " + missing);
    }
    
    return ConditionOutcome.match();
}
```

**Other conditionals**:
- `@ConditionalOnBean` - Bean exists
- `@ConditionalOnMissingBean` - Bean doesn't exist
- `@ConditionalOnProperty` - Property has value
- `@ConditionalOnWebApplication` - Web application

### 7.4 Startup Sequence

```ascii
main()
    ↓
SpringApplication.run()
    ↓
1. Create SpringApplication
2. Prepare environment
    ↓
3. Create ApplicationContext
    ↓
4. Prepare context
   - Load bean definitions
   - Apply initializers
    ↓
5. Refresh context
   - Bean instantiation
   - Auto-configuration
   - Start embedded server
    ↓
6. Call runners
   - ApplicationRunner
   - CommandLineRunner
    ↓
Application ready
```

**Code** (SpringApplication.run):

```java
public ConfigurableApplicationContext run(String... args) {
    // 1. Start timer
    StopWatch stopWatch = new StopWatch();
    stopWatch.start();
    
    // 2. Create bootstrap context
    DefaultBootstrapContext bootstrapContext = createBootstrapContext();
    
    ConfigurableApplicationContext context = null;
    
    // 3. Prepare environment
    ConfigurableEnvironment environment = prepareEnvironment(listeners, bootstrapContext, ...);
    
    // 4. Create application context
    context = createApplicationContext();
    
    // 5. Prepare context
    prepareContext(bootstrapContext, context, environment, listeners, ...);
    
    // 6. Refresh context
    refreshContext(context);
    
    // 7. Call runners
    callRunners(context, applicationArguments);
    
    stopWatch.stop();
    return context;
}
```

---

## 8. Classpath Scanning & Reflection

### 8.1 Component Scanning Process

**@ComponentScan** → `ClassPathBeanDefinitionScanner`

**Process**:
```
1. Find candidate components
    ↓
2. Read metadata (ASM - no class loading!)
    ↓
3. Evaluate @Conditional
    ↓
4. Register BeanDefinition
```

**Code** (ClassPathScanningCandidateComponentProvider):

```java
public Set<BeanDefinition> findCandidateComponents(String basePackage) {
    String packageSearchPath = "classpath*:" + 
        basePackage.replace('.', '/') + "/**/*.class";
    
    Resource[] resources = resourcePatternResolver.getResources(packageSearchPath);
    
    Set<BeanDefinition> candidates = new LinkedHashSet<>();
    
    for (Resource resource : resources) {
        if (resource.isReadable()) {
            MetadataReader metadataReader = metadataReaderFactory.getMetadataReader(resource);
            
            if (isCandidateComponent(metadataReader)) {
                ScannedGenericBeanDefinition sbd = 
                    new ScannedGenericBeanDefinition(metadataReader);
                candidates.add(sbd);
            }
        }
    }
    
    return candidates;
}

protected boolean isCandidateComponent(MetadataReader metadataReader) {
    for (TypeFilter filter : this.includeFilters) {
        if (filter.match(metadataReader, metadataReaderFactory)) {
            return isConditionMatch(metadataReader);
        }
    }
    return false;
}
```

### 8.2 Metadata Reading with ASM

**Why ASM?**: Avoid class loading overhead

**ASM** (bytecode manipulation library) reads `.class` files directly without loading them into JVM.

**Process**:
```
.class file
    ↓
ASM ClassReader
    ↓
ClassMetadata (annotations, methods, etc.)
    ↓
Used for decisions (skip loading if not needed)
```

**Performance benefit**: Only loads classes that will be instantiated.

---

## 9. Event System

### 9.1 ApplicationEvent

**Package**: `org.springframework.context.event`

```java
// Define event
public class UserRegisteredEvent extends ApplicationEvent {
    private final String username;
    
    public UserRegisteredEvent(Object source, String username) {
        super(source);
        this.username = username;
    }
}

// Publish
@Service
public class UserService {
    @Autowired
    private ApplicationEventPublisher publisher;
    
    public void registerUser(String username) {
        // ... registration logic
        publisher.publishEvent(new UserRegisteredEvent(this, username));
    }
}

// Listen
@Component
public class EmailListener {
    @EventListener
    public void onUserRegistered(UserRegisteredEvent event) {
        sendWelcomeEmail(event.getUsername());
    }
}
```

### 9.2 Event Multicasting

**Implementation** (AbstractApplicationContext):

```java
protected void publishEvent(Object event, @Nullable ResolvableType eventType) {
    ApplicationEvent applicationEvent;
    
    if (event instanceof ApplicationEvent) {
        applicationEvent = (ApplicationEvent) event;
    }
    else {
        applicationEvent = new PayloadApplicationEvent<>(this, event);
    }
    
    // Multicast to listeners
    getApplicationEventMulticaster().multicastEvent(applicationEvent, eventType);
}
```

**SimpleApplicationEventMulticaster**:
```java
public void multicastEvent(ApplicationEvent event, @Nullable ResolvableType eventType) {
    ResolvableType type = (eventType != null ? eventType : resolveDefaultEventType(event));
    Executor executor = getTaskExecutor();
    
    for (ApplicationListener<?> listener : getApplicationListeners(event, type)) {
        if (executor != null) {
            executor.execute(() -> invokeListener(listener, event));  // ASYNC
        }
        else {
            invokeListener(listener, event);  // SYNC
        }
    }
}
```

### 9.3 Sync vs Async

**Synchronous** (default):
- Listeners execute in publisher's thread
- Blocking
- Transactional (same transaction as publisher)

**Asynchronous**:
```java
@Configuration
@EnableAsync
public class AsyncConfig {
    @Bean
    public ApplicationEventMulticaster applicationEventMulticaster() {
        SimpleApplicationEventMulticaster eventMulticaster = 
            new SimpleApplicationEventMulticaster();
        eventMulticaster.setTaskExecutor(new SimpleAsyncTaskExecutor());
        return eventMulticaster;
    }
}
```

Or per-listener:
```java
@Async
@EventListener
public void handleAsync(UserRegisteredEvent event) {
    // Runs in separate thread
}
```

---

## 10. Design Philosophy & Comparisons

### 10.1 Why Spring Avoids "Magic"

**Magic** = Hidden behavior that's hard to debug/understand

**Spring's approach**:
- **Explicit configuration**: You see what's configured (even with auto-configuration)
- **Proxy transparency**: Can access underlying object via `AopContext.currentProxy()`
- **Clear lifecycle**: Well-defined bean lifecycle hooks
- **Debuggable**: Step through framework code

Contrast with some frameworks that use bytecode manipulation invisibly.

### 10.2 Inversion of Control vs Dependency Injection

**IoC (Inversion of Control)**: Broad principle
- Framework controls flow, not your code
- "Don't call us, we'll call you"

**DI (Dependency Injection)**: Specific implementation of IoC
- Framework injects dependencies
- One way to achieve IoC

**Other IoC patterns**: Template Method, Strategy, Observer, etc.

### 10.3 Spring vs Java EE/Jakarta EE CDI

| Feature | Spring | CDI |
|---------|--------|-----|
| Container | Standalone (JAR) | Requires app server |
| Scope | Flexible | Standard + custom |
| AOP | Proxy-based | Interceptors |
| Configuration | Java/Annotation/XML | Annotation-centric |
| Boot time | Fast (optimized) | Slower (full EE scan) |
| Ecosystem | Huge | Standardized but smaller |

**Spring's advantages**:
- More mature
- Better tooling
- Embedded servers
- Non-invasive (works outside containers)

**CDI's advantages**:
- Standard (JSR-365)
- True interceptors (not limited to Spring beans)
- Type-safe

### 10.4 Strengths and Limitations

**Strengths**:
- **Decoupling**: Loose coupling via DI
- **Testability**: Easy to mock dependencies
- **Consistency**: Uniform programming model
- **Integration**: Works with everything
- **Non-invasive**: POJOs

**Limitations**:
- **Proxy limitations**: Self-invocation issues
- **Performance**: Overhead from proxies and reflection
- **Complexity**: Large surface area, steep learning curve
- **Magic auto-configuration**: Can be confusing when things go wrong
- **Annotation proliferation**: Too many annotations

---

## 11. End-to-End Walkthrough

Let's trace a complete flow from **JVM startup** to **web request handling**.

### Scenario: Spring Boot REST API

```java
@SpringBootApplication
public class MyApp {
    public static void main(String[] args) {
        SpringApplication.run(MyApp.class, args);
    }
}

@RestController
public class UserController {
    @Autowired
    private UserService userService;
    
    @GetMapping("/users/{id}")
    @Transactional
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
}

@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;
    
    public User findById(Long id) {
        return userRepository.findById(id).orElseThrow();
    }
}
```

### Timeline:

**T=0ms: JVM starts**
```
1. main() invoked
2. SpringApplication.run() begins
```

**T=50ms: Bootstrap**
```
3. Load spring.factories (legacy) / AutoConfiguration.imports
4. Create ApplicationContext (AnnotationConfigServletWebServerApplicationContext)
5. Register @Configuration classes
```

**T=100ms: Context Refresh**
```
6. invokeBeanFactoryPostProcessors()
   - ConfigurationClassPostProcessor scans @ComponentScan
   - Finds UserController, UserService
   - Creates BeanDefinitions

7. registerBeanPostProcessors()
   - AutowiredAnnotationBeanPostProcessor
   - CommonAnnotationBeanPostProcessor
   - AbstractAutoProxyCreator (for AOP/Transactions)

8. initMessageSource(), initApplicationEventMulticaster()

9. onRefresh() → Start embedded Tomcat
```

**T=200ms: Bean Creation**
```
10. finishBeanFactoryInitialization()
    - Pre-instantiate singletons
    
11. Create UserRepository (assume JPA):
    - Instantiate proxy
    - No dependencies
    - Add to singleton cache

12. Create UserService:
    - Instantiate UserService
    - populateBean() → inject UserRepository
    - initializeBean():
        * No aware interfaces
        * BeanPostProcessor.postProcessBeforeInitialization()
        * No @PostConstruct
        * BeanPostProcessor.postProcessAfterInitialization()
            → AbstractAutoProxyCreator checks
            → No @Transactional on class, skip proxy
    - Add to singleton cache

13. Create UserController:
    - Instantiate UserController
    - populateBean() → inject UserService
    - initializeBean():
        * BeanPostProcessor.postProcessAfterInitialization()
            → AbstractAutoProxyCreator wraps with @Transactional proxy
    - Add to singleton cache
    
14. RequestMappingHandlerMapping.afterPropertiesSet()
    - Detect @GetMapping("/users/{id}")
    - Register handler method
```

**T=300ms: Application Ready**
```
15. finishRefresh()
    - Publish ContextRefreshedEvent
    - Start Lifecycle beans
    
16. Tomcat listening on port 8080
```

**T=500ms: HTTP GET /users/123**
```
17. Tomcat receives request
18. DispatcherServlet.doDispatch()
    
19. HandlerMapping lookup:
    - RequestMappingHandlerMapping finds UserController.getUser()
    - Returns HandlerExecutionChain (includes interceptors)
    
20. Get HandlerAdapter:
    - RequestMappingHandlerAdapter
    
21. Execute handler:
    a. Resolve arguments:
       - PathVariableMethodArgumentResolver extracts id=123
       
    b. Invoke method:
       - Proxy intercepts call (CGLIB or JDK Dynamic Proxy)
       
    c. TransactionInterceptor:
       - getTransaction() → starts new transaction
       - Bind transaction to ThreadLocal
       
    d. Actual method execution:
       - userService.findById(123)
       - userService is also a proxy (NO! We didn't add @Transactional)
       - Direct call to userRepository.findById()
       - JPA executes SELECT query
       - Returns User object
       
    e. Transaction commit:
       - TransactionInterceptor.commitTransactionAfterReturning()
       - DataSourceTransactionManager.commit()
       
22. Process return value:
    - RequestResponseBodyMethodProcessor
    - Jackson converts User → JSON
    
23. Write response:
    - HTTP 200
    - Content-Type: application/json
    - Body: {"id":123,"name":"John"}
```

**T=510ms: Request complete**

---

## Mental Model Summary

Think of Spring as **layers**:

```
┌─────────────────────────────────────────┐
│         Application Layer               │
│  (@Controller, @Service, @Repository)   │
└─────────────────────────────────────────┘
            ↑↓ (proxies)
┌─────────────────────────────────────────┐
│         AOP Layer                       │
│  (TransactionInterceptor, etc.)         │
└─────────────────────────────────────────┘
            ↑↓ (BeanPostProcessors)
┌─────────────────────────────────────────┐
│         Bean Lifecycle Layer            │
│  (Instantiation, DI, Initialization)    │
└─────────────────────────────────────────┘
            ↑↓ (BeanFactory)
┌─────────────────────────────────────────┐
│         Core Container                  │
│  (BeanDefinitions, Singleton Cache)     │
└─────────────────────────────────────────┘
            ↑↓
┌─────────────────────────────────────────┐
│         Infrastructure                  │
│  (ClassLoader, Reflection, ASM)         │
└─────────────────────────────────────────┘
```

### Key Takeaways

1. **Everything is a bean** - managed objects in the container
2. **BeanDefinition** = blueprint, **Bean** = instance
3. **BeanPostProcessor** = extension point for customization
4. **Proxies** = how AOP/Transactions work (method interception)
5. **Three-level cache** = circular dependency resolution
6. **Auto-configuration** = conditional bean registration based on classpath
7. **DispatcherServlet** = front controller orchestrating web requests

Understanding these fundamentals allows you to:
- Debug Spring issues effectively
- Extend Spring with custom behavior
- Make informed architectural decisions
- Contribute to Spring Framework

This is the knowledge expected of a Spring Framework core contributor. Every design decision has trade-offs, and Spring chose pragmatism (proxy-based AOP, conventions, ease of use) over purity (full AOP, compile-time wiring).

---

## Additional Resources

### Key Classes to Study

**Core Container**:
- `org.springframework.beans.factory.support.DefaultListableBeanFactory`
- `org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory`
- `org.springframework.beans.factory.support.AbstractBeanFactory`
- `org.springframework.beans.factory.support.DefaultSingletonBeanRegistry`

**AOP**:
- `org.springframework.aop.framework.autoproxy.AbstractAutoProxyCreator`
- `org.springframework.aop.framework.JdkDynamicAopProxy`
- `org.springframework.aop.framework.CglibAopProxy`

**Transactions**:
- `org.springframework.transaction.interceptor.TransactionInterceptor`
- `org.springframework.transaction.support.AbstractPlatformTransactionManager`

**MVC**:
- `org.springframework.web.servlet.DispatcherServlet`
- `org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerMapping`
- `org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter`

**Boot**:
- `org.springframework.boot.SpringApplication`
- `org.springframework.boot.autoconfigure.AutoConfigurationImportSelector`

### Common Misconceptions

1. **"Spring uses reflection everywhere"** - Not true. ASM reads metadata, reflection only for actual invocation
2. **"@Transactional works everywhere"** - Only on Spring-managed beans, only public methods (by default)
3. **"Circular dependencies are bad"** - Spring handles them, but indicates design issues
4. **"ApplicationContext is just BeanFactory++"** - It's a complete application environment
5. **"Spring Boot is magic"** - It's just conditional auto-configuration, fully transparent

---

**End of Guide**

This comprehensive guide covers Spring Framework internals from the perspective of a core contributor. Use it as a reference when debugging, extending, or contributing to Spring Framework.
