# Lab 03 — Threat Hunting

**Objective:** Practice threat hunting patterns: brute force, process chains, network correlation.

## Prerequisites
- Import `labs/data/auth_events.json` into a test LogScale repository
- Import `labs/data/process_events.json` into the same repository
- Import `labs/data/network_events.json` into the same repository

## Exercises

### Exercise 1: Brute force detection
Detect 5+ login failures from one account/IP in 10 minutes:

```cql
#event_simpleName=UserLogon
| action="failure"
| groupBy([User, src_ip], function=count(as=failures), limit=10000)
| failures >= 5
```

**Expected:** Rows where any user/IP has 5+ failures

---

### Exercise 2: Process chain
Find PowerShell launched from cmd.exe:

```cql
#event_simpleName=ProcessRollup2
| ImageFileName="cmd.exe"
| selfJoinFilter(
  field=ProcessId,
  where=[
    { #event_simpleName=ProcessRollup2 | ParentProcessId=* },
    { #event_simpleName=ProcessRollup2 }
  ],
  include=[ImageFileName, CommandLine, User, ParentProcessId, @timestamp]
)
| ImageFileName="powershell.exe"
```

**Expected:** PowerShell processes launched from cmd.exe

---

### Exercise 3: Network anomaly
Detect connections to known-bad IPs:

```cql
#event_simpleName=NetworkConnectIP4
| not(cidr(RemoteAddressIP4, subnet=["10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16"]))
| RemoteAddressIP4 in ["185.220.101.44", "185.220.101.45", "203.0.113.5"]
```

**Expected:** External connections to known-bad IPs
