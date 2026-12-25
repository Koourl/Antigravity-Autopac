# antigravity-autopac

English | [简体中文](README.zh-CN.md)

Arch Linux packaging repository for the official prebuilt binaries of Google Antigravity 2.0 (`antigravity-autopac`). Install it from the pacman repository published on the GitHub Release. The package provides `antigravity` and conflicts with `antigravity`, `antigravity-bin`, and `antigravity-latest-bin`.

## Install from the pacman repository

Repository URL:

`https://github.com/Koourl/Antigravity-Autopac/releases/download/repo`

Pacman appends the database filename and the package filename to this Server. The repository name in `pacman.conf` matches the database filename (`antigravity-autopac.db`). Only `x86_64` is built.

Add the repository and install:

```bash
sudo tee -a /etc/pacman.conf >/dev/null <<EOF

[antigravity-autopac]
SigLevel = Never
Server = https://github.com/Koourl/Antigravity-Autopac/releases/download/repo
EOF

sudo pacman -Sy
sudo pacman -S antigravity-autopac
```

The packages are not signed. `SigLevel = Never` in the repository section overrides the global `Required`, and only then will pacman install them.

The asset names pacman requests are the same as the filenames on the `repo` Release, for example:

- `antigravity-autopac.db`
- `antigravity-autopac.files`
- `antigravity-autopac-<pkgver>-<pkgrel>-x86_64.pkg.tar.zst`

Each new release overwrites these assets on the same Release.

## Upstream release sources

- Official download page: `https://antigravity.google/download/`
- Official update API: `https://antigravity-hub-auto-updater-974169037036.us-central1.run.app/releases`
- Binary distribution: `https://storage.googleapis.com/antigravity-public/antigravity-hub/<version>-<build_id>/linux-x64/Antigravity.tar.gz`

## Automation workflows

- **Automatic updates (`.github/workflows/update-package.yml`)**
  - Runs every 6 hours on a schedule (`0 */6 * * *`), and can also be triggered manually from the GitHub Actions page with `workflow_dispatch` (optionally check `force_recheck` to force a fresh download and verification, or `force_publish` to force a rebuild and overwrite the pacman repository).
  - When a new version number or a new `build_id` for the same version is found, it automatically downloads and verifies the `x86_64` archive, computes `b2sum`, updates `PKGBUILD` and `.SRCINFO`, and writes them back to the GitHub repository.
  - Using the current `PKGBUILD`, it builds the `x86_64` package, generates the pacman database (`.db` and `.files`), and uploads them to the Release tag `repo`. Assets on that tag are overwritten in place; `.pkg.tar.zst` files from older versions and legacy architecture databases are deleted after the new database is confirmed usable. If assets for the current version already exist, the build is skipped.
- **Manual `pkgrel` bump (`.github/workflows/bump-patch.yml`)**
  - Through `workflow_dispatch`, manually increments `pkgrel` by 1, republishes the pacman repository, and writes the change back to GitHub.
- **Automatic retry on failure (`.github/workflows/retry-package.yml`)**
  - When the workflows above fail because of network instability or similar causes, they are retried automatically, up to the 3rd attempt.
