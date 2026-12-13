# Labs — Hands-On CQL Practice

This directory contains synthetic datasets and lab exercises for practicing CQL. All examples use `createEvents()` so they run without importing external data.

## Lab 01 — Syntax Fundamentals

Practice filtering, field assignment, and basic aggregation with synthetic process events.

```cql
// Create synthetic process events
createEvents([
  "@timestamp=2026-09-23T10:15:22Z, #event_simpleName=ProcessRollup2, ImageFileName=powershell.exe, CommandLine=powershell -enc ABC, ComputerName=WKS01, User=admin",
  "@timestamp=2026-09-23T10:16:00Z, #event_simpleName=ProcessRollup2, ImageFileName=cmd.exe, CommandLine=cmd /c whoami, ComputerName=WKS02, User=admin",
  "@timestamp=2026-09-23T10:16:30Z, #event_simpleName=ProcessRollup2, ImageFileName=powershell.exe, CommandLine=powershell -enc DEF, ComputerName=WKS03, User=maya",
  "@timestamp=2026-09-23T10:17:00Z, #event_simpleName=ProcessRollup2, ImageFileName=cmd.exe, CommandLine=cmd /c dir, ComputerName=WKS03, User=maya"
])
| kvParse()
| groupBy([ComputerName], function=count())
```

**Expected output:** One row per computer with event counts.

## Lab 02 — Function Practice

Practice `groupBy`, `timeChart`, `ipLocation`, and `match` with synthetic network events.

```cql
createEvents([
  "@timestamp=2026-09-23T10:15:22Z, #event_simpleName=NetworkConnectIP4, RemoteAddressIP4=10.0.1.50, RemotePort=443, ComputerName=WKS01",
  "@timestamp=2026-09-23T10:15:25Z, #event_simpleName=NetworkConnectIP4, RemoteAddressIP4=8.8.8.8, RemotePort=443, ComputerName=WKS01",
  "@timestamp=2026-09-23T10:16:00Z, #event_simpleName=NetworkConnectIP4, RemoteAddressIP4=1.1.1.1, RemotePort=53, ComputerName=WKS02"
])
| kvParse()
| timeChart(span=1h, function=count())
```

**Expected output:** One row per hour with event counts.

## Lab 03 — Threat Hunting

Practice brute force detection with synthetic authentication events.

```cql
createEvents([
  "@timestamp=2026-09-23T10:00:00Z, #event_simpleName=UserLogon, action=failure, User=admin, src_ip=10.0.1.10",
  "@timestamp=2026-09-23T10:00:30Z, #event_simpleName=UserLogon, action=failure, User=admin, src_ip=10.0.1.10",
  "@timestamp=2026-09-23T10:01:00Z, #event_simpleName=UserLogon, action=failure, User=admin, src_ip=10.0.1.10",
  "@timestamp=2026-09-23T10:01:30Z, #event_simpleName=UserLogon, action=failure, User=admin, src_ip=10.0.1.10",
  "@timestamp=2026-09-23T10:02:00Z, #event_simpleName=UserLogon, action=failure, User=admin, src_ip=10.0.1.10"
])
| kvParse()
| action="failure"
| groupBy([User, src_ip], function=count(), limit=10000)
| count >= 5
```

**Expected output:** One row showing `admin` from `10.0.1.10` with count=5.

## Lab 04 — Arrays & Nested Data

Practice array functions with synthetic DNS events.

```cql
createEvents([
  "@timestamp=2026-09-23T10:15:22Z, #event_simpleName=DnsRequest, dns_answers=[10.0.0.1, 10.0.0.2, 10.0.0.3], QueryName=example.com",
  "@timestamp=2026-09-23T10:15:30Z, #event_simpleName=DnsRequest, dns_answers=[192.168.1.1], QueryName=malicious.example.com"
])
| kvParse()
| array:contains("dns_answers[]", value="10.0.0.1")
```

**Expected output:** Events where `10.0.0.1` appears in the `dns_answers` array.
