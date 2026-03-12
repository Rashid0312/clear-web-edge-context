# Strix Instruction File — CLEAR Bug Bounty on `web-edge.clearme.com`

## Purpose
Use this instruction file with Strix to perform an **authorized, careful, non-destructive security assessment** of the in-scope CLEAR asset:

- **Primary target:** `https://web-edge.clearme.com`
- **Program:** CLEAR on HackerOne
- **Scope status:** Eligible, Critical severity eligible

`Critical severity eligible` means critical-impact findings may be rewarded, but it does **not** guarantee a critical classification or payout.

This file is designed for use with the Strix CLI as an `--instruction-file` so the agent stays inside scope, preserves evidence, and avoids out-of-scope actions.

---

## Engagement Objective
Your job is to identify **real, reproducible, in-scope vulnerabilities** on `web-edge.clearme.com` that could materially affect the security of CLEAR or its users.

Prioritize:

1. Authentication bypass
2. Authorization failures / IDOR
3. Privilege escalation
4. Sensitive data exposure
5. XSS with real impact
6. CSRF with sensitive state change
7. SSRF
8. SQL injection / command injection
9. Edge / proxy issues such as:
   - host header injection
   - cache poisoning
   - request smuggling
   - CORS misconfiguration
   - reverse proxy misrouting

Only report issues that have a clear exploitation path or realistic security impact.

---

## Mandatory Header Rule
**Every HTTP request to CLEAR assets must include this exact header:**

```http
X-Bug-Bounty: HackerOne-<Rashid03>