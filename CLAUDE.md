# CLAUDE.md — Wayle (agrahamlincoln fork)

## Project Overview

Wayle is a compositor-agnostic Wayland desktop shell (statusbar + notification daemon) written in Rust with Relm4/GTK4. This is a personal fork of [wayle-rs/wayle](https://github.com/wayle-rs/wayle).

## Build

Build deps: GTK4 dev headers, gtk4-layer-shell, libpulse, pipewire, fftw, cmake, clang, pkg-config.

**PKGBUILD note:** makepkg's `LDFLAGS`/`CFLAGS` break `aws-lc-sys` compilation. The PKGBUILD unsets these in `build()`.

`packaging/` is fork-only and does not exist upstream.

## Git Workflow

### Remotes
- `origin` — `agrahamlincoln/wayle` (this fork)
- `upstream` — `wayle-rs/wayle` (mainline)

### Branches
- `master` — tracks upstream master, kept in sync
- `agrahamlincoln` — fork-only branch with CLAUDE.md, packaging/, and any fork-specific changes. This is what we build packages from.
- Feature branches (`feat/...`) — for changes intended to be submitted upstream as PRs

### Contributing upstream
The fork is public. Ask the user before pushing, releasing, or opening or commenting on a PR. An upstream PR branches from `master` as `feat/...` and targets `wayle-rs/wayle` (`gh pr create --repo wayle-rs/wayle`).

PR conventions: `CONTRIBUTING-UPSTREAM.md`. PR screenshots use the exact config values the PR description shows; generate real load to trigger thresholds rather than lowering them.

### Keeping the fork close to upstream
- Before building a fork-local fix, check upstream issues and recent commits. When upstream ships a fix, adopt it and drop ours, even if that means rebasing and re-releasing.
- Keep fork commits few and consolidated. Packaging tweaks go in the fork-chore commit.
- Delete upstream's `.github/workflows/` on the fork, and again after a sync adds new ones. Releases go through tatara, so they only produce failing runs.

### Syncing upstream into fork
```bash
git fetch upstream
git checkout master && git merge upstream/master && git push origin master
git checkout agrahamlincoln && git merge master
```

## Architecture Notes

### Adding/modifying a bar module
1. Config schema: `crates/wayle-config/src/schemas/modules/<module>/mod.rs`
2. Shell implementation: `crates/wayle-shell/src/shell/bar/modules/<module>/`
3. Styling: `crates/wayle-styling/scss/modules/`
4. The `BarButton` widget handles all button rendering — colors come from `BarButtonColors` struct
5. `auto_icon_color` is a hardcoded fallback when `icon-color` config is `Auto` — set per-module in the module's `mod.rs`

### Config key naming
TOML section names must match the Rust struct field names exactly (e.g., `[modules.notification]` not `[modules.notifications]`). Mismatched names are silently ignored.

### Theming
- SCSS is compiled at build time via `grass` crate — changes require rebuild
- Runtime theming uses CSS custom properties set from the palette config
- `--fg-muted` and `--fg-subtle` are used extensively in dropdowns/notifications — ensure palette values have sufficient contrast against `--bg-elevated`

## Packaging & Deployment

Package name is `wayle-agrahamlincoln` to avoid conflict with AUR `wayle-git`.
Registered on the tatara build server (grahamcube) for remote builds.

### Release workflow
```bash
# 1. Commit and push changes to the agrahamlincoln branch
git push origin agrahamlincoln

# 2. Bump version, tag, push, and create the GitHub release.
#    Use --skip-remote-build: `tatara release` derives the project name as
#    `wayle` (from the crate), but the build server registers it as
#    `wayle-agrahamlincoln`, so its auto-triggered remote build always fails
#    with "project \"wayle\" not found in registry".
tatara release --skip-remote-build --server grahamcube

# 3. Build remotely with the correct registered project name
#    (builds, packages, and publishes to the tatara repo)
tatara build-remote wayle-agrahamlincoln v0.X.Y --server grahamcube
```

### Local build (for development iteration)
```bash
# Build a local package
tatara build

# Install the package, then restart the panel to load the new binary.
# Use `wayle panel restart`, NOT `pkill` — the process is named `wayle shell`
# (not `wayle-shell`), so `pkill wayle-shell` matches nothing and leaves the
# old binary running on the deleted inode, holding the "already running" lock.
sudo pacman -U packaging/wayle-agrahamlincoln-*.pkg.tar.zst
wayle panel restart
```

**Note:** Do not copy binaries directly (`sudo cp target/release/wayle-shell /usr/bin/`). The binary is locked while the process runs and it bypasses package management.

### Build server notes
- grahamcube must have build deps installed: `gtk4 gtk4-layer-shell libpulse pipewire fftw clang cmake cargo pkg-config`
- The PKGBUILD inits git submodules (cava).
- Remote builds use the `agrahamlincoln` branch (set as default on the fork)
- Force-pushed tags require manual `git fetch --tags -f` on the build server if cached
