# civic-floor

A minimal, axiom-derived legal architecture designed to keep normal human disputes at the local layer while enforcing a hard, non-negotiable constitutional floor underneath.

## Core Design Invariant
> **Local community handles the middle band. Formal law is an exception handler. Neither can override the Rights Floor.**

## Why This Exists
Modern legal systems bloat because they try to regulate edge cases with thousands of standalone statutes instead of deriving rules from a small set of moral axioms. Meanwhile, purely decentralized "village justice" historically fails catastrophically for outsiders, minorities, and dissenters.

`civic-floor` solves both failure modes by pairing:
1. **Three Core Axioms** (the entire substantive basis for law)
2. **A 4-Rung Escalation Ladder** (reserving state force strictly for unresolved or severe breaches)
3. **A Non-Negotiable Rights Floor** (preventing mob pressure, local bias, or majority overreach)

## Quick Reference
| Layer | Role | Trigger |
|---|---|---|
| **Rung 1** | Direct private confrontation | Minor interpersonal breach |
| **Rung 2** | Mediated / restorative accountability | Rung 1 fails; mutual consent |
| **Rung 3** | Standing and cooperative exclusion | Repeated minor breach |
| **Rung 4** | Formal law & courts (backstop) | Severe harm, refusal, or local bias |
| **Floor** | Constitutional rights & due process | Always active; cannot be waived by majority |

## Repository Structure
- `CONSTITUTION.md` — The non-negotiable rights floor (circuit breaker)
- `axioms/` — The three core axioms
- `protocols/` — Escalation ladder and rung-specific protocols
- `edge_cases/` — Commons, risk coordination, asymmetric power
- `governance/` — Amendment process and jury override

## Design Principles
- Derive, don't proliferate statutes.
- Lowest rung first.
- Rights Floor is invariant.
- Explicit exclusions and proportionality gates.
- Sunset clauses on derived rules.

## Threat Model
- Mob justice / local bias against outsiders or minorities.
- State overreach via preemptive criminalization of technical non-compliance.
- Capture of community processes by power imbalances.
- Infinite escalation of minor disputes.

This architecture treats formal law as an exception handler, not the default operating system.