# Go release workflow

Build and publish one or two Go commands in a single GitHub release.
Both must cross-compile on Ubuntu with `CGO_ENABLED=0`.

## Usage

Save this as `.github/workflows/release.yml` in a repository with access to
this workflow. The example assumes a root-level `go.mod` and `package main`.

```yaml
name: Release

on:
  push:
    tags: ["v*"]

jobs:
  release:
    permissions:
      contents: write
    uses: archeopternix/go-build-workflows/.github/workflows/go-release.yml@v1
    with:
      targets: linux/amd64 windows/amd64
```

Push a version tag such as `v1.0.0` to run vet, tests and cross-compilation.
The release includes a Linux tarball, a Windows ZIP containing the `.exe`,
and `checksums.txt` with SHA-256 hashes. Branch builds are rejected.

For a GUI with an optional CLI, see the [caller example](examples/caller-release.yml).
Pin a reviewed commit SHA in production. The new inputs require a revision
that includes them.

## Inputs

All inputs are optional. Set both second command fields together.

| Input | Default |
| --- | --- |
| `main-package` | `.` |
| `binary-name` | Calling repository name |
| `targets` | `linux/amd64 linux/arm64 darwin/amd64 darwin/arm64 windows/amd64` |
| `go-version-file` | `go.mod` |
| `run-tests` | `true` (runs both vet and tests) |
| `ldflags` | `-s -w -X main.version={version}` (`{version}` expands to the tag) |
| `second-main-package` | Empty (single command) |
| `second-binary-name` | Empty |
| `second-ldflags` | Same default as `ldflags`, independently configurable |
| `windows-gui` | `false`. Set to `true` to append `-H=windowsgui` on Windows and launch without a console |
| `windows-desktop-name` | `binary-name` when customizing Windows resources |
| `windows-icon` | Keep embedded icons. Supply a checkout-relative ICO path to replace them |
| `second-windows-desktop-name` | `second-binary-name` when customizing Windows resources |
| `second-windows-icon` | Keep embedded icons. Supply a checkout-relative ICO path to replace them |
| `goyui-close-veto` | `false`. Apply the Windows close-confirmation patch supplied by the pinned GoYUI module |
| `linux-desktop-name` | Empty. Set to generate a Linux desktop launcher |
| `linux-desktop-icon` | Empty. Supply a repository-relative PNG path |
| `linux-desktop-categories` | `Utility;` |

Use checkout-relative package paths and distinct executable names without
platform extensions. Only the primary command receives GUI settings, desktop
files and the optional patch. The Windows CLI keeps its console. The patch
requires an unreplaced GoGPU version supported by the pinned GoYUI module.

### Windows names and icons

Set either Windows input for a command to customize its executable. The
workflow sets `FileDescription` and `ProductName` and passes the name to the
Go linker via `-X main.desktopName=…`. To display it in the title bar, declare
`var desktopName = "My App"` in package `main` and use it when creating the
window, for example `WithTitle(desktopName)`. A hard-coded title stays unchanged.

After linking, `go-winres` replaces existing icon groups with group 1 using
all resolutions in the supplied ICO. Checked-in `.syso` files stay in place.
Omit both inputs for a command to leave its build unchanged.

## Release contents

Each command produces `<name>_<tag>_<goos>_<goarch>.zip` on Windows and
`.tar.gz` elsewhere. Each archive includes available LICENSE, NOTICE and
README files (including .md variants). Files under `release-assets/common/`
and `release-assets/<goos>/` are copied beside each executable with subdirectories
preserved. Symlinks and duplicate destinations fail the build.

Publication requires every requested archive. Additional `dist-*` artifacts
are merged into the release. Use unique filenames. One `checksums.txt`
covers all ZIP and tar.gz archives.

## Linux desktop installation

From the extracted GUI directory, run the following for the example's
256-pixel icon. Ensure `~/.local/bin` is on the desktop session's PATH.

```sh
install -Dm755 pcdgui ~/.local/bin/pcdgui
install -Dm644 pcdgui.desktop ~/.local/share/applications/pcdgui.desktop
install -Dm644 pcdgui.png ~/.local/share/icons/hicolor/256x256/apps/pcdgui.png
```
