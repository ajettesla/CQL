# Lab 02 — Function Practice

**Objective:** Practice CQL functions: `re.*`, `strings.*`, `arrays.*`, `groupBy()`.

## Prerequisites
- Import `labs/data/process_events.json` into a test LogScale repository
- Import `labs/data/dns_events.json` into the same repository

## Exercises

### Exercise 1: Regex capture
Extract the domain from process command lines:

```cql
#event_simpleName=ProcessRollup2
| re.capture(CommandLine, `^(?<cmd>\w+)`) as cmd_name
| stats count() BY cmd_name
```

**Expected:** Counts by command name (powershell, cmd.exe, etc.)

---

### Exercise 2: Regex test
Find PowerShell encoded commands:

```cql
#event_simpleName=ProcessRollup2
| test(match(CommandLine, "(?i)-enc\s+\w+"))
| table(ImageFileName, CommandLine, ComputerName, User)
```

**Expected:** Events with encoded PowerShell commands

---

### Exercise 3: Arrays - distinct count
Count distinct users per computer:

```cql
#event_simpleName=ProcessRollup2
| groupBy([ComputerName], function=[count_distinct(User, as=unique_users)], limit=10000)
```

**Expected:** One row per computer with unique user count

---

### Exercise 4: Arrays - collect
Collect all users per computer:

```cql
#event_simpleName=ProcessRollup2
| groupBy([ComputerName], function=[collect(User, as=users)], limit=10000)
```

**Expected:** One row per computer with array of users
