# flox audit: redesigned output (prototype)

Goal: show a reader who doesn't know Nix that `flox audit <package>` can follow
an unbroken, checkable chain from a package name to the source code it was
made from. Each step has a plain-language headline, then labelled lines with
the full values it compared (paths, hashes, commits, URLs), so anyone can
repeat the check by hand. Each step uses values from the step before it.

Implemented in flox-audit 0.5.0. The other samples below are mock-ups; values in
`<angle brackets>` stand for real hashes.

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

A real run of flox-audit 0.5.0 on x86_64-linux. GitHub's API wasn't reachable
from the machine it ran on, so the tag commit (step 4), jq's signing key and
the nixpkgs history (step 7) show their fallback lines. With API access they
show the commit, the key and the first nixpkgs commit with links.

```
$ flox audit jq
jq 1.8.2  (x86_64-linux)
Tracing jq from the name in your environment back to its source code.
Each step checks the values from the step before it.

 1 ✔ Name → version
     "jq" in your environment is locked to one exact version.
       Lockfile:      ./.flox/env/manifest.lock
       Package:       jq 1.8.2
       Recipe from:   nixpkgs (the Nix package collection), github.com/flox/nixpkgs
       nixpkgs:       e713fda5ec9fad59317d86214b1ee646a11896ea (committed 2026-11-29)
                      https://github.com/flox/nixpkgs/commit/e713fda5ec9fad59317d86214b1ee646a11896ea

 2 ✔ Version → build
     That version is one specific build, and the copy here is unchanged.
       Build:         /nix/store/0vvpq4547vfdln9nqsxvk8fmhvjl72np-jq-1.8.2-bin
       Recipe:        /nix/store/igm13jszbc9ccczs80hvd3ml0sliwab9-jq-1.8.2.drv
       Content hash:  sha256:170dvad2jnqk5g589xd6l2m6cypbjwg9jhrvn3rbwk2b00r2x29c
                      (from cache.nixos.org's signed record, step 3)
       This machine:  re-hashed all files: sha256:170dvad2jnqk5g589xd6l2m6cypbjwg9jhrvn3rbwk2b00r2x29c  ✔ same

 3 ✔ Build → signature
     The build's record is signed by the NixOS project's build service
     (cache.nixos.org-1), and the signature is valid.
       Cache record:  https://cache.nixos.org/0vvpq4547vfdln9nqsxvk8fmhvjl72np.narinfo
       Signed by:     cache.nixos.org-1
       Public key:    cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY=
                      (Nix's built-in default key for cache.nixos.org)
       Result:        signature valid  ✔
       Covers:        the build path, content hash and dependencies
       Note:          The cache built it from recipe
                      5c9g00v8bsa7nh8hy7jc0akirfxp04i4-jq-1.8.2.drv. Different
                      recipes can give the same build when they differ only in
                      how the source is fetched (such as the list of mirrors).
                      Step 5 checks that yours gives this build.
       Your copy:     signed by cache.nixos.org-1, signature valid  ✔

 4 ✔ Build → upstream source
     The recipe for this build uses source from github.com/jqlang/jq.
       Recipe file:   pkgs/by-name/jq/jq/package.nix
                      https://github.com/flox/nixpkgs/blob/e713fda5ec9fad59317d86214b1ee646a11896ea/pkgs/by-name/jq/jq/package.nix#L124
       Source:        https://github.com/jqlang/jq/releases/download/jq-1.8.2/jq-1.8.2.tar.gz
       Source sha256: 71b8d6e8f5fe81f6c6d0d110e3892251f6ce76ed095abd315e26e6e1193af3af
                      (written in the recipe as sha256-cbjW6PX+gfbG0NEQ44kiUfbOdu0JWr0xXibm4Rk6868=)
       Upstream repo: https://github.com/jqlang/jq
       Release tag:   jq-1.8.2
                      https://github.com/jqlang/jq/tree/jq-1.8.2
       Tag commit:    couldn't look it up (GitHub API unavailable or
                      rate-limited)
       Why it holds:  The build path is computed from the recipe, and the
                      recipe names this exact source and hash (confirmed in
                      step 5).

 5 ✔ Recipe re-checked
     Re-reading the recipe from nixpkgs gives the same build. This doesn't
     rebuild jq; it works out what the recipe would build.
       Re-read:       jq at github.com/flox/nixpkgs commit e713fda5ec9fad59317d86214b1ee646a11896ea
       Recipe:        /nix/store/igm13jszbc9ccczs80hvd3ml0sliwab9-jq-1.8.2.drv  ✔ same (step 2)
       Build:         /nix/store/0vvpq4547vfdln9nqsxvk8fmhvjl72np-jq-1.8.2-bin  ✔ same (step 2)

 6 ✔ Source re-downloaded
     Downloading the source again today gives the exact same file.
       Downloaded:    https://github.com/jqlang/jq/releases/download/jq-1.8.2/jq-1.8.2.tar.gz
       Expected:      sha256 71b8d6e8f5fe81f6c6d0d110e3892251f6ce76ed095abd315e26e6e1193af3af  (step 4)
       Got:           sha256 71b8d6e8f5fe81f6c6d0d110e3892251f6ce76ed095abd315e26e6e1193af3af  ✔ same

 7 ✔ Independent records agree
     Two separate records agree on the same file.
       jq project
         Signature:   https://github.com/jqlang/jq/blob/HEAD/sig/v1.8.2/jq-1.8.2.tar.gz.asc
         Note:        flox audit couldn't check this signature: its key wasn't
                      found online.
         Checksums:   https://github.com/jqlang/jq/releases/download/jq-1.8.2/sha256sum.txt
         Result:      lists jq-1.8.2.tar.gz with sha256 71b8d6e8f5fe81f6c6d0d110e3892251f6ce76ed095abd315e26e6e1193af3af  ✔ same
         Note:        A checksum posted on the same site as the download, not a
                      signature.
       nixpkgs
         Recorded:    since at least 2026-11-29 (the nixpkgs commit your lockfile pins)
         Note:        flox audit couldn't look up the recipe's history (GitHub
                      API), so this uses the pinned commit's date.
         Result:      same hash then and now  ✔ same

Result: all 7 links check out.
Not covered: this doesn't rebuild jq or review its code.
```

### Lines that appear only when they apply

| Situation | Line (under the step) |
|---|---|
| Local copy came from a mirror with its own key (step 3) | `Your copy:  signed by niks3.numtide.com-1, not a key above. Step 2 re-hashed it instead.` |
| Not installed on this machine (step 2) | `This machine:  not installed, nothing to re-hash` |
| Source is a plain release file, not on GitHub (step 4) | `Upstream:  a release file from ftp.gnu.org; no commit is published with it` |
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

## Logic changes from 0.4.0 (implemented in 0.5.0)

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
