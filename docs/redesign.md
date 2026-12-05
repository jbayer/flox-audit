# flox audit: redesigned output (prototype)

Goal: show a reader who doesn't know Nix that `flox audit <package>` can follow
an unbroken, checkable chain from a package name to the source code it was
made from. One step per link, one headline per step, at most two lines of
evidence. Hashes and raw paths move to `--details`.

Sample values come from this repo's lockfile and cache.nixos.org
(aarch64-linux). Values marked `*` are placeholders: the source commit, dates
and nixpkgs history lookups weren't reachable from where this was drafted.

## The chain

| # | Claim | How it's checked | Evidence shown |
|---|---|---|---|
| 1 | The name resolves to one locked version | Lockfile lookup (`manifest.lock`) | version, lock date, nixpkgs commit |
| 2 | That version is one specific build on disk | Lockfile output path; `nix store verify` re-hashes local files | build ID, "files unchanged" |
| 3 | The build is signed, and the key checks out | Cache record + `nix store verify --trusted-public-keys` | signer, key name |
| 4 | The build names its upstream source | The build ID is a hash of its recipe; the recipe names the source URL and sha256. Tag resolved to a commit via GitHub | repo, tag, commit |
| 5 | The upstream recipe still says the same thing | Re-evaluate the recipe at the pinned nixpkgs commit; it must give the same build ID | "same build ID" |
| 6 | Today's download matches the recipe's hash | Re-download the source; Nix rejects it if sha256 differs | file name, "matches" |
| 7 | Independent records agree | (a) the project's own signature or checksum, (b) when nixpkgs first recorded this hash | one line per record |

Step 4 relies on step 5: the source named in step 4 is only tied to the signed
build once step 5 shows the recipe produces that build ID. The output says so.

## Default output: everything passes

```
$ flox audit jq

jq 1.8.2  (aarch64-linux, environment in ./)

Tracing jq from the name in your environment back to its source code.

 1 ✔ Name → version
     "jq" is locked to version 1.8.2.
     Locked to the nixpkgs package collection, commit e713fda5ec9f (2026-11-29).

 2 ✔ Version → build
     Locked build: k0y48526…-jq-1.8.2-bin
     The copy on this machine is unchanged: every file matches its fingerprint.

 3 ✔ Build → signature
     Signed by cache.nixos.org. Signature checked against its published key.

 4 ✔ Build → upstream source
     Made from jq's own release: github.com/jqlang/jq, tag jq-1.8.2
     (commit 4e5b5d2a1c90*). The build ID is computed from a recipe that names
     this exact file and its fingerprint (confirmed in step 5).

 5 ✔ Recipe re-checked
     Re-read the recipe from nixpkgs commit e713fda5ec9f: it gives the same
     build ID, so this recipe and the signed build belong together.

 6 ✔ Source re-downloaded
     Downloaded jq-1.8.2.tar.gz again just now. It matches the recipe exactly.

 7 ✔ Independent records agree
     jq project:  the file matches jq's signed checksum list.
     nixpkgs:     first recorded this file on 2025-07-02*, 6 hours* after
                  jq's release. It hasn't changed since.

Result: all 7 links check out.
Not covered: this doesn't rebuild jq or review its code (see --help).
```

### Lines that appear only when they apply

| Situation | Line (under the step) |
|---|---|
| Local copy came from a mirror with its own key (step 3) | `Your copy came via niks3.numtide.com. Step 2 checked its files directly.` |
| Not installed on this machine (step 2) | `– Not on this machine, so there's no local copy to check.` |
| Source is a plain release file, not on GitHub (step 4) | `Made from gnu.org release grep-3.12.tar.xz. GNU publishes no commit for it.` |
| Key came from a weaker place (step 7) | `jq project:  matches jq's signature (key from jq's own repo, same site as the download).` |
| Project publishes nothing (step 7) | `jq project:  publishes no signature or checksum to compare.` |

## When a link breaks

Later steps that depend on a broken link say so instead of passing.

```
 6 ✘ Source re-downloaded
     Downloaded jq-1.8.2.tar.gz again just now. It does NOT match the recipe.
     The file on the server has changed since nixpkgs recorded it.

 7 ✘ Independent records agree
     jq project:  the recorded file matches jq's signed checksum list.
     nixpkgs:     recorded it on 2025-07-02*. Today's download differs.
     So the file jq released is the one in the recipe; the server copy changed.

Result: chain broken at step 6. Your installed jq was built from the
original file; don't rebuild from today's download until this is explained.
```

## Packages published to a Flox catalog

Steps 1–3 are the same. 4–7 change because there's no public recipe:

```
 4 ✔ Build → upstream source
     Published from github.com/myorg/mytool, commit 3c1f9e0b77aa.
 5 ✔ Recipe re-checked
     That commit exists in the publisher's repository.
 6 – Source re-downloaded       Doesn't apply: built on the publisher's machine or CI.
 7 – Independent records agree  Doesn't apply: there's no public recipe to compare.

Result: 5 links check out, 2 don't apply.
To check it end to end, rebuild from that commit and compare the build ID.
```

## Logic changes from 0.3.3

- **Regroup.** Old 4 (local re-hash) becomes new 2. Old 2 and 3 (who signed, is it genuine) merge into new 3.
- **New step 4.** Evaluate the package once at the pinned commit and read `drvPath`, the output path and `src` (`urls`, `outputHash`, plus `owner`/`repo`/`rev` when it's a GitHub fetch). Then:
  - GitHub fetch: commit is `src.rev`.
  - GitHub release asset or tag archive: take the tag from the URL, resolve it with `repos/{o}/{r}/git/ref/tags/{tag}`, following annotated tags to the commit.
  - Anything else: show the host and file name, and say no commit is published.
- **Step 5** reuses that evaluation and compares build IDs. Failing 5 marks 4 as unconfirmed.
- **Step 7** prints the two records on separate labelled lines, each `matches`, `differs` or `nothing published`. The existing key-source logic and known-keys pinning stay.
- **Output helpers.** `pass`/`fail` print `N ✔ title` plus at most two wrapped lines. Everything else (full hashes, deriver mismatch note, key fingerprints, URLs tried) goes behind `--details`. `NO_COLOR` / non-UTF-8 terminals fall back to `PASS`/`FAIL`.
- **Summary** names the first broken link instead of counts.
- **`--quick`** now skips 4–7. Step 4 needs the nixpkgs evaluation, which is the slow part.
- Exit codes unchanged.
