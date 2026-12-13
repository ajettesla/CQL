# Lab 01 — Syntax Fundamentals

**Objective:** Practice basic CQL syntax: filtering, field assignment, and aggregation.

## Prerequisites
- Import `labs/data/process_events.json` into a test LogScale repository
- Import `labs/data/auth_events.json` into the same repository

## Exercises

### Exercise 1: Basic filtering
Filter for process rollup events only:

```cql
#event_simpleName=ProcessRollup2
```

**Expected:** All ProcessRollup2 events from the dataset

---

### Exercise 2: Field filtering
Filter for PowerShell execution events:

```cql
#event_simpleName=ProcessRollup2
| ImageFileName="powershell.exe"
```

**Expected:** Only PowerShell process events

---

### Exercise 3: Field assignment
Create a normalized user field:

```cql
#event_simpleName=UserLogon
| lower_user := lower(User)
| test(lower_user = "admin")
```

**Expected:** Events where the lowercase user is "admin"

---

### Exercise 4: Aggregation
Count failures per user:

```cql
#event_simpleName=UserLogon
| action="failure"
| groupBy([User], function=count(), limit=10000)
```

**Expected:** One row per user with failure counts

---

### Exercise 5: Time bucketing
Count failures per 5-minute bucket:

```cql
#event_simpleName=UserLogon
| action="failure"
| bucket(span=5m, function=count())
```

**Expected:** One row per 5-minute bucket with failure counts
