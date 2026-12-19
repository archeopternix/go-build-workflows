# Go release workflow

Build and publish a Go command as a GitHub release in the calling repository.
The command must build with `CGO_ENABLED=0`.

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

For a command under `cmd/`, see the [caller example](examples/caller-release.yml).

## Inputs

All inputs are optional.

| Input | Default |
| --- | --- |
| `main-package` | `.` |
| `binary-name` | Calling repository name |
| `targets` | `linux/amd64 linux/arm64 darwin/amd64 darwin/arm64 windows/amd64` |
| `go-version-file` | `go.mod` |
| `run-tests` | `true` (runs both vet and tests) |
| `ldflags` | `-s -w -X main.version={version}` (`{version}` expands to the tag) |
