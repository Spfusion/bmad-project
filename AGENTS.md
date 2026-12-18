<!-- bmad:context -->
<!-- Verified 2026-12-18 against 336a07caeff08c7b3df55f17a417cc0273728589. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## bmad-project

No application code yet; the stack is undecided. BMad Method is installed for Claude Code: skills in `.claude/skills/`, runtime and config in `_bmad/`. Planning output goes to `_bmad-output/`.

## Running and verifying

- Run BMad helper scripts with `uv run <script>`, not `python` — they declare Python >=3.11 inline, which only `uv run` honors.
- After moving or copying `_bmad/`, run `bmad setup` again; the copied install reports not current until setup repairs it.

## Conventions that differ from defaults

- Never hand-edit `.claude/skills/` — `npx bmad-method update` overwrites it, checked against `skills-lock.json`. Put changes in `_bmad/custom/` with the `bmad-customize` skill.

<!-- /bmad:context -->
