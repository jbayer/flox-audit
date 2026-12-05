# flox audit

`flox audit` traces a package in a Flox environment back to where it came from: the signed binary, the build recipe, the pinned nixpkgs commit, the source code, and what the project itself published. Each link is checked with a hash or a signature, and the output says in plain words what could and couldn't be checked.

```
binary on disk -> cache signature -> build recipe -> pinned nixpkgs commit -> source -> independent records (nixpkgs, project's signature)
```

```sh
$ flox audit jq
...
Summary
   6 passed, 0 failed, 0 not checked, 0 can't check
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
| `--quick` | Skip steps 5 to 7. These download nixpkgs and the package source, which takes longer. |
| `--no-key-fetch` | In step 7, don't look up signing keys online. Only keys in `FLOX_AUDIT_GPG_KEYS` are used. |
| `-h, --help` | Show help. |
| `-V, --version` | Show the version. |

`<package>` is a package installed in the environment. Name it the way it appears in your manifest's `[install]` section (`jq`), or by the package it was installed from (`myorg/mytool` for a package from a FloxHub catalog, or a nixpkgs path such as `python3Packages.requests`). It has to be installed already: `flox audit` checks what the environment's lockfile recorded.

```sh
flox audit jq                              # environment in the current directory
flox audit myorg/mytool                    # a FloxHub catalog package, by its full name
flox audit -d ~/src/myapp python3          # another environment
flox audit -r jbayer/default flox-agent    # a FloxHub environment
flox audit --quick curl                    # signature and hash checks only
```

### Exit status

| Code | Meaning |
|---|---|
| 0 | Every check that ran passed |
| 1 | At least one check failed |
| 2 | Usage error, for example a package that isn't installed or a missing tool |

## What each step checks

### Packages from nixpkgs

1. **What did Flox record?** `.flox/env/manifest.lock` records the nixpkgs commit, the build recipe (`.drv`) and the output path for each system.
2. **Who built and signed it?** Asks cache.nixos.org and cache.flox.dev for their record of that output and shows who signed it.
3. **Are those signatures genuine?** `nix store verify` checks the cache's signature using only the public keys listed below. It also checks the copy on your machine.
4. **Has the copy on this machine been changed?** Nix re-hashes every file in the store path and compares it with the signed hash. A modified file fails here.
5. **Does the recorded recipe really produce this build?** Evaluates the package again from the pinned nixpkgs commit. The result has to produce the exact output path that was signed.
6. **Is the source code the same as when the recipe was written?** Downloads the source again and checks it against the hash in the recipe. Nix fails the download if the bytes don't match.
7. **Do independent records agree on this source?** Finds when nixpkgs first recorded this source, and checks it against any signature or checksum the project published. See [Step 7](#step-7-independent-records) below.

### Packages published to a Flox catalog

Packages you or your team build and publish with Flox go through steps 1 to 4 the same way, using the local copy's signatures. Step 5 then shows the publisher's repository and commit, and checks that the commit can be fetched. Private repositories are checked if your saved git credentials can read them. `flox audit` never prompts for credentials.

A package published to a catalog was built on the publisher's machine or CI. To check it end to end, rebuild it from that commit and compare the output path.

## Step 7: independent records

Step 6 proves today's download matches the hash in the nixpkgs recipe. Step 7 asks whether independent records agree that this is the right source, and shows when they first saw it.

**nixpkgs is the first record.** nixpkgs is a community project, separate from both Flox and the project that wrote the code. When a maintainer adds or updates a package, they download the source and write its hash into the recipe. That change is reviewed in public and kept in nixpkgs' git history, which is mirrored widely and can't be quietly rewritten. Step 7 looks up the commit that first recorded this hash and its date. For releases on GitHub it also shows how long after the release that was, often a few hours. If today's download still matches, the file hasn't changed since nixpkgs saw it. To swap it without anyone noticing, someone would have needed control of the download before nixpkgs recorded it, and to have kept serving the same file ever since.

**The project's own signature or checksum is the second record**, when the project publishes one. `flox audit` checks it against the same file and says where the signing key came from:

| What step 7 says | Where the key came from |
|---|---|
| key you supplied | `FLOX_AUDIT_GPG_KEYS`, a key you got yourself. The strongest, as long as you got it through a channel the download site doesn't control. |
| key from kernel.org's keyring, kept separately from the downloads | A curated keyring on a different system from the download server (git and other kernel.org releases). |
| key the signer also publishes on their own domain | A public key directory, confirmed by the signer's own email domain (xz, via tukaani.org). |
| key from the GNU project's keyring | A curated keyring on the same server as the download (ftp.gnu.org). |
| key from the project's GitHub repository | The same GitHub repository as the download (jq keeps its signatures and key in `sig/`). |
| checksum posted next to the download | No signature, only a checksum file on the same site. |

When both records agree, step 7 says "two independent sources agree". When the project publishes nothing to compare with, or its key could only be found in a public key directory (where anyone can upload a key under any name), step 7 still passes on the nixpkgs record and says what's missing.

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

**"cache first built it from … (lockfile recipe differs; same output, checked in step 5)"**

This is a note, not a failure. Two recipes can produce the same output when they differ only in how inputs are downloaded, such as the list of source URLs. The cache records whichever recipe it built first. Step 5 checks what matters: that your lockfile's recipe produces the exact output that was signed. You'll see this for `curl`, for example.

**"local copy has no signature from the keys above"**

Your Nix config may download from a mirror that signs with its own key. The store path and content hash are the same either way, and step 4 still re-hashes the contents.

## Trusted cache keys (steps 2 and 3)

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

- `-r` reads the lockfile Flox keeps for that environment under `~/.cache/flox/remote/`. Activate the environment once on the machine first.
- Steps 6 and 7 need the package to have a single `src`. Packages built from several sources show a note and skip the check.
- Step 7 can't detect a release that was bad from the start. The records show the file hasn't changed and who signed it, not that the code is safe. The 2024 xz backdoor was in a properly signed release that nixpkgs recorded.
- `flox audit` checks one package at a time.

## License

MIT. See [LICENSE](LICENSE).
