# Spring Security Architecture Mastery Guide

**Target Audience:** Senior Java Engineers & Security Architects  
**Level:** Production-Grade Deep Dive  
**Focus:** Internal Design, Extensibility, Security Trade-offs, Enterprise Usage

---

## Table of Contents

1. [The Foundational Architectural Decision](#layer-0-the-foundational-architectural-decision)
2. [Part 1: The Filter Chain Architecture](#part-1-the-filter-chain-architecture)
   - [FilterChainProxy - The Conductor](#11-filterchainproxy---the-conductor)
   - [SecurityFilterChain - The Route Table](#12-securityfilterchain---the-route-table)
   - [The 15 Core Security Filters](#13-the-15-core-security-filters-and-why-theyre-ordered)
3. [Part 2: Authentication Architecture](#part-2-authentication-architecture)
   - [Authentication Interface](#21-the-core-abstraction-authentication-interface)
   - [AuthenticationManager](#22-authenticationmanager---the-authentication-engine)

---

## LAYER 0: The Foundational Architectural Decision

Before diving into filters and authentication, you need to understand **the single most important design choice** that shapes everything in Spring Security:

### 🔥 Core Insight: Spring Security is a Servlet Filter Chain, Not Spring MVC

**The Problem:**
- Spring MVC operates at the `DispatcherServlet` level (too late for security)
- Security must intercept requests BEFORE they reach application code
- Must work with ANY servlet-based framework (Struts, JSF, raw servlets), not just Spring MVC

**The Architectural Decision:**
Spring Security hooks into the **Servlet Filter chain** via `DelegatingFilterProxy`, establishing a security boundary at the servlet container level.

```
HTTP Request
    ↓
[Servlet Container]
    ↓
DelegatingFilterProxy (servlet filter) ← Registered in web.xml or ServletContainerInitializer
    ↓
FilterChainProxy (Spring bean) ← The bridge
    ↓
SecurityFilterChain (Spring Security's internal chain)
    ↓
[12-15 Security Filters] ← Authentication, Authorization, CSRF, etc.
    ↓
DispatcherServlet (Spring MVC) ← Application code finally executes
```

**Why This Matters:**
- Security decisions happen BEFORE framework routing
- Can protect non-Spring endpoints
- Decoupled from Spring MVC lifecycle
- Thread-bound security context established early

---

## PART 1: THE FILTER CHAIN ARCHITECTURE (The Foundation)

### 1.1 FilterChainProxy - The Conductor

**Source:** `web/src/main/java/org/springframework/security/web/FilterChainProxy.java`

**Responsibility:**
- Single entry point for all Spring Security processing
- Manages multiple `SecurityFilterChain` instances (pattern-based routing)
- Applies `HttpFirewall` (request validation/sanitization)
- Ensures `SecurityContext` cleanup after request processing

**Critical Design Patterns:**

1. **Chain of Responsibility** - Delegates to matching SecurityFilterChain
2. **Decorator** - Wraps servlet FilterChain with VirtualFilterChain
3. **Strategy** - HttpFirewall, RequestRejectedHandler are pluggable

**Request Flow (Line-by-Line):**

```java
// Line 192-211: The doFilter entry point
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) {
    boolean clearContext = request.getAttribute(FILTER_APPLIED) == null;
    if (!clearContext) {
        doFilterInternal(request, response, chain); // Already processed, skip
        return;
    }
    try {
        request.setAttribute(FILTER_APPLIED, Boolean.TRUE); // ← Prevents double-processing
        doFilterInternal(request, response, chain);
    }
    catch (Exception ex) {
        // Handle RequestRejectedException from firewall
    }
    finally {
        this.securityContextHolderStrategy.clearContext(); // ← CRITICAL: ThreadLocal cleanup
        request.removeAttribute(FILTER_APPLIED);
    }
}
```

**🔥 What Juniors Miss:**
- They think `FilterChainProxy` **IS** the security filter chain. **WRONG.**
- It's the **dispatcher** that selects which chain to execute based on RequestMatcher
- The `FILTER_APPLIED` attribute prevents re-entrant processing (e.g., forwards/includes)

**🔥 What Seniors Notice:**
- **Line 208:** `securityContextHolderStrategy.clearContext()` happens in `finally` block
  - This is why ThreadLocal leaks are rare in Spring Security
  - But fails in async scenarios (more on this later)
- **Line 215:** `FirewalledRequest` wraps the original request
  - Normalizes path handling (prevents path traversal attacks)
  - Consistent view of servletPath, pathInfo

**Architecture Decision:**
> **Why not just use multiple Filter registrations?**
> - Filter ordering in web.xml is fragile and deployment-descriptor specific
> - Cannot dynamically compose filter chains per URL pattern
> - No lifecycle management by Spring IoC
> - Cannot share state/strategy across filters easily

---

### 1.2 SecurityFilterChain - The Route Table

**Source:** `web/src/main/java/org/springframework/security/web/SecurityFilterChain.java`

**Concept:**
A `SecurityFilterChain` is a **pattern-matched set of security filters**.

```java
public interface SecurityFilterChain {
    boolean matches(HttpServletRequest request); // ← Pattern matching (AntMatcher, MvcMatcher, etc.)
    List<Filter> getFilters();                   // ← The actual security filters to apply
}
```

**Typical Configuration:**

```java
@Bean
public SecurityFilterChain apiSecurityFilterChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/api/**")  // ← RequestMatcher: matches only /api/** requests
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
        .oauth2ResourceServer(OAuth2ResourceServerConfigurer::jwt);
    return http.build(); // ← Returns DefaultSecurityFilterChain
}

@Bean
public SecurityFilterChain webSecurityFilterChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/**")      // ← Catch-all for everything else
        .authorizeHttpRequests(auth -> auth.anyRequest().permitAll())
        .formLogin(Customizer.withDefaults());
    return http.build();
}
```

**🔥 Critical Production Insight:**
The **ORDER MATTERS**. FilterChainProxy iterates `filterChains` in order.

```
Request: /api/users
    ↓
Check SecurityFilterChain[0] → matches("/api/**") → YES → apply OAuth2 filters
    ↓
(Remaining chains never evaluated)
```

**Common Anti-Pattern:**
```java
// ❌ WRONG: Broad pattern first
@Bean @Order(1)
SecurityFilterChain catchAll(HttpSecurity http) { 
    http.securityMatcher("/**"); // ← Matches EVERYTHING
    return http.build();
}

@Bean @Order(2)
SecurityFilterChain api(HttpSecurity http) { 
    http.securityMatcher("/api/**"); // ← NEVER REACHED
    return http.build();
}
```

**Fix:** Use `@Order` or `@Bean` declaration order (Spring 6+):

```java
@Bean @Order(1) // ← Most specific first
SecurityFilterChain api(HttpSecurity http) { ... }

@Bean @Order(2) // ← Broad catch-all last
SecurityFilterChain web(HttpSecurity http) { ... }
```

---

### 1.3 The 15 Core Security Filters (And Why They're Ordered)

**Source:** `config/src/main/java/org/springframework/security/config/annotation/web/builders/FilterOrderRegistration.java`

This is where Spring Security's genius (and complexity) lives. Each filter has a **specific responsibility** and **depends on filters before it**.

```
REQUEST → [Servlet Container Filter Chain]
              ↓
    ┌─────────────────────────────────────────────────────────────┐
    │ FilterChainProxy (Spring Security Entry Point)              │
    └─────────────────────────────────────────────────────────────┘
              ↓
    ┌─────────────────────────────────────────────────────────────┐
    │ SecurityFilterChain (Matched by RequestMatcher)             │
    └─────────────────────────────────────────────────────────────┘
              ↓
    ╔═════════════════════════════════════════════════════════════╗
    ║ THE CRITICAL FILTER ORDER (Lines 73-125)                    ║
    ╚═════════════════════════════════════════════════════════════╝

    [100] DisableEncodeUrlFilter
          └─ Prevents session ID in URL (security best practice)

    [200] ForceEagerSessionCreationFilter
          └─ Creates session early (for stateful apps)

    [400] HttpsRedirectFilter
          └─ Forces HTTPS before processing security

    [500] WebAsyncManagerIntegrationFilter ← CRITICAL
          └─ Copies SecurityContext to async threads
          └─ Why? Spring MVC async controllers need security context

    [600] SecurityContextHolderFilter ← THE MOST IMPORTANT FILTER
          └─ Loads SecurityContext from SecurityContextRepository
          └─ This is where authentication persistence happens
          └─ Sets SecurityContextHolder.setContext(context)

    [800] HeaderWriterFilter
          └─ Adds security headers (X-Frame-Options, CSP, etc.)

    [900] CorsFilter
          └─ CORS preflight handling BEFORE authentication

    [1000] CsrfFilter ← CRITICAL FOR STATE-CHANGING OPS
          └─ Validates CSRF token for POST/PUT/DELETE
          └─ Must run AFTER SecurityContext is loaded

    [1100] LogoutFilter
          └─ Intercepts logout URL, clears SecurityContext

    [1700] UsernamePasswordAuthenticationFilter
          └─ Processes login form submission
          └─ Creates Authentication object
          └─ Delegates to AuthenticationManager

    [2100] DefaultLoginPageGeneratingFilter
          └─ Generates /login page HTML (dev convenience)

    [3100] DigestAuthenticationFilter
    [3200] BearerTokenAuthenticationFilter ← OAuth2/JWT
    [3300] BasicAuthenticationFilter
          └─ All authentication filters here

    [4100] RequestCacheAwareFilter
          └─ Restores original request after authentication

    [4200] SecurityContextHolderAwareRequestFilter
          └─ Wraps HttpServletRequest with security-aware methods
          └─ request.isUserInRole(), request.getUserPrincipal()

    [4600] RememberMeAuthenticationFilter
          └─ Auto-login via cookie

    [4700] AnonymousAuthenticationFilter ← SUBTLE BUT CRITICAL
          └─ If no authentication exists, creates AnonymousAuthenticationToken
          └─ This is why SecurityContext is NEVER null

    [5100] SessionManagementFilter
          └─ Session fixation protection, concurrent session control

    [5200] ExceptionTranslationFilter ← SECOND MOST IMPORTANT
          └─ Catches AccessDeniedException, AuthenticationException
          └─ Starts authentication process (redirect to login)
          └─ Must run BEFORE authorization filters

    [5300] AuthorizationFilter ← THE FINAL GATEKEEPER
          └─ Enforces access control rules
          └─ Uses AuthorizationManager
          └─ Throws AccessDeniedException if denied

    [5400] SwitchUserFilter
          └─ User impersonation for admins

              ↓
    [DispatcherServlet - Your Application Code]
```

---

## 🔥 CRITICAL ARCHITECTURAL INSIGHTS

### Insight #1: SecurityContextHolderFilter vs SecurityContextPersistenceFilter

**Historical Context:**
- **Old (pre-5.7):** `SecurityContextPersistenceFilter` loaded AND saved context
- **New (5.7+):** `SecurityContextHolderFilter` only loads, `SecurityContextRepository` saves explicitly

**Why the change?**

```java
// OLD APPROACH (SecurityContextPersistenceFilter)
// Problem: Context was saved on EVERY request, even for stateless APIs
chain.doFilter(request, response);
// ... finally block ALWAYS saves to session, even if you don't want sessions

// NEW APPROACH (SecurityContextHolderFilter + explicit save)
Authentication auth = authenticationManager.authenticate(token);
SecurityContext context = securityContextHolderStrategy.createEmptyContext();
context.setAuthentication(auth);
securityContextHolderStrategy.setContext(context);
securityContextRepository.saveContext(context, request, response); // ← Explicit
```

**Production Implication:**
- **Stateless JWT APIs:** Don't configure `SecurityContextRepository` at all
- **Session-based apps:** Use `HttpSessionSecurityContextRepository`
- **Mixed:** Use `DelegatingSecurityContextRepository` with conditional logic

**What Seniors Notice:**
- Line 600 (SecurityContextHolderFilter) loads context into ThreadLocal
- Line 1700+ (authentication filters) authenticate and CREATE new context
- No filter automatically persists—you must explicitly save or configure `SecurityContextConfigurer`

---

### Insight #2: AnonymousAuthenticationFilter - The Null Object Pattern

**The Problem:**
```java
// Without anonymous auth
SecurityContext context = SecurityContextHolder.getContext();
Authentication auth = context.getAuthentication(); // ← Could be NULL
if (auth == null) {
    // Handle unauthenticated state
}
if (auth != null && auth.isAuthenticated()) {
    // Handle authenticated state
}
// Lots of null checks everywhere
```

**The Solution:**
```java
// With AnonymousAuthenticationFilter (Line 4700)
// If no authentication exists after all auth filters, creates:
AnonymousAuthenticationToken("anonymousUser", "ROLE_ANONYMOUS")

// Now authorization code can treat ALL requests uniformly
@PreAuthorize("hasRole('USER')") // ← Works for anonymous too (just denies)
public void securedMethod() { }
```

**Design Pattern:** **Null Object Pattern**
- Anonymous user is a first-class authentication object
- Simplifies authorization logic (no null checks)
- Still distinguishes authenticated vs. anonymous via `isAuthenticated()`

---

### Insight #3: ExceptionTranslationFilter - The Circuit Breaker

**Source:** `web/src/main/java/org/springframework/security/web/access/ExceptionTranslationFilter.java`

This filter is **the reason** Spring Security "works" without you understanding it.

**The Exception Translation Pattern:**

```java
// Line 125-150: The magic
public void doFilter(HttpServletRequest request, HttpServletResponse response, FilterChain chain) {
    try {
        chain.doFilter(request, response); // ← Execute remaining filters + controller
    }
    catch (Exception ex) {
        // Extract Spring Security exceptions from nested stack trace
        Throwable[] causeChain = throwableAnalyzer.determineCauseChain(ex);
        
        RuntimeException securityException = 
            (AuthenticationException) throwableAnalyzer.getFirstThrowableOfType(...);
        
        if (securityException == null) {
            securityException = (AccessDeniedException) throwableAnalyzer.getFirstThrowableOfType(...);
        }
        
        if (securityException == null) {
            rethrow(ex); // Not our problem
        }
        
        handleSpringSecurityException(request, response, chain, securityException);
    }
}

// Line 189-211: The routing logic
private void handleAccessDeniedException(..., AccessDeniedException exception) {
    Authentication authentication = securityContextHolderStrategy.getContext().getAuthentication();
    boolean isAnonymous = authenticationTrustResolver.isAnonymous(authentication);
    
    if (isAnonymous || authenticationTrustResolver.isRememberMe(authentication)) {
        // User is not fully authenticated → Treat as AuthenticationException
        sendStartAuthentication(request, response, chain, 
            new InsufficientAuthenticationException(...));
    }
    else {
        // User IS authenticated but lacks permission → 403 Forbidden
        accessDeniedHandler.handle(request, response, exception);
    }
}

// Line 215-222: Start authentication flow
protected void sendStartAuthentication(...) {
    // Clear security context (invalidate bad auth)
    SecurityContext context = securityContextHolderStrategy.createEmptyContext();
    securityContextHolderStrategy.setContext(context);
    
    // Save original request (for post-login redirect)
    requestCache.saveRequest(request, response);
    
    // Redirect to login (or return 401 for APIs)
    authenticationEntryPoint.commence(request, response, reason);
}
```

**🔥 The Genius Design Decision:**

This filter sits at **position 5200**, right BEFORE `AuthorizationFilter` (5300).

**Flow:**
```
Request → ... → AuthorizationFilter throws AccessDeniedException
                         ↑
                    (exception bubbles up)
                         ↓
       ExceptionTranslationFilter catches it
                         ↓
        ┌────────────────┴────────────────┐
        │                                 │
    Anonymous user               Authenticated user
        │                                 │
        ↓                                 ↓
  Redirect to login            403 Forbidden page
  (AuthenticationEntryPoint)   (AccessDeniedHandler)
```

**What Juniors Miss:**
- They think you need to manually redirect to login. **NO.** This filter does it automatically.
- They don't realize `AccessDeniedException` can mean "not authenticated" (anonymous user)
  OR "authenticated but no permission" (fully authenticated user)

**What Seniors Notice:**
- **Line 217:** Clears SecurityContext before starting authentication
  - Prevents session fixation attacks
  - Forces fresh authentication
- **Line 220:** `requestCache.saveRequest()` enables "redirect to original URL after login"
  - This is why you land on `/dashboard` after logging in from `/dashboard`
- **Line 143:** `response.isCommitted()` check
  - If response headers already sent, can't redirect—throws ServletException
  - Common in async scenarios or custom filters that write early

---

## PART 2: AUTHENTICATION ARCHITECTURE

### 2.1 The Core Abstraction: Authentication Interface

**Source:** `core/src/main/java/org/springframework/security/core/Authentication.java`

**🔥 The Authentication Contract:**

```java
public interface Authentication extends Principal, Serializable {
    
    Collection<? extends GrantedAuthority> getAuthorities(); // ← Roles/permissions
    Object getCredentials();    // ← Password, token, etc. (often erased after auth)
    Object getDetails();        // ← IP address, session ID, etc.
    Object getPrincipal();      // ← Usually UserDetails or username
    
    boolean isAuthenticated();  // ← THE CRITICAL FLAG
    void setAuthenticated(boolean isAuthenticated); // ← Used by AuthenticationManager
}
```

**🔥 The Two-Phase Authentication Protocol:**

Spring Security has a **genius dual-use pattern**:

```
Phase 1: UNAUTHENTICATED Authentication
┌────────────────────────────────────────────────────────┐
│ UsernamePasswordAuthenticationToken                    │
│   principal: "john"                                    │
│   credentials: "password123"                           │
│   authorities: []                                      │
│   authenticated: FALSE ← Not trusted yet               │
└────────────────────────────────────────────────────────┘
                    ↓
         (Pass to AuthenticationManager)
                    ↓
┌────────────────────────────────────────────────────────┐
│ AuthenticationManager validates credentials            │
│   - Loads user from UserDetailsService                │
│   - Checks password with PasswordEncoder               │
│   - Verifies account not locked/expired                │
└────────────────────────────────────────────────────────┘
                    ↓
Phase 2: AUTHENTICATED Authentication
┌────────────────────────────────────────────────────────┐
│ UsernamePasswordAuthenticationToken                    │
│   principal: UserDetails(username="john", ...)         │
│   credentials: null ← ERASED for security             │
│   authorities: [ROLE_USER, ROLE_ADMIN]                │
│   authenticated: TRUE ← Trusted by framework           │
└────────────────────────────────────────────────────────┘
```

**What Juniors Miss:**
They create custom `Authentication` objects and set `authenticated = true` directly:

```java
// ❌ ANTI-PATTERN - Bypasses security checks
Authentication auth = new UsernamePasswordAuthenticationToken("admin", null, 
    Collections.singletonList(new SimpleGrantedAuthority("ROLE_ADMIN")));
auth.setAuthenticated(true); // ← You just made yourself admin without validation!
SecurityContextHolder.getContext().setAuthentication(auth);
```

**What Seniors Do:**
```java
// ✅ CORRECT - Goes through AuthenticationManager
Authentication unauthenticated = 
    UsernamePasswordAuthenticationToken.unauthenticated("john", "password123");

Authentication authenticated = authenticationManager.authenticate(unauthenticated);
// ↑ This validates credentials, loads authorities, sets authenticated=true

SecurityContext context = SecurityContextHolder.createEmptyContext();
context.setAuthentication(authenticated);
SecurityContextHolder.setContext(context);
```

---

### 2.2 AuthenticationManager - The Authentication Engine

**Source:** `core/src/main/java/org/springframework/security/authentication/AuthenticationManager.java`

**🔥 The Contract:**

```java
@FunctionalInterface
public interface AuthenticationManager {
    Authentication authenticate(Authentication authentication) throws AuthenticationException;
}
```

**Simple, right? But look at the Javadoc:**

**The Authentication Contract:**
1. **DisabledException** → Account disabled
2. **LockedException** → Account locked (e.g., after failed attempts)
3. **BadCredentialsException** → Wrong password
4. **Order matters:** Test account status BEFORE credentials (don't leak info)

---

### 2.3 ProviderManager - The Authentication Dispatcher

**Source:** `core/src/main/java/org/springframework/security/authentication/ProviderManager.java`

**Concept:**
`ProviderManager` is NOT the authenticator—it's a **dispatcher** that delegates to multiple `AuthenticationProvider` strategies.

```
ProviderManager
    ├── DaoAuthenticationProvider (username/password from database)
    ├── LdapAuthenticationProvider (LDAP directory)
    ├── JwtAuthenticationProvider (JWT tokens)
    └── Parent ProviderManager (fallback)
```

**The Authentication Flow (Lines 173-247):**

```java
public Authentication authenticate(Authentication authentication) throws AuthenticationException {
    Class<? extends Authentication> toTest = authentication.getClass();
    AuthenticationException lastException = null;
    Authentication result = null;
    
    // Phase 1: Try each provider in sequence
    for (AuthenticationProvider provider : getProviders()) {
        if (!provider.supports(toTest)) { // ← Provider can handle this auth type?
            continue; // Skip
        }
        
        try {
            result = provider.authenticate(authentication);
            if (result != null) {
                copyDetails(authentication, result);
                break; // ← First success wins, stop trying
            }
        }
        catch (AccountStatusException ex) {
            // Account disabled/locked/expired
            throw ex; // ← IMMEDIATE FAILURE, don't try other providers
        }
        catch (InternalAuthenticationServiceException ex) {
            // Service error (DB down, etc.)
            throw ex; // ← IMMEDIATE FAILURE
        }
        catch (AuthenticationException ex) {
            // Bad credentials, continue to next provider
            lastException = ex;
        }
    }
    
    // Phase 2: If no provider worked, try parent
    if (result == null && this.parent != null) {
        try {
            result = this.parent.authenticate(authentication);
        }
        catch (AuthenticationException ex) {
            lastException = ex;
        }
    }
    
    // Phase 3: Post-processing
    if (result != null) {
        if (this.eraseCredentialsAfterAuthentication) {
            ((CredentialsContainer) result).eraseCredentials(); // ← Remove password
        }
        this.eventPublisher.publishAuthenticationSuccess(result);
        return result;
    }
    
    // Phase 4: Total failure
    if (lastException == null) {
        lastException = new ProviderNotFoundException(...);
    }
    throw prepareException(lastException, authentication);
}
```

---

## 🔥 CRITICAL DESIGN PATTERNS & DECISIONS

### Pattern 1: Chain of Responsibility with Early Exit

**Lines 191-212:**
- Each provider is tried sequentially
- **First successful authentication wins** (no further providers tried)
- `BadCredentialsException` → Try next provider
- `AccountStatusException` → **STOP IMMEDIATELY**

**Why?**
```java
// Scenario: User "admin" exists in DB but is DISABLED
DaoAuthenticationProvider throws AccountStatusException("Account disabled")
    ↓
❌ DON'T try LdapAuthenticationProvider 
    (Might have different "admin" that's enabled)
    ↓
✅ Throw immediately (security requirement)
```

**What Juniors Miss:**
They think all providers are tried and "best result" is chosen. **NO.**
First success OR first AccountStatusException wins.

---

### Pattern 2: Parent Delegation (Composite Pattern)

**Lines 214-226:**
```java
if (result == null && this.parent != null) {
    result = this.parent.authenticate(authentication);
}
```

**Use Case: Global + Local Authentication**

```java
@Configuration
public class SecurityConfig {
    
    @Bean
    public AuthenticationManager authenticationManager() {
        // Parent: Global authentication (LDAP, OAuth2, etc.)
        ProviderManager parent = new ProviderManager(
            ldapAuthenticationProvider(),
            oauth2AuthenticationProvider()
        );
        
        // Child: Local authentication (database)
        ProviderManager local = new ProviderManager(
            daoAuthenticationProvider(),
            parent // ← Fallback to parent if local fails
        );
        
        return local;
    }
}
```

**Flow:**
```
User "john" attempts login
    ↓
Try DaoAuthenticationProvider (local DB)
    ↓ (not found)
Try parent → LdapAuthenticationProvider
    ↓ (success)
Return LDAP authentication
```

---

### Pattern 3: Credentials Erasure (Security by Design)

**Lines 238-242:**
```java
if (this.eraseCredentialsAfterAuthentication && (result instanceof CredentialsContainer)) {
    ((CredentialsContainer) result).eraseCredentials();
}
```

**Why?**
```java
// BEFORE erasure
Authentication auth = ...;
auth.getCredentials(); // → "password123" (SENSITIVE!)

// Stored in SecurityContext (ThreadLocal, session, logs, etc.)
// Risk: Password leaked via logs, debugging, serialization

// AFTER erasure
auth.getCredentials(); // → null
```

**What Seniors Notice:**
- Password only needed DURING authentication
- After success, only need `principal` and `authorities`
- `CredentialsContainer.eraseCredentials()` sets password to `null`
- **Prevents accidental password leakage** in logs, sessions, or debugging

**Trade-off:**
- Can't re-authenticate without asking for password again
- But that's the correct behavior for security

---

---

## PART 3: THE COMPLETE AUTHENTICATION FLOW (Filter → Provider → UserDetails)

Now we connect all the pieces to show how a login request actually flows through Spring Security.

### 3.1 AuthenticationProvider - The Authentication Strategy

**Source:** `core/src/main/java/org/springframework/security/authentication/AuthenticationProvider.java`

```java
public interface AuthenticationProvider {
    
    // Returns authenticated token, or null if provider can't handle this authentication type
    @Nullable Authentication authenticate(Authentication authentication) throws AuthenticationException;
    
    // Can this provider handle this Authentication subclass?
    boolean supports(Class<?> authentication);
}
```

**🔥 The Critical Contract:**

**Line 40:** Provider can return `null` even if `supports()` returned `true`
- This allows providers to "pass" if they can't definitively authenticate
- Example: LDAP provider supports UsernamePasswordAuthenticationToken but user not found in LDAP → return null → try next provider

**What Juniors Miss:**
```java
// They think supports() == guaranteed to authenticate
public class MyProvider implements AuthenticationProvider {
    public boolean supports(Class<?> auth) {
        return UsernamePasswordAuthenticationToken.class.isAssignableFrom(auth);
    }
    
    public Authentication authenticate(Authentication auth) {
        // ❌ WRONG: Throws exception if user not in MY database
        throw new UsernameNotFoundException("Not found");
        
        // ✅ CORRECT: Return null if this provider can't handle it
        return null; // Let another provider try
    }
}
```

---

### 3.2 AbstractUserDetailsAuthenticationProvider - The Template Method

**Source:** `core/src/main/java/org/springframework/security/authentication/dao/AbstractUserDetailsAuthenticationProvider.java`

This is a **Template Method** pattern masterpiece. Let's dissect the flow:

```java
// Line 147-203: The complete authentication algorithm
public Authentication authenticate(Authentication authentication) throws AuthenticationException {
    String username = determineUsername(authentication);
    boolean cacheWasUsed = true;
    
    // Step 1: Try cache first (performance optimization)
    UserDetails user = this.userCache.getUserFromCache(username);
    
    if (user == null) {
        cacheWasUsed = false;
        try {
            // Step 2: Load user from database/LDAP/etc (TEMPLATE METHOD)
            user = retrieveUser(username, (UsernamePasswordAuthenticationToken) authentication);
        }
        catch (UsernameNotFoundException ex) {
            logger.debug(LogMessage.format("Failed to find user '%s'", username));
            
            // Security: Don't leak "user exists" vs "wrong password"
            if (!this.hideUserNotFoundExceptions) {
                throw ex;
            }
            throw new BadCredentialsException("Bad credentials", ex); // ← Generic error
        }
    }
    
    try {
        // Step 3: PRE-authentication checks (account enabled, not locked, not expired)
        this.preAuthenticationChecks.check(user);
        
        // Step 4: Validate credentials (TEMPLATE METHOD - password check)
        additionalAuthenticationChecks(user, (UsernamePasswordAuthenticationToken) authentication);
    }
    catch (AuthenticationException ex) {
        if (!cacheWasUsed) {
            throw ex; // Fresh data, definitely failed
        }
        
        // Cache might be stale - try again with fresh data
        cacheWasUsed = false;
        user = retrieveUser(username, (UsernamePasswordAuthenticationToken) authentication);
        this.preAuthenticationChecks.check(user);
        additionalAuthenticationChecks(user, (UsernamePasswordAuthenticationToken) authentication);
    }
    
    // Step 5: POST-authentication checks (password not expired)
    this.postAuthenticationChecks.check(user);
    
    // Step 6: Update cache
    if (!cacheWasUsed) {
        this.userCache.putUserInCache(user);
    }
    
    // Step 7: Create authenticated token
    Object principalToReturn = user;
    if (this.forcePrincipalAsString) {
        principalToReturn = user.getUsername();
    }
    return createSuccessAuthentication(principalToReturn, authentication, user);
}
```

**🔥 Critical Design Decisions:**

#### **Decision #1: Cache-with-Revalidation (Lines 161-183)**

```
User in cache?
    ↓ YES
Try validation with cached data
    ↓ FAIL (e.g., password changed)
Fetch fresh data from database
    ↓
Try validation again
    ↓ STILL FAIL
Throw exception
```

**Why?**
- Cache improves performance for stateless apps (JWT validation, etc.)
- But credentials might change (password reset)
- Two-phase approach: trust cache, but revalidate on failure

**What Seniors Notice:**
- Lines 175-182: Cache invalidation on auth failure
- This is why `UserCache` is rarely used in modern apps (session-based apps already cache via SecurityContext in session)

#### **Decision #2: Pre vs. Post Authentication Checks (Lines 169, 185)**

```java
// PRE-authentication checks (BEFORE password validation)
this.preAuthenticationChecks.check(user);
// - Account enabled?
// - Account not locked?
// - Account not expired?

// Password validation
additionalAuthenticationChecks(user, authentication);

// POST-authentication checks (AFTER password validation)
this.postAuthenticationChecks.check(user);
// - Password not expired?
```

**Why separate?**
- **Security requirement:** Check account status BEFORE testing password
- Prevents timing attacks that leak "account exists but is disabled"
- Password expiration checked AFTER (user proved they know password)

---

### 3.3 DaoAuthenticationProvider - The Database Authenticator

**Source:** `core/src/main/java/org/springframework/security/authentication/dao/DaoAuthenticationProvider.java`

This is the concrete implementation most apps use.

#### **Critical Method #1: retrieveUser (Lines 104-119)**

```java
protected final UserDetails retrieveUser(String username, UsernamePasswordAuthenticationToken authentication)
        throws AuthenticationException {
    prepareTimingAttackProtection(); // ← Pre-compute fake password hash
    
    try {
        UserDetails loadedUser = this.getUserDetailsService().loadUserByUsername(username);
        if (loadedUser == null) {
            throw new InternalAuthenticationServiceException(
                "UserDetailsService returned null, which is an interface contract violation");
        }
        return loadedUser;
    }
    catch (UsernameNotFoundException ex) {
        mitigateAgainstTimingAttack(authentication); // ← CRITICAL SECURITY
        throw ex;
    }
    catch (InternalAuthenticationServiceException ex) {
        throw ex;
    }
    catch (Exception ex) {
        throw new InternalAuthenticationServiceException(ex.getMessage(), ex);
    }
}
```

**🔥 The Timing Attack Mitigation (Lines 147-152):**

```java
// Lines 144-147: Pre-compute a fake password hash
private void prepareTimingAttackProtection() {
    if (this.userNotFoundEncodedPassword == null) {
        this.userNotFoundEncodedPassword = this.passwordEncoder.get().encode(USER_NOT_FOUND_PASSWORD);
    }
}

// Lines 149-152: Always perform password check, even if user doesn't exist
private void mitigateAgainstTimingAttack(UsernamePasswordAuthenticationToken authentication) {
    if (authentication.getCredentials() != null) {
        String presentedPassword = authentication.getCredentials().toString();
        // Perform fake password check (discarded result)
        this.passwordEncoder.get().matches(presentedPassword, this.userNotFoundEncodedPassword);
    }
}
```

**The Attack Scenario:**

```
Attacker tries: username="admin", password="wrong"

WITHOUT timing attack protection:
  User exists → Load from DB (50ms) → Check password (100ms) → Total: 150ms
  User doesn't exist → Return immediately → Total: 1ms
  ↑ Attacker learns "admin" exists!

WITH timing attack protection:
  User exists → Load from DB (50ms) → Check password (100ms) → Total: 150ms
  User doesn't exist → Fake password check (100ms) → Total: 101ms
  ↑ Similar timing, harder to distinguish
```

**What Seniors Notice:**
- Line 53: `USER_NOT_FOUND_PASSWORD = "userNotFoundPassword"` - Static string for fake hash
- Line 144: Lazy initialization (don't compute until needed)
- BCrypt/Argon2 are slow by design (100ms+) - this mitigation relies on that

**Trade-off:**
- Not perfect protection (DB query time still varies)
- But significantly raises the bar for timing attacks
- Modern approach: Rate limiting + account lockout policies

#### **Critical Method #2: additionalAuthenticationChecks (Lines 77-89)**

```java
protected void additionalAuthenticationChecks(UserDetails userDetails,
        UsernamePasswordAuthenticationToken authentication) throws AuthenticationException {
    if (authentication.getCredentials() == null) {
        this.logger.debug("Failed to authenticate since no credentials provided");
        throw new BadCredentialsException("Bad credentials");
    }
    
    String presentedPassword = authentication.getCredentials().toString();
    
    if (!this.passwordEncoder.get().matches(presentedPassword, userDetails.getPassword())) {
        this.logger.debug("Failed to authenticate since password does not match stored value");
        throw new BadCredentialsException("Bad credentials");
    }
}
```

**Design Pattern:** **Strategy Pattern** - PasswordEncoder is pluggable

```java
// Modern default (Spring Security 5.7+)
PasswordEncoder encoder = PasswordEncoderFactories.createDelegatingPasswordEncoder();

// Supports multiple formats:
// {bcrypt}$2a$10$... → BCryptPasswordEncoder
// {pbkdf2}... → Pbkdf2PasswordEncoder
// {scrypt}... → SCryptPasswordEncoder
// {argon2}... → Argon2PasswordEncoder
```

#### **Critical Method #3: createSuccessAuthentication (Lines 121-139)**

```java
protected Authentication createSuccessAuthentication(Object principal, Authentication authentication,
        UserDetails user) {
    String presentedPassword = authentication.getCredentials().toString();
    
    // Feature: Compromised password checking (Spring Security 6.3+)
    boolean isPasswordCompromised = this.compromisedPasswordChecker != null
            && this.compromisedPasswordChecker.check(presentedPassword).isCompromised();
    if (isPasswordCompromised) {
        throw new CompromisedPasswordException("Password is compromised, please change it");
    }
    
    // Feature: Password encoder upgrade (migrate from MD5 → BCrypt)
    String existingEncodedPassword = user.getPassword();
    boolean upgradeEncoding = existingEncodedPassword != null 
            && this.userDetailsPasswordService != null
            && this.passwordEncoder.get().upgradeEncoding(existingEncodedPassword);
    
    if (upgradeEncoding) {
        String newPassword = this.passwordEncoder.get().encode(presentedPassword);
        user = this.userDetailsPasswordService.updatePassword(user, newPassword);
    }
    
    return super.createSuccessAuthentication(principal, authentication, user);
}
```

**🔥 Advanced Features:**

1. **Compromised Password Checker** (Lines 123-127)
   - Checks password against HaveIBeenPwned API
   - Prevents users from using leaked passwords
   - Enterprise security requirement

2. **Password Encoder Migration** (Lines 130-136)
   - Detects old encoding (e.g., MD5: `{md5}5f4dcc3b5aa765d61d8327deb882cf99`)
   - Re-encodes with modern algorithm on successful login
   - Allows gradual migration without forcing password resets

**What Seniors Notice:**
- Line 132: `upgradeEncoding()` is called AFTER successful authentication
- This is why you need `UserDetailsPasswordService` - to persist the upgraded password
- Stateless JWT apps can't use this (no way to persist upgraded password)

---

### 3.4 UserDetailsService - The User Loader

**Source:** `core/src/main/java/org/springframework/security/core/userdetails/UserDetailsService.java`

```java
@FunctionalInterface
public interface UserDetailsService {
    UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
}
```

**Simplicity is Genius:**
- Single method
- Returns `UserDetails` (not `User` entity!)
- Throws `UsernameNotFoundException` (not returns null)

**Production Implementation Pattern:**

```java
@Service
public class MyUserDetailsService implements UserDetailsService {
    
    @Autowired
    private UserRepository userRepository;
    
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        // Load domain entity
        UserEntity userEntity = userRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("User not found: " + username));
        
        // Convert to Spring Security UserDetails
        return User.builder()
            .username(userEntity.getUsername())
            .password(userEntity.getPasswordHash()) // ← Already encoded
            .authorities(mapRolesToAuthorities(userEntity.getRoles()))
            .accountExpired(!userEntity.isAccountNonExpired())
            .accountLocked(!userEntity.isAccountNonLocked())
            .credentialsExpired(!userEntity.isCredentialsNonExpired())
            .disabled(!userEntity.isEnabled())
            .build();
    }
    
    private List<GrantedAuthority> mapRolesToAuthorities(Set<Role> roles) {
        return roles.stream()
            .map(role -> new SimpleGrantedAuthority("ROLE_" + role.getName()))
            .collect(Collectors.toList());
    }
}
```

**🔥 Critical Separation of Concerns:**

```
Domain Layer (JPA Entity)
    ↓
UserDetailsService (Adapter Layer)
    ↓
Spring Security (Framework Layer)
```

**What Juniors Do:**
```java
// ❌ ANTI-PATTERN: Domain entity implements UserDetails
@Entity
public class User implements UserDetails {
    // Now your domain model is coupled to Spring Security!
    // Can't serialize to JSON without exposing password
    // Can't use in non-security contexts
}
```

**What Seniors Do:**
```java
// ✅ CORRECT: Separate domain and security concerns
@Entity
public class UserEntity { /* Pure domain model */ }

public class SecurityUser implements UserDetails {
    private final UserEntity user;
    
    public SecurityUser(UserEntity user) {
        this.user = user;
    }
    
    // Delegate to domain model
    public String getUsername() { return user.getUsername(); }
    public String getPassword() { return user.getPasswordHash(); }
    // ...
}
```

---

### 3.5 UsernamePasswordAuthenticationFilter - The Login Entry Point

**Source:** `web/src/main/java/org/springframework/security/web/authentication/UsernamePasswordAuthenticationFilter.java`

This filter is where the authentication journey STARTS.

```java
// Line 70-88: The attemptAuthentication method
public Authentication attemptAuthentication(HttpServletRequest request, HttpServletResponse response)
        throws AuthenticationException {
    
    // Step 1: Validate HTTP method
    if (this.postOnly && !request.getMethod().equals("POST")) {
        throw new AuthenticationServiceException("Authentication method not supported: " + request.getMethod());
    }
    
    // Step 2: Extract credentials from request
    String username = obtainUsername(request);
    username = (username != null) ? username.trim() : "";
    String password = obtainPassword(request);
    password = (password != null) ? password : "";
    
    // Step 3: Create unauthenticated token
    UsernamePasswordAuthenticationToken authRequest = 
        UsernamePasswordAuthenticationToken.unauthenticated(username, password);
    
    // Step 4: Set details (IP address, session ID, etc.)
    setDetails(request, authRequest);
    
    // Step 5: Delegate to AuthenticationManager
    return this.getAuthenticationManager().authenticate(authRequest);
}
```

**🔥 The Complete Request Flow:**

```
POST /login
  username=john&password=secret123
      ↓
[UsernamePasswordAuthenticationFilter]
      ↓
  1. Extract "john" and "secret123" from request params
  2. Create UsernamePasswordAuthenticationToken(principal="john", credentials="secret123", authenticated=false)
  3. Call authenticationManager.authenticate(token)
      ↓
[ProviderManager]
      ↓
  4. Iterate through AuthenticationProviders
  5. Find DaoAuthenticationProvider.supports(UsernamePasswordAuthenticationToken) → true
      ↓
[DaoAuthenticationProvider]
      ↓
  6. Call retrieveUser("john", token)
      ↓
[UserDetailsService]
      ↓
  7. Load UserDetails from database
  8. Return UserDetails(username="john", password="{bcrypt}...", authorities=[ROLE_USER])
      ↓
[DaoAuthenticationProvider]
      ↓
  9. Call additionalAuthenticationChecks(userDetails, token)
  10. passwordEncoder.matches("secret123", "{bcrypt}...") → true
  11. Create authenticated token: UsernamePasswordAuthenticationToken(
        principal=userDetails,
        credentials=null,  ← ERASED
        authorities=[ROLE_USER],
        authenticated=true
      )
      ↓
[UsernamePasswordAuthenticationFilter]
      ↓
  12. Authentication successful
  13. Store in SecurityContext
  14. Redirect to target URL (or saved request)
```

**What Juniors Miss:**
- Line 85: `authRequest` is **unauthenticated** - This is intentional!
- Filter doesn't validate password - it delegates to AuthenticationManager
- This is why you can't just extend this filter to add OAuth - need different filter + provider

**What Seniors Notice:**
- Line 57: `DEFAULT_PATH_REQUEST_MATCHER = PathPatternRequestMatcher.withDefaults().matcher(HttpMethod.POST, "/login")`
  - Only matches POST /login (not GET)
  - Customizable via constructor
- Lines 107-110: `obtainUsername()` and `obtainPassword()` are protected
  - Can override to support `email` parameter instead of `username`
  - Can override to support JSON request body instead of form parameters

**Extension Point Example:**

```java
public class JsonAuthenticationFilter extends UsernamePasswordAuthenticationFilter {
    
    @Override
    public Authentication attemptAuthentication(HttpServletRequest request, HttpServletResponse response) {
        if (request.getContentType().equals("application/json")) {
            try {
                // Parse JSON body
                LoginRequest loginRequest = objectMapper.readValue(request.getInputStream(), LoginRequest.class);
                
                UsernamePasswordAuthenticationToken authRequest = 
                    UsernamePasswordAuthenticationToken.unauthenticated(
                        loginRequest.getUsername(), 
                        loginRequest.getPassword()
                    );
                
                setDetails(request, authRequest);
                return this.getAuthenticationManager().authenticate(authRequest);
            }
            catch (IOException e) {
                throw new AuthenticationServiceException("Failed to parse authentication request", e);
            }
        }
        
        // Fallback to form-based authentication
        return super.attemptAuthentication(request, response);
    }
}
```

---

## PART 4: SECURITYCONTEXT AND THREADLOCAL MECHANICS

### 4.1 SecurityContextHolder - The Thread-Bound Security Gateway

**Source:** `core/src/main/java/org/springframework/security/core/context/SecurityContextHolder.java`

**🔥 The Core Design:**

```java
public class SecurityContextHolder {
    public static final String MODE_THREADLOCAL = "MODE_THREADLOCAL";
    public static final String MODE_INHERITABLETHREADLOCAL = "MODE_INHERITABLETHREADLOCAL";
    public static final String MODE_GLOBAL = "MODE_GLOBAL";
    
    private static SecurityContextHolderStrategy strategy = new ThreadLocalSecurityContextHolderStrategy();
    
    public static SecurityContext getContext() {
        return strategy.getContext();
    }
    
    public static void setContext(SecurityContext context) {
        strategy.setContext(context);
    }
    
    public static void clearContext() {
        strategy.clearContext();
    }
}
```

**🔥 The Three Strategies:**

#### **1. MODE_THREADLOCAL (Default)**

```java
// Implementation
public class ThreadLocalSecurityContextHolderStrategy implements SecurityContextHolderStrategy {
    private static final ThreadLocal<SecurityContext> contextHolder = new ThreadLocal<>();
    
    public SecurityContext getContext() {
        SecurityContext ctx = contextHolder.get();
        if (ctx == null) {
            ctx = createEmptyContext();
            contextHolder.set(ctx);
        }
        return ctx;
    }
    
    public void setContext(SecurityContext context) {
        contextHolder.set(context);
    }
    
    public void clearContext() {
        contextHolder.remove();
    }
}
```

**Use Case:** Standard web applications
- Each HTTP request thread has isolated SecurityContext
- Thread pool reuse safe (context cleared after request)
- **PROBLEM:** Breaks in async scenarios

#### **2. MODE_INHERITABLETHREADLOCAL**

```java
// Uses InheritableThreadLocal instead of ThreadLocal
private static final InheritableThreadLocal<SecurityContext> contextHolder = new InheritableThreadLocal<>();
```

**Use Case:** Parent thread spawns child threads
- Child threads **inherit** parent's SecurityContext
- Good for: `@Async`, `CompletableFuture`, `ForkJoinPool`
- **PROBLEM:** Thread pool reuse contaminates context

**The Thread Pool Problem:**

```
Request 1 (Admin user):
  Thread-1 → SecurityContext(admin)
      ↓
  Spawns child Thread-2 (from pool) → Inherits SecurityContext(admin)
  Thread-2 completes, returned to pool

Request 2 (Regular user):
  Thread-3 → SecurityContext(user)
      ↓
  Reuses Thread-2 from pool → STILL HAS SecurityContext(admin) !
      ↑
  SECURITY BREACH!
```

**Fix:** Use `DelegatingSecurityContextExecutorService` or Spring's `@Async` with proper configuration

#### **3. MODE_GLOBAL (NEVER USE IN PRODUCTION)**

```java
// Single global context for entire JVM
private static SecurityContext contextHolder = new SecurityContextImpl();
```

**Use Case:** Desktop applications, testing
- **NEVER** use in server environments
- All threads share same SecurityContext

---

### 4.2 The Async Security Problem (And Solutions)

**The Problem:**

```java
@RestController
public class MyController {
    
    @GetMapping("/data")
    public CompletableFuture<String> getData() {
        // Main thread: SecurityContext available
        String username = SecurityContextHolder.getContext().getAuthentication().getName();
        
        return CompletableFuture.supplyAsync(() -> {
            // Async thread: SecurityContext is NULL!
            // Different thread, ThreadLocal doesn't propagate
            String name = SecurityContextHolder.getContext().getAuthentication().getName();
            // ↑ NullPointerException!
            return "Data for " + name;
        });
    }
}
```

**🔥 Solution #1: SecurityContextHolder.MODE_INHERITABLETHREADLOCAL**

```java
// In application startup
SecurityContextHolder.setStrategyName(SecurityContextHolder.MODE_INHERITABLETHREADLOCAL);
```

**Pros:** Simple
**Cons:** Thread pool contamination (as explained above)

**🔥 Solution #2: DelegatingSecurityContextExecutorService**

```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {
    
    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.initialize();
        
        // Wrap with security context propagation
        return new DelegatingSecurityContextExecutorService(executor.getThreadPoolExecutor());
    }
}
```

**How it works:**

```java
// Internal implementation
public <T> Future<T> submit(Callable<T> task) {
    // Capture SecurityContext from calling thread
    SecurityContext context = SecurityContextHolder.getContext();
    
    // Wrap task to set context in execution thread
    Callable<T> wrappedTask = () -> {
        try {
            SecurityContextHolder.setContext(context); // ← Set context
            return task.call();
        }
        finally {
            SecurityContextHolder.clearContext(); // ← Always cleanup
        }
    };
    
    return delegate.submit(wrappedTask);
}
```

**🔥 Solution #3: Spring @Async with SecurityContextPropagation**

```java
@Configuration
@EnableAsync
public class AsyncConfig {
    
    @Bean
    public TaskExecutor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setTaskDecorator(new SecurityContextCopyingTaskDecorator());
        executor.initialize();
        return executor;
    }
}

// Custom decorator
public class SecurityContextCopyingTaskDecorator implements TaskDecorator {
    @Override
    public Runnable decorate(Runnable runnable) {
        SecurityContext context = SecurityContextHolder.getContext();
        return () -> {
            try {
                SecurityContextHolder.setContext(context);
                runnable.run();
            }
            finally {
                SecurityContextHolder.clearContext();
            }
        };
    }
}
```

**What Seniors Notice:**
- Security context propagation is **manual** - framework doesn't do it automatically
- Always cleanup in `finally` block (prevent thread pool contamination)
- Modern approach: Use Spring's `@Async` with proper configuration

---

## PART 5: CSRF PROTECTION INTERNALS

### 5.1 CsrfFilter - The Synchronizer Token Pattern

**Source:** `web/src/main/java/org/springframework/security/web/csrf/CsrfFilter.java`

**The Attack Scenario:**

```html
<!-- Attacker's website (evil.com) -->
<form action="https://bank.com/transfer" method="POST">
    <input name="to" value="attacker" />
    <input name="amount" value="1000000" />
</form>
<script>document.forms[0].submit();</script>

<!-- 
  User visits evil.com while logged into bank.com
  Browser auto-sends bank.com cookies (session ID)
  Bank processes transfer (thinks it's legitimate request from user)
  ↑ CSRF Attack!
-->
```

**The Defense: Synchronizer Token Pattern**

```java
// Line 107-134: The core CSRF validation
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
        throws ServletException, IOException {
    
    // Step 1: Load or generate CSRF token
    DeferredCsrfToken deferredCsrfToken = this.tokenRepository.loadDeferredToken(request, response);
    request.setAttribute(DeferredCsrfToken.class.getName(), deferredCsrfToken);
    this.requestHandler.handle(request, response, deferredCsrfToken);
    
    // Step 2: Check if CSRF protection required
    if (!this.requireCsrfProtectionMatcher.matches(request)) {
        // GET, HEAD, OPTIONS, TRACE → No CSRF check
        filterChain.doFilter(request, response);
        return;
    }
    
    // Step 3: Extract token from request (header or parameter)
    CsrfToken csrfToken = deferredCsrfToken.get();
    String actualToken = this.requestHandler.resolveCsrfTokenValue(request, csrfToken);
    
    // Step 4: Validate token (constant-time comparison)
    if (!equalsConstantTime(csrfToken.getToken(), actualToken)) {
        boolean missingToken = deferredCsrfToken.isGenerated();
        
        AccessDeniedException exception = (!missingToken) 
            ? new InvalidCsrfTokenException(csrfToken, actualToken)
            : new MissingCsrfTokenException(actualToken);
        
        this.accessDeniedHandler.handle(request, response, exception);
        return;
    }
    
    filterChain.doFilter(request, response);
}
```

**🔥 The Flow:**

```
Request: POST /transfer

1. CsrfFilter checks: Is this a state-changing method?
   → POST, PUT, DELETE, PATCH → YES
   → GET, HEAD, OPTIONS, TRACE → NO (skip CSRF check)

2. Load expected token from session:
   CsrfToken{
       token: "e3b0c442-98fc-1c14-9afb-f2c24e086b84",
       headerName: "X-CSRF-TOKEN",
       parameterName: "_csrf"
   }

3. Extract actual token from request:
   - Check HTTP header: X-CSRF-TOKEN
   - Check request parameter: _csrf
   - Check request attribute (for internal forwards)

4. Compare tokens (constant-time):
   expected: "e3b0c442-98fc-1c14-9afb-f2c24e086b84"
   actual:   "e3b0c442-98fc-1c14-9afb-f2c24e086b84"
   → Match! Allow request

5. If mismatch:
   → Throw InvalidCsrfTokenException
   → AccessDeniedHandler returns 403 Forbidden
```

**🔥 The DefaultRequiresCsrfMatcher:**

```java
private static final class DefaultRequiresCsrfMatcher implements RequestMatcher {
    private static final HashSet<String> ALLOWED_METHODS = 
        new HashSet<>(Arrays.asList("GET", "HEAD", "TRACE", "OPTIONS"));
    
    public boolean matches(HttpServletRequest request) {
        return !ALLOWED_METHODS.contains(request.getMethod());
    }
}
```

**Why these methods?**
- **GET, HEAD, OPTIONS, TRACE:** Safe methods (should not change state)
- **POST, PUT, DELETE, PATCH:** Unsafe methods (must have CSRF token)
- **RFC 7231:** Safe methods should have no side effects

**What Juniors Miss:**
- They disable CSRF for their API: `.csrf().disable()`
- Then wonder why their session-based SPA is vulnerable

**What Seniors Do:**

```java
// Option 1: Cookie-based CSRF (stateless)
http.csrf(csrf -> csrf
    .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
    .csrfTokenRequestHandler(new CsrfTokenRequestAttributeHandler())
);

// Frontend reads token from cookie, sends in header
// No server-side session required

// Option 2: Stateless JWT APIs - disable CSRF
http.csrf(csrf -> csrf
    .ignoringRequestMatchers("/api/**") // JWT APIs don't need CSRF
);
```

**🔥 The Constant-Time Comparison (Lines 196-210):**

```java
private static boolean equalsConstantTime(String expected, @Nullable String actual) {
    if (expected == actual) {
        return true;
    }
    if (expected == null || actual == null) {
        return false;
    }
    
    // Convert to bytes
    byte[] expectedBytes = Utf8.encode(expected);
    byte[] actualBytes = Utf8.encode(actual);
    
    // Use MessageDigest.isEqual (constant-time comparison)
    return MessageDigest.isEqual(expectedBytes, actualBytes);
}
```

**Why constant-time?**

```
Naive comparison:
  for (int i = 0; i < expected.length; i++) {
      if (expected[i] != actual[i]) {
          return false; // ← Early exit! Timing leak!
      }
  }

Attacker can:
  1. Send token: "a000..." → Fast rejection (first char wrong)
  2. Send token: "e000..." → Slower rejection (first char correct)
  3. Repeat for each character
  ↑ Reconstruct token via timing attack!

Constant-time comparison:
  Always compares ALL bytes, regardless of mismatch position
  ↑ No timing leak
```

---

---

## PART 6: AUTHORIZATION ARCHITECTURE

### 6.1 AuthorizationManager - The Modern Authorization Strategy

**Source:** `core/src/main/java/org/springframework/security/authorization/AuthorizationManager.java`

Spring Security 5.5+ introduced `AuthorizationManager` to replace the older `AccessDecisionManager` / `AccessDecisionVoter` pattern.

```java
@FunctionalInterface
public interface AuthorizationManager<T> {
    
    // Returns AuthorizationResult (granted/denied with reason)
    @Nullable AuthorizationResult authorize(
        Supplier<? extends Authentication> authentication, 
        T object
    );
    
    // Convenience method: throws exception if denied
    default void verify(
        Supplier<? extends Authentication> authentication, 
        T object
    ) {
        AuthorizationResult result = authorize(authentication, object);
        if (result != null && !result.isGranted()) {
            throw new AuthorizationDeniedException("Access Denied", result);
        }
    }
}
```

**🔥 Why the Change from AccessDecisionVoter?**

**Old Architecture (Pre-5.5):**
```java
// Multiple voters vote (GRANT/DENY/ABSTAIN)
interface AccessDecisionVoter {
    int ACCESS_GRANTED = 1;
    int ACCESS_ABSTAIN = 0;
    int ACCESS_DENIED = -1;
    
    int vote(Authentication auth, Object object, Collection<ConfigAttribute> attributes);
}

// Manager tallies votes
interface AccessDecisionManager {
    void decide(Authentication auth, Object object, Collection<ConfigAttribute> attributes);
}
```

**Problems:**
- Complex voting logic (affirmative, consensus, unanimous)
- ConfigAttribute abstraction was confusing
- Tight coupling between voter and decision manager
- Hard to compose authorization logic

**New Architecture (5.5+):**
```java
// Simple boolean decision
interface AuthorizationManager<T> {
    AuthorizationResult authorize(Supplier<Authentication> auth, T object);
}

// Easy composition
AuthorizationManager<T> composite = AuthorizationManagers.allOf(
    manager1, 
    manager2, 
    manager3
);
```

**Benefits:**
- Simpler contract (no voting, just grant/deny)
- Type-safe (generic T for different object types)
- Easy composition via `allOf()`, `anyOf()`
- Lazy authentication loading (Supplier pattern)
- Better error reporting (AuthorizationResult contains reason)

---

### 6.2 AuthorizationFilter - The Gatekeeper

**Source:** `web/src/main/java/org/springframework/security/web/access/intercept/AuthorizationFilter.java`

```java
// Line 77-101: The authorization logic
public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain chain)
        throws ServletException, IOException {
    
    HttpServletRequest request = (HttpServletRequest) servletRequest;
    HttpServletResponse response = (HttpServletResponse) servletResponse;
    
    // Skip if already applied (forward/include protection)
    if (this.observeOncePerRequest && isApplied(request)) {
        chain.doFilter(request, response);
        return;
    }
    
    // Skip ERROR and ASYNC dispatches if configured
    if (skipDispatch(request)) {
        chain.doFilter(request, response);
        return;
    }
    
    String alreadyFilteredAttributeName = getAlreadyFilteredAttributeName();
    request.setAttribute(alreadyFilteredAttributeName, Boolean.TRUE);
    try {
        // THE CRITICAL LINE: Authorize the request
        AuthorizationResult result = this.authorizationManager.authorize(
            this::getAuthentication, 
            request
        );
        
        // Publish event (for auditing)
        this.eventPublisher.publishAuthorizationEvent(this::getAuthentication, request, result);
        
        // Deny if not granted
        if (result != null && !result.isGranted()) {
            throw new AuthorizationDeniedException("Access Denied", result);
        }
        
        chain.doFilter(request, response);
    }
    finally {
        request.removeAttribute(alreadyFilteredAttributeName);
    }
}
```

**🔥 The Flow:**

```
Request: GET /admin/users
    ↓
[AuthorizationFilter] (position 5300)
    ↓
1. Get Authentication from SecurityContext
   → UsernamePasswordAuthenticationToken(principal=john, authorities=[ROLE_USER])
    ↓
2. Call authorizationManager.authorize(auth, request)
   → RequestMatcherDelegatingAuthorizationManager checks URL patterns
   → Finds pattern: /admin/** → requires ROLE_ADMIN
   → AuthorityAuthorizationManager checks authorities
   → User has ROLE_USER, needs ROLE_ADMIN → DENY
    ↓
3. Throw AuthorizationDeniedException
    ↓
[ExceptionTranslationFilter] (position 5200) catches it
    ↓
4. User is authenticated (not anonymous) → 403 Forbidden
```

**What Seniors Notice:**
- Line 96: `this::getAuthentication` - Lazy loading via method reference
  - Authentication only retrieved if authorization check actually needs it
  - Optimizes performance when authorization is skipped
- Line 99: `eventPublisher.publishAuthorizationEvent()` - Auditing hook
  - Every authorization decision can be logged
  - Critical for compliance (GDPR, SOX, HIPAA)
- Line 141: `getAuthentication()` throws if auth is null
  - This is why AnonymousAuthenticationFilter is critical
  - Without it, every public endpoint would throw exception

---

### 6.3 Common AuthorizationManager Implementations

#### **1. AuthorityAuthorizationManager - Role-Based Access**

```java
AuthorizationManager<RequestAuthorizationContext> manager = 
    AuthorityAuthorizationManager.hasRole("ADMIN");

// Implementation
public class AuthorityAuthorizationManager<T> implements AuthorizationManager<T> {
    private final Set<GrantedAuthority> authorities;
    
    public AuthorizationResult authorize(Supplier<Authentication> authentication, T object) {
        Authentication auth = authentication.get();
        if (auth == null || !auth.isAuthenticated()) {
            return new AuthorizationResult(false);
        }
        
        // Check if user has ANY of the required authorities
        for (GrantedAuthority grantedAuthority : auth.getAuthorities()) {
            if (this.authorities.contains(grantedAuthority)) {
                return new AuthorizationResult(true);
            }
        }
        
        return new AuthorizationResult(false);
    }
}
```

**Configuration:**
```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(auth -> auth
        .requestMatchers("/public/**").permitAll()
        .requestMatchers("/admin/**").hasRole("ADMIN")
        .requestMatchers("/user/**").hasAnyRole("USER", "ADMIN")
        .anyRequest().authenticated()
    );
    return http.build();
}
```

#### **2. AuthenticatedAuthorizationManager - Authentication Status**

```java
public class AuthenticatedAuthorizationManager<T> implements AuthorizationManager<T> {
    
    public AuthorizationResult authorize(Supplier<Authentication> authentication, T object) {
        Authentication auth = authentication.get();
        
        // Check authentication status
        if (auth == null || !auth.isAuthenticated()) {
            return new AuthorizationResult(false);
        }
        
        // Reject anonymous and remember-me (require full authentication)
        if (auth instanceof AnonymousAuthenticationToken) {
            return new AuthorizationResult(false);
        }
        
        if (auth instanceof RememberMeAuthenticationToken) {
            return new AuthorizationResult(false); // fullyAuthenticated() behavior
        }
        
        return new AuthorizationResult(true);
    }
}
```

**Modes:**
```java
// 1. permitAll() - Always allow
.requestMatchers("/public/**").permitAll()

// 2. authenticated() - Require ANY authentication (including anonymous)
.requestMatchers("/api/**").authenticated()

// 3. fullyAuthenticated() - Require real authentication (no anonymous, no remember-me)
.requestMatchers("/sensitive/**").fullyAuthenticated()

// 4. denyAll() - Always deny
.requestMatchers("/forbidden/**").denyAll()
```

#### **3. WebExpressionAuthorizationManager - SpEL-Based**

```java
// SpEL expressions for complex logic
http.authorizeHttpRequests(auth -> auth
    .requestMatchers("/api/**").access(
        new WebExpressionAuthorizationManager("hasRole('ADMIN') and hasIpAddress('192.168.1.0/24')")
    )
    .requestMatchers("/user/{id}/**").access(
        new WebExpressionAuthorizationManager("#id == authentication.name")
    )
);
```

**Built-in SpEL Functions:**
```java
hasRole('ADMIN')                           // Has specific role
hasAnyRole('ADMIN', 'USER')               // Has any of the roles
hasAuthority('READ_PRIVILEGES')           // Has specific authority
hasAnyAuthority('READ', 'WRITE')          // Has any authority
principal                                  // The Authentication.principal object
authentication                             // The full Authentication object
permitAll                                  // Always true
denyAll                                    // Always false
isAnonymous()                              // Is anonymous user
isRememberMe()                             // Is remember-me authenticated
isAuthenticated()                          // Is authenticated (any type)
isFullyAuthenticated()                     // Is fully authenticated (not anonymous/remember-me)
hasIpAddress('192.168.1.0/24')            // IP address match
hasPermission(object, permission)          // Custom permission evaluator
```

---

## PART 7: METHOD SECURITY (AOP Integration)

### 7.1 The @PreAuthorize Annotation

**Source:** Method security uses Spring AOP to intercept method calls.

```java
@Service
public class BankService {
    
    // Basic role check
    @PreAuthorize("hasRole('ADMIN')")
    public void deleteAccount(String accountId) {
        // Only ADMIN role can execute
    }
    
    // SpEL with method parameters
    @PreAuthorize("#username == authentication.name")
    public Account getAccount(String username) {
        // Users can only access their own account
    }
    
    // Complex SpEL expressions
    @PreAuthorize("hasRole('ADMIN') or (#account.owner == authentication.name and hasRole('USER'))")
    public void updateAccount(Account account) {
        // Admins can update any account
        // Users can update only their own accounts
    }
    
    // Custom permission evaluator
    @PreAuthorize("hasPermission(#accountId, 'Account', 'WRITE')")
    public void transfer(String accountId, BigDecimal amount) {
        // Delegates to custom PermissionEvaluator
    }
    
    // Return value filtering
    @PostFilter("filterObject.owner == authentication.name or hasRole('ADMIN')")
    public List<Account> findAllAccounts() {
        // Returns all accounts from DB
        // Framework filters out accounts user can't access
        // Only sees their own accounts (unless ADMIN)
    }
    
    // Post-authorization check
    @PostAuthorize("returnObject.owner == authentication.name or hasRole('ADMIN')")
    public Account loadAccount(String accountId) {
        // Loads account from DB
        // After method returns, checks if user can access it
        // Throws AccessDeniedException if not
    }
}
```

**Enabling Method Security:**
```java
@Configuration
@EnableMethodSecurity(prePostEnabled = true) // Spring Security 6+
// @EnableGlobalMethodSecurity(prePostEnabled = true) // Spring Security 5
public class SecurityConfig {
    
    @Bean
    public MethodSecurityExpressionHandler expressionHandler() {
        DefaultMethodSecurityExpressionHandler handler = new DefaultMethodSecurityExpressionHandler();
        handler.setPermissionEvaluator(new CustomPermissionEvaluator());
        return handler;
    }
}
```

---

### 7.2 How Method Security Works (AOP Deep Dive)

**The Architecture:**

```
Client calls: bankService.deleteAccount("12345")
    ↓
[Spring AOP Proxy] intercepts call
    ↓
[MethodSecurityInterceptor]
    ↓
1. Extract @PreAuthorize annotation
   → "hasRole('ADMIN')"
    ↓
2. Parse SpEL expression
   → Create Expression object
    ↓
3. Create EvaluationContext
   → authentication: current Authentication from SecurityContext
   → method: deleteAccount method
   → arguments: ["12345"]
    ↓
4. Evaluate expression
   → SecurityContextHolder.getContext().getAuthentication()
   → Check if authorities contain "ROLE_ADMIN"
   → Result: true/false
    ↓
5. If false → throw AccessDeniedException
   If true → proceed to actual method
    ↓
[BankService.deleteAccount()] executes
    ↓
6. If @PostAuthorize exists, evaluate after method returns
    ↓
Return result to client
```

**🔥 Critical AOP Configuration:**

```java
@Configuration
@EnableMethodSecurity
public class MethodSecurityConfig {
    
    // CRITICAL: Method security uses AOP proxies
    // Only works if called through Spring proxy
    
    @Bean
    public BankService bankService() {
        return new BankService(); // ← Spring wraps with proxy
    }
}

// ❌ ANTI-PATTERN: Self-invocation
@Service
public class BankService {
    
    @PreAuthorize("hasRole('ADMIN')")
    public void deleteAccount(String accountId) {
        // ...
    }
    
    public void deleteMultipleAccounts(List<String> accountIds) {
        for (String id : accountIds) {
            this.deleteAccount(id); // ← BYPASSES SECURITY!
            // Calling through 'this' reference, not Spring proxy
            // @PreAuthorize is not enforced!
        }
    }
}

// ✅ CORRECT: Inject self to use proxy
@Service
public class BankService {
    
    @Autowired
    private BankService self; // ← Spring injects the proxy
    
    @PreAuthorize("hasRole('ADMIN')")
    public void deleteAccount(String accountId) {
        // ...
    }
    
    public void deleteMultipleAccounts(List<String> accountIds) {
        for (String id : accountIds) {
            self.deleteAccount(id); // ← Goes through proxy, security enforced
        }
    }
}
```

**What Seniors Notice:**
- Method security is **aspect-oriented** - requires Spring proxy
- Self-invocation bypasses security (common pitfall)
- Alternative: Use AspectJ weaving for compile-time aspects (covers self-invocation)
- Performance: Every secured method has AOP overhead (~microseconds, but adds up)

---

### 7.3 Custom PermissionEvaluator

**Production Pattern:**

```java
// Domain-specific permissions
@Component
public class CustomPermissionEvaluator implements PermissionEvaluator {
    
    @Autowired
    private AccountRepository accountRepository;
    
    @Override
    public boolean hasPermission(
        Authentication authentication, 
        Object targetDomainObject, 
        Object permission
    ) {
        if (authentication == null || !authentication.isAuthenticated()) {
            return false;
        }
        
        if (targetDomainObject instanceof Account) {
            Account account = (Account) targetDomainObject;
            String permissionStr = permission.toString();
            
            // Check ownership
            if ("READ".equals(permissionStr)) {
                return account.getOwner().equals(authentication.getName())
                    || hasRole(authentication, "ADMIN");
            }
            
            if ("WRITE".equals(permissionStr)) {
                return account.getOwner().equals(authentication.getName())
                    || hasRole(authentication, "ADMIN");
            }
        }
        
        return false;
    }
    
    @Override
    public boolean hasPermission(
        Authentication authentication, 
        Serializable targetId, 
        String targetType, 
        Object permission
    ) {
        if ("Account".equals(targetType)) {
            Account account = accountRepository.findById((String) targetId)
                .orElseThrow(() -> new EntityNotFoundException());
            return hasPermission(authentication, account, permission);
        }
        
        return false;
    }
    
    private boolean hasRole(Authentication authentication, String role) {
        return authentication.getAuthorities().stream()
            .anyMatch(auth -> auth.getAuthority().equals("ROLE_" + role));
    }
}

// Usage
@Service
public class BankService {
    
    @PreAuthorize("hasPermission(#accountId, 'Account', 'WRITE')")
    public void transfer(String accountId, String toAccount, BigDecimal amount) {
        // Custom permission logic evaluated
    }
}
```

---

## PART 8: SESSION MANAGEMENT

### 8.1 SessionManagementFilter - Session Security

**Source:** `web/src/main/java/org/springframework/security/web/session/SessionManagementFilter.java`

```java
// Line 88-128: The session management logic
private void doFilter(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
        throws IOException, ServletException {
    
    // Skip if already applied
    if (request.getAttribute(FILTER_APPLIED) != null) {
        chain.doFilter(request, response);
        return;
    }
    request.setAttribute(FILTER_APPLIED, Boolean.TRUE);
    
    // Check if security context is NOT in session (new authentication)
    if (!this.securityContextRepository.containsContext(request)) {
        Authentication authentication = this.securityContextHolderStrategy.getContext().getAuthentication();
        
        if (this.trustResolver.isAuthenticated(authentication)) {
            // User authenticated DURING this request (not from session)
            try {
                // Apply session strategies (fixation protection, concurrent session control)
                this.sessionAuthenticationStrategy.onAuthentication(
                    authentication, request, response
                );
            }
            catch (SessionAuthenticationException ex) {
                // Rejected (e.g., max sessions exceeded)
                this.securityContextHolderStrategy.clearContext();
                this.failureHandler.onAuthenticationFailure(request, response, ex);
                return;
            }
            
            // Save context to session
            this.securityContextRepository.saveContext(
                this.securityContextHolderStrategy.getContext(), 
                request, 
                response
            );
        }
        else {
            // Not authenticated, check for session timeout
            if (request.getRequestedSessionId() != null && !request.isRequestedSessionIdValid()) {
                // Session expired
                if (this.invalidSessionStrategy != null) {
                    this.invalidSessionStrategy.onInvalidSessionDetected(request, response);
                    return;
                }
            }
        }
    }
    
    chain.doFilter(request, response);
}
```

**🔥 What This Filter Does:**

1. **Detects new authentication** (not loaded from session)
2. **Applies session strategies**:
   - Session fixation protection
   - Concurrent session control
   - Session timeout detection
3. **Saves SecurityContext to session**

---

### 8.2 Session Fixation Protection

**The Attack:**

```
1. Attacker gets session ID from vulnerable site
   → JSESSIONID=ATTACKER_SESSION

2. Attacker tricks victim into using this session ID
   → Send email: "Click here: http://bank.com?JSESSIONID=ATTACKER_SESSION"

3. Victim logs in with attacker's session ID
   → Session becomes authenticated

4. Attacker uses same session ID
   → Now authenticated as victim!
```

**The Defense: Session Fixation Protection Strategy**

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http.sessionManagement(session -> session
        .sessionFixation()
            .newSession()          // Create new session, don't migrate attributes (most secure)
            // .migrateSession()   // Create new session, migrate attributes (default)
            // .changeSessionId()  // Change session ID only (Servlet 3.1+, efficient)
            // .none()             // No protection (DANGEROUS)
    );
    return http.build();
}
```

**How It Works:**

```java
public class ChangeSessionIdAuthenticationStrategy implements SessionAuthenticationStrategy {
    
    @Override
    public void onAuthentication(Authentication authentication, 
                                 HttpServletRequest request, 
                                 HttpServletResponse response) {
        // Before: JSESSIONID=ATTACKER_SESSION (unauthenticated)
        HttpSession session = request.getSession(false);
        if (session != null) {
            String oldSessionId = session.getId();
            
            // Change session ID (Servlet 3.1+ feature)
            request.changeSessionId();
            
            // After: JSESSIONID=NEW_RANDOM_SESSION (authenticated)
            String newSessionId = session.getId();
            
            logger.debug("Changed session id from " + oldSessionId + " to " + newSessionId);
        }
    }
}
```

**Strategy Comparison:**

| Strategy | Behavior | Security | Performance | Use Case |
|----------|----------|----------|-------------|----------|
| `none()` | No change | ❌ Vulnerable | ⚡ Fast | Never use |
| `changeSessionId()` | Change ID only | ✅ Secure | ⚡ Fast | Servlet 3.1+ (default) |
| `migrateSession()` | New session, copy attributes | ✅ Secure | 🐌 Slow | Servlet 2.5 fallback |
| `newSession()` | New session, no copy | ✅✅ Most secure | ⚡ Fast | High security apps |

---

### 8.3 Concurrent Session Control

**Scenario:** Prevent user from logging in from multiple locations.

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http.sessionManagement(session -> session
        .maximumSessions(1) // Only 1 session per user
        .maxSessionsPreventsLogin(true) // Block new login (vs. expire old session)
        .expiredUrl("/session-expired")
    );
    return http.build();
}

@Bean
public HttpSessionEventPublisher httpSessionEventPublisher() {
    return new HttpSessionEventPublisher(); // Required for session tracking
}
```

**How It Works:**

```java
public class ConcurrentSessionControlAuthenticationStrategy implements SessionAuthenticationStrategy {
    
    private SessionRegistry sessionRegistry;
    private int maximumSessions = 1;
    private boolean exceptionIfMaximumExceeded = false;
    
    @Override
    public void onAuthentication(Authentication authentication, 
                                 HttpServletRequest request, 
                                 HttpServletResponse response) {
        // Get existing sessions for this user
        List<SessionInformation> sessions = sessionRegistry.getAllSessions(
            authentication.getPrincipal(), 
            false // excludeExpiredSessions
        );
        
        int sessionCount = sessions.size();
        int allowedSessions = maximumSessions;
        
        if (sessionCount < allowedSessions) {
            // Under limit, allow login
            return;
        }
        
        if (sessionCount == allowedSessions) {
            HttpSession session = request.getSession(false);
            if (session != null && containsSessionId(sessions, session.getId())) {
                // This is a refresh of existing session, allow it
                return;
            }
        }
        
        // Over limit
        if (exceptionIfMaximumExceeded || allowedSessions == -1) {
            // Prevent new login
            throw new SessionAuthenticationException(
                "Maximum sessions of " + allowedSessions + " for this principal exceeded"
            );
        }
        
        // Expire oldest session
        SessionInformation leastRecentlyUsed = sessions.get(0);
        for (SessionInformation session : sessions) {
            if (session.getLastRequest().before(leastRecentlyUsed.getLastRequest())) {
                leastRecentlyUsed = session;
            }
        }
        leastRecentlyUsed.expireNow();
    }
}
```

**Architecture:**

```
User logs in from Device A
    ↓
SessionRegistry records: user → [sessionA]
    ↓
User logs in from Device B
    ↓
SessionRegistry checks: user has 1 session (max = 1)
    ↓
Option 1: maxSessionsPreventsLogin = true
    → Block login on Device B
    → User must logout from Device A first
    ↓
Option 2: maxSessionsPreventsLogin = false (default)
    → Expire sessionA
    → Device A gets "session expired" error
    → Device B successfully logs in
```

**What Seniors Notice:**
- Requires `HttpSessionEventPublisher` bean (tracks session lifecycle)
- SessionRegistry is in-memory by default (lost on restart)
- For distributed systems, need distributed SessionRegistry (Redis, Hazelcast)
- Performance: Every login checks ALL sessions for that user (O(n) per user)

---

### 8.4 Session Timeout Handling

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http.sessionManagement(session -> session
        .invalidSessionUrl("/session-invalid")
        .invalidSessionStrategy((request, response) -> {
            // Custom handling
            response.sendRedirect("/login?session-expired");
        })
    );
    
    return http.build();
}

// Configure Servlet container timeout
@Bean
public ServletContextInitializer servletContextInitializer() {
    return servletContext -> {
        servletContext.getSessionCookieConfig().setMaxAge(30 * 60); // 30 minutes
    };
}
```

---

## PART 9: OAUTH2 & JWT ARCHITECTURE

### 9.1 JWT Token Structure

```
JWT = Header.Payload.Signature (Base64 URL encoded)

Header:
{
  "alg": "HS256",  // Algorithm
  "typ": "JWT"     // Token type
}

Payload:
{
  "sub": "john",              // Subject (username)
  "iss": "https://auth.com",  // Issuer
  "aud": "https://api.com",   // Audience
  "exp": 1735574400,          // Expiration (Unix timestamp)
  "iat": 1735570800,          // Issued at
  "roles": ["ROLE_USER"]      // Custom claims
}

Signature:
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
```

**🔥 Stateless Authentication:**

```
Traditional Session-Based:
  Client → Server (with session cookie)
      ↓
  Server looks up session in database/Redis
      ↓
  Loads SecurityContext from session
      ↓
  Expensive! Every request = DB query

JWT-Based:
  Client → Server (with JWT in Authorization header)
      ↓
  Server validates JWT signature (cryptographic check, no DB)
      ↓
  Extracts user info from JWT payload
      ↓
  Creates SecurityContext from JWT claims
      ↓
  Fast! No database query required
```

---

### 9.2 OAuth2 Resource Server Configuration

```java
@Configuration
@EnableWebSecurity
public class ResourceServerConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/api/**").hasAuthority("SCOPE_read")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .decoder(jwtDecoder())
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())
                )
            )
            .csrf(csrf -> csrf.disable()); // Stateless, no CSRF needed
        
        return http.build();
    }
    
    @Bean
    public JwtDecoder jwtDecoder() {
        // Option 1: Symmetric key (HS256)
        SecretKey key = new SecretKeySpec(
            "your-256-bit-secret".getBytes(), 
            "HmacSHA256"
        );
        return NimbusJwtDecoder.withSecretKey(key).build();
        
        // Option 2: Asymmetric key (RS256) - more secure
        // return NimbusJwtDecoder.withPublicKey(rsaPublicKey()).build();
        
        // Option 3: OIDC discovery (fetch keys from auth server)
        // return JwtDecoders.fromOidcIssuerLocation("https://auth.server.com");
    }
    
    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter grantedAuthoritiesConverter = 
            new JwtGrantedAuthoritiesConverter();
        
        // Extract roles from JWT 'roles' claim
        grantedAuthoritiesConverter.setAuthoritiesClaimName("roles");
        grantedAuthoritiesConverter.setAuthorityPrefix("ROLE_");
        
        JwtAuthenticationConverter jwtConverter = new JwtAuthenticationConverter();
        jwtConverter.setJwtGrantedAuthoritiesConverter(grantedAuthoritiesConverter);
        return jwtConverter;
    }
}
```

**Request Flow:**

```
GET /api/users
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
    ↓
[BearerTokenAuthenticationFilter] (position 3200)
    ↓
1. Extract JWT from Authorization header
   → "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
    ↓
2. Create BearerTokenAuthenticationToken (unauthenticated)
    ↓
3. Pass to AuthenticationManager
    ↓
[JwtAuthenticationProvider]
    ↓
4. Decode JWT (verify signature)
   → JwtDecoder.decode(token)
   → Validates: signature, expiration, issuer, audience
    ↓
5. Extract claims
   → sub: "john"
   → roles: ["ROLE_USER"]
    ↓
6. Convert to GrantedAuthorities
   → ["ROLE_USER"]
    ↓
7. Create JwtAuthenticationToken (authenticated)
   → principal: Jwt object
   → authorities: [ROLE_USER]
    ↓
8. Store in SecurityContext
    ↓
[AuthorizationFilter] checks authorities
    ↓
9. Allow/deny request
```

---

### 9.3 JWT vs. Session Trade-offs

| Aspect | Session-Based | JWT-Based |
|--------|---------------|-----------|
| **State** | Stateful (server stores session) | Stateless (token contains all info) |
| **Storage** | Server: DB/Redis<br>Client: Cookie | Client: localStorage/sessionStorage<br>Server: Nothing |
| **Scalability** | Sticky sessions or shared storage | Horizontally scalable (no shared state) |
| **Revocation** | Easy (delete session) | Hard (token valid until expiry) |
| **Size** | Small (session ID only) | Large (entire payload in token) |
| **Security** | CSRF vulnerable | XSS vulnerable (if stored in localStorage) |
| **Network** | Cookie auto-sent | Must manually add header |

**When to Use JWT:**
- Microservices architecture (no shared session storage)
- Mobile apps (no cookie support)
- High-traffic APIs (no DB query per request)
- Cross-domain authentication

**When to Use Sessions:**
- Traditional web apps
- Need instant revocation (logout, permission changes)
- Sensitive applications (banking, healthcare)
- Small-scale monoliths

---

## PART 10: PERFORMANCE & SCALABILITY

### 10.1 Filter Chain Performance

**Measurement:**

```java
@Component
public class PerformanceLoggingFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                   HttpServletResponse response, 
                                   FilterChain chain) 
            throws ServletException, IOException {
        
        long startTime = System.nanoTime();
        try {
            chain.doFilter(request, response);
        }
        finally {
            long duration = System.nanoTime() - startTime;
            logger.info("Request took {} ms", duration / 1_000_000);
        }
    }
}
```

**Typical Overhead:**

```
Filter Chain Execution Time (per request):
─────────────────────────────────────────
DisableEncodeUrlFilter:              ~0.01ms
SecurityContextHolderFilter:         ~0.1ms  (ThreadLocal access)
HeaderWriterFilter:                  ~0.05ms (add headers)
CsrfFilter:                          ~0.2ms  (session lookup + comparison)
AuthorizationFilter:                 ~0.3ms  (pattern matching + auth check)
────────────────────────────────────────────
Total:                               ~0.7ms  (minimal overhead)

With Database Session:
SecurityContextHolderFilter:         ~10-50ms (DB/Redis lookup)
```

**Optimization Strategies:**

1. **Use Stateless JWT** (avoid session DB queries)
2. **Cache UserDetails** (avoid repeated DB lookups)
3. **Optimize RequestMatchers** (use specific patterns, avoid regexes)
4. **Disable unused filters** (e.g., CSRF for stateless APIs)
5. **Connection pooling** (for session storage)

---

### 10.2 Method Security Performance

```java
@Service
public class ProductService {
    
    @PreAuthorize("hasRole('ADMIN')") // ~0.05ms overhead
    public void deleteProduct(Long id) {
        // AOP proxy interception
        // SpEL expression evaluation
        // Authority check
        // Method invocation
    }
    
    // Optimization: Cache expensive permission checks
    @Cacheable(value = "productPermissions", key = "#id + '-' + authentication.name")
    @PreAuthorize("hasPermission(#id, 'Product', 'WRITE')")
    public void updateProduct(Long id, Product product) {
        // Permission check result cached
        // Subsequent calls skip PermissionEvaluator
    }
}
```

---

## PART 11: TESTING SPRING SECURITY

### 11.1 MockMvc with Security

```java
@SpringBootTest
@AutoConfigureMockMvc
public class ApiControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    public void testPublicEndpoint() throws Exception {
        mockMvc.perform(get("/public/hello"))
            .andExpect(status().isOk());
    }
    
    @Test
    @WithMockUser(username = "john", roles = {"USER"})
    public void testAuthenticatedEndpoint() throws Exception {
        mockMvc.perform(get("/api/profile"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.username").value("john"));
    }
    
    @Test
    @WithMockUser(username = "admin", roles = {"ADMIN"})
    public void testAdminEndpoint() throws Exception {
        mockMvc.perform(delete("/api/users/123"))
            .andExpect(status().isNoContent());
    }
    
    @Test
    public void testUnauthorized() throws Exception {
        mockMvc.perform(get("/api/profile"))
            .andExpect(status().isUnauthorized());
    }
    
    @Test
    @WithMockUser(username = "user", roles = {"USER"})
    public void testForbidden() throws Exception {
        mockMvc.perform(delete("/api/users/123"))
            .andExpect(status().isForbidden());
    }
}
```

---

### 11.2 Custom Security Annotations

```java
// Create custom annotation
@Retention(RetentionPolicy.RUNTIME)
@WithMockUser(username = "admin", roles = {"ADMIN", "USER"})
public @interface WithMockAdmin {
}

@Retention(RetentionPolicy.RUNTIME)
@WithSecurityContext(factory = WithMockCustomUserSecurityContextFactory.class)
public @interface WithMockCustomUser {
    String username() default "user";
    String[] roles() default {"USER"};
    String[] permissions() default {};
}

// Factory for custom authentication
public class WithMockCustomUserSecurityContextFactory 
        implements WithSecurityContextFactory<WithMockCustomUser> {
    
    @Override
    public SecurityContext createSecurityContext(WithMockCustomUser annotation) {
        SecurityContext context = SecurityContextHolder.createEmptyContext();
        
        List<GrantedAuthority> authorities = new ArrayList<>();
        for (String role : annotation.roles()) {
            authorities.add(new SimpleGrantedAuthority("ROLE_" + role));
        }
        for (String permission : annotation.permissions()) {
            authorities.add(new SimpleGrantedAuthority(permission));
        }
        
        UserDetails user = User.builder()
            .username(annotation.username())
            .password("password")
            .authorities(authorities)
            .build();
        
        Authentication auth = new UsernamePasswordAuthenticationToken(
            user, user.getPassword(), user.getAuthorities()
        );
        
        context.setAuthentication(auth);
        return context;
    }
}

// Usage
@Test
@WithMockAdmin
public void testAsAdmin() {
    // Test runs with admin user
}

@Test
@WithMockCustomUser(username = "john", roles = {"USER"}, permissions = {"READ_PRODUCTS"})
public void testCustomUser() {
    // Test runs with custom user setup
}
```

---

## Key Architectural Takeaways

### Design Patterns Used Throughout Spring Security

1. **Chain of Responsibility** - FilterChainProxy, ProviderManager
2. **Strategy** - AuthenticationManager, PasswordEncoder, SecurityContextHolderStrategy
3. **Template Method** - AbstractUserDetailsAuthenticationProvider
4. **Decorator** - SecurityContextHolder (wraps ThreadLocal strategies)
5. **Null Object** - AnonymousAuthenticationToken
6. **Proxy** - Method security via Spring AOP
7. **Observer** - AuthenticationEventPublisher, AuthorizationEventPublisher
8. **Factory** - PasswordEncoderFactories, SecurityFilterChain builders

### Security Best Practices Summary

1. **Never bypass AuthenticationManager** - Always authenticate properly
2. **Erase credentials after authentication** - Prevent password leaks
3. **Use stateless JWT for APIs** - Avoid session overhead
4. **Enable session fixation protection** - Default is good
5. **Implement concurrent session control** - For sensitive apps
6. **Use method security sparingly** - AOP overhead on hot paths
7. **Test security thoroughly** - Use @WithMockUser annotations
8. **Monitor authorization events** - Implement AuthorizationEventPublisher
9. **Use constant-time comparisons** - Prevent timing attacks
10. **Keep Spring Security updated** - Security patches are critical

---

*End of Spring Security Architecture Mastery Guide*

## Key Takeaways (So Far)

### Architecture-Level Principles

1. **Spring Security operates at the Servlet Filter level**, NOT Spring MVC level
   - This allows it to protect ANY servlet-based application
   - Security boundaries established before framework routing

2. **FilterChainProxy is a dispatcher, not a filter chain itself**
   - Routes requests to appropriate SecurityFilterChain based on RequestMatcher
   - Order of SecurityFilterChain beans matters (most specific first)

3. **Filter ordering is critical and non-negotiable**
   - SecurityContext must be loaded before authentication filters
   - Authentication must happen before authorization
   - ExceptionTranslationFilter must wrap authorization filters

4. **Authentication is a two-phase protocol**
   - Phase 1: Unauthenticated token (credentials present)
   - Phase 2: Authenticated token (credentials erased, authorities loaded)

5. **ProviderManager uses Chain of Responsibility with early exit**
   - First successful provider wins
   - AccountStatusException causes immediate failure
   - Parent delegation enables hybrid authentication strategies

### Security Best Practices

1. **Never set authenticated=true directly** - Always go through AuthenticationManager
2. **Credentials are erased after authentication** - Prevents password leakage
3. **Anonymous authentication eliminates null checks** - Null Object Pattern
4. **ExceptionTranslationFilter handles authentication flow** - Don't manually redirect to login
5. **SecurityContext cleanup is automatic** - But fails in async scenarios

### Common Pitfalls

1. **Incorrect SecurityFilterChain ordering** - Broad patterns shadow specific ones
2. **Bypassing AuthenticationManager** - Creating authenticated tokens directly
3. **Not understanding filter dependencies** - e.g., CSRF needs SecurityContext loaded
4. **Assuming all providers are tried** - First success or AccountStatusException wins
5. **Thread safety issues in async code** - SecurityContext is ThreadLocal

---

*This guide is a living document. More sections will be added as we progress through Spring Security's architecture.*
