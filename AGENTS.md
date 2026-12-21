# Math Star: notes for AI agents (Claude, Codex, T3)

Read `docs/HANDOFF.md` before changing anything: architecture, decisions, open tasks and known traps.

- Push to `main` = production deploy (Cloudflare Workers Builds). Check `gh api repos/yosinv/math-star/commits/<sha>/check-runs` afterwards.
- Run `npm test` before every push.
- Accounts, kids and the parent PIN are shared with English Star (same Clerk app, same D1). Never store a Clerk secret here.
- Keep guest (device-only) mode working.
- New child-facing feminine Hebrew needs a masculine entry in `public/js/gender.js`.

## Notes and work tracking
- Project notes live outside this repo, in the Obsidian vault: `~/Documents/Obsidian/Projects/Math Star/` (`Home.md`, `Still waiting.md`, `Work log.md`).
- At the start of a session read them. After work, add a dated entry to `Work log.md` and update `Still waiting.md`. Keep other agents' entries.
- No secrets (keys, tokens, passwords) in notes or in this repo.
