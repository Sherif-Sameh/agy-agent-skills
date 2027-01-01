---
name: wrapup
description: Update the active plan file and TODO.md with verified progress and the next session's starting point.
disable-model-invocation: true
---
# Wrapup

Update the specified plan file, or the plan this session followed (ask if unclear).

Edit only the plan file and TODO.md. Do not change source files.

Base all progress on git status, git diff, and checks actually run this session, not recollection. Record if a check was not run.

## Plan Updates

Update the plan in place (record state, not session history):

1. Tick a step only if its done-when condition was met and verified. Leave partly finished steps unticked and note what remains directly under them.
2. Replace the Status block (do not append) with: the next step and exact resume point (file, function, or command); uncommitted files belonging to this work; last checks run and their results, including failures; anything the next session must verify or decide first.
3. Under Deviations and notes (create if missing), record deviations from the plan and why, implementation decisions, discovered issues, and out-of-scope follow-ups. Correct any outdated step so the plan stays executable.

## TODO.md

If TODO.md exists, identify Active items completed in this session (whether or not they belong to this plan). List them and ask the user to confirm before moving them. Move only confirmed items from Active to Done; leave Queued, Blocked, and existing Done items untouched.

## Response

Reply with only: steps completed, where the next session starts, which TODO items moved to Done, and anything that needs the user. Do not repeat the plan's contents.
