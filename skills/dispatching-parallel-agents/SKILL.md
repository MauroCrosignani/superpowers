---
name: dispatching-parallel-agents
description: Use whenever dispatching work to subagents, especially when tasks depend on local plans, specs, tickets, or other project documents and missing context could degrade quality or auditability.
---

# Dispatching Parallel Agents

## Overview

Dispatching agents well is not just about parallelism. It is about **controlling context, ownership, and verification** so the agent solves the right problem and the result can survive audit.

**Core principle:** Every agent task gets an explicit execution envelope. For all agent work, use the base protocol. For tasks with higher semantic or documentary risk, escalate to the high-context protocol.

## When to Use

**Always use this skill before dispatching subagents.**

Use it for:
- any delegated implementation task;
- parallel work across independent domains;
- single-agent delegation where context loss would be costly;
- tasks that depend on plans, specs, ADRs, tickets, or operational notes;
- tasks that will require independent audit afterward.

Do not use parallel dispatch when:
- tasks edit the same files or same narrow write surface;
- one task is blocked on another's result;
- the problem is still exploratory and not yet decomposed.

## Protocol Levels

### Base Protocol

Use this for **all** agent dispatches.

Required:
- isolate the work in a safe scope;
- give the agent a concrete task, owned files, and success criteria;
- use real file paths, not vague references;
- tell the agent what verification to run;
- require a concise summary of changes and verification;
- perform independent audit after the agent returns.

### High-Context Protocol

Escalate when the task depends materially on project context or the cost of semantic error is high.

Add:
- local synchronization of relevant documents into the agent's worktree if they are not already present there;
- prompt preflight before dispatch;
- optional premortem of the prompt when ambiguity or semantic drift is plausible;
- stronger audit focused on plan/spec adherence, not just green tests.

## Decision Rule

```dot
digraph dispatch_protocol {
    "Need a subagent?" [shape=diamond];
    "Use base protocol" [shape=box];
    "High semantic or document risk?" [shape=diamond];
    "Add high-context protocol" [shape=box];
    "Can tasks run independently?" [shape=diamond];
    "Parallel dispatch" [shape=box];
    "Sequential dispatch" [shape=box];

    "Need a subagent?" -> "Use base protocol" [label="yes"];
    "Use base protocol" -> "High semantic or document risk?";
    "High semantic or document risk?" -> "Add high-context protocol" [label="yes"];
    "High semantic or document risk?" -> "Can tasks run independently?" [label="no"];
    "Add high-context protocol" -> "Can tasks run independently?";
    "Can tasks run independently?" -> "Parallel dispatch" [label="yes"];
    "Can tasks run independently?" -> "Sequential dispatch" [label="no"];
}
```

## Base Protocol

### 1. Define the unit of work

Each agent should own:
- one task;
- one clear goal;
- a disjoint write surface where possible;
- explicit constraints.

Bad:
- "Fix the project"
- "Handle everything in this area"

Good:
- "Implement Task 4 in these two files and do not touch UI files"
- "Investigate failing tests in this file only"

### 2. Provide real paths and concrete outputs

Always give:
- absolute or worktree-real file paths;
- the exact plan or task reference if one exists;
- expected verification commands;
- expected return format.

Required outputs:
- files changed;
- what was implemented;
- what was verified;
- unresolved risks or limitations.

### 3. State ownership and boundaries

Tell the agent:
- which files it owns;
- which files it must not change;
- whether it is alone in the codebase;
- whether other agents may be editing nearby areas.

### 4. Dispatch parallel work in one response

Issue independent subagent dispatches in the same response when they should run in parallel:

```text
Subagent (general-purpose): "Fix agent-tool-abort.test.ts failures"
Subagent (general-purpose): "Fix batch-completion-behavior.test.ts failures"
Subagent (general-purpose): "Fix tool-approval-race-conditions.test.ts failures"
# All three run concurrently.
```

Multiple dispatch calls in one response = parallel execution. One per response = sequential.

### 5. Audit after completion

Do not trust agent self-review as final evidence.

After the agent returns:
- inspect the diff;
- verify scope compliance;
- run or review verification;
- look for semantic drift against the real task.

## High-Context Protocol

Use this when:
- the task depends on a spec, plan, ADR, runbook, or ticket thread;
- the task could go green locally while still solving the wrong problem;
- persistence, contracts, naming, release semantics, or security boundaries are involved;
- the cost of a wrong interpretation is high.

### 1. Sync documentary context into the worktree

If the necessary documents are not available in the agent's worktree, copy them there before dispatch.

Typical examples:
- specification;
- implementation plan;
- architecture notes;
- audit document;
- execution notes;
- task tracker export.

The rule is not "copy these exact files". The rule is: **the agent's disk context must match the task's real documentary dependencies**.

### 2. Preflight the prompt

Before dispatch, check:
1. Does the task depend on documents or decisions outside normal code context?
2. Are those materials available in the agent's worktree?
3. Does the prompt use real paths?
4. Is success defined in a verifiable way?
5. Is write ownership clear?
6. Is required verification clear?
7. Is there an obvious way the agent could satisfy the prompt locally but still miss the real goal?

If the answer to 7 is yes, strengthen the prompt before dispatch.

### 3. Premortem the prompt when needed

For high-risk tasks, do a short prompt premortem:
- how could this prompt fail?
- what context might still be missing?
- what "apparently correct" result would actually be weak?

Do not run a giant project premortem every time. This is a compact check for prompt fragility.

## Prompt Structure

Every agent prompt should include:

1. **Task identity**
   - what task this is;
   - what success means.

2. **Scope**
   - files owned;
   - files excluded.

3. **Context**
   - relevant docs, paths, or task references.

4. **Constraints**
   - no unrelated refactors;
   - preserve existing behavior unless task says otherwise;
   - do not revert others' changes.

5. **Verification**
   - exact commands to run.

6. **Return contract**
   - files changed;
   - summary;
   - verification results;
   - remaining concerns.

## Parallel vs Sequential Dispatch

Use parallel dispatch only when tasks are truly independent.

Parallel is good for:
- separate failing test files with different causes;
- different subsystems;
- read-only investigations with disjoint questions;
- multiple bounded code changes with separate write sets.

Sequential is better when:
- tasks share files or state;
- one task changes the assumptions of another;
- the second task needs the first result immediately.

## Audit Standard

Independent audit is part of the protocol, not optional cleanup.

Audit should check:
- did the agent solve the intended problem;
- did it stay within scope;
- did verification really cover the change;
- did the result align with plan/spec semantics where relevant;
- what did the agent not notice about its own work.

For high-context tasks, audit must evaluate:
- documentary adherence;
- semantic alignment;
- quality of boundaries, not just passing tests.

## Common Mistakes

**Too little context**
- Agent gets a task name but not the governing documents.

**Context only in chat history**
- Agent cannot inspect the real files from its own worktree.

**Vague file ownership**
- Agents wander into unrelated files or collide with each other.

**Green test over-trust**
- A passing test is accepted as proof the right problem was solved.

**No post-return audit**
- Controller assumes the agent's self-report is enough.

**Using the heavy protocol everywhere**
- Adds friction on trivial tasks without measurable value.

## Minimal Checklist

Before dispatch:
- [ ] Task is bounded
- [ ] Ownership is clear
- [ ] Real paths are provided
- [ ] Verification is specified
- [ ] Base protocol is satisfied
- [ ] If needed, high-context protocol is satisfied

After return:
- [ ] Diff reviewed
- [ ] Verification reviewed or rerun
- [ ] Scope compliance checked
- [ ] Semantic alignment checked
- [ ] Risks recorded

## Reusable Rule

Default stance:
- **Base protocol: mandatory**
- **High-context protocol: apply whenever document dependence or semantic risk is materially high**

This keeps the workflow disciplined without forcing maximum ceremony onto every trivial delegation.
