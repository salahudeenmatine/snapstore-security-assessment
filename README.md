# Snapstore Security Assessment

A hands-on security assessment of `snapstore` (`r2c-mock-polyglot`) — a
deliberately-vulnerable practice service written in Go, C, Rust, and Python.
Findings were located through manual code review supported by AI assistance, then
independently reproduced by exploitation against the running service.

**Report:** [snapstore-security-assessment.pdf](snapstore-security-assessment.pdf)

## Scope

- **Target:** `snapstore` / `r2c-mock-polyglot` (multi-language artifact-ingest service)
- **Environment:** authorized local lab; the target is intentionally vulnerable
- **Approach:** static review of every file, plus dynamic validation through the live HTTP gateway
- **Out of scope:** production deployment, third-party infrastructure

## Findings

| # | Finding | Location | Severity |
|---|---------|----------|----------|
| 1 | Server-Side Request Forgery (SSRF) | `gateway` — `/import` | High |
| 2 | Stack Buffer Overflow | `exiftrim` (C) — via `/trim` | High (remote crash confirmed; code execution not demonstrated) |
| 3 | Path Traversal | `worker` (Rust) — via `/jobs` | High |
| 4 | SQL Injection | `report` (Python) — via `/reports` | High |
| 5 | Untrusted PATH Resolution → Code Execution | `gateway` — child process invocation | Conditional (High only if attacker can write to an early-PATH directory) |

The core four are reachable without authentication. Finding 5 leads to code
execution but is **conditional** — it requires the attacker to already have write
access to a directory on the service's PATH, so it is not a standalone remote exploit.

## Method & limitations

- Findings 1 and 4 were driven end-to-end through the live gateway; findings 2 and
  3 were proven against the helper binaries and then re-proven through the gateway's
  `/trim` and `/jobs` endpoints.
- Each finding in the report includes the vulnerable code, the exact request used,
  proof output, and remediation advice.
- AI assistance was used during discovery; the assessed source also carried inline
  CWE comments that named the vulnerability classes. Every issue was independently
  reproduced rather than taken from those comments.

---

*Assessment by Salahudeen Matine.*
