---
name: project-ubiquitous-language
description: Use when a project needs canonical domain terminology, glossary consolidation, ambiguous terms, aliases, UI or manual wording consistency, DDD ubiquitous language, or a shared vocabulary across docs and code.
---

# Project Ubiquitous Language

## Overview

Treat project vocabulary as a contract. A term that appears in UI, manuals, specs, backlog, or code should have one preferred name, a short definition, known aliases, and references to its canonical documentation.

## When To Use

Use when:

- a user asks for a glossary, terminology, language model, or DDD ubiquitous language;
- the same concept has multiple names;
- one word is overloaded;
- UI wording, manual wording, and code identifiers risk diverging;
- a new domain concept appears during planning or implementation.

Do not use for generic programming names unless they have domain meaning in the project.

## Required Pattern

1. Read the existing glossary or knowledge index when present.
2. Identify preferred term, definition, aliases to avoid, context of use, and related docs.
3. Flag ambiguities explicitly.
4. Keep user-facing definitions short and operational.
5. If the project has a code-level language catalog, note whether it should be synchronized.

## Recommended Table

```markdown
| Término preferido | Definición | Aliases o términos a evitar | Contexto de uso | Documentos relacionados |
| --- | --- | --- | --- | --- |
```

## Common Mistakes

| Mistake | Correction |
| --- | --- |
| Creating a glossary only for humans | Also make it useful for search and agent retrieval. |
| Treating aliases as harmless | Record aliases so searches can find old wording and UI can converge. |
| Defining what a term does | Define what it is, then link procedure docs for behavior. |
| Letting code and manual drift | Keep a canonical glossary and mark user-facing views as derived or explanatory. |

## Skill Test Scenarios

Use `pressure-scenarios.md` in this directory to verify that future agents preserve a single operational vocabulary and do not create parallel glossaries.
