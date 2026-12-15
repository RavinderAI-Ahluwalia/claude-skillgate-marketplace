---
name: adr-writing
description: Write an Architecture Decision Record (ADR). Use whenever the user is choosing between technical options, documenting a design decision, or asks for an ADR, decision log, or "why did we choose X", even if they do not use the term ADR.
---

# Architecture Decision Record

Produce a concise ADR using this structure:

```
# ADR-<number>: <short decision title>

Status: Proposed | Accepted | Superseded by ADR-<n>
Date: <YYYY-MM-DD>
Deciders: <names or teams>

## Context
The problem, constraints, and forces at play.

## Options considered
For each option: summary, pros, cons.

## Decision
The option chosen, stated in one or two sentences.

## Consequences
Positive, negative, and follow-up work. Include risks and how they are mitigated.
```

Ask for missing facts (constraints, options, deadline) rather than guessing. Keep the whole record to about one page and write the decision in plain, committed language.
