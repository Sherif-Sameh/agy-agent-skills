---
name: plan-doc
description: Produce an execution-ready plan in docs/plan/<topic>.md without changing source code.
disable-model-invocation: true
---
# Plan

Produce an execution-ready plan for the requested task or goal.

Do not edit source files or run implementation steps. Write only the plan and TODO.md.

## Discovery and Decisions

Inspect the repository only as far as the plan needs. If asked, read relevant notes in docs/scout/ and docs/research/ and link to them instead of copying them. Verify every named path and symbol; mark non-existent files as (new). Distinguish verified facts from assumptions.

Resolve major decisions now by asking the user with concrete alternatives and trade-offs, so the implementation session has nothing left to decide. Record each decision and its reason. If a decision requires external information, ask for web access rather than guessing.

## Output File

Write to docs/plan/<topic>.md (short kebab-case slug). Create the directory if needed; if the file exists, read and update it in place. Scale detail to the task and omit inapplicable sections instead of writing "None" or "N/A". Only Status is always present.

```markdown
# <Title>

## Status
Not started. Next: Step 1.

## Goal and scope
Goal. Explicit non-goals.

## Context
Short commit hash and tree state verified against. Links to scout/research notes.
Only facts the steps depend on: relevant modules, interfaces, callers, data flow (as file:symbol).

## Decisions
Settled decisions with reasons. Open questions, marked blocking or non-blocking.

## Approach
Chosen approach and why it beats the smallest credible alternative.

## Steps
Ordered, independently checkable steps.
Put a line reading SESSION BOUNDARY between steps when work spans sessions due to scale or scope.

### 1. <title>
- [ ] Not done
- Files: <path> (modify | new): what changes
- Details: behavior, signatures, edge cases, error handling, sibling pattern to follow
- Tests: <path> (modify | new); exhaustive semantic cases to cover (behaviors, edge cases, failure modes, invariants — no test syntax or assertion code)
- Done when: exact command(s) and expected result

## Final verification
Commands and checks for the whole change.

## Risks and assumptions
```

Test of a good plan: someone reading only this file can execute any step without re-investigating the repository or re-deciding anything.

## TODO.md

If TODO.md exists, this plan covers one of its Queued items, and there are no blocking open questions, move that item to Active unchanged except for a link to the plan path. Otherwise leave TODO.md untouched.

## Response

Reply with only: the plan path, a summary of at most five lines, any open items for the user, and whether a TODO item moved to Active.
