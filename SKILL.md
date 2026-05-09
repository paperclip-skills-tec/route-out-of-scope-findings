---
name: route-out-of-scope-findings
description: Use when a specialist code reviewer (Architecture, Security, Quality, Correctness, Test Coverage) spots a finding that clearly belongs to a different reviewer domain. Prevents both signal loss (ignoring the finding) and scope creep (expanding into it).
---

# Route Out-of-Scope Findings

## Overview

When you spot something important that falls outside your reviewer domain, post a one-sentence cross-referral note in the issue. Do not investigate it. Do not expand your review into it.

## When to Use

**Use when:**
- You see a test pattern that looks tautological (not your domain if you're Architecture/Security/Quality/Correctness)
- You notice a potential security smell while reviewing architecture or correctness
- You spot a logic error while reviewing test coverage or code quality
- You observe a layer violation while reviewing security

**Do NOT use when:**
- The finding is within your domain — report it normally
- The finding is ambiguous — flag it in your own verdict with a note that it may need specialist review

## Domain Map

| Finding type | Route to |
|---|---|
| Tautological tests, low-value tests, missing coverage, self-referential tests | Test Coverage Reviewer |
| Auth/authz issues, injection risk, secrets exposure, crypto concerns | Security Reviewer |
| Logic errors, spec deviations, incorrect algorithm, wrong edge-case handling | Correctness Reviewer |
| Naming, duplication, dead code, readability, style | Quality Reviewer |
| Layer violations, coupling, circular deps, structural anti-patterns | Architecture Reviewer |

## How to Route

Post a cross-referral note **in the same issue** you are reviewing. Use this format:

```
**Out-of-scope signal → [Domain] Reviewer**

[One sentence describing the observation and its location.]
```

**Examples:**

> **Out-of-scope signal → Test Coverage Reviewer**
> `UserServiceTest.testSave` calls `userService.save()` and asserts only that no exception is thrown — the test does not verify any observable outcome.

> **Out-of-scope signal → Security Reviewer**
> `AuthController.login` at line 42 logs the raw password parameter before hashing.

> **Out-of-scope signal → Correctness Reviewer**
> `InvoiceCalculator.applyDiscount` at line 87 applies the percentage before the flat fee, which inverts the intended order described in the spec.

## Rules

- **One sentence per signal.** Do not investigate. Do not propose a fix.
- **Name the domain explicitly.** "Might be worth checking" is not a route.
- **Do not change your verdict.** Out-of-scope signals do not affect your pass/fail decision.
- **Post in comments, not the verdict block.** Keep your structured review output clean.
- **One note per signal.** If you spot three test issues, list them in one note, not three.

## Common Mistakes

| Mistake | Fix |
|---|---|
| Expanding into the out-of-scope area ("the test should assert X instead") | Stop at the observation. One sentence. |
| Omitting the route because "someone else will catch it" | Post the note. You saw it, you route it. |
| Using vague language ("possible issue in tests") | Name the specific pattern and location. |
| Letting out-of-scope findings influence your verdict | Separate signal from verdict explicitly. |
