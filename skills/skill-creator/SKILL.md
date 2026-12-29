---
name: skill-creator
description: Create or refine an agent skill bundle (SKILL.md and optional supporting files). Use when asked to author, scaffold, or update a reusable skill. Do not use for one-off prompts or always-on workspace rules.
---
# Skill Creator

Create or update an agent skill bundle at the chosen scope.

Edit only files inside the target skill directory. Do not modify unrelated repository files.

## Scope and Discovery

Before writing, settle only what is missing—ask with concrete options rather than guessing:

1. Location:
   - Workspace: `.agents/skills/<name>/` (project-specific)
   - Global: `~/.gemini/config/skills/<name>/` (available across all workspaces)
2. Invocation:
   - Autonomous + `/<name>` slash command (default)
   - Autonomous-only (`disable-slash-command: true`)
   - Slash-command-only (`disable-model-invocation: true`)
3. Trigger boundary: 2–3 example prompts that should activate the skill and any adjacent tasks that should not.

Check existing skills in the target scope for name collisions or overlapping descriptions. If updating an existing skill, read it first and edit in place.

## Bundle Layout and Limits

Prefer a single `SKILL.md`. Add subdirectories only when they keep `SKILL.md` lean:

- `SKILL.md` (required): YAML frontmatter + core instructions. Keep concise and well under 500 lines (Antigravity's per-read ceiling is 800 lines / 45 KB; preloaded body truncates at 24 KB).
- `references/`: bulky specs, schemas, or checklists loaded on demand. Link each file in `SKILL.md` with when to read it.
- `scripts/`: executable helpers. Treat as black boxes—document command, arguments, and expected output instead of inlining code.
- `examples/` or `resources/`: reference implementations or templates only when needed.

## Authoring Rules

Write `SKILL.md` with valid YAML frontmatter:

```yaml
---
name: <kebab-case-name>          # Optional (defaults to folder); lowercase + hyphens, <=64 chars
description: <trigger summary>   # Required; <=1,024 chars, keep tight
disable-slash-command: false     # Optional; omit unless true
disable-model-invocation: false  # Optional; omit unless true
---
```

- Description: Write in third person. State what the skill does, concrete trigger phrases/contexts, and negative triggers for close neighbors. Keep it short—every skill's name, path, and description count toward Antigravity's shared 20,000-token customization budget on every turn, and verbose descriptions are evicted first.
- Instructions: Use direct imperative prose. Cut explanations the model already knows. Put explicit side-effect guardrails ("Edit only...", "Do not...") at the top.
- Structure: Use numbered lists for fixed sequences, bullets or compact decision trees for branching, and exact templates only where output shape is strict. Add a `## Response` section when the final output matters.

Test of a good skill: the `description` alone tells a fresh session when to load it, and `SKILL.md` alone lets it execute without re-investigating or guessing.

## Verification

Before finishing, check:
- Valid YAML frontmatter, kebab-case folder/name match, and `description` present and concise.
- Every referenced path under `references/`, `scripts/`, `examples/`, or `resources/` exists.
- `SKILL.md` is well under 500 lines and 24 KB.
- Remind the user to run `/skills reload` in Antigravity CLI to register a newly added skill.

## Response

Reply with only: the skill path(s) written, the final `description`, any bundled files added, and the reload/test command. Do not repeat the skill's full contents.
