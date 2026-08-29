# Snapstore Security Assessment

A hands-on security assessment of `snapstore` (a deliberately-vulnerable,
multi-language practice service written in Go, C, Rust, and Python).

## Summary

Five vulnerabilities were identified and **proven by exploitation** — each one
triggered for real and evidenced with terminal output, not flagged from a code
read alone. All are reachable through the unauthenticated HTTP gateway.

| # | Finding | Location | Severity |
|---|---------|----------|----------|
| 1 | Server-Side Request Forgery (SSRF) | `gateway` — `/import` | High |
| 2 | Stack Buffer Overflow | `exiftrim` (C) — via `/trim` | High |
| 3 | Path Traversal | `worker` (Rust) — via `/jobs` | High |
| 4 | SQL Injection | `report` (Python) — via `/reports` | High |
| 5 | Untrusted PATH Resolution to RCE | `gateway` — child process invocation | High (conditional) |

## Contents

- **`snapstore_security_report_v2.docx`** — full assessment report: each finding
  with vulnerable code, proof-of-exploitation screenshots, and remediation advice.

## Method

Findings were located through manual code review supported by AI assistance, then
independently reproduced end-to-end through the live gateway. Every file in the
target was reviewed.

---

*Assessment by Salahudeen Matine.*
