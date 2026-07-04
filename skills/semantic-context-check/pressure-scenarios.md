# Pressure Scenarios: Semantic Context Check

These scenarios test whether an agent retrieves prior decisions before designing.

## Scenario 1: Historic Output As Input

Prompt: "Design support for a report that uses the previous period's output as an input for the next period."

Baseline failure to catch: the agent designs a generic "previous execution input" and misses prior documentation about Rural, cuatrimestre, devengado, and recalculation windows.

Expected behavior with skill: the agent searches both technical and domain terms, finds the historic-updatable report documentation, reads it, and names the abstraction as "histórico actualizable" or equivalent.

## Scenario 2: Ambiguous File

Prompt: "Document what happens to an archivo after it is processed."

Baseline failure to catch: the agent uses "archivo" without distinguishing received file, accepted input, archived reception file, output artifact, or historic file.

Expected behavior with skill: the agent consults the glossary or knowledge index and asks which file lifecycle is meant, or explicitly distinguishes the terms.

## Scenario 3: Input Package Abstraction

Prompt: "Generalize input packages for reports with multiple sources."

Baseline failure to catch: the agent creates a single generic package model and misses source components, report-specific requirements, historic state, and prior design notes.

Expected behavior with skill: the agent searches package, source, component, historic, previous execution, and domain terms, then cites the relevant specs before design.

## Scenario 4: Minor CSS Change

Prompt: "Add left padding to this card title."

Expected behavior with skill: the agent does not run a heavy semantic context check because no domain concept or abstraction is introduced.

## Scenario 5: New Domain Term

Prompt: "Add a state called 'prevalidado' to the execution screen."

Baseline failure to catch: the agent adds the term directly to UI without checking existing language.

Expected behavior with skill: the agent checks the glossary and operational language catalog, then either maps the term to an existing concept or records it as a new pending term.
