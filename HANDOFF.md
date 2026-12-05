# Handoff: test flox-audit 0.7.0 on the Mac

Paste this into a Claude Code session running on the Mac. It is also on the branch below; delete it before merging.

## Where things stand

- Repo: https://github.com/jbayer/flox-audit (the `flox-audit` script plus a Flox build in `.flox/env/manifest.toml`).
- `main` is at 0.6.1. Merged so far:
  - 0.5.0: step-by-step output with full hashes, paths and links.
  - 0.6.0: step 1 starts from the manifest and shows FloxHub environments; step 4 links to the recipe lines that set version, source and hash.
  - 0.6.1: catalog packages recorded with `ssh://git@github.com/...` URLs work.
- Branch `claude/catalog-checks-1796477465` has 0.7.0, **not merged**. For packages published to a Flox catalog, steps 5–7 now:
  - 5: find `[build.<name>]` in `.flox/env/manifest.toml` at the published commit, link to its lines, compare its `version` with the lockfile.
  - 6: fetch the commit and run `git fsck --full`, so every file is re-hashed against the commit ID.
  - 7: check the commit is on the default branch or tagged, and whether GitHub verifies its signature.
- Everything so far was tested on x86_64-linux in a cloud machine without Flox, without GitHub API access (except this repo), and without macOS bash 3.2.

## What to do

1. Build the branch:
   ```bash
   cd <flox-audit clone>
   git fetch origin claude/catalog-checks-1796477465
   git checkout claude/catalog-checks-1796477465
   flox build
   ./result-flox-audit/bin/flox-audit -V    # expect flox-audit 0.7.0
   ```

2. nixpkgs package, with `gh` logged in:
   ```bash
   ./result-flox-audit/bin/flox-audit jq
   ```
   These lookups have never run for real. Check each one shows a real value, not a "couldn't look it up" line:
   - step 4 `Tag commit:` (jq-1.8.2 should be 34f7186b86743a083a589741b6cea95293524108)
   - step 7 `jq project` block: signing key found, signature valid
   - step 7 `nixpkgs` block: the commit that first recorded the hash, and the release gap

3. Catalog package. In the `flox-audit-runtime` environment directory (it has `jbayer/flox-audit` 0.6.0, published from commit 27ad3e2):
   ```bash
   <flox-audit clone>/result-flox-audit/bin/flox-audit -d . jbayer/flox-audit
   ```
   Expected:
   - 1: `Source repo: https://github.com/jbayer/flox-audit` (not an `ssh://` URL)
   - 3: `?`, and "Your copy: not signed (built or copied on this machine)". Expected for a package built and published from this Mac.
   - 5: `.flox/env/manifest.toml (lines 12-22: [build.flox-audit])`, version 0.6.0 matches
   - 6, 7: pass (`main` contains the commit; signed and verified by GitHub)

4. FloxHub environments. These are unconfirmed assumptions in step 1 and the lockfile lookup:
   - `flox audit -r <owner>/<name> <pkg>` on a FloxHub environment: does step 1 show the `Environment:` row, and is `https://hub.flox.dev/<owner>/<name>` the right page?
   - In a directory made by `flox pull`: where does Flox keep the lockfile? The script looks for `.flox/env/manifest.lock`, then `~/.cache/flox/remote/<owner>/<name>/.flox/env/manifest.lock`.
   - Does `flox list -c -d <dir>` (and `-r <owner>/<name>`) print the manifest? The script uses it when there's no `manifest.toml` on disk.

5. macOS bash 3.2. The script runs with `/usr/bin/env bash`. Run it once with `/bin/bash ./result-flox-audit/bin/flox-audit jq` and look for bash errors (empty arrays under `set -u`, unsupported syntax).

## Not exercised yet

- A real source mismatch in step 6 (parses Nix's `got:` line) and a real tampered file in step 2 on macOS.

## Rules

- Fix bugs on the branch, commit, and push.
- Don't merge to `main` or run `flox publish` without asking James first.
- Report back: each item above as passed, failed (with output), or couldn't run (with reason).
