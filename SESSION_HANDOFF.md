# Levelwright — Session Handoff

> Use this prompt to resume work in a new session.

---

## Resume Prompt (copy-paste below the line into the new session)

---

I'm building **Levelwright** — an open-source, handheld-native, system-level AI gaming assistant. Starting with Steam Deck; designed to extend to ROG Ally, Legion Go, MSI Claw.

(Originally codenamed "GameDweeb" after TechDweeb's PocketDweeb April Fools concept; renamed 2026-04-19 for commercial-path reasons. The PocketDweeb tribute lives in `DESIGN.md` §I.)

### Current status (end of session 1, 2026-04-19)

**Done — design + OSS infrastructure complete, no code yet:**

- `DESIGN.md` (§I–XI) — full architecture, distribution strategy, naming decision
- `docs/prd/levelwright-poc-prd.md` — 12-week MVP PRD, 3 success metrics
- `docs/adr/` — 11 Accepted ADRs (Nygard format) covering every load-bearing decision
- `docs/guides/pypi-and-github-setup.md` — reusable setup reference
- `docs/guides/releasing.md` — release flow (coordinated + single-package)
- GitHub org `github.com/levelwright` with 2FA + org profile README
- Flagship repo `github.com/levelwright/levelwright` (public, MIT, pushed)
- 3 PyPI packages claimed at v0.0.2:
  - `levelwright` (umbrella)
  - `levelwright-system` (hardware telemetry plugin)
  - `levelwright-steam` (Steam API + ProtonDB plugin)
- PyPI Trusted Publishing via OIDC — wired and smoke-tested for all three
- `.github/workflows/publish.yml` — matrix workflow, no long-lived tokens

**Not yet done:**

- Domains (`levelwright.com`, `.dev` via Squarespace; optional `.gg` via Porkbun)
- Email on `levelwright.com` (eventually `admin@levelwright.com`)
- Optional: rename local dir `gamedweeb/` → `levelwright/`
- Revoke any remaining PyPI API tokens (OIDC handles future publishes)

### Locked-in architecture (see ADRs)

- Hermes-Agent v0.9.0+ as base runtime (Python 3.11) — ADR-0001
- Two plugins: `levelwright-system` + `levelwright-steam` — ADR-0002
- `HardwareAdapter` abstraction for handheld portability — ADR-0003
- Decky Loader plugin for Game Mode UI — ADR-0004
- Local terminal backend on Deck (no Docker) — ADR-0005
- Hermes built-in memory; Honcho deferred — ADR-0006
- Privilege-tier tagging (`public`/`elevated`/`homebrew`) — ADR-0007
- License: MIT + CLA — ADR-0008
- LLM backend: user choice at install (cloud or local Ollama) — ADR-0009
- Steam Web API key: user-provided — ADR-0010
- Brand: Levelwright OSS; commercial brand deferred to Phase B — ADR-0011

### Phase 1 starts here (PRD §6.1, Milestone M0 — Foundation, Week 1)

1. Install Hermes-Agent on the Steam Deck (local backend per ADR-0005)
2. Verify a Hermes hello-world plugin loads from `~/.hermes/plugins/`
3. Sketch + commit the `HardwareAdapter` interface (Python `Protocol`) in `plugins/levelwright-system/src/levelwright_system/adapters/`
4. Implement `MockAdapter` for unit tests on dev machine without a Deck
5. Implement `SteamDeckAdapter` (real sysfs reads)
6. Stand up basic `pytest` + CI test job
7. Add CLA workflow (CLA Assistant GitHub App) before accepting outside PRs

### Key files / URLs

- Repo: https://github.com/levelwright/levelwright
- Org: https://github.com/levelwright
- PyPI: https://pypi.org/project/levelwright/
- DESIGN.md (architecture): https://github.com/levelwright/levelwright/blob/main/DESIGN.md
- PRD: https://github.com/levelwright/levelwright/blob/main/docs/prd/levelwright-poc-prd.md
- ADRs: https://github.com/levelwright/levelwright/tree/main/docs/adr
- Setup guide: https://github.com/levelwright/levelwright/blob/main/docs/guides/pypi-and-github-setup.md
- Release guide: https://github.com/levelwright/levelwright/blob/main/docs/guides/releasing.md

Read `DESIGN.md` and `docs/prd/levelwright-poc-prd.md` for full context. Then begin with PRD M0.
