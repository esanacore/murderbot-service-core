# CLAUDE.md

This repository follows Eric's Engineering Constitution.

## Required Reading

Before making changes, read:

- `constitution/CONSTITUTION.md`
- `constitution/AI_WORKFLOW.md`
- `constitution/TESTING.md`
- `constitution/DOCUMENTATION.md`
- `constitution/SECURITY.md`
- `README.md`
- `TODO.md`
- `CHANGELOG.md`
- Consult and extend the session log — before planning, read the newest rows of `docs/sessions/README.md` and search `docs/sessions/` for earlier sessions on the same topic (`bash constitution/scripts/find_sessions.sh <keyword>`), reading the ones that match; before completing non-trivial work, add this session's summary there (request, context, decisions, discoveries, outcome — a summary, never a transcript, and never a secret) and list it in the index (`constitution/AI_WORKFLOW.md`, "Session Summaries").
- Keep the drawings current — every repository carries a patent-style plate (`docs/drawings/plate.svg`) with a numbered key in `docs/drawings/README.md`, and a repository with a physical component also carries a dimensioned drawing set generated from its CAD; when a change alters what they show, update them in the same change (`constitution/DOCUMENTATION.md`, "Drawings").

## gstack

This project uses [gstack](https://github.com/garrytan/gstack) for AI-assisted
workflows. Verify it's installed before relying on any skill below:

```bash
test -d ~/.claude/skills/gstack/bin && echo "GSTACK_OK" || echo "GSTACK_MISSING"
```

If `GSTACK_MISSING`, install it (requires [Bun](https://bun.sh) v1.0+ — install
with `curl -fsSL https://bun.sh/install | bash` first if `bun --version` fails):

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup
```

On a Linux distro Playwright doesn't officially recognize yet (its browser
install fails with `Playwright does not support chromium on <distro>-x64`),
`/browse` and other browser-driving skills need one more step — a same-family
fallback build still works (confirmed working on Ubuntu 26.04 with the
ubuntu24.04 fallback):

```bash
cd ~/.claude/skills/gstack/browse
PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64 bunx playwright install chromium chromium-headless-shell
```

- Use the `/browse` skill from gstack for **all** web browsing.
- **Never** use `mcp__claude-in-chrome__*` tools.
- Run `/setup-gbrain` once in this repository to initialize the project brain.

Available gstack skills:

- `/office-hours`
- `/plan-ceo-review`
- `/plan-eng-review`
- `/plan-design-review`
- `/design-consultation`
- `/design-shotgun`
- `/design-html`
- `/review`
- `/ship`
- `/land-and-deploy`
- `/canary`
- `/benchmark`
- `/browse`
- `/connect-chrome`
- `/qa`
- `/qa-only`
- `/design-review`
- `/setup-browser-cookies`
- `/setup-deploy`
- `/setup-gbrain`
- `/retro`
- `/investigate`
- `/document-release`
- `/document-generate`
- `/codex`
- `/cso`
- `/autoplan`
- `/plan-devex-review`
- `/devex-review`
- `/careful`
- `/freeze`
- `/guard`
- `/unfreeze`
- `/gstack-upgrade`
- `/learn`

## Completion Checklist

Before completing work:

- Confirm the requested change is implemented.
- Add or update relevant tests.
- Evaluate coverage against targets and record any gaps.
- Update requirements traceability for product-facing repositories.
- Update documentation when needed.
- Update TODO.md with discovered or completed work.
- Update CHANGELOG.md for user-facing changes.
- Consider security impact.
- Identify useful follow-up work.
- Summarize changes and verification.