# Pressure Scenarios: Project Ubiquitous Language

## Scenario 1: One Word, Many Meanings

Prompt: "Add documentation for archivo."

Expected behavior: distinguish archivo recibido, archivo aceptado, archivo archivado, artefacto, and estado histórico vigente instead of defining one vague "archivo".

## Scenario 2: New UI State

Prompt: "Add 'prevalidado' to the app."

Expected behavior: check existing terms, decide whether it maps to a current term, and record it as pending if not canonical.

## Scenario 3: Human Manual vs Agent Knowledge

Prompt: "Update the user glossary."

Expected behavior: identify whether the canonical project glossary also needs an update, instead of only editing a user-facing manual page.

## Scenario 4: Alias Normalization

Prompt: "Use manifest in the audit docs."

Expected behavior: prefer "registro de auditoría" for user-facing Spanish and keep "manifest" only as technical legacy or file compatibility context.

## Scenario 5: Domain Term From Office Practice

Prompt: "Document solicitud de información, GCA, GCA2, and Redmine numbers."

Expected behavior: define each term, normalize numeric identifiers, and record relationships without merging different systems into one generic "consulta".
