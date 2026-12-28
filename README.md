# my-aur-packages

CI-driven AUR maintenance using
[aur-updater](https://github.com/kralonur/aur-updater).

`packages.toml` lists the packages this repo keeps in sync. The
`.github/workflows/update.yml` workflow checks upstream versions on a schedule,
bumps `pkgver`, regenerates checksums and `.SRCINFO`, then commits the change
here and reconciles the tracked package files with AUR.

## Layout

```
packages.toml        # list of packages + upstream sources
eim-bin/             # mirror of the AUR package directory (tracked files only)
snander/             # source build using Arch's libusb
snander-bin/         # upstream prebuilt binary
hp-charge-limit-rs/  # mirror of the AUR package directory (tracked files only)
hp-charge-limit-rs-bin/ # mirror of the AUR package directory (tracked files only)
tlp-ui-rs/           # mirror of the AUR package directory (tracked files only)
tlp-ui-rs-bin/       # mirror of the AUR package directory (tracked files only)
.github/workflows/   # update workflow
```

## Packages

### eim-bin

- **AUR package:** [`eim-bin`](https://aur.archlinux.org/packages/eim-bin)
  (split: `eim-cli`, `eim-gui`)
- **Upstream source:** GitHub release, tracked via
  [aur-updater](https://github.com/kralonur/aur-updater) `source = "github_release"`.
- **Upstream repository:**
  [`espressif/idf-im-ui`](https://github.com/espressif/idf-im-ui)
  (ESP-IDF Installation Manager UI; binary releases of the `eim` CLI and GUI).
- **Version detection:** latest non-prerelease GitHub release tag, with the `v`
  prefix stripped (e.g. `v0.14.1` -> `0.14.1`).
- **Architectures:** `x86_64`, `aarch64`, `armv7h` (see `eim-bin/PKGBUILD`).
- **Mirrored files** under `eim-bin/`:
  - `PKGBUILD`
  - `.SRCINFO`
  - `eim-gui.desktop`
- **Update path:** when a new release appears, `aur-updater` bumps `pkgver`,
  resets `pkgrel=1`, refreshes the per-arch `sha256sums_*` blocks via
  `updpkgsums`, regenerates `.SRCINFO`, then CI commits the change here and
  pushes the updated tracked package files to the AUR package repository.

The ZIP archives and icon come from the same upstream tag. Only the recipe,
metadata, desktop entry and `.gitignore` are tracked.

### snander

- **AUR package:** [`snander`](https://aur.archlinux.org/packages/snander)
- **Upstream source:** GitHub release tag from
  [`McMCCRU/SNANDer`](https://github.com/McMCCRU/SNANDer), tracked via
  [aur-updater](https://github.com/kralonur/aur-updater) `source = "github_release"`.
- **Version detection:** latest non-prerelease GitHub release tag, with the
  `v.` prefix stripped (e.g. `v.1.7.9.3` -> `1.7.9.3`).
- **Architecture:** `x86_64`. The source build links against Arch's `libusb`
  instead of building the bundled copy.
- **Mirrored files** under `snander/`:
  - `PKGBUILD`
  - `.SRCINFO`
  - `system-libusb.patch`
- **Update path:** when a new release appears, `aur-updater` updates the
  version and checksum, regenerates `.SRCINFO`, then CI commits the change here
  and pushes the updated tracked package files to the AUR package repository.

### snander-bin

- **AUR package:** [`snander-bin`](https://aur.archlinux.org/packages/snander-bin)
  (prebuilt `x86_64` binary; conflicts with `snander`).
- **Upstream source and version detection:** same as `snander`. The binary
  recipe installs `Linux/SNANDer` from the tagged archive without rebuilding it.
- **Mirrored files** under `snander-bin/`: `PKGBUILD` and `.SRCINFO`.

**USB access for both packages:** Reconnect the CH341A after upgrading.
The active local session gets access through `uaccess`. For headless use,
grant the account membership in `uucp` and start a new login session. The
rules no longer grant write access to every user.

### hp-charge-limit-rs

- **AUR package:**
  [`hp-charge-limit-rs`](https://aur.archlinux.org/packages/hp-charge-limit-rs)
  (built from source with `cargo`)
- **Upstream source:** GitHub release tag from
  [`kralonur/hp-charge-limit-rs`](https://github.com/kralonur/hp-charge-limit-rs),
  tracked via [aur-updater](https://github.com/kralonur/aur-updater)
  `source = "github_release"`.
- **Version detection:** latest non-prerelease GitHub release tag, with the `v`
  prefix stripped (e.g. `v0.3.0` -> `0.3.0`).
- **Architecture:** `x86_64`.
- **Mirrored files** under `hp-charge-limit-rs/`:
  - `PKGBUILD`
  - `.SRCINFO`
- **Update path:** when a new release appears, `aur-updater` bumps `pkgver`,
  resets `pkgrel=1`, refreshes the source tarball checksum, regenerates
  `.SRCINFO`, then CI commits the change here and pushes the updated tracked
  package files to the AUR package repository.

### hp-charge-limit-rs-bin

- **AUR package:**
  [`hp-charge-limit-rs-bin`](https://aur.archlinux.org/packages/hp-charge-limit-rs-bin)
  (prebuilt static musl binaries; conflicts with `hp-charge-limit-rs`)
- **Upstream source:** release archives from
  [`kralonur/hp-charge-limit-rs`](https://github.com/kralonur/hp-charge-limit-rs),
  tracked via [aur-updater](https://github.com/kralonur/aur-updater)
  `source = "github_release"`.
- **Version detection:** same as `hp-charge-limit-rs`.
- **Architectures:** `x86_64`, `aarch64`.
- **Mirrored files** under `hp-charge-limit-rs-bin/`:
  - `PKGBUILD`
  - `.SRCINFO`
- **Update path:** when a new release appears, `aur-updater` bumps `pkgver`,
  resets `pkgrel=1`, refreshes the per-arch `sha256sums_*` blocks via
  `updpkgsums`, regenerates `.SRCINFO`, then CI commits the change here and
  pushes the updated tracked package files to the AUR package repository.

### tlp-ui-rs

- **AUR package:**
  [`tlp-ui-rs`](https://aur.archlinux.org/packages/tlp-ui-rs)
  (built from source with `cargo`)
- **Upstream source:** GitHub release tag from
  [`kralonur/tlp-ui-rs`](https://github.com/kralonur/tlp-ui-rs),
  tracked via [aur-updater](https://github.com/kralonur/aur-updater)
  `source = "github_release"`.
- **Version detection:** latest non-prerelease GitHub release tag, with the `v`
  prefix stripped (e.g. `v0.1.0` -> `0.1.0`).
- **Architecture:** `x86_64`.
- **Mirrored files** under `tlp-ui-rs/`:
  - `PKGBUILD`
  - `.SRCINFO`
- **Update path:** when a new release appears, `aur-updater` bumps `pkgver`,
  resets `pkgrel=1`, refreshes the source tarball checksum, regenerates
  `.SRCINFO`, then CI commits the change here and pushes the updated tracked
  package files to the AUR package repository.

### tlp-ui-rs-bin

- **AUR package:**
  [`tlp-ui-rs-bin`](https://aur.archlinux.org/packages/tlp-ui-rs-bin)
  (prebuilt glibc binary from the release archive; conflicts with `tlp-ui-rs`)
- **Upstream source:** release archive from
  [`kralonur/tlp-ui-rs`](https://github.com/kralonur/tlp-ui-rs),
  tracked via [aur-updater](https://github.com/kralonur/aur-updater)
  `source = "github_release"`.
- **Version detection:** same as `tlp-ui-rs`.
- **Architecture:** `x86_64`.
- **Mirrored files** under `tlp-ui-rs-bin/`:
  - `PKGBUILD`
  - `.SRCINFO`
- **Update path:** when a new release appears, `aur-updater` bumps `pkgver`,
  resets `pkgrel=1`, refreshes the `sha256sums_x86_64` block via `updpkgsums`,
  regenerates `.SRCINFO`, then CI commits the change here and pushes the
  updated tracked package files to the AUR package repository.

The update workflow processes every package configured in `packages.toml`,
creates a separate maintenance-repository commit for each changed package, and
reconciles all tracked package files with the matching AUR repository. The
tracked files in this repository are authoritative for that synchronization.

## Adding a package

Append a `[[package]]` block to `packages.toml` (see the
[aur-updater config docs](https://github.com/kralonur/aur-updater#config) for
all supported source types and fields) and copy the AUR-tracked files
(`PKGBUILD`, `.SRCINFO`, auxiliary sources, `.gitignore`) into a matching
directory. Add a short entry to the **Packages** section above describing the
package and its upstream source.

## Checking a package

Run these commands as a regular user in the package directory after reviewing
the recipe and installing its dependencies:

```bash
bash -n PKGBUILD
makepkg --printsrcinfo | diff -u .SRCINFO -
makepkg --source
makepkg --cleanbuild
(GLOBIGNORE="${PWD##*/}-debug-*.pkg.tar.zst"; namcap PKGBUILD *.pkg.tar.zst)
```

Use `makepkg --printsrcinfo > .SRCINFO` to refresh changed metadata. Increment
`pkgrel` when a packaging change affects what users install, not for comments
or formatting. Reset it to 1 on an upstream version bump.

[Check packages](.github/workflows/check-packages.yml) runs on pull requests.
It compares the package directories with `packages.toml`, verifies sources for
all listed architectures, and builds and tests each recipe as an unprivileged
user in a fresh x86-64 Arch container. Lint the recipes and runtime packages,
not auto-generated debug packages: their symlinks point into the uninstalled
main package. Review `namcap` warnings; errors fail the job. This workflow has
no AUR credentials and does not publish packages.
Scheduled updates still use the separate AUR Updates workflow.

## Secrets

The AUR push step needs two GitHub Actions secrets:

- `AUR_SSH_PRIVATE_KEY` - a dedicated Ed25519 private key registered on the AUR
  account (do not reuse your personal key).
- `AUR_SSH_KNOWN_HOSTS` - output of `ssh-keyscan -t ed25519 aur.archlinux.org`,
  pinned to prevent MITM.

Both are injected only on `schedule`/`push`/`workflow_dispatch`, never on
`pull_request`, so fork PRs cannot read the key.

## Security notes

- Keep `main`/`master` protected: required reviews, no direct pushes to
  `.github/` by anyone, treat administrators like everyone else.
- Review any PR that touches `.github/workflows/` or `packages.toml` before
  merging - a malicious workflow change is the only realistic exfiltration path.
- The CI key is revocable instantly from the AUR account SSH keys page; rotate
  the GitHub secret if it is ever suspected.