# Releasing Levelwright to PyPI

Reference for cutting new versions of the three Levelwright PyPI packages (`levelwright`, `levelwright-system`, `levelwright-steam`).

This assumes the one-time setup from [`pypi-and-github-setup.md`](./pypi-and-github-setup.md) is already complete: GitHub org, Trusted Publishing configured, no long-lived tokens.

---

## Two flows

### Flow A — coordinated release (all three packages, same version)

Use when: shipping a milestone (`v0.1.0`, `v0.2.0`), or when changes span multiple packages.

```bash
# 1. From a clean main branch
git checkout main
git pull

# 2. Bump version in ALL six files (the three pyproject.toml + the three __init__.py)
#    Pick the new version per Semver below, e.g. 0.1.0
NEW=0.1.0
sed -i "s/^version = \".*\"/version = \"${NEW}\"/" pyproject.toml \
    plugins/levelwright-system/pyproject.toml \
    plugins/levelwright-steam/pyproject.toml
sed -i "s/^__version__ = \".*\"/__version__ = \"${NEW}\"/" \
    src/levelwright/__init__.py \
    plugins/levelwright-system/src/levelwright_system/__init__.py \
    plugins/levelwright-steam/src/levelwright_steam/__init__.py

# 3. Commit + push
git add -u
git commit -m "release: v${NEW}"
git push

# 4. Tag + push tag
git tag "v${NEW}"
git push origin "v${NEW}"

# 5. Create the GitHub release (this fires the publish workflow)
gh release create "v${NEW}" \
    --title "v${NEW}" \
    --generate-notes

# 6. Approve the deployment when the workflow pauses
#    GitHub will email you, or watch the run live:
gh run watch "$(gh run list --workflow=publish.yml --limit 1 --json databaseId -q '.[0].databaseId')"
```

The workflow's matrix builds and uploads all three packages from the same commit. A single GitHub release covers all three on PyPI.

### Flow B — single-package release (one package only)

Use when: hotfix to one package, or staggered rollout.

```bash
# 1. Bump version only in the one package's files
#    (e.g. levelwright-steam patch release)
sed -i "s/^version = \".*\"/version = \"0.1.1\"/" plugins/levelwright-steam/pyproject.toml
sed -i "s/^__version__ = \".*\"/__version__ = \"0.1.1\"/" plugins/levelwright-steam/src/levelwright_steam/__init__.py

# 2. Commit + push (no tag, no GitHub release)
git add -u
git commit -m "fix(steam): <description>; release v0.1.1"
git push

# 3. Dispatch the workflow for that package only
gh workflow run publish.yml -f package=levelwright-steam

# 4. Approve when paused; watch
gh run watch "$(gh run list --workflow=publish.yml --limit 1 --json databaseId -q '.[0].databaseId')"
```

Single-package versions are allowed to drift from the umbrella. PyPI doesn't care that `levelwright` is `0.1.0` while `levelwright-steam` is `0.1.1`.

---

## Versioning policy (Semver)

Format: `MAJOR.MINOR.PATCH` per [semver.org](https://semver.org/).

| Stage | Versions | Meaning |
|---|---|---|
| Pre-MVP placeholder | `0.0.x` | Reserved namespace; nothing usable |
| MVP & v0.x | `0.x.y` | API may change at any minor bump; PRD success metrics being collected |
| Stable | `1.0.0+` | API stability commitment; breaking changes only on MAJOR bump |

Bump rules once stable:

- **MAJOR** — breaking change to a tool's signature, plugin manifest format, or the `HardwareAdapter` interface
- **MINOR** — new tool, new adapter, new feature, backwards-compatible enhancement
- **PATCH** — bug fix, doc-only change, internal refactor

Pre-release versions (alphas / RCs) use [PEP 440](https://peps.python.org/pep-0440/) syntax:

- `0.2.0a1`, `0.2.0a2` — alpha
- `0.2.0b1` — beta
- `0.2.0rc1` — release candidate
- `0.2.0` — final

Pre-release versions install only with `pip install --pre levelwright`. Use them when sharing builds with the beta circle (PRD §2.2 Stage S2).

---

## Pre-release checklist

Before bumping the version, verify:

- [ ] All tests pass locally (`pytest` once tests exist)
- [ ] `python -m build` succeeds in each package directory
- [ ] `twine check dist/*` reports `PASSED` for each package's artifacts
- [ ] `README.md` previews correctly on GitHub (no broken Markdown)
- [ ] `pyproject.toml` `dependencies` reflect any new imports added since last release
- [ ] No secrets, tokens, or generated artifacts are committed (check `git status` before tagging)
- [ ] If shipping a coordinated release: `CHANGELOG.md` updated (when we have one)

---

## Approval and audit

- The `pypi` GitHub environment requires your manual approval before each publish
- Approvals are logged and visible in the **Environments** tab of the repo
- Every published file's SHA256 is printed in the Actions log via `print-hash: true` — useful for supply-chain verification later
- PyPI also generates digital attestations automatically (visible on the PyPI project page under each release)

---

## Things to remember

- **Versions are immutable on PyPI.** Once `0.1.0` is published, you can never re-upload `0.1.0`. If a release is broken, **yank** it (PyPI project settings → Releases → Yank) and ship `0.1.1` with the fix. Yanked versions stay installable by exact pin but disappear from default `pip install`.
- **Tag and version must match.** If `pyproject.toml` says `0.1.0` but the tag is `v0.1.0-rc1`, audit trails get messy. Keep them in lockstep.
- **`v` prefix on tags.** Convention: tags are `v0.1.0`, package versions are `0.1.0`. The workflow doesn't enforce this — it's a community standard.
- **Coordinated releases use one tag.** Don't create three tags for `v0.1.0/levelwright`, `v0.1.0/levelwright-system`, `v0.1.0/levelwright-steam` — confusing. One tag, one GitHub release, three PyPI uploads from the matrix.
- **Don't push a tag you didn't intend to release.** Pushing a tag fires the release event, which fires the workflow. If you tag locally for bookkeeping but don't intend to publish, don't `git push origin <tag>`.
- **Yanking is not deletion.** Yanked versions are still on PyPI, just hidden from new installs. Real deletion requires a PyPI admin and is rare.

---

## Quick reference card

```bash
# All three together
NEW=0.1.0
# ...bump version files (see Flow A)...
git tag "v${NEW}" && git push origin "v${NEW}"
gh release create "v${NEW}" --generate-notes

# One only
NEW=0.1.1
# ...bump that package's two files...
git push
gh workflow run publish.yml -f package=levelwright-steam

# Watch latest run
gh run watch "$(gh run list --workflow=publish.yml --limit 1 --json databaseId -q '.[0].databaseId')"

# Confirm a package landed
curl -s https://pypi.org/pypi/<package>/json | python3 -c "import json,sys;d=json.load(sys.stdin);print(d['info']['version'])"
```

---

## Yanking a bad release

If a release ships and you discover it's broken:

```bash
# Through the web UI (easier):
# https://pypi.org/manage/project/<package>/release/<version>/
# Click "Options" -> "Yank"

# Or via twine (project-scoped token required for yank operations on some flows;
# the web UI is the supported path)
```

Then ship a fix:

1. Bump to the next PATCH (e.g., `0.1.0` yanked → ship `0.1.1`)
2. Reference the yank in the release notes
3. Standard release flow above

Never delete a published release; always yank. Deletion can break downstream pinned dependencies.
