# flox audit

`flox audit` traces a package in a Flox environment back to the source code it was made from. Each link is checked with a hash or a signature. Every step says in plain words what it found, then lists the exact paths, hashes, commits and URLs it compared, so you can repeat any check by hand.

```
name -> version -> build -> signature -> upstream source -> recipe re-checked -> source re-downloaded -> independent records
```

```
$ flox audit jq
jq 1.8.2  (x86_64-linux)
...
 2 ✔ Version → build
     That version is one specific build, and the copy here is unchanged.
       Build:         /nix/store/0vvpq4547vfdln9nqsxvk8fmhvjl72np-jq-1.8.2-bin
       Recipe:        /nix/store/igm13jszbc9ccczs80hvd3ml0sliwab9-jq-1.8.2.drv
       Content hash:  sha256:170dvad2jnqk5g589xd6l2m6cypbjwg9jhrvn3rbwk2b00r2x29c
                      (from cache.nixos.org's signed record, step 3)
       This machine:  re-hashed all files: sha256:170dvad2jnqk5g589xd6l2m6cypbjwg9jhrvn3rbwk2b00r2x29c  ✔ same
...
 6 ✔ Source re-downloaded
     Downloading the source again today gives the exact same file.
       Downloaded:    https://github.com/jqlang/jq/releases/download/jq-1.8.2/jq-1.8.2.tar.gz
       Expected:      sha256 71b8d6e8f5fe81f6c6d0d110e3892251f6ce76ed095abd315e26e6e1193af3af  (step 4)
       Got:           sha256 71b8d6e8f5fe81f6c6d0d110e3892251f6ce76ed095abd315e26e6e1193af3af  ✔ same
...
Result: all 7 links check out.
Not covered: this doesn't rebuild jq or review its code.
```

## Requirements

- Flox with beta features turned on (see below). Tested with Flox 1.20.0.
- Nix on the host. Installing Flox also typically installs Nix. `flox audit` uses the host's `nix` so it matches your Nix daemon.

`jq`, `curl`, `git`, `gnupg`, `xz`, `coreutils` and `gnused` come with the package, so they don't need to be installed on the machine.

Tested on macOS (aarch64-darwin) and Ubuntu 24.04 (aarch64-linux).

## Install

Clone the repository and build it with Flox:

```sh
git clone https://github.com/jbayer/flox-audit
cd flox-audit
flox build
```

The build puts the command in `result-flox-audit/bin` inside your clone. Add that folder to your PATH:

```sh
export PATH="$PWD/result-flox-audit/bin:$PATH"
```

To have it in every new shell, add the same line to your shell profile (`~/.zshrc` or `~/.bashrc`) with the full path to your clone, for example:

```sh
export PATH="$HOME/src/flox-audit/result-flox-audit/bin:$PATH"
```

To update, pull and build again:

```sh
git pull
flox build
```

Changing into the clone may ask whether to auto-activate its Flox environment. You don't need to: the environment is only used to build `flox-audit`. Answer `n`, or run `flox activate deny` in the clone to stop being asked.

## Turn on beta features

Flox passes `flox audit` to the `flox-audit` command only when beta features are on. Without them you'll see:

```
✘ ERROR: no such command or positional: `audit`, did you mean `edit`?
```

Turn them on for your user:

```sh
flox config --set features.beta true
```

Or for a single command:

```sh
FLOX_FEATURES_BETA=true flox audit jq
```

You can also skip the subcommand and run `flox-audit jq` directly. That works with or without beta features.

To turn beta features off again, run `flox config --delete features`. Note that `flox config --delete features.beta` leaves `beta = false` in your config instead of removing it.

## Usage

```
flox audit [-d <dir> | -r <owner>/<name>] [--quick] [--no-key-fetch] <package>
```

| Option | What it does |
|---|---|
| `-d, --dir <dir>` | Environment directory. Defaults to the current directory. |
| `-r, --remote <owner>/<name>` | A FloxHub environment you have activated on this machine before. |
| `--quick` | Skip steps 4 to 7. These download nixpkgs and the package source, which takes longer. |
| `--no-key-fetch` | In step 7, don't look up signing keys online. Only keys in `FLOX_AUDIT_GPG_KEYS` are used. |
| `-h, --help` | Show help. |
| `-V, --version` | Show the version. |

`<package>` is a package installed in the environment. Name it the way it appears in your manifest's `[install]` section (`jq`), or by the package it was installed from (`myorg/mytool` for a package from a FloxHub catalog, or a nixpkgs path such as `python3Packages.requests`). It has to be installed already: `flox audit` checks what the environment's lockfile recorded.

```sh
flox audit jq                              # environment in the current directory
flox audit myorg/mytool                    # a FloxHub catalog package, by its full name
flox audit -d ~/src/myapp python3          # another environment
flox audit -r jbayer/default flox-agent    # a FloxHub environment
flox audit --quick curl                    # steps 1 to 3: version, build and signature only
```

### Exit status

| Code | Meaning |
|---|---|
| 0 | Every check that ran passed |
| 1 | At least one check failed |
| 2 | Usage error, for example a package that isn't installed or a missing tool |

## What each step checks

Each step has a mark: `✔` passed, `✘` failed, `?` couldn't be checked, `–` doesn't apply. Without a UTF-8 terminal they read `PASS`, `FAIL`, `????` and `n/a`. Set `NO_COLOR` to turn off colour.

### Packages from nixpkgs

1. **Name → version.** Shows the manifest lines that ask for the package and the lockfile that pins it, then its version and the nixpkgs commit the recipe comes from. When the manifest and lockfile are committed and pushed to GitHub, each gets a link to that commit (the manifest link goes to the exact line). For a FloxHub environment (`-r owner/name`, or a directory created by `flox pull`), it also shows the environment's FloxHub page. If the manifest isn't on disk, it's read with `flox list -c`, or from the copy Flox records inside the lockfile.
2. **Version → build.** Shows the exact build (Nix store path) and recipe (`.drv`) the lockfile recorded, and the content hash from the cache's signed record. If the build is on this machine, Nix re-hashes every file and the result has to match that signed hash. A modified file, or a copy built somewhere else, fails here.
3. **Build → signature.** Shows the cache record (`.narinfo`), who signed it and the full public key, and checks the signature with `nix store verify` using only the keys listed below. It also says who signed the copy on this machine.
4. **Build → upstream source.** Reads the recipe from the pinned nixpkgs commit and shows the recipe file, with a link to the lines that set the version, the source and its hash, the source URL and its sha256 in hex, the upstream GitHub repository, the release tag and the commit it points to. The build path is computed from the recipe, so a recipe that names this source and gives this build path ties the two together. That second part is step 5.
5. **Recipe re-checked.** Compares the recipe and build path the pinned nixpkgs commit gives today with the ones in the lockfile. The build path has to match. This doesn't rebuild the program.
6. **Source re-downloaded.** Downloads the source again from the URL in the recipe, hashes it, and shows the expected and actual hashes side by side.
7. **Independent records agree.** Shows the project's own signature or checksum list and the signing key, and the nixpkgs commit that first recorded this hash, with links. See [Step 7](#step-7-independent-records) below.

At the end, `Result:` says whether every link checks out, or names the first step where the chain breaks.

### Packages published to a Flox catalog

Steps 1 to 3 work the same way, using the local copy's signatures when no public cache has the build. Steps 4 to 7 use the repository and commit the catalog recorded. Private repositories are checked if your saved git credentials can read them. `flox audit` never prompts for credentials.

4. **Build → upstream source.** Shows the repository and commit the catalog recorded, with a link.
5. **Recipe re-checked.** Fetches that commit and finds the `[build.<name>]` table in `.flox/env/manifest.toml` (or `.flox/pkgs/<name>.nix`), with a link to its lines. If the recipe sets a plain `version`, it has to match the installed version.
6. **Source re-downloaded.** A git commit ID is a hash of every file in the commit. `git fsck` re-hashes everything that was downloaded, so the source is exactly what the commit names. Shows the commit and its file tree hash.
7. **Independent records agree.** Compares the catalog's record with the repository's own: whether the commit is on the default branch, which tags point to it, and whether it's signed (and, on GitHub, whether GitHub verifies the signature). A commit that's on no default branch and has no tag can't be checked. A signature GitHub says is bad fails.

None of this proves the build came from that commit, because a published build path isn't computed from the source the way a nixpkgs one is. To check it end to end, run `flox build` at that commit and compare the build path with step 2.

## Step 7: independent records

Step 6 proves today's download matches the hash in the nixpkgs recipe. Step 7 asks whether independent records agree that this is the right source, and shows when they first saw it.

**nixpkgs is the first record.** nixpkgs is a community project, separate from both Flox and the project that wrote the code. When a maintainer adds or updates a package, they download the source and write its hash into the recipe. That change is reviewed in public and kept in nixpkgs' git history, which is mirrored widely and can't be quietly rewritten. Step 7 looks up the commit that first recorded this hash and its date. For releases on GitHub it also shows how long after the release that was, often a few hours. If today's download still matches, the file hasn't changed since nixpkgs saw it. To swap it without anyone noticing, someone would have needed control of the download before nixpkgs recorded it, and to have kept serving the same file ever since.

**The project's own signature or checksum is the second record**, when the project publishes one. `flox audit` checks it against the same file and says where the signing key came from:

| Step 7's `Key from:` line | Where the key came from |
|---|---|
| FLOX_AUDIT_GPG_KEYS (a key you supplied) | `FLOX_AUDIT_GPG_KEYS`, a key you got yourself. The strongest, as long as you got it through a channel the download site doesn't control. |
| kernel.org's keyring of release signers, kept apart from the download server | A curated keyring on a different system from the download server (git and other kernel.org releases). |
| …, and the signer also publishes it on tukaani.org | A public key directory, confirmed by the signer's own email domain (xz, via tukaani.org). |
| the GNU project's keyring, on the same server as the download | A curated keyring on the same server as the download (ftp.gnu.org). |
| github.com/jqlang/jq (sig/…), the same site as the download | The same GitHub repository as the download (jq keeps its signatures and key in `sig/`). |
| (a `Checksums:` line instead) | No signature, only a checksum file on the same site. |

When both records agree, step 7 says "Two separate records agree". When the project publishes nothing to compare with, or its key could only be found in a public key directory (where anyone can upload a key under any name), step 7 still passes on the nixpkgs record and says what's missing.

Step 7 fails if:

- today's download doesn't match what nixpkgs recorded (step 6 fails too)
- the project's signature or checksum doesn't match the file
- the project's signed checksum list doesn't include the file
- the project's signing key changed since an earlier audit

Keys are only ever looked up by the full fingerprint in the signature, and a key is only used if its fingerprint matches exactly.

### Looking up the nixpkgs record

Finding the first commit uses a few GitHub API calls. `flox audit` uses the GitHub CLI (`gh`) if you're logged in, or `GITHUB_TOKEN` if it's set; otherwise it calls the API without a login, which GitHub limits to 60 requests an hour. If the lookup fails, step 7 falls back to the date of the nixpkgs commit your lockfile pins and says "since at least" that date.

If the recipe moved to a new file, the history may stop at the move, and step 7 also says "since at least".

### Confirming keys yourself

To make the second record as strong as possible, download each project's key from its own website and pass it in:

```sh
curl -fsSLo ~/keys/curl.asc https://daniel.haxx.se/mykey.asc
FLOX_AUDIT_GPG_KEYS=~/keys/curl.asc flox audit curl
```

Separate several key files with `:`.

### Remembered keys

The first time `flox audit` sees a valid signature for a project, it saves the signing key's fingerprint in `~/.config/flox-audit/known-keys` (or `$FLOX_AUDIT_KNOWN_KEYS`). If a later release is signed with a different key, step 7 fails and shows both fingerprints. Projects do change keys, so check the project's announcements. If the change is expected, delete the old line from the file.

## Reading the output

**"The cache built it from recipe …" (step 3)**

This is a note, not a failure. Two recipes can produce the same output when they differ only in how inputs are downloaded, such as the list of source URLs. The cache records whichever recipe it built first. Step 5 checks what matters: that your lockfile's recipe produces the exact output that was signed. You'll see this for `curl`, for example.

**"Your copy: signed by …, not a key above" (step 3)**

Your Nix config may download from a mirror that signs with its own key. The store path and content hash are the same either way, and step 2 still re-hashes the contents.

## Trusted cache keys (step 3)

`flox audit` checks binary cache signatures against these public keys:

```
cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY=
flox-cache-public-1:7F4OyH7ZCnFhcze3fJdfyXYLQw/aV7GEed86nQ7IsOs=
```

Check them against each publisher's documentation rather than trusting this file. To trust more keys, such as your own signing key, set `FLOX_AUDIT_EXTRA_KEYS`:

```sh
FLOX_AUDIT_EXTRA_KEYS="mycompany-1:..." flox audit my-tool
```

## Limits

- `-r` reads the lockfile Flox keeps for that environment under `~/.cache/flox/remote/`. Activate the environment once on the machine first. A directory created by `flox pull` uses its own `.flox/env/manifest.lock` if there is one, and otherwise that same cache.
- Steps 4, 6 and 7 need the package to have a single `src`. Packages built from several sources show a note and skip the check.
- Step 7 can't detect a release that was bad from the start. The records show the file hasn't changed and who signed it, not that the code is safe. The 2024 xz backdoor was in a properly signed release that nixpkgs recorded.
- `flox audit` checks one package at a time.

## License

MIT. See [LICENSE](LICENSE).
