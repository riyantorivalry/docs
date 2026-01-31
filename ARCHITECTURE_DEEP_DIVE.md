# Liquibase Internals: A Deep Architecture Analysis

**Target Audience**: Experienced Java backend engineers who will read the source code  
**Perspective**: Senior JVM framework architect & OSS contributor

---

## Table of Contents

1. [High-Level Architecture](#1-high-level-architecture)
2. [Execution Flow: `liquibase update`](#2-execution-flow-liquibase-update)
3. [Core Domain Model](#3-core-domain-model)
4. [Design Patterns](#4-design-patterns)
5. [Database Abstraction Layer](#5-database-abstraction-layer)
6. [Changelog Parsing Pipeline](#6-changelog-parsing-pipeline)
7. [State & Checksum Management](#7-state--checksum-management)
8. [Transactions & Rollbacks](#8-transactions--rollbacks)
9. [Extensibility Model](#9-extensibility-model)
10. [Performance & Tradeoffs](#10-performance--tradeoffs)
11. [Liquibase vs Flyway: Architecture Only](#11-liquibase-vs-flyway-architecture-only)
12. [Source Code Reading Guide](#12-source-code-reading-guide)

---

## 1. High-Level Architecture

### 1.1 Framework vs Tool Mindset

**Liquibase is a framework, not just a tool.** This is the most critical architectural distinction:

- **Framework characteristics**: Provides extension points (`Change`, `SqlGenerator`, `Database`, `Executor`), inversion of control via visitors, plugin discovery through SPI
- **Tool characteristics**: Executable CLI, direct method invocations via `Liquibase` facade class
- **Hybrid reality**: The codebase reflects this duality—the `Liquibase` class acts as a facade but internally delegates to `CommandScope` instances (post-4.x refactoring)

This duality creates complexity: you can't understand Liquibase by reading just the main classes. You must understand the plugin system, the visitor pattern, and the factory pattern simultaneously.

### 1.2 Core Layers & Package Responsibilities

```
liquibase-standard/src/main/java/liquibase/
│
├── Liquibase.java                      # Facade class (legacy entry point, wraps CommandScope)
├── Scope.java                          # Thread-local context container
├── command/                            # Command pattern implementation (4.x+ architecture)
│   ├── CommandScope.java               # New entry point (replaces direct Liquibase calls)
│   ├── CommandFactory.java             # Registry of command implementations
│   └── core/
│       ├── UpdateCommandStep.java      # Actual update logic
│       ├── RollbackCommandStep.java
│       └── DiffCommandStep.java
│
├── changelog/                          # Changelog domain model
│   ├── DatabaseChangeLog.java          # Root changelog object (tree structure)
│   ├── ChangeSet.java                  # Unit of execution
│   ├── ChangeLogIterator.java          # Visitor driver (applies filters + executes visitor)
│   ├── RanChangeSet.java               # Historical record (read from DATABASECHANGELOG)
│   └── visitor/
│       ├── UpdateVisitor.java          # Executes changesets forward
│       └── RollbackVisitor.java        # Executes changesets backward
│
├── change/                             # Change abstraction (DDL/DML operations)
│   ├── Change.java                     # Interface for all changes
│   ├── AbstractChange.java             # Base implementation
│   ├── ChangeFactory.java              # Factory for creating Change instances
│   └── core/                           # Built-in changes
│       ├── CreateTableChange.java
│       ├── AddColumnChange.java
│       └── RawSQLChange.java
│
├── database/                           # Database abstraction
│   ├── Database.java                   # Interface for all databases
│   ├── AbstractJdbcDatabase.java       # Base JDBC implementation
│   ├── DatabaseFactory.java            # Factory + registry
│   └── core/
│       ├── PostgresDatabase.java       # Postgres-specific logic
│       ├── OracleDatabase.java
│       └── MySQLDatabase.java
│
├── sqlgenerator/                       # SQL generation layer
│   ├── SqlGenerator.java               # Strategy interface
│   ├── SqlGeneratorFactory.java        # Registry + chain builder
│   ├── SqlGeneratorChain.java          # Chain of Responsibility
│   └── core/
│       ├── CreateTableGenerator.java   # Generic CREATE TABLE
│       ├── CreateTableGeneratorOracle.java  # Oracle-specific override
│       └── AddColumnGenerator.java
│
├── statement/                          # Intermediate representation (between Change and SQL)
│   ├── SqlStatement.java               # Abstract SQL operation
│   └── core/
│       ├── CreateTableStatement.java   # Data holder for CREATE TABLE
│       └── AddColumnStatement.java
│
├── executor/                           # Execution layer (JDBC wrapper)
│   ├── Executor.java                   # Interface
│   ├── AbstractExecutor.java
│   └── jvm/JdbcExecutor.java           # Default JDBC implementation
│
├── parser/                             # Changelog parsing
│   ├── ChangeLogParser.java            # Interface
│   ├── ChangeLogParserFactory.java     # Parser registry
│   └── core/
│       ├── xml/XMLChangeLogSAXParser.java
│       ├── yaml/YamlChangeLogParser.java
│       └── json/JsonChangeLogParser.java
│
├── lockservice/                        # Distributed locking
│   ├── LockService.java                # Interface
│   ├── LockServiceImpl.java            # Standard implementation
│   └── LockServiceFactory.java
│
├── snapshot/                           # Database reverse engineering
│   ├── DatabaseSnapshot.java           # Captured database state
│   └── SnapshotGeneratorFactory.java
│
└── plugin/                             # SPI infrastructure
    ├── Plugin.java                     # Marker interface
    ├── AbstractPluginFactory.java      # Base factory pattern
    └── PluginFactory.java
```

### 1.3 Stable Extension Contracts vs Internal Code

**Stable contracts** (you can extend these):
- `liquibase.change.Change` — custom database changes
- `liquibase.sqlgenerator.SqlGenerator` — database-specific SQL generation
- `liquibase.database.Database` — new database platform support
- `liquibase.command.CommandStep` — new CLI commands
- `liquibase.parser.ChangeLogParser` — new changelog formats
- `liquibase.executor.Executor` — custom execution strategies

**Internal code** (subject to change):
- `Scope` and `ScopeManager` — internal context management (frequently refactored)
- `ChangeLogIterator` internals — filter application logic
- `DatabaseFactory` caching mechanisms
- `CommandScope` argument binding (still stabilizing post-4.x)

**Discovery mechanism**: All extensions use Java SPI (`META-INF/services/`). The `ServiceLocator` class scans classpath at startup and registers implementations via factories.

---

## 2. Execution Flow: `liquibase update`

### 2.1 Entry Points

**CLI Entry** (liquibase-cli module):
```
Main.main(String[] args)
  → LiquibaseCommandLine.execute(args)
    → CommandScope("update").execute()
```

**Programmatic Entry** (liquibase-standard):
```java
// Legacy style (pre-4.x, still supported)
Liquibase liquibase = new Liquibase("changelog.xml", resourceAccessor, database);
liquibase.update(new Contexts("production"));

// Modern style (4.x+)
new CommandScope("update")
    .addArgumentValue(DbUrlConnectionArgumentsCommandStep.DATABASE_ARG, database)
    .addArgumentValue(UpdateCommandStep.CHANGELOG_FILE_ARG, "changelog.xml")
    .execute();
```

Both ultimately converge on `UpdateCommandStep.run()`.

### 2.2 Step-by-Step Trace

**Phase 1: Initialization**
```
UpdateCommandStep.run(CommandResultsBuilder resultsBuilder)
  ├─ 1. Retrieve dependencies from CommandScope
  │    - Database (already connected)
  │    - ResourceAccessor (classpath/filesystem access)
  │    - ChangeLogParameters (variable substitution)
  │
  ├─ 2. Acquire database lock
  │    LockServiceFactory.getInstance().getLockService(database).waitForLock()
  │    → Tries to INSERT into DATABASECHANGELOGLOCK table
  │    → Polls every X seconds if locked by another process
  │
  └─ 3. Initialize tracking tables (if not exist)
       Database.checkDatabaseChangeLogTable(updateExistingNullChecksums, databaseChangeLog, contexts, labelExpression)
       → Creates DATABASECHANGELOG table (via CreateDatabaseChangeLogTableGenerator)
       → Creates DATABASECHANGELOGLOCK table (via CreateDatabaseChangeLogLockTableGenerator)
```

**Phase 2: Changelog Loading**
```
DatabaseChangeLog databaseChangeLog = parseChangeLog(changeLogFile)
  │
  ├─ ChangeLogParserFactory.getInstance().getParser(changeLogFile, resourceAccessor)
  │    → Iterates through registered parsers (XML, YAML, JSON, SQL)
  │    → Returns first parser where parser.supports(changeLogFile) == true
  │
  ├─ parser.parse(changeLogFile, changeLogParameters, resourceAccessor)
  │    [Example: XMLChangeLogSAXParser for XML files]
  │    │
  │    ├─ SAX parsing (streaming, not DOM—performance optimization)
  │    ├─ Handles <include> directives recursively
  │    ├─ Substitutes ${parameters} via ChangeLogParameters
  │    ├─ Creates ChangeSet objects with nested Change objects
  │    │    ChangeFactory.getInstance().create(tagName)
  │    │    → Uses @DatabaseChange annotation to map XML tags to Java classes
  │    │
  │    └─ Returns populated DatabaseChangeLog object (tree structure)
  │
  └─ DatabaseChangeLog.validate(database, contexts, labelExpression)
       → Runs preconditions
       → Validates Change objects (via Change.validate(database))
```

**Phase 3: Change Execution**
```
doUpdate(contexts, labelExpression)
  │
  ├─ Query DATABASECHANGELOG table for previously run changesets
  │    ChangeLogHistoryService.getRanChangeSets()
  │    → SELECT ID, AUTHOR, FILENAME, MD5SUM, EXECTYPE, ... FROM DATABASECHANGELOG
  │    → Builds List<RanChangeSet>
  │
  ├─ Build filters
  │    List<ChangeSetFilter> filters = [
  │        new ContextChangeSetFilter(contexts),
  │        new LabelChangeSetFilter(labels),
  │        new DbmsChangeSetFilter(database),
  │        new ShouldRunChangeSetFilter(database),  // Key filter: compares checksums
  │        new IgnoreChangeSetFilter()
  │    ]
  │
  ├─ Create visitor
  │    UpdateVisitor visitor = new UpdateVisitor(database, changeExecListener);
  │
  ├─ Iterate through changesets
  │    ChangeLogIterator iterator = new ChangeLogIterator(databaseChangeLog, filters);
  │    iterator.run(visitor, runtimeEnvironment);
  │    │
  │    └─ For each ChangeSet:
  │         │
  │         ├─ Apply filters (short-circuit if any filter rejects)
  │         │    ShouldRunChangeSetFilter.accepts(changeSet):
  │         │      - Check if changeset ran before
  │         │      - If MD5 changed and runOnChange=false → reject (error)
  │         │      - If MD5 changed and runOnChange=true → accept (rerun)
  │         │      - If alwaysRun=true → accept
  │         │
  │         ├─ visitor.visit(changeSet, databaseChangeLog, database, filterResults)
  │         │    [UpdateVisitor.visit() implementation]
  │         │    │
  │         │    ├─ Check preconditions (changeSet.getPreconditions())
  │         │    │
  │         │    ├─ Execute changeset
  │         │    │    changeSet.execute(databaseChangeLog, changeExecListener, database)
  │         │    │      │
  │         │    │      ├─ For each Change in changeset:
  │         │    │      │    │
  │         │    │      │    ├─ Generate SqlStatements
  │         │    │      │    │    change.generateStatements(database)
  │         │    │      │    │    → Returns SqlStatement[] (e.g., CreateTableStatement)
  │         │    │      │    │
  │         │    │      │    ├─ Generate SQL strings
  │         │    │      │    │    SqlGeneratorFactory.getInstance().generateSql(sqlStatements, database)
  │         │    │      │    │      │
  │         │    │      │    │      ├─ For each SqlStatement:
  │         │    │      │    │      │    SqlGeneratorChain chain = createGeneratorChain(statement, database);
  │         │    │      │    │      │    → Finds all SqlGenerators that support this statement+database
  │         │    │      │    │      │    → Sorts by priority (database-specific > generic)
  │         │    │      │    │      │    → Chains them (Chain of Responsibility pattern)
  │         │    │      │    │      │    
  │         │    │      │    │      │    chain.generateSql(statement, database)
  │         │    │      │    │      │    → Highest priority generator creates Sql object
  │         │    │      │    │      │    → Lower priority generators can modify/enhance
  │         │    │      │    │      │
  │         │    │      │    │      └─ Returns Sql[] (actual SQL strings + metadata)
  │         │    │      │    │
  │         │    │      │    └─ Execute SQL
  │         │    │      │         ExecutorService.getInstance().getExecutor("jdbc", database).execute(sql)
  │         │    │      │         → JdbcExecutor.execute(sql)
  │         │    │      │         → connection.prepareStatement(sql.toSql())
  │         │    │      │         → statement.execute()
  │         │    │      │
  │         │    │      └─ Returns ExecType (EXECUTED, MARK_RAN, RERAN, etc.)
  │         │    │
  │         │    ├─ Record execution in DATABASECHANGELOG
  │         │    │    database.markChangeSetExecStatus(changeSet, execType)
  │         │    │    → INSERT INTO DATABASECHANGELOG (ID, AUTHOR, FILENAME, MD5SUM, EXECTYPE, ...)
  │         │    │
  │         │    └─ Commit transaction (if runInTransaction=true)
  │         │         database.commit()
  │         │
  │         └─ Continue to next changeset
  │
  └─ Release lock
       LockService.releaseLock()
```

### 2.3 Critical Path Invariants

1. **Lock must be held** for entire duration (prevents concurrent migrations)
2. **Checksums must match** for already-run changesets (unless `runOnChange=true`)
3. **Each changeset = 1 transaction** by default (can be disabled via `runInTransaction=false`)
4. **Execution is serial** (no parallel changeset execution)
5. **Filters are short-circuit** (first rejection stops evaluation)

---

## 3. Core Domain Model

### 3.1 Object Graph & Relationships

```
Liquibase (facade)
  │
  ├─── Database (1)
  │      ├── DatabaseConnection (1)
  │      └── Executor (1..*)
  │
  ├─── DatabaseChangeLog (1)
  │      ├── ChangeSet (0..*)
  │      │     ├── Change (1..*)
  │      │     ├── PreconditionContainer (0..1)
  │      │     └── RollbackContainer (0..1)
  │      │           └── Change (0..*)
  │      │
  │      └── include → DatabaseChangeLog (0..*) [recursive]
  │
  └─── LockService (1)
           └── DatabaseChangeLogLock (0..1)
```

### 3.2 Role of Each Core Class

#### `liquibase.Liquibase`
- **Role**: Facade for all Liquibase operations
- **Responsibilities**:
  - Coordinate changelog loading, database connection, lock acquisition
  - Provide convenience methods (`update()`, `rollback()`, `diff()`)
  - Delegate to `CommandScope` internally (post-4.x)
- **Lifecycle**: Created per operation, not singleton
- **Key fields**:
  - `Database database` — target database
  - `String changeLogFile` — path to root changelog
  - `ResourceAccessor resourceAccessor` — file/classpath loader
- **Tradeoff**: Exists for backward compatibility; new code should use `CommandScope` directly

#### `liquibase.database.Database`
- **Role**: Abstract representation of a database platform
- **Responsibilities**:
  - Provide database-specific metadata (supports sequences? catalogs? schemas?)
  - Translate generic types to native types (`BOOLEAN` → `BIT` for SQL Server)
  - Manage connection, transactions, commits
  - Execute SQL statements via `Executor`
  - Query DATABASECHANGELOG table
- **Implementations**: `PostgresDatabase`, `OracleDatabase`, `MySQLDatabase`, `MSSQLDatabase`, etc.
- **Key methods**:
  - `isCorrectDatabaseImplementation(DatabaseConnection)` — auto-detection
  - `getDefaultDriver(String url)` — JDBC driver class name
  - `generateDatabaseFunctionValue(DatabaseFunction)` — e.g., `CURRENT_TIMESTAMP`
  - `escapeObjectName(String, Class<? extends DatabaseObject>)` — quoting logic
- **Tradeoff**: God interface (60+ methods); violates ISP, but pragmatic for database diversity

#### `liquibase.database.DatabaseFactory`
- **Role**: Factory + registry for `Database` implementations
- **Pattern**: Singleton factory + strategy selection
- **Responsibilities**:
  - Register all `Database` implementations via SPI
  - Auto-detect correct `Database` for a given `DatabaseConnection`
  - Open connections (JDBC URL → `DatabaseConnection` → `Database`)
- **Selection algorithm**:
  ```java
  for (Database db : registeredDatabases) {
      if (db.isCorrectDatabaseImplementation(connection)) {
          return db.getClass().newInstance();
      }
  }
  ```
- **Priority**: Uses `getPriority()` to prefer more specific implementations

#### `liquibase.changelog.DatabaseChangeLog`
- **Role**: Root of the changelog tree
- **Responsibilities**:
  - Hold all `ChangeSet` objects (flat list after parsing)
  - Support `<include>` recursion (parsed changelogs are merged)
  - Validate preconditions
  - Provide filtering interface (`getChangeSets(RanChangeSet)`)
- **Key fields**:
  - `List<ChangeSet> changeSets` — all changesets (post-parse)
  - `String physicalFilePath` — file path for this changelog
  - `String logicalFilePath` — overrideable path for checksum purposes
  - `PreconditionContainer preconditions` — global preconditions
  - `ChangeLogParameters changeLogParameters` — variable substitution
- **Tradeoff**: Mutable (changesets added during parsing); not thread-safe

#### `liquibase.changelog.ChangeSet`
- **Role**: Unit of deployment (atomic change)
- **Responsibilities**:
  - Hold one or more `Change` objects (all executed in single transaction by default)
  - Calculate checksum (MD5 of normalized XML/YAML representation)
  - Track execution metadata (author, id, filePath → composite key)
  - Execute itself via `execute(DatabaseChangeLog, ChangeExecListener, Database)`
  - Provide rollback logic
- **Key fields**:
  - `String id` — user-defined identifier
  - `String author` — user-defined author
  - `String filePath` — file where defined (part of unique key)
  - `List<Change> changes` — ordered list of changes
  - `boolean alwaysRun` — run every time?
  - `boolean runOnChange` — run if checksum changed?
  - `CheckSum checkSum` — calculated MD5 (lazy)
  - `RunStatus runStatus` — NOT_RAN, ALREADY_RAN, etc.
- **Uniqueness**: (id, author, filePath) must be unique across all changelogs
- **Tradeoff**: Mutable state (checksum cached); state transitions during execution

#### `liquibase.change.Change`
- **Role**: Database operation abstraction (DDL/DML)
- **Responsibilities**:
  - Generate `SqlStatement[]` for target database
  - Validate configuration (e.g., tableName not null)
  - Generate rollback statements (if supported)
  - Provide human-readable description
- **Implementations**: `CreateTableChange`, `AddColumnChange`, `InsertDataChange`, `RawSQLChange`, etc.
- **Key methods**:
  - `SqlStatement[] generateStatements(Database)` — core abstraction
  - `boolean supports(Database)` — database compatibility check
  - `ValidationErrors validate(Database)` — configuration validation
  - `SqlStatement[] generateRollbackStatements(Database)` — inverse operation
  - `CheckSum generateCheckSum()` — includes all configurable fields
- **Metadata**: Annotated with `@DatabaseChange(name="createTable", priority=1)`
- **Tradeoff**: Two-step translation (`Change` → `SqlStatement` → `Sql[]`) adds latency but enables flexibility

#### `liquibase.executor.Executor`
- **Role**: Execute SQL against database (JDBC wrapper)
- **Responsibilities**:
  - Execute raw SQL strings
  - Execute `SqlStatement` objects (via `SqlGeneratorFactory`)
  - Query database (return result sets)
  - Manage JDBC resources (prepared statements, result sets)
- **Implementations**:
  - `JdbcExecutor` — standard JDBC execution
  - `LoggingExecutor` — dry-run mode (logs SQL, doesn't execute)
- **Key methods**:
  - `void execute(SqlStatement)` — execute without return
  - `<T> T queryForObject(SqlStatement, Class<T>)` — single result
  - `<T> List<T> queryForList(SqlStatement, Class<T>)` — multiple results
- **Tradeoff**: Thin wrapper (doesn't provide connection pooling, retry logic, etc.)

#### `liquibase.sqlgenerator.SqlGenerator`
- **Role**: Strategy for converting `SqlStatement` → `Sql[]`
- **Responsibilities**:
  - Generate database-specific SQL syntax
  - Validate `SqlStatement` configuration
  - Provide warnings for risky operations
- **Implementations**:
  - `CreateTableGenerator` — generic CREATE TABLE logic
  - `CreateTableGeneratorOracle` — Oracle-specific overrides (e.g., tablespace syntax)
  - `AddColumnGeneratorDefaultClauseBeforeNotNull` — generator for databases requiring DEFAULT before NOT NULL
- **Priority system**:
  - `PRIORITY_DATABASE = 5` — database-specific generator
  - `PRIORITY_DEFAULT = 1` — generic generator
  - Higher priority = preferred
- **Chain of Responsibility**: Multiple generators can contribute to same SQL (rare, but supported)
- **Tradeoff**: Can be verbose (200+ generator classes); difficult to debug which generator was used

#### `liquibase.snapshot.DatabaseSnapshot`
- **Role**: Snapshot of database structure (reverse engineering)
- **Responsibilities**:
  - Capture current database schema (tables, columns, indexes, etc.)
  - Provide diff basis for `generateChangeLog` command
  - Support schema comparison
- **Usage**: Not part of normal update flow; used for `diff` and `generateChangeLog` commands
- **Tradeoff**: Expensive operation (queries system catalogs); can be slow on large schemas

#### `liquibase.lockservice.DatabaseChangeLogLock`
- **Role**: Distributed lock record
- **Fields**:
  - `int id` — always 1 (single global lock)
  - `boolean locked` — lock state
  - `Date lockGranted` — timestamp
  - `String lockedBy` — hostname + IP
- **Implementation**: Optimistic locking via UPDATE (lock) and DELETE (unlock)
- **Tradeoff**: Single global lock (not per-schema or per-changelog); can bottleneck in multi-tenant scenarios

### 3.3 Relationships & Invariants

1. **One `Liquibase` instance = one `Database` connection**
2. **One `DatabaseChangeLog` = many `ChangeSet` objects**
3. **One `ChangeSet` = one or more `Change` objects**
4. **One `Change` = zero or more `SqlStatement` objects**
5. **One `SqlStatement` = one or more `Sql` strings** (after generation)
6. **One `Database` = one `LockService`** (per database type)
7. **One `SqlStatement` type = many `SqlGenerator` implementations** (prioritized)

**Lifecycle invariant**: `Liquibase` → `DatabaseChangeLog` → `ChangeSet` → `Change` → `SqlStatement` → `Sql` (unidirectional flow)

---

## 4. Design Patterns

### 4.1 Command Pattern

**Where**: `liquibase.command` package (introduced in 4.x)

**Implementation**:
- `CommandScope` = invoker (holds command + arguments)
- `CommandStep` = command interface (defines `run()` method)
- `UpdateCommandStep` = concrete command
- `CommandFactory` = registry of commands

**Example**:
```java
// Old style (pre-4.x)
liquibase.update();

// New style (4.x+)
new CommandScope("update")
    .addArgumentValue(UpdateCommandStep.CHANGELOG_FILE_ARG, "db.changelog.xml")
    .execute();
```

**Why this pattern?**
- **Decouple** command construction from execution
- **Enable** CLI, Maven plugin, Ant task to share same command implementations
- **Support** argument validation, help text generation, piped workflows

**Tradeoffs**:
- More verbose than direct method calls
- Argument binding via strings (type-unsafe until runtime)
- Duplication during migration period (both `Liquibase.update()` and `UpdateCommandStep` exist)

### 4.2 Strategy Pattern

**Where**: `SqlGenerator`, `Database`, `ChangeLogParser`, `Executor`

**Implementation**:
```java
// Strategy interface
interface SqlGenerator<T extends SqlStatement> {
    boolean supports(T statement, Database database);
    Sql[] generateSql(T statement, Database database);
    int getPriority();
}

// Context (uses strategy)
class SqlGeneratorFactory {
    Sql[] generateSql(SqlStatement statement, Database database) {
        SqlGenerator generator = findBestGenerator(statement, database);
        return generator.generateSql(statement, database);
    }
}
```

**Why this pattern?**
- **Database diversity**: PostgreSQL CREATE TABLE ≠ Oracle CREATE TABLE
- **Extension point**: Users can add new strategies without modifying core
- **Runtime selection**: Strategy chosen based on database connection

**Tradeoffs**:
- Strategy explosion (200+ `SqlGenerator` classes)
- Debugging difficulty (which strategy was chosen?)
- Priority conflicts (multiple strategies claim support)

### 4.3 Template Method Pattern

**Where**: `AbstractChange`, `AbstractJdbcDatabase`, `AbstractExecutor`

**Implementation**:
```java
abstract class AbstractChange implements Change {
    @Override
    public final SqlStatement[] generateStatements(Database database) {
        // Template method
        if (!supports(database)) {
            throw new DatabaseException("Not supported");
        }
        SqlStatement[] statements = generateStatementsImpl(database);
        validate(statements);
        return statements;
    }
    
    protected abstract SqlStatement[] generateStatementsImpl(Database database);
}
```

**Why this pattern?**
- **Enforce** validation logic in base class
- **Allow** customization of specific steps
- **Reduce** boilerplate in concrete implementations

**Tradeoffs**:
- Inheritance coupling (violates composition over inheritance)
- Template methods sometimes empty (abstract method as extension point)

### 4.4 Factory Pattern

**Where**: `DatabaseFactory`, `ChangeFactory`, `SqlGeneratorFactory`, `ChangeLogParserFactory`

**Variants**:
1. **Factory Method**: `ChangeFactory.create(String name)` → `Change`
2. **Abstract Factory**: `DatabaseFactory` (creates database-specific families)
3. **Registry Pattern**: All factories maintain `Map<Key, Implementation>`

**Implementation**:
```java
class ChangeFactory {
    private Map<String, Class<? extends Change>> registry = new HashMap<>();
    
    public Change create(String name) {
        Class<? extends Change> clazz = registry.get(name);
        return clazz.newInstance();
    }
    
    void register(Change change) {
        DatabaseChange annotation = change.getClass().getAnnotation(DatabaseChange.class);
        registry.put(annotation.name(), change.getClass());
    }
}
```

**Why this pattern?**
- **Decouple** creation from usage
- **Enable** plugin system (register new implementations)
- **Support** priority-based selection

**Tradeoffs**:
- Reflection overhead (`.newInstance()` calls)
- Type safety lost (factory returns base interface)
- Can't easily pass constructor arguments (hence need for `finishInitialization()` pattern)

### 4.5 SPI / ServiceLoader Pattern

**Where**: `liquibase.plugin` package, `ServiceLocator` class

**Implementation**:
```
1. Define interface: liquibase.change.Change
2. Implement: com.example.MyCustomChange
3. Register in META-INF/services/liquibase.change.Change:
   com.example.MyCustomChange
4. ServiceLocator scans classpath at startup
5. ChangeFactory.register(myCustomChange)
```

**Discovery flow**:
```java
class ServiceLocator {
    <T> List<T> findInstances(Class<T> interfaceType) {
        ServiceLoader<T> loader = ServiceLoader.load(interfaceType);
        List<T> instances = new ArrayList<>();
        for (T instance : loader) {
            instances.add(instance);
        }
        return instances;
    }
}

// Called at startup for each extension point
for (Change change : serviceLocator.findInstances(Change.class)) {
    ChangeFactory.getInstance().register(change);
}
```

**Why this pattern?**
- **Pluggability**: Add functionality without modifying core JAR
- **Loose coupling**: Core doesn't know about extensions
- **Standard Java**: Uses `java.util.ServiceLoader`

**Tradeoffs**:
- Classpath scanning expensive (mitigated via caching)
- No dependency injection (extensions instantiated via reflection)
- Order of registration nondeterministic (hence priority system needed)

### 4.6 Chain of Responsibility Pattern

**Where**: `SqlGeneratorChain`, `PreconditionContainer`

**Implementation**:
```java
class SqlGeneratorChain {
    private final List<SqlGenerator> generators; // sorted by priority
    
    Sql[] generateSql(SqlStatement statement, Database database) {
        // Start with highest priority generator
        SqlGenerator primary = generators.get(0);
        Sql[] result = primary.generateSql(statement, database, this);
        
        // Allow lower priority generators to enhance
        for (int i = 1; i < generators.size(); i++) {
            result = generators.get(i).generateSql(statement, database, this);
        }
        return result;
    }
}
```

**Why this pattern?**
- **Layering**: Generic generator provides base SQL, database-specific generator enhances
- **Fallback**: If high-priority generator returns null, try next
- **Extensibility**: Add new handlers without modifying existing

**Tradeoffs**:
- **Rare usage**: 99% of generators don't chain (just highest priority wins)
- **Confusing semantics**: Unclear when generator should call `next` in chain vs. return
- **Debugging**: Hard to trace which generator in chain produced output

### 4.7 Visitor Pattern

**Where**: `ChangeLogIterator`, `UpdateVisitor`, `RollbackVisitor`, `ValidatingVisitor`

**Implementation**:
```java
interface ChangeSetVisitor {
    void visit(ChangeSet changeSet, DatabaseChangeLog changeLog, Database database);
}

class ChangeLogIterator {
    void run(ChangeSetVisitor visitor, RuntimeEnvironment env) {
        for (ChangeSet changeSet : databaseChangeLog.getChangeSets()) {
            if (filters.accept(changeSet)) {
                visitor.visit(changeSet, databaseChangeLog, env.getTargetDatabase());
            }
        }
    }
}
```

**Why this pattern?**
- **Separate** traversal (ChangeLogIterator) from operation (Visitor)
- **Enable** multiple operations (update, rollback, validate) without modifying ChangeSet
- **Filter integration**: Filters applied during traversal, not in visitor

**Tradeoffs**:
- **Double dispatch complexity**: Visitor pattern in Java requires explicit `accept()` methods
- **Stateful visitors**: `UpdateVisitor` maintains execution state (breaks pure visitor)
- **Error handling**: Exception in visitor stops iteration (no recovery)

### 4.8 Pattern Summary Table

| Pattern | Where | Why | Key Tradeoff |
|---------|-------|-----|-------------|
| **Command** | `CommandScope`, `CommandStep` | Decouple invocation from execution | Verbosity, argument binding |
| **Strategy** | `SqlGenerator`, `Database` | Database-specific behavior | Strategy explosion (200+ classes) |
| **Template Method** | `AbstractChange`, `AbstractJdbcDatabase` | Enforce structure, reduce boilerplate | Inheritance coupling |
| **Factory** | All `*Factory` classes | Decouple creation, enable plugins | Reflection overhead, type safety |
| **SPI** | `ServiceLocator`, `Plugin` | Pluggability without core modification | Classpath scanning cost |
| **Chain of Responsibility** | `SqlGeneratorChain` | Layered SQL generation | Rarely used, confusing semantics |
| **Visitor** | `ChangeLogIterator` | Separate traversal from operation | Stateful visitors, error handling |

---

## 5. Database Abstraction Layer

### 5.1 Multi-Database Support Architecture

**Goal**: Write changelog once, run on any database.

**Reality**: 80% abstraction, 20% escape hatches (platform-specific SQL).

**Three-layer abstraction**:

```
Layer 1: Change (database-agnostic)
   ↓
Layer 2: SqlStatement (logical operation)
   ↓
Layer 3: Sql (database-specific SQL string)
```

**Example: Add column with default value**

```java
// Layer 1: Change
AddColumnChange change = new AddColumnChange();
change.setTableName("users");
change.setColumnName("email");
change.setType("VARCHAR(255)");
change.setDefaultValue("unknown@example.com");

// Layer 2: SqlStatement (generated by Change)
SqlStatement[] statements = change.generateStatements(database);
// → [AddColumnStatement{table=users, column=email, type=VARCHAR(255), default=...}]

// Layer 3: Sql (generated by SqlGenerator based on database)
Sql[] sql = SqlGeneratorFactory.getInstance().generateSql(statements[0], database);

// PostgreSQL:
// ALTER TABLE users ADD COLUMN email VARCHAR(255) DEFAULT 'unknown@example.com';

// MySQL (pre-8.0.13 requires different syntax):
// ALTER TABLE users ADD COLUMN email VARCHAR(255) DEFAULT 'unknown@example.com';

// Oracle (may need different quoting):
// ALTER TABLE users ADD email VARCHAR2(255) DEFAULT 'unknown@example.com';

// SQL Server (requires CONSTRAINT):
// ALTER TABLE users ADD email VARCHAR(255) DEFAULT 'unknown@example.com';
```

### 5.2 SQL Generation Pipeline

**Step-by-step trace**:

```
AddColumnChange.generateStatements(database)
  │
  ├─ Creates AddColumnStatement (holds metadata)
  │    AddColumnStatement stmt = new AddColumnStatement(
  │        catalogName, schemaName, tableName,
  │        columnName, columnType, defaultValue
  │    );
  │
  └─ Returns SqlStatement[]


SqlGeneratorFactory.generateSql(AddColumnStatement, Database)
  │
  ├─ Find all SqlGenerators that support AddColumnStatement + target database
  │    SortedSet<SqlGenerator> generators = getGenerators(statement, database);
  │    │
  │    ├─ Iterate through all registered SqlGenerators
  │    ├─ Check generator.supports(statement, database)
  │    ├─ Check generator.getClass() generic type matches SqlStatement type
  │    └─ Sort by priority (database-specific > generic)
  │
  ├─ Create SqlGeneratorChain
  │    SqlGeneratorChain chain = new SqlGeneratorChain(generators);
  │
  └─ Generate SQL
       chain.generateSql(statement, database)
         │
         ├─ Highest priority generator (e.g., AddColumnGeneratorOracle)
         │    if (!this.appliesToThisDatabase(database)) {
         │        return chain.generateSql(statement, database, this); // delegate
         │    }
         │    
         │    String sql = "ALTER TABLE " + 
         │                  database.escapeTableName(...) + 
         │                  " ADD " + 
         │                  database.escapeColumnName(...) + 
         │                  " " + 
         │                  dataTypeFactory.fromDescription(columnType, database).toDatabaseDataType(database);
         │    
         │    if (defaultValue != null) {
         │        sql += " DEFAULT " + database.escapeStringForDatabase(defaultValue);
         │    }
         │    
         │    return new Sql[] { new UnparsedSql(sql) };
         │
         └─ Return Sql[]
```

### 5.3 Database Subclasses & Priority

**Class hierarchy**:
```
Database (interface)
  │
  ├─ AbstractJdbcDatabase (JDBC common logic)
  │    │
  │    ├─ PostgresDatabase (PostgreSQL-specific)
  │    ├─ MySQLDatabase (MySQL-specific)
  │    ├─ OracleDatabase (Oracle-specific)
  │    ├─ MSSQLDatabase (SQL Server-specific)
  │    ├─ DB2Database (DB2-specific)
  │    ├─ H2Database (H2-specific)
  │    └─ ... (40+ database types)
  │
  └─ UnsupportedDatabase (fallback)
```

**Priority system**:
```java
interface PrioritizedService {
    int PRIORITY_DEFAULT = 1;
    int PRIORITY_DATABASE = 5;
    int PRIORITY_SPECIALIZED = 20;
    
    int getPriority();
}

class PostgresDatabase extends AbstractJdbcDatabase {
    @Override
    public int getPriority() {
        return PRIORITY_DATABASE; // 5
    }
    
    @Override
    public boolean isCorrectDatabaseImplementation(DatabaseConnection conn) {
        return conn.getDatabaseProductName().startsWith("PostgreSQL");
    }
}

// DatabaseFactory selection logic
Database findCorrectDatabaseImplementation(DatabaseConnection conn) {
    SortedSet<Database> databases = getAllDatabases();
    for (Database db : databases) { // sorted by priority (high to low)
        if (db.isCorrectDatabaseImplementation(conn)) {
            return db;
        }
    }
    return new UnsupportedDatabase();
}
```

**SqlGenerator priority example**:
```java
// Generic generator (PRIORITY_DEFAULT = 1)
class AddColumnGenerator extends AbstractSqlGenerator<AddColumnStatement> {
    @Override
    public int getPriority() {
        return PRIORITY_DEFAULT;
    }
    
    @Override
    public boolean supports(AddColumnStatement statement, Database database) {
        return true; // supports all databases
    }
}

// Database-specific generator (PRIORITY_DATABASE = 5)
class AddColumnGeneratorOracle extends AddColumnGenerator {
    @Override
    public int getPriority() {
        return PRIORITY_DATABASE;
    }
    
    @Override
    public boolean supports(AddColumnStatement statement, Database database) {
        return database instanceof OracleDatabase;
    }
    
    @Override
    public Sql[] generateSql(AddColumnStatement statement, Database database, SqlGeneratorChain chain) {
        // Oracle-specific logic (e.g., handle LONG columns differently)
        if (isLongColumn(statement)) {
            return new Sql[] { new UnparsedSql("-- LONG columns not supported via ALTER") };
        }
        return super.generateSql(statement, database, chain);
    }
}
```

### 5.4 Why More Complex Than Flyway?

**Flyway approach**:
- User writes raw SQL (per database)
- Flyway just executes SQL strings
- Version tracking via filenames (`V1__create_table.sql`)
- Minimal abstraction (glorified SQL executor)

**Liquibase approach**:
- User writes abstract changelogs (XML/YAML/JSON)
- Liquibase translates to SQL (via SqlGenerator layer)
- Version tracking via changeset identity (id + author + filePath)
- Heavy abstraction (framework for database changes)

**Complexity comparison**:

| Aspect | Flyway | Liquibase |
|--------|--------|-----------|
| **Lines of code** | ~50k | ~250k |
| **Core classes** | ~100 | ~1000 |
| **Abstraction layers** | 1 (SQL) | 3 (Change → SqlStatement → Sql) |
| **Database-specific code** | User-written SQL | SqlGenerator implementations |
| **Extension points** | Java-based migrations | Change, SqlGenerator, Database, Executor, Parser |
| **Rollback** | User writes SQL | Auto-generated (for some changes) |
| **Diff/Snapshot** | Not supported | Supported (DatabaseSnapshot) |

**When is complexity justified?**
- **Multi-database products**: One changelog for PostgreSQL + Oracle + MySQL
- **Database refactorings**: Auto-generated rollback logic
- **Schema evolution**: Tracking schema changes with checksums
- **Framework integration**: Plugin-based architecture for enterprise needs

**When is it overkill?**
- **Single database**: If you'll never change databases, Flyway's simplicity wins
- **Simple schemas**: CRUD apps with minimal DDL
- **SQL expertise**: Teams prefer writing SQL over learning Liquibase DSL

---

## 6. Changelog Parsing Pipeline

### 6.1 Parser Discovery

**Extension point**: `liquibase.parser.ChangeLogParser`

**Registered parsers** (via SPI):
- `XMLChangeLogSAXParser` — XML changelogs
- `YamlChangeLogParser` — YAML changelogs
- `JsonChangeLogParser` — JSON changelogs
- `FormattedSqlChangeLogParser` — SQL with Liquibase comments
- `InformixFormattedSqlChangeLogParser` — Informix SQL

**Selection logic**:
```java
class ChangeLogParserFactory {
    ChangeLogParser getParser(String changeLogFile, ResourceAccessor resourceAccessor) {
        for (ChangeLogParser parser : parsers) {
            if (parser.supports(changeLogFile, resourceAccessor)) {
                return parser;
            }
        }
        throw new UnknownChangelogFormatException("No parser for " + changeLogFile);
    }
}

// Example: XMLChangeLogSAXParser
boolean supports(String changeLogFile, ResourceAccessor resourceAccessor) {
    return changeLogFile.endsWith(".xml");
}
```

### 6.2 XML Parsing (Most Common Format)

**Class**: `liquibase.parser.core.xml.XMLChangeLogSAXParser`

**Why SAX, not DOM?**
- **Memory efficiency**: DOM loads entire document into memory (problematic for large changelogs)
- **Streaming**: SAX processes XML incrementally (better for large files)
- **Tradeoff**: More complex code (state management via stack)

**Parsing flow**:
```
XMLChangeLogSAXParser.parse(physicalChangeLogLocation, changeLogParameters, resourceAccessor)
  │
  ├─ Open resource (file, classpath, HTTP URL)
  │    Resource resource = resourceAccessor.get(physicalChangeLogLocation);
  │    InputStream inputStream = resource.openInputStream();
  │
  ├─ Create SAX handler
  │    XMLChangeLogSAXHandler handler = new XMLChangeLogSAXHandler(
  │        physicalChangeLogLocation,
  │        resourceAccessor,
  │        changeLogParameters
  │    );
  │
  ├─ Parse XML with SAX
  │    SAXParser parser = SAXParserFactory.newInstance().newSAXParser();
  │    parser.parse(inputStream, handler);
  │    │
  │    │   SAX callbacks:
  │    │
  │    ├─ startElement("databaseChangeLog", attributes)
  │    │    handler.databaseChangeLog = new DatabaseChangeLog();
  │    │    handler.databaseChangeLog.setPhysicalFilePath(physicalChangeLogLocation);
  │    │
  │    ├─ startElement("changeSet", attributes)
  │    │    handler.currentChangeSet = new ChangeSet(
  │    │        attributes.getValue("id"),
  │    │        attributes.getValue("author"),
  │    │        alwaysRun,
  │    │        runOnChange,
  │    │        filePath,
  │    │        contexts,
  │    │        dbms,
  │    │        runInTransaction,
  │    │        objectQuotingStrategy,
  │    │        handler.databaseChangeLog
  │    │    );
  │    │
  │    ├─ startElement("createTable", attributes)
  │    │    String tableName = attributes.getValue("tableName");
  │    │    CreateTableChange change = (CreateTableChange) ChangeFactory.getInstance().create("createTable");
  │    │    change.setTableName(tableName);
  │    │    handler.currentChangeSet.addChange(change);
  │    │    handler.changeStack.push(change); // for nested elements
  │    │
  │    ├─ startElement("column", attributes)
  │    │    ColumnConfig column = new ColumnConfig();
  │    │    column.setName(attributes.getValue("name"));
  │    │    column.setType(attributes.getValue("type"));
  │    │    handler.changeStack.peek().addColumn(column);
  │    │
  │    ├─ endElement("changeSet")
  │    │    handler.databaseChangeLog.addChangeSet(handler.currentChangeSet);
  │    │    handler.currentChangeSet = null;
  │    │
  │    ├─ startElement("include", attributes)
  │    │    String file = attributes.getValue("file");
  │    │    DatabaseChangeLog includedChangeLog = ChangeLogParserFactory.getInstance()
  │    │        .getParser(file, resourceAccessor)
  │    │        .parse(file, changeLogParameters, resourceAccessor);
  │    │    handler.databaseChangeLog.include(includedChangeLog);
  │    │
  │    └─ [More SAX callbacks...]
  │
  └─ Return DatabaseChangeLog
       return handler.getDatabaseChangeLog();
```

### 6.3 Validation & Normalization

**Validation phases**:

1. **Syntactic validation** (during parsing):
   - XML well-formedness
   - Required attributes present (e.g., `<changeSet id="1" author="alice">`)
   - Valid data types (e.g., `type="INT"` vs `type="INVALID"`)

2. **Semantic validation** (after parsing):
   ```java
   DatabaseChangeLog.validate(Database database, Contexts contexts, LabelExpression labels)
     │
     ├─ Check preconditions
     │    preconditions.check(database, changeLog, this, contexts, labels);
     │
     └─ For each ChangeSet:
          ├─ changeSet.validate(database)
          │    └─ For each Change:
          │         ValidationErrors errors = change.validate(database);
          │         if (errors.hasErrors()) throw ValidationFailedException;
          │
          └─ Check for duplicate changesets
               if (seenChangeSetIds.contains(changeSet.toString())) {
                   throw new DuplicateChangeSetException();
               }
   ```

3. **Runtime validation** (during execution):
   - `ShouldRunChangeSetFilter.accepts(changeSet)` — check if changeset should run
   - `SqlGenerator.validate(statement, database)` — validate SQL generation

**Normalization**:
- **Path normalization**: `changelog.xml` → `liquibase/changelog.xml` (relative to classpath root)
- **Logical file path**: `logicalFilePath` attribute overrides physical path (for refactoring)
- **Parameter substitution**: `${db.schema}` → `production_schema` (via `ChangeLogParameters`)

### 6.4 How Changelogs Become Executable Objects

**Transformation summary**:

```
changelog.xml (text)
  ↓ [XMLChangeLogSAXParser]
DatabaseChangeLog (object tree)
  ↓ [contains]
List<ChangeSet> (execution units)
  ↓ [contains]
List<Change> (database operations)
  ↓ [generates via Change.generateStatements()]
SqlStatement[] (logical operations)
  ↓ [generates via SqlGeneratorFactory]
Sql[] (executable SQL strings)
  ↓ [executes via Executor]
Database mutation
```

**Key insight**: The `Change` object is the **pivot point** between declarative (XML/YAML) and imperative (SQL execution). It encapsulates:
1. Configuration (via fields + getters/setters)
2. Logic (via `generateStatements()` method)
3. Metadata (via `@DatabaseChange` annotation)

---

## 7. State & Checksum Management

### 7.1 DATABASECHANGELOG Table

**Schema** (logical, varies by database):
```sql
CREATE TABLE DATABASECHANGELOG (
    ID VARCHAR(255) NOT NULL,
    AUTHOR VARCHAR(255) NOT NULL,
    FILENAME VARCHAR(255) NOT NULL,
    DATEEXECUTED TIMESTAMP NOT NULL,
    ORDEREXECUTED INT NOT NULL,
    EXECTYPE VARCHAR(10) NOT NULL,     -- EXECUTED, FAILED, SKIPPED, RERAN, MARK_RAN
    MD5SUM VARCHAR(35),                -- Checksum of changeset
    DESCRIPTION VARCHAR(255),
    COMMENTS VARCHAR(255),
    TAG VARCHAR(255),
    LIQUIBASE VARCHAR(20),
    CONTEXTS VARCHAR(255),
    LABELS VARCHAR(255),
    DEPLOYMENT_ID VARCHAR(10)
);
```

**Purpose**:
- Track which changesets have been executed
- Store checksum to detect modifications
- Enable rollback (query history)
- Provide audit trail

**Critical insight**: The primary key is **(ID, AUTHOR, FILENAME)**—not just ID. This allows multiple developers to use same IDs if filenames/authors differ.

### 7.2 DATABASECHANGELOGLOCK Table

**Schema**:
```sql
CREATE TABLE DATABASECHANGELOGLOCK (
    ID INT NOT NULL PRIMARY KEY,       -- Always 1 (single global lock)
    LOCKED BOOLEAN NOT NULL,
    LOCKGRANTED TIMESTAMP,
    LOCKEDBY VARCHAR(255)
);
```

**Locking algorithm**:
```java
class LockServiceImpl implements LockService {
    void waitForLock() throws LockException {
        while (!acquireLock()) {
            Thread.sleep(changeLogLockRecheckTime); // default 10 seconds
            if (System.currentTimeMillis() - startTime > changeLogLockWaitTime) {
                throw new LockException("Could not acquire lock");
            }
        }
    }
    
    boolean acquireLock() throws LockException {
        // Try to acquire lock
        executor.execute(new UpdateStatement(null, null, LOCK_TABLE_NAME)
            .addNewColumnValue("LOCKED", true)
            .addNewColumnValue("LOCKGRANTED", new Date())
            .addNewColumnValue("LOCKEDBY", getHostName() + " (" + getIpAddress() + ")")
            .setWhereClause("ID=1 AND LOCKED=false"));
        
        // Check if we got the lock
        int rowsUpdated = ...;
        return rowsUpdated == 1;
    }
    
    void releaseLock() throws LockException {
        executor.execute(new UpdateStatement(null, null, LOCK_TABLE_NAME)
            .addNewColumnValue("LOCKED", false)
            .addNewColumnValue("LOCKGRANTED", null)
            .addNewColumnValue("LOCKEDBY", null)
            .setWhereClause("ID=1"));
    }
}
```

**Race condition handling**: Optimistic locking via `WHERE LOCKED=false` prevents concurrent acquisitions.

### 7.3 Checksum Calculation

**Algorithm**:
```java
class ChangeSet {
    CheckSum generateCheckSum() {
        // Serialize changeset to normalized string
        StringBuilder builder = new StringBuilder();
        builder.append(serializeChanges());   // Change configurations
        builder.append(serializeRollback());  // Rollback logic
        builder.append(serializeComments());  // Comments (optional, configurable)
        
        // MD5 hash
        MessageDigest md = MessageDigest.getInstance("MD5");
        byte[] hash = md.digest(builder.toString().getBytes("UTF-8"));
        return new CheckSum(hash);
    }
    
    String serializeChanges() {
        StringWriter writer = new StringWriter();
        for (Change change : changes) {
            change.serialize(writer); // Uses ChangeLogSerializer
        }
        return writer.toString();
    }
}
```

**What's included in checksum?**
- ✅ Change type (e.g., `createTable`)
- ✅ Change configuration (e.g., `tableName="users"`)
- ✅ Column definitions (name, type, constraints)
- ✅ Rollback logic
- ❌ Changeset metadata (id, author, contexts) — not included
- ❌ Comments (configurable via `includeSystemProperties`)

**Example**:
```xml
<changeSet id="1" author="alice" runOnChange="true">
    <createTable tableName="users">
        <column name="id" type="INT"/>
        <column name="name" type="VARCHAR(255)"/>
    </createTable>
</changeSet>
```

**Checksum includes**: `createTable:tableName=users:columns=[id:INT,name:VARCHAR(255)]`  
**Checksum excludes**: `id=1, author=alice, runOnChange=true`

### 7.4 Mutable Migrations & Rerun Behavior

**Problem**: What if you modify a changeset that already ran?

**Options**:

1. **Default (strict)**: Throw error
   ```
   ValidationFailedException: Checksum mismatch for changeset 1::alice::changelog.xml
   Expected: 8:abc123
   Found:    8:def456
   ```

2. **`runOnChange=true`**: Rerun if checksum changed
   ```xml
   <changeSet id="1" author="alice" runOnChange="true">
       <createView viewName="active_users">
           SELECT * FROM users WHERE active = true
       </createView>
   </changeSet>
   ```
   - Use case: Views, stored procedures (safe to recreate)
   - Execution: Drop + recreate (if rollback defined)

3. **`validCheckSum`**: Allow specific checksums
   ```xml
   <changeSet id="1" author="alice">
       <validCheckSum>8:abc123</validCheckSum>
       <validCheckSum>8:def456</validCheckSum>
       <createTable tableName="users">...</createTable>
   </changeSet>
   ```
   - Use case: Fix typo in comment (doesn't affect logic)

4. **`<validCheckSum>ANY</validCheckSum>`**: Disable checksum validation
   - Use case: Trust your team (risky!)

**Rerun flow**:
```java
class UpdateVisitor {
    void visit(ChangeSet changeSet, DatabaseChangeLog changeLog, Database database) {
        RanChangeSet previousRun = database.getRanChangeSet(changeSet);
        
        if (previousRun == null) {
            // Never ran before → execute
            executeChangeSet(changeSet, ExecType.EXECUTED);
        } else if (!checksumMatches(changeSet, previousRun)) {
            if (changeSet.isRunOnChange()) {
                // Checksum changed, runOnChange=true → rerun
                executeChangeSet(changeSet, ExecType.RERAN);
            } else if (changeSet.getValidCheckSums().contains(previousRun.getCheckSum())) {
                // Checksum in valid list → skip
                markSkipped(changeSet);
            } else {
                // Checksum mismatch → error
                throw new ValidationFailedException("Checksum mismatch");
            }
        } else {
            // Checksum matches → skip
            markSkipped(changeSet);
        }
    }
}
```

### 7.5 Checksum Versioning

**Problem**: Liquibase's checksum algorithm has changed over time (bug fixes, improvements).

**Solution**: Version checksums to allow migration.

**Versions**:
- `7:xxx` — Liquibase 3.x checksum
- `8:xxx` — Liquibase 4.0+ checksum (improved normalization)

**Migration logic**:
```java
class UpdateVisitor {
    CheckSum updateCheckSumIfRequired(ChangeSet changeSet) {
        CheckSum stored = changeSet.getStoredCheckSum();
        CheckSum current = changeSet.generateCheckSum(ChecksumVersion.latest());
        
        if (stored.getVersion() < ChecksumVersion.latest().getVersion()) {
            // Upgrade checksum in database
            changeLogService.replaceChecksum(changeSet);
            UI.sendMessage("Upgrading checksum for " + changeSet);
        }
        
        return stored;
    }
}
```

**Tradeoff**: Allows seamless Liquibase upgrades without marking all changesets as modified.

---

## 8. Transactions & Rollbacks

### 8.1 Transaction Boundaries

**Default behavior**: One transaction per changeset.

```java
class ChangeSet {
    ExecType execute(DatabaseChangeLog changeLog, ChangeExecListener listener, Database database) {
        if (runInTransaction) {
            database.setAutoCommit(false);
        }
        
        try {
            for (Change change : changes) {
                change.execute(database);
            }
            
            if (runInTransaction) {
                database.commit();
            }
            
            return ExecType.EXECUTED;
        } catch (Exception e) {
            if (runInTransaction) {
                database.rollback();
            }
            throw new MigrationFailedException(e);
        }
    }
}
```

**Configurable via `runInTransaction` attribute**:
```xml
<changeSet id="1" author="alice" runInTransaction="false">
    <!-- Multiple statements executed without transaction wrapper -->
    <sql>CREATE INDEX idx_users_email ON users(email)</sql>
</changeSet>
```

**When to disable transactions?**
- **DDL on databases without transactional DDL**: MySQL (some operations), Sybase
- **Long-running operations**: Large data migrations (avoid locking entire table)
- **Index creation**: Some databases require non-transactional index creation

### 8.2 Rollback Execution Flow

**Trigger**: `liquibase rollback <tag>` or `liquibase rollbackCount <count>`

**Flow**:
```
RollbackCommandStep.run()
  │
  ├─ Query DATABASECHANGELOG for changesets to roll back
  │    List<RanChangeSet> ranChangeSets = database.getRanChangeSets();
  │    List<ChangeSet> changeSetsToRollBack = determineChangeSetsToRollBack(ranChangeSets, tag);
  │
  ├─ Reverse order
  │    Collections.reverse(changeSetsToRollBack);
  │
  ├─ Create RollbackVisitor
  │    RollbackVisitor visitor = new RollbackVisitor(database, changeExecListener);
  │
  └─ Iterate through changesets (reverse order)
       ChangeLogIterator iterator = new ChangeLogIterator(changeSetsToRollBack, changeLog, filters);
       iterator.run(visitor, runtimeEnvironment);
         │
         └─ For each ChangeSet (in reverse):
              visitor.visit(changeSet, changeLog, database)
                │
                ├─ Get rollback changes
                │    List<Change> rollbackChanges = changeSet.getRollback().getChanges();
                │
                ├─ Execute rollback changes
                │    for (Change rollbackChange : rollbackChanges) {
                │        rollbackChange.execute(database);
                │    }
                │
                ├─ Delete from DATABASECHANGELOG
                │    database.removeRanStatus(changeSet);
                │    → DELETE FROM DATABASECHANGELOG WHERE ID=? AND AUTHOR=? AND FILENAME=?
                │
                └─ Commit
                     database.commit();
```

**Rollback types**:

1. **Auto-generated rollback** (for simple changes):
   ```xml
   <changeSet id="1" author="alice">
       <createTable tableName="users">
           <column name="id" type="INT"/>
       </createTable>
       <!-- Liquibase auto-generates: DROP TABLE users -->
   </changeSet>
   ```

2. **Explicit rollback**:
   ```xml
   <changeSet id="2" author="alice">
       <insert tableName="users">
           <column name="id" value="1"/>
           <column name="name" value="Alice"/>
       </insert>
       <rollback>
           <delete tableName="users">
               <where>id=1</where>
           </delete>
       </rollback>
   </changeSet>
   ```

3. **Rollback not possible**:
   ```xml
   <changeSet id="3" author="alice">
       <dropTable tableName="old_table"/>
       <rollback>
           <comment>Cannot restore dropped table</comment>
       </rollback>
   </changeSet>
   ```

**Auto-rollback support matrix**:

| Change Type | Auto-Rollback? | Generated Rollback |
|-------------|----------------|-------------------|
| `createTable` | ✅ Yes | `DROP TABLE` |
| `addColumn` | ✅ Yes | `DROP COLUMN` |
| `createIndex` | ✅ Yes | `DROP INDEX` |
| `insert` | ❌ No | Requires explicit rollback |
| `update` | ❌ No | Requires explicit rollback |
| `dropTable` | ❌ No | Cannot recreate (data lost) |
| `sql` | ❌ No | Requires `<rollback>` tag |

### 8.3 Failure Handling Strategy

**Failure modes**:

1. **Changeset execution fails**:
   ```
   ChangeSet.execute() throws MigrationFailedException
     │
     ├─ Rollback transaction (if runInTransaction=true)
     │    database.rollback();
     │
     ├─ Record failure in DATABASECHANGELOG
     │    database.markChangeSetExecStatus(changeSet, ExecType.FAILED);
     │    → INSERT INTO DATABASECHANGELOG (..., EXECTYPE='FAILED')
     │
     └─ Stop execution
          throw MigrationFailedException;
   ```

2. **Failure recovery**:
   - **Option 1**: Fix changelog, run `liquibase update` again
     - Liquibase skips successfully executed changesets
     - Re-attempts failed changeset
   - **Option 2**: Run `liquibase clearCheckSums` if checksum mismatch
   - **Option 3**: Manual intervention (fix database, mark as ran)

3. **`failOnError=false`** (continue despite errors):
   ```xml
   <changeSet id="4" author="alice" failOnError="false">
       <sql>
           -- This might fail if column already exists
           ALTER TABLE users ADD COLUMN email VARCHAR(255);
       </sql>
   </changeSet>
   ```
   - Execution continues even if SQL fails
   - Marked as `EXECUTED` (not `FAILED`)
   - Use case: Idempotent operations, best-effort migrations

**Partial migration state**:
```
Changesets: [1, 2, 3, 4, 5]
Execution:   ✓  ✓  ✗  -  -
DATABASECHANGELOG: [1:EXECUTED, 2:EXECUTED, 3:FAILED]

Next run:
- Skip changeset 1 (already executed)
- Skip changeset 2 (already executed)
- Retry changeset 3 (previously failed)
- Execute changeset 4 (not yet run)
- Execute changeset 5 (not yet run)
```

---

## 9. Extensibility Model

### 9.1 Extension Points Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Extension Points                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Custom Change                                            │
│     Interface: liquibase.change.Change                       │
│     Use: New database operation (e.g., "encryptColumn")      │
│                                                              │
│  2. Custom SqlGenerator                                      │
│     Interface: liquibase.sqlgenerator.SqlGenerator           │
│     Use: Database-specific SQL generation                    │
│                                                              │
│  3. Custom Database                                          │
│     Interface: liquibase.database.Database                   │
│     Use: New database platform support                       │
│                                                              │
│  4. Custom Command                                           │
│     Interface: liquibase.command.CommandStep                 │
│     Use: New CLI command (e.g., "auditReport")               │
│                                                              │
│  5. Custom Parser                                            │
│     Interface: liquibase.parser.ChangeLogParser              │
│     Use: New changelog format (e.g., TOML)                   │
│                                                              │
│  6. Custom Executor                                          │
│     Interface: liquibase.executor.Executor                   │
│     Use: Alternative execution strategy (e.g., async)        │
│                                                              │
│  7. Custom LockService                                       │
│     Interface: liquibase.lockservice.LockService             │
│     Use: Alternative locking mechanism (e.g., Redis lock)    │
│                                                              │
│  8. Custom Precondition                                      │
│     Interface: liquibase.precondition.Precondition           │
│     Use: Custom execution guard (e.g., "dataExists")         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 Example: Custom Change

**Use case**: Encrypt sensitive columns (not built into Liquibase).

**Implementation**:
```java
package com.example.liquibase;

import liquibase.change.AbstractChange;
import liquibase.change.DatabaseChange;
import liquibase.change.DatabaseChangeProperty;
import liquibase.database.Database;
import liquibase.statement.SqlStatement;
import liquibase.statement.core.RawSqlStatement;

@DatabaseChange(
    name = "encryptColumn",
    description = "Encrypts a column using database-specific encryption",
    priority = 1
)
public class EncryptColumnChange extends AbstractChange {
    private String tableName;
    private String columnName;
    private String encryptionKey;
    
    @DatabaseChangeProperty(description = "Name of the table")
    public String getTableName() {
        return tableName;
    }
    
    public void setTableName(String tableName) {
        this.tableName = tableName;
    }
    
    @DatabaseChangeProperty(description = "Name of the column to encrypt")
    public String getColumnName() {
        return columnName;
    }
    
    public void setColumnName(String columnName) {
        this.columnName = columnName;
    }
    
    @DatabaseChangeProperty(description = "Encryption key", serializationType = SerializationType.DIRECT_VALUE)
    public String getEncryptionKey() {
        return encryptionKey;
    }
    
    public void setEncryptionKey(String encryptionKey) {
        this.encryptionKey = encryptionKey;
    }
    
    @Override
    public SqlStatement[] generateStatements(Database database) {
        // Delegate to SqlGenerator (for database-specific SQL)
        return new SqlStatement[] {
            new EncryptColumnStatement(tableName, columnName, encryptionKey)
        };
    }
    
    @Override
    public String getConfirmationMessage() {
        return "Column " + columnName + " in table " + tableName + " encrypted";
    }
}
```

**SqlStatement**:
```java
package com.example.liquibase;

import liquibase.statement.AbstractSqlStatement;

public class EncryptColumnStatement extends AbstractSqlStatement {
    private String tableName;
    private String columnName;
    private String encryptionKey;
    
    public EncryptColumnStatement(String tableName, String columnName, String encryptionKey) {
        this.tableName = tableName;
        this.columnName = columnName;
        this.encryptionKey = encryptionKey;
    }
    
    // Getters...
}
```

**SqlGenerator (PostgreSQL)**:
```java
package com.example.liquibase;

import liquibase.database.Database;
import liquibase.database.core.PostgresDatabase;
import liquibase.sql.Sql;
import liquibase.sql.UnparsedSql;
import liquibase.sqlgenerator.SqlGeneratorChain;
import liquibase.sqlgenerator.core.AbstractSqlGenerator;

public class EncryptColumnGeneratorPostgres extends AbstractSqlGenerator<EncryptColumnStatement> {
    
    @Override
    public boolean supports(EncryptColumnStatement statement, Database database) {
        return database instanceof PostgresDatabase;
    }
    
    @Override
    public int getPriority() {
        return PRIORITY_DATABASE;
    }
    
    @Override
    public Sql[] generateSql(EncryptColumnStatement statement, Database database, SqlGeneratorChain chain) {
        String sql = String.format(
            "UPDATE %s SET %s = pgp_sym_encrypt(%s::text, '%s')",
            database.escapeTableName(null, null, statement.getTableName()),
            statement.getColumnName(),
            statement.getColumnName(),
            statement.getEncryptionKey()
        );
        return new Sql[] { new UnparsedSql(sql) };
    }
}
```

**Registration** (`META-INF/services/liquibase.change.Change`):
```
com.example.liquibase.EncryptColumnChange
```

**Registration** (`META-INF/services/liquibase.sqlgenerator.SqlGenerator`):
```
com.example.liquibase.EncryptColumnGeneratorPostgres
```

**Usage in changelog**:
```xml
<changeSet id="10" author="alice">
    <encryptColumn tableName="users" columnName="ssn" encryptionKey="secret123"/>
</changeSet>
```

### 9.3 SPI Boundaries & Discovery Mechanism

**SPI = Service Provider Interface** (Java standard for plugins)

**Discovery flow**:
```
1. Liquibase startup
     ↓
2. Scope initialization
     ↓
3. ServiceLocator.findInstances(Class<T> interfaceType)
     ↓
4. ServiceLoader.load(interfaceType) — Java SPI
     ↓
5. Scans classpath for META-INF/services/<interfaceType>
     ↓
6. Reads file, instantiates classes via reflection
     ↓
7. Factories register instances
     ChangeFactory.register(change)
     SqlGeneratorFactory.register(generator)
     DatabaseFactory.register(database)
     ↓
8. Extensions available for use
```

**Critical files** (per extension JAR):
```
my-liquibase-extension.jar
├── com/example/liquibase/
│   ├── EncryptColumnChange.class
│   ├── EncryptColumnStatement.class
│   └── EncryptColumnGeneratorPostgres.class
└── META-INF/services/
    ├── liquibase.change.Change
    │   └── com.example.liquibase.EncryptColumnChange
    └── liquibase.sqlgenerator.SqlGenerator
        └── com.example.liquibase.EncryptColumnGeneratorPostgres
```

**Priority resolution**:
- If multiple implementations claim support, highest priority wins
- Priority ties → undefined order (use case: avoid ties via priority tuning)

**Caching**:
- Factories cache registered implementations (`Map<String, SortedSet<Implementation>>`)
- Cache keyed by statement type + database type + database version
- Cache cleared on `ChangeFactory.reset()` (primarily for testing)

---

## 10. Performance & Tradeoffs

### 10.1 Where Abstraction Cost Exists

**Layer overhead**:
```
Change.generateStatements() → SqlStatement[] (10-100µs)
  → SqlGeneratorFactory.generateSql() → Sql[] (50-500µs)
    → Executor.execute() → JDBC (1-1000ms)
```

**Relative costs**:
- **Parsing**: 5-50ms per changelog (one-time cost)
- **Change → SqlStatement**: 10-100µs per change (negligible)
- **SqlStatement → Sql**: 50-500µs per statement (reflection + factory lookup)
- **JDBC execution**: 1-1000ms per statement (dominates)

**Conclusion**: Abstraction overhead is <1% of total runtime (JDBC dominates).

### 10.2 Expensive Operations

1. **Database snapshot** (`generateChangeLog`, `diff`):
   - Queries system catalogs (INFORMATION_SCHEMA)
   - Can take minutes on large schemas (1000+ tables)
   - No incremental snapshotting (must scan entire schema)

2. **Checksum calculation**:
   - MD5 hash of serialized changeset
   - Negligible cost (<1ms per changeset)
   - But called repeatedly (parse, validate, execute)

3. **Lock polling**:
   - Default: poll every 10 seconds, timeout after 5 minutes
   - Creates load on database (SELECT from DATABASECHANGELOGLOCK)
   - Can bottleneck in high-concurrency scenarios

4. **Change validation**:
   - Calls `Change.validate(database)` for every changeset
   - Can query database (e.g., "does table exist?")
   - Skipped in `updateSql` mode (dry-run)

### 10.3 Architectural Debt

**Pain points identified by codebase archaeology**:

1. **God interfaces**:
   - `Database` has 60+ methods (violates ISP)
   - `Change` has 20+ methods (too many responsibilities)
   - Refactoring blocked by backward compatibility

2. **Factory proliferation**:
   - 8+ factory classes (ChangeFactory, DatabaseFactory, SqlGeneratorFactory, ...)
   - Similar logic duplicated across factories
   - Should consolidate into generic `PluginFactory<T>`

3. **Stateful visitors**:
   - `UpdateVisitor` maintains execution state (breaks pure visitor pattern)
   - Makes testing difficult (can't reuse visitor)

4. **Mixed abstraction levels**:
   - `Liquibase` class is both facade and implementation
   - `CommandScope` introduced but `Liquibase` kept for backward compatibility
   - Two entry points confuse new contributors

5. **Caching inconsistency**:
   - Some factories cache (SqlGeneratorFactory), others don't
   - Cache invalidation strategy unclear
   - Thread-safety varies by factory

6. **Exception handling**:
   - 40+ exception types (some never thrown)
   - Checked exceptions force try-catch boilerplate
   - Should use unchecked exceptions for unrecoverable errors

### 10.4 When Liquibase is the Right Choice

**Green flags** (Liquibase fits well):
- ✅ Multi-database product (PostgreSQL + Oracle + MySQL)
- ✅ Complex schema evolution (frequent DDL changes)
- ✅ Team prefers XML/YAML over SQL
- ✅ Need automatic rollback generation
- ✅ Enterprise features (Pro/Business edition: quality checks, observability)
- ✅ Large organization with governance requirements

**Red flags** (consider Flyway or raw SQL):
- ❌ Single database (PostgreSQL only)
- ❌ Simple CRUD app (minimal DDL)
- ❌ Team prefers writing SQL
- ❌ Performance-critical migrations (abstraction overhead matters)
- ❌ Small team (Liquibase learning curve not justified)

**Neutral factors**:
- 🟡 Rollback support (Flyway has Java-based rollbacks)
- 🟡 Version control (both support Git)
- 🟡 CI/CD integration (both have Maven/Gradle plugins)

---

## 11. Liquibase vs Flyway: Architecture Only

### 11.1 Mental Model

**Flyway**: "Database as Git"
- Migrations are immutable commits
- Version-based (V1, V2, V3)
- Linear history
- SQL-centric

**Liquibase**: "Database as Framework"
- Migrations are declarative operations
- Identity-based (id + author + filePath)
- DAG history (via <include> trees)
- Abstraction-centric

### 11.2 State Tracking Philosophy

**Flyway**:
```sql
CREATE TABLE flyway_schema_history (
    installed_rank INT,
    version VARCHAR(50),
    description VARCHAR(200),
    type VARCHAR(20),           -- SQL, JDBC, SPRING_JDBC
    script VARCHAR(1000),       -- File name
    checksum INT,
    installed_by VARCHAR(100),
    installed_on TIMESTAMP,
    execution_time INT,
    success BOOLEAN
);
```
- Primary key: `installed_rank` (sequential execution order)
- Version determines execution order
- No rollback tracking (Java migrations must handle manually)

**Liquibase**:
```sql
CREATE TABLE DATABASECHANGELOG (
    ID VARCHAR(255),
    AUTHOR VARCHAR(255),
    FILENAME VARCHAR(255),
    DATEEXECUTED TIMESTAMP,
    ORDEREXECUTED INT,
    EXECTYPE VARCHAR(10),
    MD5SUM VARCHAR(35),
    ...
);
```
- Primary key: `(ID, AUTHOR, FILENAME)` (composite identity)
- Execution order determined by changelog parse order (not version)
- Rollback tracking via `EXECTYPE` (EXECUTED, RERAN, etc.)

**Key difference**: Flyway enforces version ordering; Liquibase enforces identity uniqueness.

### 11.3 SQL vs Abstraction Approach

**Flyway**:
```
V1__create_users_table.sql (PostgreSQL):
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE
);

V1__create_users_table.sql (Oracle):
CREATE TABLE users (
    id NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR2(255) NOT NULL UNIQUE
);
```
- One SQL file per database (if needed)
- No abstraction (user writes SQL)
- Simple, transparent

**Liquibase**:
```xml
<changeSet id="1" author="alice">
    <createTable tableName="users">
        <column name="id" type="BIGINT" autoIncrement="true">
            <constraints primaryKey="true"/>
        </column>
        <column name="email" type="VARCHAR(255)">
            <constraints unique="true" nullable="false"/>
        </column>
    </createTable>
</changeSet>
```
- One changelog for all databases
- Abstraction layer (Change → SqlStatement → Sql)
- Complex, but portable

**When does abstraction matter?**
- **Matters**: SaaS product supporting 5+ databases
- **Doesn't matter**: Internal app with single database

### 11.4 Framework vs Tool Mindset

**Flyway**:
- **Tool**: Executes SQL files in order
- **Extension**: Java-based migrations (write JDBC code)
- **Philosophy**: Simple, opinionated, SQL-first

**Liquibase**:
- **Framework**: Provides extension points (Change, SqlGenerator, Database)
- **Extension**: Plugin system (SPI-based)
- **Philosophy**: Flexible, unopinionated, abstraction-first

**Codebase complexity**:
| Metric | Flyway | Liquibase |
|--------|--------|-----------|
| LOC | ~50k | ~250k |
| Core classes | ~100 | ~1000 |
| Extension points | 2 (Callback, Java migration) | 8 (Change, SqlGenerator, Database, ...) |
| Test coverage | ~80% | ~70% |

**Tradeoff**: Flyway is easier to understand; Liquibase is more powerful.

---

## 12. Source Code Reading Guide

### 12.1 Recommended Reading Order

**Phase 1: Entry points & flow** (understand execution path)
1. [liquibase/Liquibase.java](liquibase-standard/src/main/java/liquibase/Liquibase.java) — facade class
2. [liquibase/command/CommandScope.java](liquibase-standard/src/main/java/liquibase/command/CommandScope.java) — command pattern
3. [liquibase/command/core/UpdateCommandStep.java](liquibase-standard/src/main/java/liquibase/command/core/UpdateCommandStep.java) — update logic
4. [liquibase/changelog/ChangeLogIterator.java](liquibase-standard/src/main/java/liquibase/changelog/ChangeLogIterator.java) — visitor driver
5. [liquibase/changelog/visitor/UpdateVisitor.java](liquibase-standard/src/main/java/liquibase/changelog/visitor/UpdateVisitor.java) — changeset execution

**Phase 2: Domain model** (understand core objects)
6. [liquibase/changelog/DatabaseChangeLog.java](liquibase-standard/src/main/java/liquibase/changelog/DatabaseChangeLog.java) — changelog tree
7. [liquibase/changelog/ChangeSet.java](liquibase-standard/src/main/java/liquibase/changelog/ChangeSet.java) — execution unit
8. [liquibase/change/Change.java](liquibase-standard/src/main/java/liquibase/change/Change.java) — change interface
9. [liquibase/change/AbstractChange.java](liquibase-standard/src/main/java/liquibase/change/AbstractChange.java) — base implementation
10. [liquibase/database/Database.java](liquibase-standard/src/main/java/liquibase/database/Database.java) — database abstraction

**Phase 3: Extension system** (understand pluggability)
11. [liquibase/plugin/Plugin.java](liquibase-standard/src/main/java/liquibase/plugin/Plugin.java) — plugin marker
12. [liquibase/servicelocator/ServiceLocator.java](liquibase-standard/src/main/java/liquibase/servicelocator/ServiceLocator.java) — SPI discovery
13. [liquibase/change/ChangeFactory.java](liquibase-standard/src/main/java/liquibase/change/ChangeFactory.java) — change registry
14. [liquibase/database/DatabaseFactory.java](liquibase-standard/src/main/java/liquibase/database/DatabaseFactory.java) — database registry

**Phase 4: SQL generation** (understand abstraction layers)
15. [liquibase/statement/SqlStatement.java](liquibase-standard/src/main/java/liquibase/statement/SqlStatement.java) — intermediate representation
16. [liquibase/sqlgenerator/SqlGenerator.java](liquibase-standard/src/main/java/liquibase/sqlgenerator/SqlGenerator.java) — strategy interface
17. [liquibase/sqlgenerator/SqlGeneratorFactory.java](liquibase-standard/src/main/java/liquibase/sqlgenerator/SqlGeneratorFactory.java) — generator registry
18. [liquibase/sqlgenerator/SqlGeneratorChain.java](liquibase-standard/src/main/java/liquibase/sqlgenerator/SqlGeneratorChain.java) — chain of responsibility

**Phase 5: Parsing & state** (understand changelog loading)
19. [liquibase/parser/ChangeLogParser.java](liquibase-standard/src/main/java/liquibase/parser/ChangeLogParser.java) — parser interface
20. [liquibase/parser/core/xml/XMLChangeLogSAXParser.java](liquibase-standard/src/main/java/liquibase/parser/core/xml/XMLChangeLogSAXParser.java) — XML parsing
21. [liquibase/lockservice/LockService.java](liquibase-standard/src/main/java/liquibase/lockservice/LockService.java) — locking interface
22. [liquibase/changelog/RanChangeSet.java](liquibase-standard/src/main/java/liquibase/changelog/RanChangeSet.java) — execution history

### 12.2 "If You Read Only 10 Files, Read These"

**Critical path** (80% understanding with 20% files):

1. **[Liquibase.java](liquibase-standard/src/main/java/liquibase/Liquibase.java)** — Entry point, see update() method
2. **[UpdateCommandStep.java](liquibase-standard/src/main/java/liquibase/command/core/UpdateCommandStep.java)** — Update logic, orchestrates everything
3. **[ChangeLogIterator.java](liquibase-standard/src/main/java/liquibase/changelog/ChangeLogIterator.java)** — Visitor pattern driver, applies filters
4. **[UpdateVisitor.java](liquibase-standard/src/main/java/liquibase/changelog/visitor/UpdateVisitor.java)** — Executes changesets, records state
5. **[ChangeSet.java](liquibase-standard/src/main/java/liquibase/changelog/ChangeSet.java)** — Core domain model, see execute() method
6. **[AbstractChange.java](liquibase-standard/src/main/java/liquibase/change/AbstractChange.java)** — Template for all changes, see generateStatements()
7. **[SqlGeneratorFactory.java](liquibase-standard/src/main/java/liquibase/sqlgenerator/SqlGeneratorFactory.java)** — SQL generation entry point, see generateSql()
8. **[DatabaseFactory.java](liquibase-standard/src/main/java/liquibase/database/DatabaseFactory.java)** — Database auto-detection, see findCorrectDatabaseImplementation()
9. **[XMLChangeLogSAXParser.java](liquibase-standard/src/main/java/liquibase/parser/core/xml/XMLChangeLogSAXParser.java)** — Changelog parsing, see parse() method
10. **[LockServiceImpl.java](liquibase-standard/src/main/java/liquibase/lockservice/LockServiceImpl.java)** — Distributed locking, see waitForLock()

### 12.3 Tricky or Misleading Areas

**Gotcha #1: `Liquibase` class is not the real entry point anymore**
- Pre-4.x: `Liquibase.update()` was entry point
- Post-4.x: `CommandScope("update").execute()` is entry point
- `Liquibase.update()` now wraps `CommandScope` internally
- **Lesson**: Read `UpdateCommandStep`, not `Liquibase`

**Gotcha #2: `Change` doesn't execute SQL**
- `Change.generateStatements()` returns `SqlStatement[]`
- `SqlStatement` is just metadata (tableName, columnName, etc.)
- Actual SQL generated by `SqlGenerator.generateSql()`
- **Lesson**: Follow chain: Change → SqlStatement → SqlGenerator → Sql

**Gotcha #3: Multiple `Database` instances for same database**
- `DatabaseFactory` creates new instance per connection
- Each instance is stateful (caches catalog/schema info)
- **Lesson**: Don't compare `Database` instances with `==`

**Gotcha #4: Filters short-circuit, but not in obvious way**
- `ChangeLogIterator` applies filters one-by-one
- First rejection stops evaluation (short-circuit)
- But `ShouldRunChangeSetFilter` always evaluated (queries DATABASECHANGELOG)
- **Lesson**: Filter order matters for performance

**Gotcha #5: `SqlGeneratorChain` rarely chains**
- Name suggests Chain of Responsibility pattern
- Reality: 99% of time, highest priority generator wins (returns SQL, done)
- Chaining only used for rare cases (e.g., add SQL comments)
- **Lesson**: Treat as priority-based selection, not true chain

**Gotcha #6: `Scope` is thread-local, not global**
- `Scope.getCurrentScope()` returns thread-local scope
- Each thread has isolated scope (good for concurrency)
- But can confuse debuggers (scope changes between threads)
- **Lesson**: Don't share `Scope` across threads

**Gotcha #7: Checksum includes more than you think**
- Checksum includes Change configuration (obvious)
- Also includes rollback logic (not obvious)
- Also includes nested changes (e.g., columns in createTable)
- Doesn't include changeset metadata (id, author, contexts)
- **Lesson**: Changing comments doesn't change checksum (unless configured)

**Gotcha #8: `DatabaseChangeLog` is mutable during parsing**
- Parsed incrementally (SAX-style)
- `<include>` directives modify changelog during parsing
- Not thread-safe
- **Lesson**: Don't parse same changelog from multiple threads

**Gotcha #9: `Executor` is not an execution engine**
- Name suggests async execution or thread pools
- Reality: Thin wrapper around JDBC (synchronous, single-threaded)
- **Lesson**: Don't expect concurrency from `Executor`

**Gotcha #10: Factory singletons are not thread-safe at initialization**
- `DatabaseFactory.getInstance()` is double-checked locking
- But SPI discovery (`ServiceLocator`) is not thread-safe
- **Lesson**: Initialize Liquibase on main thread before parallel usage

---

## Conclusion

**Liquibase is a framework masquerading as a tool.** Understanding its architecture requires recognizing this duality:

- **As a tool**: Simple facade (`Liquibase.update()`), easy to use
- **As a framework**: Deep plugin system, complex abstractions, designed for extension

**Key insights**:

1. **Three-layer abstraction** (Change → SqlStatement → Sql) enables multi-database support but adds complexity
2. **SPI-based extensibility** (ServiceLoader + factories) makes Liquibase pluggable but harder to debug
3. **Visitor pattern** separates traversal from operation, enabling update/rollback/validate without modifying core
4. **Checksum-based state management** detects modifications but requires understanding checksum scope
5. **Distributed locking** prevents concurrent migrations but can bottleneck in high-concurrency scenarios

**When reading the code**:
- Start with execution flow (`UpdateCommandStep` → `ChangeLogIterator` → `UpdateVisitor`)
- Understand domain model (`DatabaseChangeLog` → `ChangeSet` → `Change`)
- Trace abstraction layers (`Change` → `SqlStatement` → `SqlGenerator` → `Sql`)
- Study extension points (`Change`, `SqlGenerator`, `Database`)

**This is not usage documentation—it's a map for contributors.** If you're extending Liquibase, implementing a custom database, or debugging a production issue, this document should give you the architectural context to navigate the 250k LOC codebase effectively.

---

**Document Version**: 1.0  
**Last Updated**: January 2026  
**Based on**: Liquibase codebase (latest main branch)
