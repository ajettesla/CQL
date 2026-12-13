# Lab 04 — Dashboards

**Objective:** Practice charting and time-series visualization with CQL.

## Prerequisites
- Import `labs/data/auth_events.json` into a test LogOps repository
- Import `labs/data/process_events.json` into the same repository

## Exercises

### Exercise 1: Time series chart
Chart login failures per 5 minutes:

```cql
#event_simpleName=UserLogon
| action="failure"
| timeChart(span=5m, function=count(), timezone=UTC)
```

**Expected:** One row per 5-minute bucket with failure counts

---

### Exercise 2: Time series with series
Chart failures per user per 5 minutes:

```cql
#event_simpleName=UserLogon
| action="failure"
| timeChart(span=5m, function=count(), series=User, timezone=UTC)
```

**Expected:** One row per 5-minute bucket per user with failure counts

---

### Exercise 3: Aggregation per user
Count total failures per user:

```cql
#event_simpleName=UserLogon
| action="failure"
| groupBy([User], function=count(as=total_failures), limit=10000)
| sort(total_failures, order=desc)
```

**Expected:** Users ranked by failure count
