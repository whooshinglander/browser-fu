# CLAUDE.md — browser-fu

## What this is
OpenClaw skill published on ClawHub. Gives AI agents advanced browser automation capabilities. Published under whooshinglander account.

## Stack
OpenClaw skill (SKILL.md + supporting files). No web app, no Next.js.

## Critical rules
- **Published on ClawHub** — breaking changes require a version bump and republish. Do not push breaking changes to main without versioning.
- **Semantic versioning** — follow MAJOR.MINOR.PATCH. Bug fixes = patch, new features = minor, breaking changes = major.
- **One change, one version, one publish** — never rapid-fire versions for trivial fixes.
- **Test before publishing** — always run the skill locally and verify it works before `openclaw skills publish`.
- **Paperclip project:** Browser Fu (2ffaf750-9842-4241-89a2-afe0386cdd5a).
- **WHO-89** tracks ClawHub stats for this skill.

## Known gotchas
- ClawHub has hourly rate limits on installs — space out test installs.
- `--name "Display Name"` must be passed on CLI publish — frontmatter name alone may not update the listing title.
- After publishing: check for duplicate rules in AGENTS.md/SOUL.md that the skill now covers — remove duplicates.
