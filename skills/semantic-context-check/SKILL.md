---
name: semantic-context-check
description: Use when planning or designing new abstractions, data contracts, validation, audit, scheduling, input packages, domain language, or behavior in a project with existing docs, decisions, specs, handoffs, or backlog.
---

# Semantic Context Check

## Overview

Before creating a new abstraction, recover prior domain decisions using both technical terms and domain terms. The goal is to prevent a design from simplifying or contradicting cases already documented elsewhere.

## When To Use

Use for:

- new abstractions or generalized features;
- data contracts, schemas, manifests, audit records, schedules, validations, or input packages;
- domain wording, UI states, glossary changes, or operational concepts;
- work resumed after compaction, handoff, or a long gap.

Do not use for:

- isolated visual polish, copy edits, or CSS changes that introduce no new concept;
- mechanical typo fixes.

## Required Pattern

1. Search the project docs before designing.
2. Use at least two kinds of terms:
   - technical terms from the current implementation;
   - domain terms a subject-matter expert would use.
3. Prefer project knowledge indexes when present, for example `docs/knowledge/`.
4. Read the strongest candidate references before proposing design.
5. If a new abstraction excludes a known case, state the excluded case and cite where it is documented.

## Output Shape

Keep the result short:

```markdown
Semantic context checked:
- Terms used: paquete_insumos, resultado anterior, Rural, cuatrimestre, devengado
- References found: docs/.../archivo.md
- Risk: prior design has a special recalculation rule
- Required reading before design: docs/.../archivo.md
```

## Common Mistakes

| Mistake | Correction |
| --- | --- |
| Searching only code identifiers | Also search domain terms and synonyms. |
| Treating handoffs as stale | Use them as routing hints, then read canonical specs/ADRs. |
| Reading only the first match | Compare candidates and choose the strongest reference. |
| Designing from an immediate symptom | First check whether the project already named the concept. |

## Skill Test Scenarios

Use `pressure-scenarios.md` in this directory to verify that future agents recover prior decisions, especially the historic-updatable report case with Rural, cuatrimestre, devengado, and recalculation windows.
