# Liquibase Common Issues - Production Guide

**Version:** 1.0  
**Date:** January 28, 2026  
**Audience:** Senior practitioners, database migration architects, DevOps engineers

This guide provides **root cause analysis** and **production-grade solutions** for common Liquibase issues encountered in CI/CD and production environments.

---

## Table of Contents

1. [Validation Failed](#1-validation-failed)
2. [Checksum Mismatch](#2-checksum-mismatch)
3. [DATABASECHANGELOGLOCK Stuck](#3-databasechangeloglock-stuck)
4. [Multiple Instances Competing for Lock](#4-multiple-instances-competing-for-lock)
5. [Half-Applied Migration After Lock Release](#5-half-applied-migration-after-lock-release)
6. [Changelog Not Found](#6-changelog-not-found)
7. [include / includeAll Ordering Problems](#7-include--includeall-ordering-problems)
8. [Duplicate ChangeSet IDs](#8-duplicate-changeset-ids)
9. [Rollback Does Nothing](#9-rollback-does-nothing)
10. [Column Rename Breaks Application](#10-column-rename-breaks-application)
11. [Dropping Column Too Early](#11-dropping-column-too-early)
12. [Index Creation Blocks Production](#12-index-creation-blocks-production)

---

## 1. Validation Failed

### Classification
**Validation / Checksum Issue**

### Internal Mechanics
When Liquibase runs, it:
1. Loads the changelog file(s)
2. Queries `DATABASECHANGELOG` for executed ChangeSets
3. Compares each ChangeSet's `id + author + filepath` combination
4. **Validates uniqueness** across the entire changelog history

The `ValidationFailedException` is thrown by `DatabaseChangeLog.validate()` when:
- Duplicate `id + author + filepath` detected
- ChangeSet marked as executed but missing from current changelog
- Preconditions fail on the target database

### Root Cause Analysis

**Why this happens:**
- **Copy-paste errors**: Developer duplicates a ChangeSet without changing ID
- **Environment mismatch**: Different changelog loaded in dev vs prod
- **Deleted ChangeSet**: A previously executed ChangeSet removed from changelog (severe violation)
- **File path changes**: Renamed/moved changelog files without updating `DATABASECHANGELOG.FILENAME`

**Production risk:**
- Migration halts completely
- Deployment pipeline blocked
- Impossible to determine actual schema state

### Resolution Strategy

#### ✅ Recommended (Safe)
1. **For duplicate IDs:**
   ```bash
   # Find the duplicate
   grep -r "id=\"problematic-id\"" db/changelog/
   # Change one to a unique ID (must be a NEW ChangeSet)
   ```
   
2. **For deleted ChangeSets:**
   ```sql
   -- NEVER delete from DATABASECHANGELOG unless emergency
   -- Instead, add the ChangeSet back with empty/commented content
   ```

3. **For environment mismatch:**
   ```bash
   # Ensure same changelog version deployed everywhere
   # Use Git tags/commits to track changelog versions
   git log --oneline db/changelog/
   ```

#### ⚠️ Conditional
- **Missing ChangeSet recovery**: If a ChangeSet was genuinely removed by mistake, re-add it with original content and mark as `runAlways="false"`

#### ❌ Anti-patterns
- **Deleting rows from `DATABASECHANGELOG`**: Breaks audit trail, causes drift
- **Changing IDs of executed ChangeSets**: Liquibase will try to re-run them
- **Using same ID across different files**: Relies on filepath uniqueness (fragile)

### Verification
```sql
-- Check for duplicates in tracking table
SELECT id, author, filename, COUNT(*) 
FROM DATABASECHANGELOG 
GROUP BY id, author, filename 
HAVING COUNT(*) > 1;

-- Verify changelog ordering
SELECT orderexecuted, id, author, filename, dateexecuted 
FROM DATABASECHANGELOG 
ORDER BY orderexecuted;
```

### Prevention
- **ID Convention**: Use `YYYYMMDD-HHMM-description` format (ensures uniqueness)
- **Code Review**: Check for duplicate IDs before merge
- **CI Validation**: Run `liquibase validate` in pull request pipeline
- **Immutability Rule**: Never modify/delete executed ChangeSets

---

## 2. Checksum Mismatch

### Classification
**Validation / Checksum Issue**

### Internal Mechanics
Liquibase calculates MD5 checksum for each ChangeSet:
1. **At execution time**: Checksum stored in `DATABASECHANGELOG.MD5SUM`
2. **At next run**: Recalculates checksum from current changelog content
3. **Comparison**: If checksums differ, throws `ValidationFailedException`

Checksum includes:
- ChangeSet attributes (`id`, `author`, `dbms`, etc.)
- All change tags (`<createTable>`, `<sql>`, etc.)
- **Exact content** including whitespace in `<sql>` tags

### Root Cause Analysis

**Why this happens:**
- **Edited executed ChangeSet**: Developer "fixes" typo or adjusts SQL
- **Line ending changes**: Windows (CRLF) ↔ Unix (LF) conversion
- **Formatter/IDE auto-format**: Adds spaces, reorders attributes
- **Liquibase version upgrade**: Checksum algorithm changed (rare, but happened in 3.x → 4.x)
- **Generated SQL differences**: `<sql>` with dynamic content or comments

**Production risk:**
- Blocks deployment until resolved
- Temptation to use `clearCheckSums` (dangerous)
- Indicates potential schema drift if change was intentional

### Resolution Strategy

#### ✅ Recommended (Safe)
1. **If edit was unintentional (formatting only):**
   ```bash
   # Revert the changelog to original content
   git diff db/changelog/changelog.xml
   git checkout HEAD -- db/changelog/changelog.xml
   ```

2. **If edit was intentional (fixing a bug in SQL):**
   ```xml
   <!-- DO NOT edit the old ChangeSet -->
   <!-- Add a NEW ChangeSet to correct the mistake -->
   <changeSet id="2024-01-28-fix-typo" author="developer">
       <sql>ALTER TABLE users MODIFY email VARCHAR(255);</sql>
   </changeSet>
   ```

3. **Update checksum explicitly (last resort):**
   ```bash
   liquibase update-sql --output-file=review.sql  # Review first
   liquibase clearCheckSums  # Only if confident no real drift
   liquibase update
   ```

#### ⚠️ Conditional
- **For line-ending issues across team:**
  ```bash
  # Standardize in .gitattributes
  *.xml text eol=lf
  *.sql text eol=lf
  ```
  Then run `clearCheckSums` ONCE after team-wide normalization

#### ❌ Anti-patterns
- **Routine use of `clearCheckSums`**: Masks real problems
- **Editing executed ChangeSets "just to fix typos"**: Violates immutability
- **Running `clearCheckSums` in production without investigation**: Dangerous

### Verification
```sql
-- Compare checksums
SELECT id, author, md5sum, dateexecuted 
FROM DATABASECHANGELOG 
WHERE id = 'problematic-changeset-id';

-- After clearCheckSums, verify new checksums match
liquibase status --verbose
```

### Prevention
- **`.gitattributes` enforcement**: Normalize line endings
- **Pre-commit hooks**: Block modifications to executed ChangeSets
  ```bash
  # In pre-commit hook
  git diff --cached --name-only | grep "db/changelog/" | while read file; do
    # Check if file has executed ChangeSets
    # Warn if modified
  done
  ```
- **Immutability culture**: "Executed ChangeSets are immutable. Always add new ones."
- **Checksum validation in CI**: Run `liquibase validate` before merge

---

## 3. DATABASECHANGELOGLOCK Stuck

### Classification
**Locking Issue**

### Internal Mechanics
Liquibase uses pessimistic locking:
1. **Before migration**: `UPDATE DATABASECHANGELOGLOCK SET LOCKED=TRUE, LOCKEDBY='hostname', LOCKGRANTED=NOW() WHERE ID=1`
2. **After migration**: `UPDATE DATABASECHANGELOGLOCK SET LOCKED=FALSE WHERE ID=1`
3. **On startup**: Checks if `LOCKED=TRUE`; if yes, waits or fails

The lock protects against:
- Concurrent migrations from multiple instances
- Race conditions in distributed deployments

**Lock acquisition logic** (simplified):
```java
// liquibase.lockservice.StandardLockService
if (isDatabaseChangeLogLockTableCreated()) {
    if (isLocked()) {
        throw new LockException("Database locked by " + lockedBy);
    }
    acquireLock();
}
```

### Root Cause Analysis

**Why this happens:**
- **Application crash**: JVM killed before `finally` block releases lock
- **Network interruption**: Connection lost mid-migration
- **Container/pod restart**: Kubernetes kills pod during migration
- **Force kill**: `kill -9` or OOM killer
- **Transaction timeout**: Long-running migration times out, but lock persists

**Production risk:**
- All future migrations blocked
- Manual intervention required
- Potential for half-applied migration (see next issue)

### Resolution Strategy

#### ✅ Recommended (Safe)
1. **Check if migration actually running:**
   ```sql
   -- Check lock status
   SELECT * FROM DATABASECHANGELOGLOCK;
   
   -- Check for active transactions
   -- PostgreSQL:
   SELECT pid, usename, state, query_start, query 
   FROM pg_stat_activity 
   WHERE datname = 'your_db' AND state != 'idle';
   
   -- MySQL:
   SHOW PROCESSLIST;
   ```

2. **If confirmed no active migration:**
   ```bash
   # Use Liquibase command
   liquibase releaseLocks
   ```
   
   OR manually:
   ```sql
   UPDATE DATABASECHANGELOGLOCK SET LOCKED=FALSE, LOCKEDBY=NULL, LOCKGRANTED=NULL WHERE ID=1;
   ```

3. **Verify database state:**
   ```sql
   -- Check last executed ChangeSet
   SELECT * FROM DATABASECHANGELOG ORDER BY orderexecuted DESC LIMIT 1;
   
   -- Compare with expected schema
   ```

#### ⚠️ Conditional
- **If migration was actually running**: DO NOT release lock. Wait for completion or investigate why it's slow.

#### ❌ Anti-patterns
- **Releasing lock without investigation**: May interrupt active migration
- **Deleting lock table**: Breaks future lock mechanism
- **Disabling lock entirely**: Removes concurrency protection

### Verification
```sql
-- After release, confirm
SELECT * FROM DATABASECHANGELOGLOCK;
-- Should show LOCKED=FALSE

-- Test new migration
liquibase status
liquibase update
```

### Prevention
- **Graceful shutdown**: Ensure applications wait for Liquibase to complete
  ```yaml
  # Kubernetes example
  spec:
    terminationGracePeriodSeconds: 300
    lifecycle:
      preStop:
        exec:
          command: ["/bin/sh", "-c", "sleep 10"]
  ```
  
- **Single migration instance**: Use init containers or migration jobs
  ```yaml
  # Kubernetes init container
  initContainers:
  - name: liquibase-migration
    image: liquibase/liquibase
    command: ["liquibase", "update"]
  ```
  
- **Timeout configuration**:
  ```properties
  liquibase.command.timeout=1800
  ```
  
- **Monitoring**: Alert on stuck locks
  ```sql
  -- Alert if lock held > 10 minutes
  SELECT * FROM DATABASECHANGELOGLOCK 
  WHERE LOCKED=TRUE 
  AND LOCKGRANTED < NOW() - INTERVAL '10 minutes';
  ```

---

## 4. Multiple Instances Competing for Lock

### Classification
**Locking Issue**

### Internal Mechanics
When multiple Liquibase instances start simultaneously:
1. Each tries to acquire lock
2. Only one succeeds
3. Others wait (default: 5 minutes) or fail immediately

**Race condition window:**
- Between checking `LOCKED=FALSE` and setting `LOCKED=TRUE`
- Database isolation level determines safety
- Most databases handle this correctly, but **retries can cause issues**

### Root Cause Analysis

**Why this happens:**
- **Kubernetes horizontal scaling**: Multiple pods start simultaneously, all run Liquibase
- **Blue-green deployment**: New version starts while old version still running migrations
- **CI/CD + application startup**: Both trigger migrations at same time
- **Misconfigured init strategy**: Application startup hook runs Liquibase instead of dedicated job

**Production risk:**
- Unnecessary wait times in startup
- One instance may fail if timeout expires
- Log noise and confusion during incidents
- Rare: If locking mechanism fails, **double execution risk**

### Resolution Strategy

#### ✅ Recommended (Safe)
1. **Use dedicated migration job (Kubernetes):**
   ```yaml
   apiVersion: batch/v1
   kind: Job
   metadata:
     name: liquibase-migration
   spec:
     template:
       spec:
         containers:
         - name: liquibase
           image: liquibase/liquibase
           command: ["liquibase", "update"]
         restartPolicy: Never
     backoffLimit: 3
   
   # Application pods DO NOT run Liquibase
   ```

2. **Disable auto-run in application:**
   ```properties
   # Spring Boot
   spring.liquibase.enabled=false
   
   # Or run only on specific profile
   spring.liquibase.enabled=${LIQUIBASE_ENABLED:false}
   ```

3. **Leader election pattern:**
   ```java
   // Only run Liquibase if this instance is leader
   if (isLeader()) {
       liquibase.update();
   }
   ```

#### ⚠️ Conditional
- **Allow waiting with increased timeout:**
  ```properties
  liquibase.lockWaitTime=600  # 10 minutes
  ```
  Only acceptable for small deployments where migration delay is acceptable.

#### ❌ Anti-patterns
- **Disabling locking**: Extremely dangerous
- **Running migrations on every pod**: Wastes resources, causes contention
- **Ignoring lock failures**: May indicate deeper issues

### Verification
```bash
# Check application logs for lock contention
kubectl logs -l app=myapp | grep -i "waiting for lock"

# Verify only one migration ran
kubectl logs -l job-name=liquibase-migration
```

### Prevention
- **Architecture decision**: Migrations run BEFORE application pods start
- **CI/CD pipeline**: Separate migration step before deployment
  ```yaml
  # Example pipeline
  steps:
    - name: Database Migration
      run: liquibase update
    - name: Deploy Application
      run: kubectl apply -f deployment.yaml
  ```
- **Document strategy**: Make it clear who runs migrations (CI vs app vs job)
- **Monitoring**: Alert on multiple concurrent lock attempts

---

## 5. Half-Applied Migration After Lock Release

### Classification
**Locking Issue + Transaction Issue**

### Internal Mechanics
Critical sequence of events:
1. Liquibase acquires lock
2. Begins transaction (if supported)
3. **DDL executes** (may auto-commit on some databases)
4. **Crash occurs** before Liquibase inserts into `DATABASECHANGELOG`
5. Lock eventually released (timeout or manual)
6. **Schema changed, but Liquibase thinks it didn't run**

**Database-specific behavior:**
- **PostgreSQL**: DDL is transactional (safe)
- **MySQL**: DDL auto-commits (dangerous)
- **Oracle**: DDL auto-commits (dangerous)
- **SQL Server**: DDL is transactional (safe)

### Root Cause Analysis

**Why this happens:**
- Database crashed during DDL execution
- Lock released manually while migration was running
- Process killed between DDL execution and tracking table insert
- Network partition between Liquibase and database

**Production risk:**
- **Schema drift**: Actual schema ≠ Liquibase's understanding
- **Re-execution attempts fail**: DDL tries to create existing object
- **Data corruption**: If ChangeSet runs twice partially

### Resolution Strategy

#### ✅ Recommended (Safe)
1. **Investigate actual schema state:**
   ```sql
   -- Check if table/column exists
   SELECT * FROM information_schema.tables WHERE table_name = 'new_table';
   SELECT * FROM information_schema.columns WHERE table_name = 'users' AND column_name = 'new_column';
   ```

2. **Compare with `DATABASECHANGELOG`:**
   ```sql
   -- Find last executed ChangeSet
   SELECT * FROM DATABASECHANGELOG ORDER BY orderexecuted DESC LIMIT 10;
   
   -- Check if problematic ChangeSet is there
   SELECT * FROM DATABASECHANGELOG WHERE id = 'problematic-id';
   ```

3. **Manual reconciliation:**
   
   **Case A: Schema changed, not tracked:**
   ```sql
   -- Manually insert into DATABASECHANGELOG
   -- Get exact values from changelog file
   INSERT INTO DATABASECHANGELOG (
       ID, AUTHOR, FILENAME, DATEEXECUTED, ORDEREXECUTED, 
       EXECTYPE, MD5SUM, DESCRIPTION, COMMENTS, TAG, 
       LIQUIBASE, CONTEXTS, LABELS, DEPLOYMENT_ID
   ) VALUES (
       'changeset-id', 'author', 'db/changelog/file.xml',
       NOW(), (SELECT MAX(orderexecuted)+1 FROM DATABASECHANGELOG),
       'EXECUTED', 'checksum-value', 'createTable tableName=new_table',
       '', NULL, '4.x.x', NULL, NULL, 'manual-fix'
   );
   ```
   
   **Case B: Schema not changed, tracked:**
   ```sql
   -- Remove from tracking table
   DELETE FROM DATABASECHANGELOG WHERE id = 'problematic-id' AND author = 'author';
   -- Then run migration again
   ```

#### ⚠️ Conditional
- **Use `changeLogSync` with caution:**
  ```bash
  # Marks ChangeSet as executed WITHOUT running it
  liquibase changelogSync
  # Only use if you're 100% certain schema matches changelog
  ```

#### ❌ Anti-patterns
- **Blindly running `update` again**: May fail or cause partial re-execution
- **Dropping and recreating objects**: Loses data
- **Ignoring the drift**: Compounds over time

### Verification
```bash
# Generate SQL without executing
liquibase update-sql --output-file=pending.sql

# Review pending.sql to see what Liquibase thinks needs to run
# Compare with actual schema

# After fix, verify
liquibase validate
liquibase status --verbose
```

### Prevention
- **Use transactional databases**: PostgreSQL, SQL Server
- **For non-transactional DDL**: Break ChangeSets into smaller units
  ```xml
  <!-- Bad: Multiple DDL in one ChangeSet -->
  <changeSet id="1" author="dev">
      <createTable tableName="t1"/>
      <createTable tableName="t2"/>
      <createIndex tableName="t1"/>
  </changeSet>
  
  <!-- Good: One DDL per ChangeSet -->
  <changeSet id="1" author="dev">
      <createTable tableName="t1"/>
  </changeSet>
  <changeSet id="2" author="dev">
      <createTable tableName="t2"/>
  </changeSet>
  ```
  
- **Idempotent ChangeSets**: Use preconditions
  ```xml
  <changeSet id="1" author="dev">
      <preConditions onFail="MARK_RAN">
          <not><tableExists tableName="users"/></not>
      </preConditions>
      <createTable tableName="users"/>
  </changeSet>
  ```
  
- **Health checks**: After deployment, verify schema matches expectations
- **Monitoring**: Alert on lock duration anomalies

---

## 6. Changelog Not Found

### Classification
**Changelog & Parsing Issue**

### Internal Mechanics
Liquibase searches for changelog via:
1. **Classpath lookup**: `liquibase.change-log=classpath:/db/changelog/changelog.xml`
2. **Filesystem lookup**: `liquibase.change-log=file:/path/to/changelog.xml`
3. **Relative path**: Depends on working directory

**Resolution process:**
```java
// liquibase.resource.ResourceAccessor
ResourceAccessor resourceAccessor = new ClassLoaderResourceAccessor();
InputStream stream = resourceAccessor.openStream(changeLogFile);
if (stream == null) {
    throw new ChangeLogParseException("Changelog not found: " + changeLogFile);
}
```

### Root Cause Analysis

**Why this happens:**
- **Different working directory**: Local dev vs CI vs container
  - Dev: `./gradlew liquibaseUpdate` (project root)
  - CI: `/builds/project/` 
  - Container: `/app/`
  
- **Classpath mismatch**: 
  - JAR built with changelog in `src/main/resources/db/changelog/`
  - Runtime expects it in `db/changelog/`
  
- **Case sensitivity**: Linux vs Windows/Mac
  - `changelog.xml` vs `Changelog.xml`
  
- **Missing file in build**: Changelog not packaged in JAR/Docker image

**Production risk:**
- Deployment fails immediately
- May fall back to old changelog (dangerous if path changes)
- Silent failure if error handling is poor

### Resolution Strategy

#### ✅ Recommended (Safe)
1. **Use classpath with absolute path from resources root:**
   ```properties
   liquibase.change-log=classpath:/db/changelog/db.changelog-master.xml
   ```
   
   Ensure file is in `src/main/resources/db/changelog/db.changelog-master.xml`

2. **Verify packaging:**
   ```bash
   # Check JAR contents
   jar -tf target/app.jar | grep changelog
   
   # Check Docker image
   docker run --rm myapp ls -la /app/db/changelog/
   ```

3. **Use environment-specific configuration:**
   ```yaml
   # application.yml
   spring:
     liquibase:
       change-log: ${LIQUIBASE_CHANGELOG:classpath:/db/changelog/db.changelog-master.xml}
   ```

#### ⚠️ Conditional
- **Filesystem path for CLI usage:**
  ```bash
  liquibase --changelog-file=src/main/resources/db/changelog/db.changelog-master.xml update
  ```
  Only for direct CLI execution, not for packaged applications.

#### ❌ Anti-patterns
- **Relative paths without documentation**: Fragile across environments
- **Hardcoded absolute paths**: Breaks across machines
  ```properties
  # Bad
  liquibase.change-log=/home/developer/project/db/changelog.xml
  ```
- **Different paths in different environments**: Causes subtle bugs

### Verification
```bash
# Test locally
liquibase --changelog-file=<path> validate

# Test in container
docker run --rm myapp liquibase validate

# Check application startup logs
grep -i "liquibase" application.log | grep -i "changelog"
```

### Prevention
- **Standardize path convention**: Always use `classpath:/db/changelog/db.changelog-master.xml`
- **Document in README**: Clear instructions for dev, CI, production
- **Verify in CI**: Run `liquibase validate` after build
- **Build verification**:
  ```bash
  # In CI pipeline
  jar -tf target/app.jar | grep "db/changelog/db.changelog-master.xml" || exit 1
  ```

---

## 7. include / includeAll Ordering Problems

### Classification
**Changelog & Parsing Issue**

### Internal Mechanics
Liquibase processes `includeAll`:
1. **Reads directory**: Lists all files
2. **Sorts lexicographically**: `001_file.xml`, `002_file.xml`, etc.
3. **Executes in sorted order**: NOT creation time, NOT modification time

**Key behavior:**
- **`include`**: Explicit order, you control sequence
- **`includeAll`**: Implicit order, filesystem-dependent
- **Relative paths**: Resolved relative to parent changelog location

```xml
<databaseChangeLog>
    <!-- Explicit order -->
    <include file="v1.0/001_create_users.xml"/>
    <include file="v1.0/002_create_orders.xml"/>
    
    <!-- Implicit lexicographic order -->
    <includeAll path="v1.0/"/>
</databaseChangeLog>
```

### Root Cause Analysis

**Why this happens:**
- **New file inserted alphabetically before expected**: 
  - Had: `001_users.xml`, `002_orders.xml`
  - Added: `001a_roles.xml` → runs before orders (wrong dependency)
  
- **Operating system differences**:
  - Linux: Case-sensitive sorting
  - Windows/Mac: Case-insensitive sorting
  - `File.xml` vs `file.xml` may sort differently
  
- **Timestamp-based naming**: 
  - `2024-01-15-users.xml`, `2024-01-14-orders.xml` (wrong order)
  
- **Missing zero-padding**:
  - `1_users.xml`, `10_orders.xml`, `2_products.xml` → `1, 10, 2` (wrong)

**Production risk:**
- Foreign key errors (referenced table doesn't exist yet)
- Data migration fails (source table missing)
- Different execution order in CI vs prod (if filesystem differs)

### Resolution Strategy

#### ✅ Recommended (Safe)
1. **Use explicit `include` for critical ordering:**
   ```xml
   <databaseChangeLog>
       <include file="db/changelog/001_create_users.xml"/>
       <include file="db/changelog/002_create_orders.xml"/>
       <include file="db/changelog/003_create_products.xml"/>
   </databaseChangeLog>
   ```

2. **Strict naming convention for `includeAll`:**
   ```
   db/changelog/
       001_create_schema.xml
       002_create_users_table.xml
       003_create_orders_table.xml
       ...
       099_final_migration.xml
   ```
   - **Zero-padded**: `001`, `002`, not `1`, `2`
   - **Never insert between**: If need to add after `002`, use `003` and renumber others (risky) or use `002a` (hacky)

3. **Version-based directories:**
   ```xml
   <databaseChangeLog>
       <includeAll path="db/changelog/v1.0/"/>
       <includeAll path="db/changelog/v1.1/"/>
       <includeAll path="db/changelog/v2.0/"/>
   </databaseChangeLog>
   ```

#### ⚠️ Conditional
- **Append-only strategy**: Only add new files with incremented numbers
  ```
  # When adding new migration
  # Find highest number: ls -1 db/changelog/ | tail -1
  # 099_last_migration.xml
  # New file: 100_new_migration.xml
  ```

#### ❌ Anti-patterns
- **Random file names**: `users.xml`, `orders.xml` → undefined order
- **Timestamp without padding**: `20240115.xml`, `202401141030.xml`
- **Renaming executed files**: Breaks `DATABASECHANGELOG.FILENAME` tracking
- **Mixing `include` and `includeAll` carelessly**: Hard to reason about order

### Verification
```bash
# Preview execution order
liquibase status --verbose

# Check actual execution order
SELECT orderexecuted, filename, id, author, dateexecuted 
FROM DATABASECHANGELOG 
ORDER BY orderexecuted;

# List files in lexicographic order (test locally)
ls -1v db/changelog/*.xml
```

### Prevention
- **Naming convention document**:
  ```
  db/changelog/
      {version}_{sequence}_{description}.xml
  Examples:
      v1.0_001_create_users.xml
      v1.0_002_create_orders.xml
  ```
  
- **Linter/validator**: Check file naming in CI
  ```bash
  # CI check
  for file in db/changelog/*.xml; do
      if ! [[ "$file" =~ ^db/changelog/[0-9]{3}_ ]]; then
          echo "Invalid file name: $file"
          exit 1
      fi
  done
  ```
  
- **Code review checklist**: Verify new files have correct sequence number
- **Prefer `include` over `includeAll`**: Explicit is better than implicit

---

## 8. Duplicate ChangeSet IDs

### Classification
**Changelog & Parsing Issue**

### Internal Mechanics
Liquibase uniquely identifies a ChangeSet by:
```
PRIMARY KEY: id + author + filename
```

**Validation happens at:**
1. **Changelog parsing**: Checks for duplicates within current changelog tree
2. **Execution comparison**: Compares current changelog against `DATABASECHANGELOG`

```java
// liquibase.changelog.DatabaseChangeLog
for (ChangeSet changeSet : changeSets) {
    String key = changeSet.toString(); // id:author:filepath
    if (seenChangeSets.contains(key)) {
        throw new DuplicateChangeSetException(changeSet);
    }
    seenChangeSets.add(key);
}
```

### Root Cause Analysis

**Why this happens:**
- **Copy-paste error**: Developer duplicates ChangeSet, forgets to change ID
  ```xml
  <changeSet id="1" author="dev">...</changeSet>
  <changeSet id="1" author="dev">...</changeSet> <!-- Duplicate! -->
  ```
  
- **Poor ID convention**: Using `id="1"`, `id="2"` across multiple developers/branches
  
- **Merge conflicts**: Two branches add ChangeSet with same ID
  ```
  Branch A: <changeSet id="1" author="alice">
  Branch B: <changeSet id="1" author="bob">
  ```
  
- **Misunderstanding uniqueness**: Thinking different filenames make IDs unique (they DO, but fragile)

**Production risk:**
- Deployment blocked immediately
- Confusion about which ChangeSet actually ran
- Merge conflicts during git merge

### Resolution Strategy

#### ✅ Recommended (Safe)
1. **Change one ID to be unique:**
   ```xml
   <!-- Before -->
   <changeSet id="1" author="dev">
       <createTable tableName="users"/>
   </changeSet>
   <changeSet id="1" author="dev">  <!-- Duplicate -->
       <createTable tableName="orders"/>
   </changeSet>
   
   <!-- After -->
   <changeSet id="1" author="dev">
       <createTable tableName="users"/>
   </changeSet>
   <changeSet id="2" author="dev">
       <createTable tableName="orders"/>
   </changeSet>
   ```

2. **Use UUID or timestamp-based IDs:**
   ```xml
   <changeSet id="2024-01-28-1430-create-users" author="alice">
       <createTable tableName="users"/>
   </changeSet>
   <changeSet id="2024-01-28-1445-create-orders" author="bob">
       <createTable tableName="orders"/>
   </changeSet>
   ```

3. **For cross-file duplicates (rare):**
   ```bash
   # Find duplicates across files
   grep -r "<changeSet id=" db/changelog/ | awk -F'id="' '{print $2}' | awk -F'"' '{print $1}' | sort | uniq -d
   
   # Change ID in one of the files
   ```

#### ⚠️ Conditional
- **Same ID, different author**: Technically allowed but confusing
  ```xml
  <changeSet id="1" author="alice">...</changeSet>
  <changeSet id="1" author="bob">...</changeSet>  <!-- Legal but bad practice -->
  ```

#### ❌ Anti-patterns
- **Deleting one duplicate**: If already executed, causes "missing ChangeSet" error
- **Changing both IDs**: Confusing, loses traceability
- **Relying on filename uniqueness**: Fragile if files get renamed/moved

### Verification
```bash
# Check for duplicates before deployment
liquibase validate

# Find duplicates in tracking table (shouldn't happen, but check)
SELECT id, author, filename, COUNT(*) as cnt
FROM DATABASECHANGELOG
GROUP BY id, author, filename
HAVING COUNT(*) > 1;
```

### Prevention
- **ID convention with uniqueness guarantee**:
  ```
  Format: {YYYYMMDD}-{HHMM}-{developer-initials}-{description}
  Example: 20240128-1430-jd-create-users-table
  ```
  
- **Code review**: Check for duplicate IDs before merge
- **Pre-commit hook**:
  ```bash
  # .git/hooks/pre-commit
  duplicates=$(grep -h 'changeSet id=' db/changelog/*.xml | sort | uniq -d)
  if [ -n "$duplicates" ]; then
      echo "Duplicate changeSet IDs found!"
      echo "$duplicates"
      exit 1
  fi
  ```
  
- **CI validation**: Run `liquibase validate` in PR pipeline
- **Team training**: Explain `id + author + filename` as composite key

---

## 9. Rollback Does Nothing

### Classification
**Transaction & Rollback Issue**

### Internal Mechanics
Liquibase rollback requires:
1. **Explicit rollback definition** in ChangeSet
2. **Rollback strategy** (by tag, count, or date)

**Rollback resolution:**
```xml
<!-- Auto-generated rollback (only for some change types) -->
<changeSet id="1" author="dev">
    <createTable tableName="users"/>
    <!-- Liquibase auto-generates: DROP TABLE users -->
</changeSet>

<!-- Custom rollback -->
<changeSet id="2" author="dev">
    <sql>INSERT INTO config VALUES ('key', 'value');</sql>
    <rollback>
        DELETE FROM config WHERE key = 'key';
    </rollback>
</changeSet>

<!-- No rollback -->
<changeSet id="3" author="dev">
    <sql>UPDATE users SET status = 'active';</sql>
    <!-- Rollback: NOTHING HAPPENS -->
</changeSet>
```

**Auto-rollback supported for:**
- `createTable`, `dropTable`
- `addColumn`, `dropColumn`
- `createIndex`, `dropIndex`
- NOT supported: `<sql>`, `<sqlFile>`, data changes

### Root Cause Analysis

**Why rollback does nothing:**
- **No `<rollback>` tag defined**: For `<sql>` ChangeSets, rollback must be explicit
- **Empty rollback**: `<rollback/>`
- **Database doesn't support transactional DDL**: 
  - MySQL: DDL auto-commits, rollback only affects current transaction
  - Oracle: Same issue
- **Rollback not tested**: Written but never verified

**Production risk:**
- Cannot revert bad migrations
- Manual schema fixes required
- Downtime during incident response

### Resolution Strategy

#### ✅ Recommended (Safe)
1. **Always define rollback for `<sql>` ChangeSets:**
   ```xml
   <changeSet id="1" author="dev">
       <sql>
           ALTER TABLE users ADD COLUMN email VARCHAR(255);
       </sql>
       <rollback>
           ALTER TABLE users DROP COLUMN email;
       </rollback>
   </changeSet>
   ```

2. **For data changes, write compensating logic:**
   ```xml
   <changeSet id="2" author="dev">
       <update tableName="users">
           <column name="status" value="active"/>
           <where>status = 'pending'</where>
       </update>
       <rollback>
           <update tableName="users">
               <column name="status" value="pending"/>
               <where>status = 'active'</where>
           </update>
       </rollback>
   </changeSet>
   ```

3. **Test rollback in dev/staging:**
   ```bash
   # Apply migration
   liquibase update
   
   # Test rollback
   liquibase rollback-count 1
   
   # Verify schema reverted
   # Re-apply
   liquibase update
   ```

#### ⚠️ Conditional
- **Mark as non-rollbackable explicitly:**
   ```xml
   <changeSet id="3" author="dev">
       <sql>DROP TABLE legacy_table;</sql>
       <rollback>
           <!-- Intentionally empty: cannot rollback data loss -->
       </rollback>
   </changeSet>
   ```
   Document why rollback is impossible.

#### ❌ Anti-patterns
- **Assuming rollback "just works"**: Always test
- **No rollback for destructive changes**: Should at least document impossibility
- **Complex rollback logic**: If rollback is as complex as forward migration, reconsider approach

### Verification
```bash
# Preview rollback SQL
liquibase rollback-sql --count=1 --output-file=rollback-preview.sql

# Review rollback-preview.sql
# If empty or "-- No rollback", investigate

# Test in staging
liquibase rollback-count 1
# Verify schema
# Re-apply
liquibase update
```

### Prevention
- **Rollback required policy**: Every ChangeSet must have rollback or documented reason why not
- **Code review checklist**: "Does this ChangeSet have a rollback?"
- **Testing protocol**: All migrations tested with rollback before production
- **CI enforcement**:
  ```bash
  # Check for <sql> without <rollback>
  for file in db/changelog/*.xml; do
      if grep -q "<sql>" "$file" && ! grep -q "<rollback>" "$file"; then
          echo "Missing rollback in $file"
          exit 1
      fi
  done
  ```

---

## 10. Column Rename Breaks Application

### Classification
**Schema Evolution Pitfall**

### Internal Mechanics
When you rename a column:
```sql
ALTER TABLE users RENAME COLUMN old_name TO new_name;
```

**What happens:**
1. **Database**: Column renamed immediately (DDL)
2. **Old application code**: Still references `old_name` → **SQLException**
3. **New application code**: References `new_name` → Works

**No backward compatibility window** = Zero-downtime deployment impossible.

### Root Cause Analysis

**Why this breaks applications:**
- **Deployed application expects old column name**
- **Blue-green deployment**: Both versions run simultaneously
- **Rolling updates**: Old pods still serving traffic
- **Long-running queries**: Started before migration, finish after

**Production risk:**
- **Immediate outage**: All queries referencing old column fail
- **Partial failures**: Some requests succeed (hitting new pods), others fail (old pods)
- **Data loss**: If application has fallback logic that masks errors

### Resolution Strategy

#### ✅ Recommended (Safe) - Multi-Phase Approach

**Phase 1: Add new column, copy data**
```xml
<changeSet id="1-add-new-column" author="dev">
    <addColumn tableName="users">
        <column name="email_address" type="VARCHAR(255)"/>
    </addColumn>
    <sql>UPDATE users SET email_address = old_email;</sql>
</changeSet>
```

Deploy application v1.1: Reads both columns, writes to both
```java
// Application code v1.1
String email = user.getEmailAddress() != null ? user.getEmailAddress() : user.getOldEmail();
user.setEmailAddress(email);
user.setOldEmail(email); // Write to both
```

**Phase 2: Drop old column (after all instances updated)**
```xml
<changeSet id="2-drop-old-column" author="dev">
    <dropColumn tableName="users" columnName="old_email"/>
</changeSet>
```

Deploy application v1.2: Only references new column

**Phase 3: Cleanup**
```java
// Application code v1.2
String email = user.getEmailAddress(); // Only new column
user.setEmailAddress(email);
```

#### ⚠️ Conditional - Database Views (PostgreSQL, MySQL)
```sql
-- Create view with old column name
CREATE OR REPLACE VIEW users_compat AS
SELECT 
    id, 
    email_address AS old_email,  -- Alias for backward compat
    email_address,
    ...
FROM users;

-- Application uses view instead of table
```

**Caveat**: Doesn't work for INSERT/UPDATE unless you add triggers.

#### ❌ Anti-patterns
- **Direct rename in production**: Immediate outage
- **Assuming "quick deployment" is safe**: Even 30 seconds causes errors
- **Feature flags without data compatibility**: Code may be disabled but database schema changed

### Verification
```bash
# Before Phase 2, verify all instances updated
kubectl get pods -l app=myapp -o jsonpath='{.items[*].spec.containers[*].image}'
# Ensure all show v1.1 or later

# Check for errors in logs
kubectl logs -l app=myapp --since=10m | grep -i "column.*not found"
```

### Prevention
- **Expand-contract pattern**: Always add before remove
  1. Expand: Add new column/table
  2. Dual-write: Application writes both old and new
  3. Contract: Drop old column/table
  
- **Schema change review checklist**:
  - [ ] Does this break running application?
  - [ ] Can old and new code coexist?
  - [ ] Is there a backward-compatible path?
  
- **Automated compatibility checks**: Static analysis to detect schema-breaking changes
- **Canary deployments**: Deploy to 1% of traffic first, monitor errors

---

## 11. Dropping Column Too Early

### Classification
**Schema Evolution Pitfall**

### Internal Mechanics
```sql
DROP COLUMN old_column;
```

**Impact timeline:**
1. **T+0**: DDL executes, column gone from database
2. **T+0 to T+rollout**: Old application code tries to SELECT/INSERT/UPDATE → **SQLException**
3. **T+rollout**: All instances updated, errors stop

**But also:**
- **Background jobs**: May still reference old column (cron jobs, workers)
- **Reporting tools**: Dashboards, analytics queries
- **Third-party integrations**: External systems querying database directly

### Root Cause Analysis

**Why this happens:**
- **Incomplete dependency analysis**: Didn't check all code paths
- **Forgotten background processes**: Scheduled jobs not updated
- **External consumers**: API consumers, data pipelines, BI tools
- **Eager cleanup**: Removing "unused" column that's still referenced

**Production risk:**
- **Application crashes**: NullPointerException, SQLException
- **Data loss**: If code has fallback logic that silently ignores missing column
- **Reporting failures**: Dashboards break, data pipelines fail

### Resolution Strategy

#### ✅ Recommended (Safe) - Multi-Phase Removal

**Phase 1: Stop writing to column (weeks before removal)**
```java
// Application code v1.0
user.setOldColumn(null); // Stop writing
// Monitor: No business logic depends on this column
```

**Phase 2: Mark as deprecated, monitor usage (1-2 weeks)**
```sql
-- Add comment to column
COMMENT ON COLUMN users.old_column IS 'DEPRECATED: Will be removed on 2024-02-15';

-- Monitor queries (PostgreSQL)
SELECT query, calls, total_time 
FROM pg_stat_statements 
WHERE query LIKE '%old_column%';
```

**Phase 3: Stop reading from column (1 week before removal)**
```java
// Application code v1.1
// String value = user.getOldColumn(); // Remove all reads
```

**Phase 4: Drop column (after verification)**
```xml
<changeSet id="drop-old-column" author="dev">
    <preConditions onFail="WARN">
        <sqlCheck expectedResult="0">
            -- Check no recent usage (adjust based on DB)
            SELECT COUNT(*) FROM monitoring_table 
            WHERE column_accessed = 'old_column' 
            AND access_time > NOW() - INTERVAL '7 days'
        </sqlCheck>
    </preConditions>
    <dropColumn tableName="users" columnName="old_column"/>
</changeSet>
```

#### ⚠️ Conditional - Feature Flag Protection
```java
// Application code with safety check
if (featureFlags.isEnabled("use_old_column")) {
    String value = user.getOldColumn();
}
```

Only drop column after feature flag off for 2+ weeks.

#### ❌ Anti-patterns
- **Dropping column same deployment as code change**: Race condition
- **No grace period**: Doesn't account for background jobs, external consumers
- **Assuming "unused" means safe**: May be used in ways you don't see

### Verification
```sql
-- Before drop, check for recent reads (if you have query logging)
-- PostgreSQL example
SELECT query, calls, last_call 
FROM pg_stat_statements 
WHERE query LIKE '%old_column%' 
ORDER BY last_call DESC;

-- Check application logs for column access
grep -r "getOldColumn\|old_column" logs/ | tail -100
```

### Prevention
- **Minimum waiting period**: 2-4 weeks between stopping use and dropping
- **Monitoring**: Track column access in application metrics
  ```java
  metrics.increment("database.column.access", "column=old_column");
  ```
  
- **Deprecation workflow**:
  1. Week 0: Stop writing, add deprecation notice
  2. Week 2: Stop reading in application
  3. Week 4: Verify no external access
  4. Week 6: Drop column
  
- **Communication**: Announce deprecation to all teams (data, BI, integrations)
- **Rollback plan**: Can you re-add column and restore data if needed?

---

## 12. Index Creation Blocks Production

### Classification
**Schema Evolution Pitfall**

### Internal Mechanics
Standard index creation:
```sql
CREATE INDEX idx_users_email ON users(email);
```

**Database behavior:**
- **PostgreSQL**: Takes `SHARE` lock, blocks INSERT/UPDATE/DELETE
- **MySQL**: Rebuilds table (in older versions), blocks all writes
- **SQL Server**: Takes `S` lock, blocks writes

**On large table (millions of rows):**
- Index creation takes **minutes to hours**
- All writes blocked during creation
- Queries timeout, requests fail

### Root Cause Analysis

**Why this blocks production:**
- **Table-level locking**: Database needs consistent snapshot
- **Large table scan**: Must read all rows to build index
- **Default behavior**: Databases prioritize correctness over availability

**Production risk:**
- **Write outage**: All INSERT/UPDATE/DELETE fail
- **Lock timeout cascades**: Other transactions waiting for lock also timeout
- **Application errors**: Users see errors, transactions fail

### Resolution Strategy

#### ✅ Recommended (Safe) - Concurrent Index Creation

**PostgreSQL:**
```xml
<changeSet id="1" author="dev">
    <sql>
        CREATE INDEX CONCURRENTLY idx_users_email ON users(email);
    </sql>
    <rollback>
        DROP INDEX CONCURRENTLY IF EXISTS idx_users_email;
    </rollback>
</changeSet>
```

**Key points:**
- **CONCURRENTLY**: Doesn't block writes
- **Slower**: Takes 2-3x longer than regular index creation
- **Risk**: Can fail mid-creation, leaves invalid index

**MySQL (5.6+):**
```sql
CREATE INDEX idx_users_email ON users(email) ALGORITHM=INPLACE, LOCK=NONE;
```

**SQL Server:**
```sql
CREATE INDEX idx_users_email ON users(email) WITH (ONLINE=ON);
```

#### ⚠️ Conditional - Off-Peak Creation
```xml
<changeSet id="1" author="dev">
    <preConditions onFail="WARN">
        <sqlCheck expectedResult="1">
            -- Only run during maintenance window (e.g., 2-4 AM)
            SELECT CASE 
                WHEN EXTRACT(HOUR FROM NOW()) BETWEEN 2 AND 4 THEN 1 
                ELSE 0 
            END
        </sqlCheck>
    </preConditions>
    <createIndex indexName="idx_users_email" tableName="users">
        <column name="email"/>
    </createIndex>
</changeSet>
```

**Caveat**: Requires manual deployment timing.

#### ❌ Anti-patterns
- **Creating index during business hours**: Causes outage
- **No CONCURRENTLY on large tables**: Blocks writes
- **Assuming "it's fast in dev"**: Dev has 100 rows, prod has 10 million
- **Multiple indexes in one ChangeSet**: Compounds blocking time

### Verification
```sql
-- Check index creation progress (PostgreSQL)
SELECT 
    phase,
    blocks_done,
    blocks_total,
    ROUND(100.0 * blocks_done / blocks_total, 2) AS percent_done
FROM pg_stat_progress_create_index;

-- Check for blocked queries
SELECT 
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock';
```

### Prevention
- **Always use concurrent creation for large tables**:
  ```xml
  <!-- Default for all index creation -->
  <createIndex indexName="..." tableName="..." >
      <column name="..."/>
      <!-- Add custom SQL for CONCURRENTLY if needed -->
  </createIndex>
  ```
  
- **Table size threshold**: If table > 1M rows, always use CONCURRENTLY
- **Test in staging with production-like data volume**
- **Monitoring**: Alert on long-running DDL
  ```sql
  -- Alert if DDL running > 5 minutes
  SELECT * FROM pg_stat_activity 
  WHERE query LIKE 'CREATE INDEX%' 
  AND state_change < NOW() - INTERVAL '5 minutes';
  ```
  
- **Separate ChangeSet for each index**: Easier to rollback individual failures

---

## Summary: Production-Grade Mindset

Every schema change should answer:
1. **Can old and new application code coexist?**
2. **Will this block writes or reads?**
3. **How long will this take on production data volume?**
4. **Can we rollback without data loss?**
5. **What happens if deployment fails mid-migration?**

### Golden Rules

- ✅ **Immutability**: Never modify executed ChangeSets
- ✅ **Expand-contract**: Add before remove
- ✅ **Idempotency**: Use preconditions
- ✅ **Concurrency**: Use CONCURRENTLY for large tables
- ✅ **Testing**: Always test rollback
- ✅ **Monitoring**: Alert on stuck locks, long DDL

### When in Doubt

- Break into smaller ChangeSets
- Add a grace period
- Test in staging with production-like data
- Have a rollback plan

---

## Quick Reference: Emergency Commands

### Release Stuck Lock
```sql
-- Check lock
SELECT * FROM DATABASECHANGELOGLOCK;

-- Release (if safe)
UPDATE DATABASECHANGELOGLOCK SET LOCKED=FALSE WHERE ID=1;
```

### Check Last Executed ChangeSet
```sql
SELECT * FROM DATABASECHANGELOG 
ORDER BY orderexecuted DESC 
LIMIT 10;
```

### Preview Pending Changes
```bash
liquibase status --verbose
liquibase update-sql --output-file=preview.sql
```

### Manual ChangeSet Tracking
```sql
-- Mark as executed without running
liquibase changelogSync

-- OR manually insert
INSERT INTO DATABASECHANGELOG (ID, AUTHOR, FILENAME, ...) 
VALUES (...);
```

### Rollback Commands
```bash
# Rollback last N ChangeSets
liquibase rollback-count N

# Rollback to tag
liquibase rollback TAG_NAME

# Preview rollback
liquibase rollback-sql --count=1
```

---

## Additional Resources

- [Liquibase Official Documentation](https://docs.liquibase.com/)
- [Database-Specific DDL Locking Behavior](https://wiki.postgresql.org/wiki/Lock_Monitoring)
- [Zero-Downtime Database Migrations](https://www.braintreepayments.com/blog/safe-operations-for-high-volume-postgresql/)
- [Expand-Contract Pattern](https://martinfowler.com/bliki/ParallelChange.html)

---

**Document Version History:**
- v1.0 (2026-01-28): Initial comprehensive guide

**Feedback:** This is a living document. Contributions and real-world case studies welcome.
