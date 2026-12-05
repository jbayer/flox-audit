# flox audit: redesigned output (prototype)

Goal: show a reader who doesn't know Nix that `flox audit <package>` can follow
an unbroken, checkable chain from a package name to the source code it was
made from. Each step has a plain-language headline, then labelled lines with
the full values it compared (paths, hashes, commits, URLs), so anyone can
repeat the check by hand. Each step uses values from the step before it.

Sample values come from this repo's lockfile and cache.nixos.org
(aarch64-linux). Values in `<angle brackets>`, or marked `*`, were not looked
up for this draft (GitHub wasn't reachable from where it was written). A real
run fills them in.

## The chain

| # | Claim | How it's checked | Values shown |
|---|---|---|---|
| 1 | The name resolves to one locked version | Lockfile lookup (`manifest.lock`) | lockfile, version, nixpkgs commit + link |
| 2 | That version is one specific build on disk | Lockfile build path; local files re-hashed and compared with the cache's signed content hash | build path, recipe path, content hash |
| 3 | The build is signed, and the key checks out | Cache record + `nix store verify --trusted-public-keys` | cache record URL, signer, full public key |
| 4 | The build names its upstream source | The build path is a hash of its recipe; the recipe names the source URL and sha256. Tag resolved to a commit | recipe file link, source URL, sha256, repo, tag, commit + link |
| 5 | The upstream recipe still says the same thing | Re-evaluate the recipe at the pinned nixpkgs commit; it must give the same recipe and build paths | recomputed paths next to expected ones |
| 6 | Today's download matches the recipe's hash | Re-download the source; compare sha256 | URL, expected and actual sha256 |
| 7 | Independent records agree | (a) the project's own signed checksum or signature, (b) the nixpkgs commit that first recorded this sha256 | checksum/signature URLs, key fingerprint, nixpkgs commit + link |

Step 4 relies on step 5: the source named in step 4 is only tied to the signed
build once step 5 shows the recipe produces that build path. The output says so.

## Default output: everything passes

```
$ flox audit jq

jq 1.8.2  (aarch64-linux)
Tracing jq from the name in your environment back to its source code.
Each step checks the values from the step before it.

 1 ✔ Name → version
     "jq" in your environment is locked to one exact version.
       Lockfile:      ./.flox/env/manifest.lock
       Package:       jq 1.8.2
       Recipe from:   nixpkgs (the Nix package collection), locked 2026-11-29
       nixpkgs:       e713fda5ec9fad59317d86214b1ee646a11896ea
                      https://github.com/NixOS/nixpkgs/commit/e713fda5ec9fad59317d86214b1ee646a11896ea

 2 ✔ Version → build
     That version is one specific build, and the copy here is unchanged.
       Build:         /nix/store/k0y48526w5ay3gixa1xg592rdp33slb0-jq-1.8.2-bin
       Recipe:        /nix/store/4zxizi5bs118hjn5aqfg6529m9vl71i9-jq-1.8.2.drv
       Content hash:  sha256:095ldn7vpb0py67s5l5w6lzk68mkcy0hk9kvjmhjcj5lpgxljcjl
                      (from the cache's signed record, step 3)
       This machine:  re-hashed all files: sha256:095ldn7vpb0py67s5l5w6lzk68mkcy0hk9kvjmhjcj5lpgxljcjl  ✔ same

 3 ✔ Build → signature
     The build's record is signed by cache.nixos.org, and the signature is valid.
       Cache record:  https://cache.nixos.org/k0y48526w5ay3gixa1xg592rdp33slb0.narinfo
       Signed by:     cache.nixos.org-1
       Public key:    cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY=
                      (Nix's built-in default key for cache.nixos.org)
       Covers:        build path, content hash and dependencies above
       Note:          the cache built it from recipe rrpi4j75xngvdah7h5dgknz5kwarr3ix-jq-1.8.2.drv.
                      It differs from yours only in how the source is downloaded
                      (e.g. mirror list); both give the same build path (step 5).

 4 ✔ Build → upstream source
     The recipe for this build uses jq's own 1.8.2 release.
       Recipe file:   pkgs/by-name/jq/jq/package.nix*
                      https://github.com/NixOS/nixpkgs/blob/e713fda5ec9fad59317d86214b1ee646a11896ea/pkgs/by-name/jq/jq/package.nix*
       Source:        https://github.com/jqlang/jq/releases/download/jq-1.8.2/jq-1.8.2.tar.gz
       Source sha256: <64 hex characters>
                      (written in the recipe as sha256-<base64>)
       Upstream repo: https://github.com/jqlang/jq
       Release tag:   jq-1.8.2  https://github.com/jqlang/jq/releases/tag/jq-1.8.2
       Tag commit:    <40 hex characters>
                      https://github.com/jqlang/jq/commit/<40 hex characters>
       Why it holds:  the build path is computed from the recipe, and the recipe
                      names this exact file and sha256 (confirmed in step 5).

 5 ✔ Recipe re-checked
     Re-reading the recipe from nixpkgs gives the same recipe and build.
       Re-read:       jq at nixpkgs e713fda5ec9fad59317d86214b1ee646a11896ea
       Recipe:        /nix/store/4zxizi5bs118hjn5aqfg6529m9vl71i9-jq-1.8.2.drv  ✔ same as step 2
       Build:         /nix/store/k0y48526w5ay3gixa1xg592rdp33slb0-jq-1.8.2-bin  ✔ same as step 2
       This doesn't rebuild jq; it recomputes what the recipe would build.

 6 ✔ Source re-downloaded
     Downloading jq's release again today gives the exact same file.
       Downloaded:    https://github.com/jqlang/jq/releases/download/jq-1.8.2/jq-1.8.2.tar.gz
       Expected:      sha256 <64 hex characters>  (step 4)
       Got:           sha256 <64 hex characters>  ✔ same

 7 ✔ Independent records agree
     Two records kept apart from this download agree on the same sha256.
       jq project
         Checksums:   https://github.com/jqlang/jq/blob/jq-1.8.2/sig/v1.8.2/sha256sum.txt*
         Signature:   https://github.com/jqlang/jq/blob/jq-1.8.2/sig/v1.8.2/sha256sum.txt.asc*
         Signing key: <40 hex character fingerprint>
                      from jq's repository (sig/jq-release-new.key*), the same site
                      as the download
         Result:      lists jq-1.8.2.tar.gz with sha256 <64 hex characters>  ✔ same
                      signature valid
       nixpkgs
         First recorded: <date>, <N> hours after jq's release
                         https://github.com/NixOS/nixpkgs/commit/<40 hex characters>
         Result:      same sha256 then and now  ✔ same

Result: all 7 links check out.
Not covered: this doesn't rebuild jq or review its code (see --help).
```

### Lines that appear only when they apply

| Situation | Line (under the step) |
|---|---|
| Local copy came from a mirror with its own key (step 3) | `Your copy:  signed by niks3.numtide.com-1, not a key above. Step 2 re-hashed it instead.` |
| Not installed on this machine (step 2) | `This machine:  – not installed, nothing to re-hash.` |
| Source is a plain release file, not on GitHub (step 4) | `Release tag:  none. GNU publishes release files, not commits.` |
| Key came from somewhere stronger or weaker (step 7) | The `Signing key` line says where it came from, as in 0.3.3's table. |
| Project publishes nothing (step 7) | `jq project:  publishes no signature or checksum to compare.` |
| Recipe and cache built from the same recipe (step 3) | The `Note` line is left out. |

## When a link breaks

Later steps that depend on a broken link say so instead of passing.

```
 6 ✘ Source re-downloaded
     Today's download does NOT match the recipe.
       Downloaded:    https://github.com/jqlang/jq/releases/download/jq-1.8.2/jq-1.8.2.tar.gz
       Expected:      sha256 <hash A>  (step 4)
       Got:           sha256 <hash B>  ✘ different

 7 ✘ Independent records agree
     The project's record agrees with the recipe, not with today's download.
       jq project
         Result:      lists jq-1.8.2.tar.gz with sha256 <hash A>  ✔ matches recipe
       nixpkgs
         First recorded: <date>  https://github.com/NixOS/nixpkgs/commit/<sha>
         Result:      recorded <hash A>; today's download is <hash B>  ✘ changed

Result: chain broken at step 6. The file on the server changed after jq
released it. Your installed jq was built from the original file (hash A);
don't rebuild from today's download until this is explained.
```

## Packages published to a Flox catalog

Steps 1–3 are the same. 4–7 change because there's no public recipe:

```
 4 ✔ Build → upstream source
       Published from: https://github.com/myorg/mytool
       Commit:         <40 hex characters>
                       https://github.com/myorg/mytool/commit/<40 hex characters>
 5 ✔ Recipe re-checked
       Fetched that commit from the publisher's repository  ✔ exists
 6 – Source re-downloaded       Doesn't apply: built on the publisher's machine or CI.
 7 – Independent records agree  Doesn't apply: there's no public recipe to compare.

Result: 5 links check out, 2 don't apply.
To check it end to end, rebuild from that commit and compare the build path.
```

## Logic changes from 0.3.3

- **Regroup.** Old 4 (local re-hash) becomes new 2. Old 2 and 3 (who signed, is it genuine) merge into new 3.
- **Show what was compared.** Every check prints both sides in full (expected, then actual) with `✔ same` / `✘ different`. Commits get a GitHub link. Hashes are never shortened.
- **Step 2** compares the local content hash (`nix path-info --json` → `narHash`) with the `NarHash` in the cache's signed record, not just the local database.
- **New step 4.** Evaluate the package once at the pinned commit and read `drvPath`, the output path, `meta.position` and `src` (`urls`, `outputHash`, plus `owner`/`repo`/`rev` when it's a GitHub fetch). Show the sha256 in hex, so it can be compared with the project's `sha256sum.txt`. Then:
  - GitHub fetch: commit is `src.rev`.
  - GitHub release asset or tag archive: take the tag from the URL, resolve it with `repos/{o}/{r}/git/ref/tags/{tag}`, following annotated tags to the commit.
  - Anything else: show the host and file name, and say no commit is published.
- **Step 5** reuses that evaluation and compares both paths. Failing 5 marks 4 as unconfirmed.
- **Step 7** prints the two records as labelled blocks, each with its URLs, key fingerprint and result. The existing key-source logic and known-keys pinning stay.
- **Output helpers.** `pass`/`fail` print `N ✔ title`, a one-sentence answer, then `label: value` rows. Long URLs go on their own line instead of wrapping. `NO_COLOR` / non-UTF-8 terminals fall back to `PASS`/`FAIL` and `same`/`different`.
- **Summary** names the first broken link instead of counts.
- **`--quick`** now skips 4–7. Step 4 needs the nixpkgs evaluation, which is the slow part.
- Exit codes unchanged.
