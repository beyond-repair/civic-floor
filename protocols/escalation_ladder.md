# Dispute Escalation State Machine

All disputes enter at the lowest viable rung and escalate **only** when the previous rung fails or a hard bypass condition is met.

```text
[Dispute Detected]
       │
       ▼
  Rung 1: Direct Private Talk ──(Resolved)──▶ [CLOSED]
       │ (Unresolved / Escalated)
       ▼
  Rung 2: Mediated / Restorative ──(Resolved)──▶ [CLOSED]
       │ (Refusal / Repeat Breach)
       ▼
  Rung 3: Standing & Exclusion ──(Compliance)──▶ [CLOSED]
       │ (Severe Harm / Bias / Refusal)
       ▼
  Rung 4: Formal Law (Backstop) ──▶ [DUE PROCESS & RULING]
```

## Mandatory Bypass to Rung 4
A dispute skips Rungs 1–3 and goes immediately to formal law when:
- There is credible, active violence, severe bodily harm, or ongoing abuse.
- The victim declines restorative mediation.
- The offender refuses to accept responsibility for the facts.
- There is a conflict of interest, local bias, or power imbalance that breaks community impartiality.

## General Rules
- Escalation is not punishment; it is failure of the lower layer.
- Each rung must document why the previous rung failed before escalation.
- The Rights Floor applies at every rung.
- No rung may impose sanctions that violate CONSTITUTION.md.