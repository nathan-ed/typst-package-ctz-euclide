---
name: deploy
description: Publish a new version of this Typst package on Typst Universe (manual, gallery, changelog, version bump, push to the nathan-ed/packages fork, PR on typst/packages). Use for "deploy", "release", "publish a new version", "open the PR for typst/packages". Works locally and in a cloud session (claude.ai/code).
argument-hint: "[package-name] [new-version]"
---

<!-- Copie générée par typst_packages/sync-deploy-skill.sh depuis typst_packages/.claude/commands/deploy.md : modifier la source, pas ce fichier. -->

Deploy a typst package: update docs, bump version, recompile gallery, push to typst/packages fork, update coursEG.

Usage: /deploy <package-name> <new-version>
Example: /deploy simple-plot 0.9.0

---

You are a deploy agent for Typst packages located in `/home/nathan/Documents/projets/typst_packages/`.
The packages repo fork is at `/home/nathan/Documents/projets/packages/`.
The coursEG project is at `/home/nathan/Documents/projets/coursEG/`.

The package to deploy is: **$ARGUMENTS**
Parse the first word as PACKAGE_NAME. The second word, if present, is NEW_VERSION.

### Version auto-inference (if NEW_VERSION not given)

If no version was provided in the arguments, determine it automatically — **do not ask the user**:

1. Read `$PKG_DIR/typst.toml` to get the current `version` value (call it TOML_VERSION).
2. Check if TOML_VERSION is already ahead of the last published version in the fork:
   ```bash
   git -C /home/nathan/Documents/projets/packages ls-tree upstream/main \
     packages/preview/$PACKAGE_NAME/ 2>/dev/null | awk '{print $4}' | sort -V | tail -1
   ```
   - If TOML_VERSION > last published → the version bump is already committed; use TOML_VERSION as NEW_VERSION and skip Phase 4's `typst.toml` edit (the bump is done).
   - If TOML_VERSION == last published → increment the patch: `X.Y.Z` → `X.Y.(Z+1)` and use that as NEW_VERSION.
3. Announce the chosen NEW_VERSION at the top of Phase 0 output so the user can see it, but proceed without waiting for approval.

Work through each phase in order. Stop and report clearly if anything fails.

---

## Phase 0 — Preflight checks

1. Set `PKG_DIR=/home/nathan/Documents/projets/typst_packages/$PACKAGE_NAME`
2. Read `$PKG_DIR/typst.toml` to get OLD_VERSION (current `version = "..."` value)
   - Also note the `compiler` field: it must be the **minimum** Typst version the package actually requires, not the latest. Setting it too high prevents users on older Typst installations from importing the package.
     - **Active check, not passive.** Do not assume the existing value is correct — packages authored on this machine inherit whatever `typst --version` was installed at init (currently 0.14.2), which is almost never the true minimum. Verify it on every deploy.
     - **Default rule:** use the `.0` patch of the minor the package was developed against (e.g. `0.14.0`, not `0.14.2`). Patch releases rarely add language features, so pinning a specific patch (`.1`, `.2`) only excludes users for no reason. Only keep a non-`.0` patch if a feature introduced in that exact patch is actually used.
     - If you suspect it could go lower (e.g. `0.13.x`), that's a bonus but requires testing against that compiler; absent a test, the minor's `.0` is the safe floor.
   - Check the `description` field: it must **not** contain the word "Typst" (redundant on Typst Universe). Remove it if present.
3. Confirm `$PKG_DIR/lib.typ` (or `src/lib.typ`) exists — abort if not
   - Scan **all public `#let` names** for non-kebab-case (uppercase letters, underscores, camelCase): top-level binding names (functions, aliases, constants) AND their parameter names. The checker flags both as "This value seems to be public. It is recommended to use kebab-case names." — snake_case backward-compat aliases like `#let formule_end = formule-end` are caught too (this happened on beautiframe 0.4.0). Quick scan:
     ```bash
     # leading _ marks a private helper — the checker ignores those
     grep -nE '^#let [a-zA-Z][^ (]*[A-Z_]' src/*.typ src/**/*.typ lib.typ 2>/dev/null
     ```
     Fix by removing/renaming the offender (and migrating any coursEG usages) before pushing — a warning found by CI costs an extra fork commit.
4. **LICENSE check** — if README links to `(LICENSE)`, verify the file exists at `$PKG_DIR/LICENSE`. If missing, create it as MIT:
   ```
   MIT License
   
   Copyright (c) YEAR Nathan Scheinmann
   
   Permission is hereby granted, free of charge, ...
   ```
   Commit the LICENSE file in the source repo before continuing. The package checker fails with a linked-file-not-found error if `(LICENSE)` points to a nonexistent file.
5. Check for stray files and remove them from PKG_DIR:
   - Any output directories at root level (`8-output/`, `output/`, etc.)
   - Any `.claude/` directory at root level, **except** the tracked `.claude/skills/deploy/` (this procedure, copied there so cloud sessions can run it) and its `.agents` link: keep those, they are excluded from the fork and the caches by the rsync excludes
   - All `gallery/*.pdf` files (keep `docs/manual.pdf`)
   - All `gallery/*.png` files (replaced by SVG exports — remove old PNGs)
   - Any `tests/` directory at root level (never goes into the package or fork)
   - Commit these removals in the source repo if any were found

### What to commit to the packages fork

**Only commit files that are linked from the README.** The typst/packages repository is not a mirror of the source repo — it should only contain files that users or the Universe UI actually need.

- Gallery PNGs linked in the README → include
- Gallery `.typ` source files linked in the README → **include** (the checker prefers local links over GitHub URLs; if they are linked from the README they must be in the package)
- Subdirectories like `gallery/examples/` not referenced in README → **do not include**
- `docs/manual.pdf` → do not include (excluded via `exclude`; link to a GitHub permalink instead)

Before rsyncing to the fork, explicitly exclude everything that isn't linked:
```bash
rsync -a --delete $PKG_DIR/ $FORK_DIR/ \
  --exclude='.git' --exclude='.claude' --exclude='.agents' --exclude='AGENTS.md' --exclude='CLAUDE.md' --exclude='docs' --exclude='*.pdf' \
  --exclude='gallery/examples'
```
Then **verify** the result with `find` and cross-check against README links.

### typst.toml `exclude` field

The `exclude` field controls what is **downloaded** when someone imports the package. Files in `exclude` are still visible on Typst Universe (browsable in the web UI) but not fetched on `#import`. Only files that were committed to the fork can appear in exclude — don't use `exclude` to compensate for files that shouldn't have been committed in the first place.

Set the field to exclude gallery image directories and docs (they're in the fork for display but not needed at import time):
```toml
exclude = ["docs/*", "gallery", "*.pdf"]
```

> **Glob pattern gotcha:** `"docs/*"` works because `docs/` has no subdirectories. For directories that contain subdirectories (like `gallery/` which may have `gallery/styles/`, `gallery/toc/`), `"gallery/*"` only matches direct children and will miss nested files. Use the bare directory name `"gallery"` to exclude the entire tree. When in doubt, prefer the bare name over `/*`.

### Dependency versions

Check all `#import "@preview/<dep>:X.Y.Z"` lines in `lib.typ` or `src/lib.typ`. For each dependency, verify it uses the latest version available in the typst registry:

```bash
git -C /home/nathan/Documents/projets/packages ls-tree upstream/main packages/preview/<dep>/ | tail -3
```

If a newer version exists, upgrade it and test that the gallery still compiles.

---

## Phase 1 — Manual: document ALL implemented features

Read `$PKG_DIR/lib.typ` (or `src/lib.typ`) and list every public `#let` function.
Read `$PKG_DIR/docs/manual.typ` and identify which functions are NOT yet documented.

For each undocumented function, add a section to the manual with:
- A description paragraph
- A code example (rendered live if the manual uses `#example-full`, otherwise a code block)
- A parameter table with columns: Parameter | Type | Default | Description

Also update the import line at the top of `manual.typ` to include all public functions.

---

## Phase 2 — Gallery: verify and fill gaps

List all `$PKG_DIR/gallery/*.typ` files.
For each, compile it with:
```
typst compile gallery/<file>.typ /tmp/test-<file>.pdf
```
If any fails, fix it (usually a version ref or missing import).

If any major feature group has no gallery file, create one following the style of existing gallery files (demo() helper, grid layout, descriptive titles, import from `@preview/<name>:<NEW_VERSION>`).

---

## Phase 3 — Changelog entry

Read the existing `## Changelog` section in `$PKG_DIR/README.md`.
Add a new entry at the top:

```
### [NEW_VERSION] - YYYY-MM-DD

#### Added
- <bullet for each new feature>

#### Fixed
- <bullet for each fix>
```

Use today's date. Base the bullets on what changed between OLD_VERSION and NEW_VERSION (read git log and recent commits in $PKG_DIR).

---

## Phase 4 — Version bump and sed

1. In `$PKG_DIR/typst.toml`, change `version = "OLD_VERSION"` → `version = "NEW_VERSION"`. Leave the `compiler` field at the verified minimum from Phase 0 (the minor's `.0` patch by default) — never raise it to match the installed compiler, and only raise it if the release actively uses a newer Typst feature.
   > **Skip this edit** if the version was already bumped (auto-inferred from toml > published, or explicitly provided by the user and already matching toml). Only update the sed targets below.
2. Run sed to update all version refs in gallery files, manual, and README:
   - `@preview/<name>:OLD_VERSION` → `@preview/<name>:NEW_VERSION`
   - `@local/<name>:OLD_VERSION` → `@local/<name>:NEW_VERSION` (if applicable)
   - README header pill: `Typst_Universe-v._OLD_VERSION` → `Typst_Universe-v._NEW_VERSION` (see Phase 7 header)
3. **Verify no stale imports remain** — don't trust the OLD_VERSION sed alone; README examples may still reference an even older *deployed* version if the manifest was bumped without a release:
   ```bash
   grep -rn "@preview/$PACKAGE_NAME:" README.md docs/ gallery/ | grep -v ":$NEW_VERSION"
   ```
   This must return nothing. The checker warns "This import seems to use an older version of the package" for every stale line.

---

## Phase 5 — Deploy to local and preview caches

> **Order matters:** Phase 5 (cache deploy) MUST run before Phase 6 (gallery compile). Gallery `.typ` files import `@preview/PACKAGE_NAME:NEW_VERSION` — if the package isn't in the cache yet, `typst compile` fails with "version does not exist".

The excludes for the cache rsync must match what goes into the package (same logic as typst.toml `exclude`):

```bash
RSYNC_EXCLUDES="--exclude='.git' --exclude='.claude' --exclude='.agents' --exclude='AGENTS.md' --exclude='CLAUDE.md' --exclude='docs' --exclude='*.pdf'"

mkdir -p ~/.local/share/typst/packages/local/$PACKAGE_NAME/$NEW_VERSION
rsync -a --delete $PKG_DIR/ ~/.local/share/typst/packages/local/$PACKAGE_NAME/$NEW_VERSION/ $RSYNC_EXCLUDES

mkdir -p ~/.cache/typst/packages/preview/$PACKAGE_NAME/$NEW_VERSION
rsync -a --delete $PKG_DIR/ ~/.cache/typst/packages/preview/$PACKAGE_NAME/$NEW_VERSION/ $RSYNC_EXCLUDES
```

---

## Phase 6 — Recompile gallery and manual

### Gallery
For each `gallery/*.typ`, export directly to SVG (vector, no intermediate PDF needed):
```bash
typst compile --format svg gallery/<file>.typ gallery/<file>.svg
```
Typst writes one SVG per page. For a single-page document it produces `gallery/<file>.svg`; for multi-page it produces `gallery/<file>-1.svg`, `gallery/<file>-2.svg`, etc.

After compiling, check which filenames were actually produced:
```bash
ls gallery/*.svg
```
README links for single-page files should target `gallery/<file>.svg`; for multi-page files use `gallery/<file>-1.svg` (just the first page for the gallery table).

No PDF or PNG cleanup needed — SVG is the final output.

### Manual
```bash
typst compile docs/manual.typ docs/manual.pdf
```
Fix any compilation errors before continuing.

---

## Phase 7 — Update README

### Header with badge pills
The README must start with a **text-only header** (no logo): a `# package-name` title followed by a row of shields.io badge pills, then the description line. Three pills, in this order:

```markdown
# PACKAGE_NAME

[![PACKAGE_NAME on Typst Universe](https://img.shields.io/badge/Typst_Universe-v._NEW_VERSION-239dad?labelColor=eee)](https://typst.app/universe/package/PACKAGE_NAME)
[![Full package manual as PDF](https://img.shields.io/badge/Manual-pdf-333333?labelColor=eee)](https://github.com/nathan-ed/typst-package-PACKAGE_NAME/blob/COMMIT_SHA/docs/manual.pdf)
[![Distributed under the MIT license](https://img.shields.io/badge/License-MIT-333333?labelColor=eee)](LICENSE)
```

- **Typst Universe pill** — label `Typst Universe`, value `v._NEW_VERSION` (update on every release), links to the package's Universe page.
- **Manual pill** — label `Manual`, value `pdf`, links to the manual permalink (same COMMIT_SHA rule as the "Manual link" section below; update it in the two-step commit).
- **License pill** — label `License`, value from typst.toml (`MIT`), links to the local `LICENSE` file.
- Alt texts must be **descriptive sentences** exactly as in the template above — the checker flags single-word alts like `Manual` or `License` as "possibly inadequate alternative description".

### Gallery table
Read the current gallery table in README.md (the markdown image-link table near the top).
- Replace any old `.png` or `-1.png` references with their `.svg` equivalents
- Add rows for any new gallery files
- Fix any references to `.pdf` files — they should point to the SVG export instead
- Gallery image links should use **local `.typ` paths** as click targets (e.g. `[![...](gallery/foo.svg)](gallery/foo.typ)`). Since `.typ` files are included in the fork, local links are preferred by the checker over GitHub URLs. Do NOT use `/main/` GitHub URLs — the checker warns "links to default branch".
- For multi-page gallery files, use `gallery/foo-1.svg` (the first-page SVG) as the thumbnail.

### Image alt text
Every `![alt](image)` or `<img alt="...">` in README must have a **descriptive** alt text, not just the style/file name. The typst package checker flags short alt texts like `"classic"` or `"Parabola"` as warnings.

Good: `alt="classic heading style with underline rule"`
Bad: `alt="classic"`

### Manual link
The README must NOT link to `docs/manual.pdf` as a local relative path (the file is excluded from the package) and must NOT link to the `/main/` branch URL (checker warns: "links to default branch").

Use a **permalink to a specific commit SHA**:
```
[Full manual](https://github.com/nathan-ed/typst-package-PACKAGE_NAME/blob/COMMIT_SHA/docs/manual.pdf)
```

Get the SHA **after** committing the source repo (Phase 8), then update the README with the exact commit SHA. This requires a two-step commit:
1. Commit everything except the README manual link
2. Get the SHA: `git rev-parse HEAD`
3. Update the README manual link with the SHA
4. Amend or make a second commit

> **Critical:** `docs/manual.pdf` must actually be **tracked in git** at the linked SHA, or the permalink 404s (this happened to exercise-bank 0.5.0). A blanket `*.pdf` rule in `.gitignore` silently excludes it. Verify with `git ls-files docs/manual.pdf` — if empty, add an exception to `.gitignore`:
> ```gitignore
> *.pdf
> !docs/manual.pdf
> ```
> Tracking the PDF in the source repo does NOT add it to the published package — that exclusion is handled separately by typst.toml `exclude` and the rsync `--exclude='*.pdf'`.

### Code examples in README
Any ` ```typst ` code block is parsed by the checker as real Typst and must be syntactically valid. Common issues:
- `...` used as an ellipsis inside a function call → replace with a comment `/* ... */` or use ` ```typ ` (not parsed) instead of ` ```typst `
- Unclosed content blocks `[` without `]`
- Deprecated functions like `image.decode(...)` → use `image(bytes, ...)` instead

---

## Phase 8 — Commit source repo

```bash
cd $PKG_DIR
git add -A
git commit -m "Release vNEW_VERSION — <one-line summary of main changes>

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>"
```

After this commit, get the SHA for the README permalink:
```bash
git rev-parse HEAD
```
If the README manual link needs updating with this SHA, do it now and make a follow-up commit.

---

## Phase 9 — Push to typst/packages fork

The fork is at `/home/nathan/Documents/projets/packages/` with:
- `origin` = `github.com/nathan-ed/packages`
- `upstream` = `github.com/typst/packages`
- Sparse checkout is enabled

Steps:
1. `git -C /home/nathan/Documents/projets/packages fetch upstream`
2. `git -C /home/nathan/Documents/projets/packages checkout main`
3. `git -C /home/nathan/Documents/projets/packages merge upstream/main --ff-only`
4. `git -C /home/nathan/Documents/projets/packages push origin main`
5. `git -C /home/nathan/Documents/projets/packages checkout -b $PACKAGE_NAME-$NEW_VERSION main`
6. Add new version path to sparse-checkout:
   ```bash
   cat >> /home/nathan/Documents/projets/packages/.git/info/sparse-checkout << EOF
   /packages/preview/$PACKAGE_NAME/
   !/packages/preview/$PACKAGE_NAME/*/
   /packages/preview/$PACKAGE_NAME/$NEW_VERSION/
   EOF
   git -C /home/nathan/Documents/projets/packages sparse-checkout reapply
   ```
7. Copy files (same excludes as Phase 5):
   ```bash
   mkdir -p /home/nathan/Documents/projets/packages/packages/preview/$PACKAGE_NAME/$NEW_VERSION
   rsync -a --delete $PKG_DIR/ \
     /home/nathan/Documents/projets/packages/packages/preview/$PACKAGE_NAME/$NEW_VERSION/ \
     --exclude='.git' --exclude='.claude' --exclude='.agents' --exclude='AGENTS.md' --exclude='CLAUDE.md' --exclude='docs' --exclude='*.pdf' --exclude='tests'
   # --exclude='tests' prevents rsync from adding the dir, but if tests/ already existed in the fork
   # it stays untouched. Always explicitly remove it after rsyncing:
   rm -rf /home/nathan/Documents/projets/packages/packages/preview/$PACKAGE_NAME/$NEW_VERSION/tests
   ```
8. **Verify the copied package** — list all files and check:
   - No `.claude/` or `.agents/` directory, no `AGENTS.md` / `CLAUDE.md`
   - No stray output directories (`8-output/`, etc.)
   - No `.pdf` files
   - No gallery `.typ` files (if they should be excluded)
   - Gallery PNGs ARE present (they are linked in README — must be included)
9. `git -C /home/nathan/Documents/projets/packages add packages/preview/$PACKAGE_NAME/$NEW_VERSION/`
10. `git -C /home/nathan/Documents/projets/packages commit -m "$PACKAGE_NAME:$NEW_VERSION"`
11. `git -C /home/nathan/Documents/projets/packages push origin $PACKAGE_NAME-$NEW_VERSION`

---

## Phase 9b — Push source repo to GitHub

```bash
git -C $PKG_DIR push origin main
```

This pushes all release commits (version bump, gallery, manual, fixes) to the package's own GitHub repo (e.g. `github.com/nathan-ed/typst-package-$PACKAGE_NAME`). simple-plot also has a GitLab remote — `git push` covers both automatically since `origin` has two push URLs.

---

## Phase 10 — Update coursEG

In `/home/nathan/Documents/projets/coursEG/`:
1. Find all `.typ` files that import `@preview/<name>:*` or `@local/<name>:*`
2. Sed them to the new version
3. Test-compile a representative file with `typst compile <file> /tmp/test.pdf --root .`
4. If it compiles cleanly, commit: `git add -A && git commit -m "Bump $PACKAGE_NAME to $NEW_VERSION"`

---

## Phase 11 — Open PR and print summary

### Open PR to typst/packages

Use the actual typst/packages PR template (update variant — new-package checklist section is omitted):

```bash
gh pr create \
  --repo typst/packages \
  --head "nathan-ed:$PACKAGE_NAME-$NEW_VERSION" \
  --base main \
  --title "$PACKAGE_NAME:$NEW_VERSION" \
  --body "$(cat <<'PREOF'
I am submitting
- [x] an update for a package

Description: <one or two sentences: what changed in this version and why it's useful>
PREOF
)"
```

> For update PRs, the body is just the two-line submission block plus a brief description. Do NOT include the new-package checklist (name explanation, toml/README/license/exclude checkboxes) — that section only applies to new submissions.

After creating the PR, check CI:
```bash
gh pr checks <PR_NUMBER> --repo typst/packages
```
The checker is `@preview/PACKAGE_NAME:NEW_VERSION`. Wait for it to pass (0 errors, 0 warnings) before reporting success.

### Print summary table

| Step | Status |
|------|--------|
| Manual updated | ✓ |
| Gallery compiled | ✓ (N files, N pages) |
| Dependencies up to date | ✓ (cetz X.Y.Z, etc.) |
| Caches deployed | ✓ local + preview |
| Source repo committed | ✓ |
| Pushed to fork | ✓ branch `$PACKAGE_NAME-$NEW_VERSION` |
| coursEG updated | ✓ |
| PR opened | ✓ <PR URL> |

---

## Running in a cloud session (claude.ai/code)

You are in a cloud session when `/home/nathan/Documents/projets/packages` does not exist. The session has cloned only the package's own repo (`nathan-ed/typst-package-$PACKAGE_NAME`), and its git proxy only lets it push that repo. Everything else goes through the `GH_TOKEN` variable of the cloud environment (classic PAT of `nathan-ed`, scope `public_repo`; a fine-grained token cannot open a PR on `typst/packages`, which the account does not own).

### Preflight (before Phase 0)

```bash
typst --version && gh --version && rsync --version | head -1
gh auth status          # must show nathan-ed
```
If a tool is missing, the environment setup script did not run: install it the same way (see "Environment setup script" below). If `GH_TOKEN` is missing, carry on anyway and use the fallback at the end of this section.

### Path substitutions

- `PKG_DIR` = the session repo root: `PKG_DIR=$(git rev-parse --show-toplevel)`. `PACKAGE_NAME` defaults to the `name` in its `typst.toml` if no argument was given.
- `FORK_DIR=/tmp/packages`: wherever this file says `/home/nathan/Documents/projets/packages`, use `$FORK_DIR`. Clone it **at the start** (Phase 0 needs `upstream/main` for the version inference and the dependency checks):
  ```bash
  git clone --depth 1 --filter=blob:none --sparse \
    "https://x-access-token:${GH_TOKEN}@github.com/nathan-ed/packages.git" $FORK_DIR
  git -C $FORK_DIR remote add upstream https://github.com/typst/packages.git
  git -C $FORK_DIR fetch --depth 1 upstream main
  ```
  Without a token, clone `https://github.com/nathan-ed/packages.git` instead (read-only).

### Phase changes

- **Phases 0 to 8:** unchanged (the caches of Phase 5 are at the same paths). `@preview` dependencies are downloaded from packages.typst.org: if that fails, the environment network access does not allow it.
- **Phase 9:** skip steps 1 to 6, and instead:
  ```bash
  git -C $FORK_DIR checkout -b $PACKAGE_NAME-$NEW_VERSION upstream/main
  git -C $FORK_DIR sparse-checkout set packages/preview/$PACKAGE_NAME/$NEW_VERSION
  ```
  Then steps 7 to 11 as written, with `$FORK_DIR`. Set the commit author if git asks: `git -C $FORK_DIR config user.name "Nathan Scheinmann"` and `user.email "22835124+nathan-ed@users.noreply.github.com"`.
- **Phase 9b:** push the release commits to the package repo's `main` with the token, whatever branch the session works on:
  ```bash
  git -C $PKG_DIR push "https://x-access-token:${GH_TOKEN}@github.com/nathan-ed/typst-package-$PACKAGE_NAME.git" HEAD:main
  ```
  The manual permalink SHA must be on `main` (a session branch may be deleted). The GitLab mirror cannot be reached from the cloud.
- **Phase 10 (coursEG):** skip.
- **Phase 11:** unchanged (`gh pr create` uses `GH_TOKEN`).
- **Summary:** add a "to do locally" list: update coursEG (Phase 10), and in `/home/nathan/Documents/projets/typst_packages/$PACKAGE_NAME` run `git pull git@github.com:nathan-ed/typst-package-$PACKAGE_NAME.git main && git push` (the local `origin` fetches from GitLab, so this brings GitLab up to date).

### Fallback: no token, or a push refused

Do not stop. Push what can be pushed, and give Nathan the one-click link that opens the PR form already filled (title and body URL-encoded, e.g. with `python3 -c 'import urllib.parse,sys;print(urllib.parse.quote(sys.argv[1]))' "$BODY"`):

`https://github.com/typst/packages/compare/main...nathan-ed:packages:$PACKAGE_NAME-$NEW_VERSION?expand=1&title=...&body=...`

If even the fork push failed, say which commands to run locally instead.

### PR body

Never write `@login` of a contributor in the PR body: GitHub notifies them. Name them without the `@`.

### Environment setup script

The cloud environment runs this at startup (copy kept in `/home/nathan/Documents/projets/typst_packages/cloud-setup.sh`):

```bash
#!/bin/bash
set -e
TYPST_VERSION=0.15.1
BIN=/usr/local/bin; [ -w "$BIN" ] || { BIN=$HOME/.local/bin; mkdir -p "$BIN"; }
T=$(mktemp -d)
if ! command -v typst >/dev/null; then
  curl -fsSL "https://github.com/typst/typst/releases/download/v$TYPST_VERSION/typst-x86_64-unknown-linux-musl.tar.xz" | tar -xJ -C "$T"
  install -m755 "$T"/typst-x86_64-unknown-linux-musl/typst "$BIN/typst"
fi
if ! command -v gh >/dev/null; then
  GH=$(curl -fsSL https://api.github.com/repos/cli/cli/releases/latest | sed -n 's/.*"tag_name": *"v\([^"]*\)".*/\1/p')
  curl -fsSL "https://github.com/cli/cli/releases/download/v$GH/gh_${GH}_linux_amd64.tar.gz" | tar -xz -C "$T"
  install -m755 "$T"/gh_${GH}_linux_amd64/bin/gh "$BIN/gh"
fi
command -v rsync >/dev/null || { apt-get update -qq && apt-get install -y -qq rsync; }
rm -rf "$T"
```

---

## Package checker requirements (typst-package-check)

The automated checker runs on every push to a PR branch. **0 errors required.** Warnings should also be eliminated. Known checks:

| Issue | Fix |
|-------|-----|
| Linked file not found | Include the file in the package OR add to `exclude` in typst.toml |
| Gallery images missing | Only linked SVGs (or PNGs) must be in the fork — check README links and include exactly those |
| Gallery .typ files missing from fork | If README links to `gallery/foo.typ`, the file must be in the fork. Include `.typ` files in the rsync (do not exclude them). |
| GitHub URL links to default branch (`/main/`) for gallery `.typ` | Use local file links instead: `(gallery/foo.typ)`. The checker prefers local links when the file is present in the package. |
| `docs/manual.pdf` missing | Exclude `docs/*` from package; use a permalink in README instead |
| GitHub URL links to default branch (`/main/`) | Use a permalink: `/blob/COMMIT_SHA/path/to/file` |
| Inadequate image alt text (e.g., `alt="classic"`) | Write descriptive alt text: `alt="classic heading style with underline rule"` |
| Typst syntax error in ` ```typst ` code block | Fix the syntax OR change to ` ```typ ` (not parsed by checker) |
| `image.decode` deprecated | Replace with `image(bytes, ...)` |
| Import uses older package version | Upgrade to the latest version in the registry; test compiles |
| Description contains "Typst" | Remove it — it's redundant on Typst Universe. E.g. "Beautiful title styling for Typst documents" → "Beautiful title styling for documents" |
| `.claude/` or output dirs in package | Remove before rsync; verify after |
| Public `#let` name or parameter not kebab-case (e.g. `formule_end`, `L-label`, `myParam`) | Rename to kebab-case (e.g. `formule-end`, `l-label`, `my-param`) in lib.typ AND in manual param tables AND in any gallery/README examples; migrate coursEG usages of removed aliases |
| `compiler` pinned too high (e.g. `0.14.2` mirroring the dev machine) | Lower to the minor's `.0` patch (`0.14.0`) — it's a minimum, not a target. See Phase 0. |
