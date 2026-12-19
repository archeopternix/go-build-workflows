# Reusable workflow: build, package and publish a pure-Go (CGO_ENABLED=0) binary
# for every tag matching vX.Y.Z (optionally with -prerelease / +build suffix).
name: Go release

on:
  workflow_call:
    inputs:
      main-package:
        description: Package to build, relative to the module root (e.g. ./cmd/myapp)
        type: string
        default: "."
      binary-name:
        description: Base name of the produced binaries. Defaults to the repository name.
        type: string
        default: ""
      targets:
        description: Space-separated GOOS/GOARCH pairs
        type: string
        default: "linux/amd64 linux/arm64 darwin/amd64 darwin/arm64 windows/amd64"
      ldflags:
        description: Linker flags. The placeholder {version} is replaced with the release tag.
        type: string
        default: "-s -w -X main.version={version}"
      go-version-file:
        description: File that declares the Go version (go.mod or go.work)
        type: string
        default: "go.mod"
      run-tests:
        description: Run go vet and go test before building
        type: boolean
        default: true

permissions:
  contents: read

jobs:
  validate:
    name: Validate tag and build matrix
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.tag.outputs.version }}
      matrix: ${{ steps.matrix.outputs.matrix }}
    steps:
      - name: Check that the ref is a SemVer tag
        id: tag
        env:
          REF_NAME: ${{ github.ref_name }}
        run: |
          re='^v(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)(-[0-9A-Za-z.-]+)?(\+[0-9A-Za-z.-]+)?$'
          if [[ "$GITHUB_REF_TYPE" != "tag" ]]; then
            echo "::error::This workflow only publishes releases for tags (got ref type '$GITHUB_REF_TYPE')."
            exit 1
          fi
          if [[ ! "$REF_NAME" =~ $re ]]; then
            echo "::error::Tag '$REF_NAME' is not a valid SemVer tag (expected vX.Y.Z)."
            exit 1
          fi
          echo "version=$REF_NAME" >> "$GITHUB_OUTPUT"

      - name: Build the matrix from the targets input
        id: matrix
        env:
          TARGETS: ${{ inputs.targets }}
          BIN_INPUT: ${{ inputs.binary-name }}
          DEFAULT_NAME: ${{ github.event.repository.name }}
        run: |
          name="${BIN_INPUT:-$DEFAULT_NAME}"
          matrix=$(printf '%s\n' $TARGETS | jq -R -s -c --arg name "$name" '
            {include: (split("\n") | map(select(length > 0) | split("/")
              | {goos: .[0], goarch: .[1], binary: $name}))}')
          echo "Matrix: $matrix"
          echo "matrix=$matrix" >> "$GITHUB_OUTPUT"

  test:
    name: Vet and test
    needs: validate
    if: ${{ inputs.run-tests }}
    runs-on: ubuntu-latest
    env:
      CGO_ENABLED: "0"
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version-file: ${{ inputs.go-version-file }}
          cache: true
      - name: go vet
        run: go vet ./...
      - name: go test
        run: go test ./...

  build:
    name: Build ${{ matrix.goos }}/${{ matrix.goarch }}
    needs: [validate, test]
    if: ${{ always() && needs.validate.result == 'success' && (needs.test.result == 'success' || needs.test.result == 'skipped') }}
    runs-on: ubuntu-latest
    strategy:
      fail-fast: true
      matrix: ${{ fromJSON(needs.validate.outputs.matrix) }}
    env:
      CGO_ENABLED: "0"
      GOOS: ${{ matrix.goos }}
      GOARCH: ${{ matrix.goarch }}
      VERSION: ${{ needs.validate.outputs.version }}
      BIN_NAME: ${{ matrix.binary }}
      MAIN_PKG: ${{ inputs.main-package }}
      LDFLAGS_TEMPLATE: ${{ inputs.ldflags }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version-file: ${{ inputs.go-version-file }}
          cache: true

      - name: Compile
        run: |
          ext=""
          [ "$GOOS" = "windows" ] && ext=".exe"
          base="${BIN_NAME}_${VERSION}_${GOOS}_${GOARCH}"
          dir="dist/${base}"
          mkdir -p "$dir"
          ldflags="${LDFLAGS_TEMPLATE//\{version\}/$VERSION}"
          go build -trimpath -ldflags "$ldflags" -o "$dir/${BIN_NAME}${ext}" "$MAIN_PKG"
          for f in LICENSE LICENSE.md README README.md; do
            [ -f "$f" ] && cp "$f" "$dir/"
          done
          cd dist
          if [ "$GOOS" = "windows" ]; then
            zip -r -q "${base}.zip" "${base}"
          else
            tar -czf "${base}.tar.gz" "${base}"
          fi
          rm -rf "${base}"

      - uses: actions/upload-artifact@v4
        with:
          name: dist-${{ matrix.goos }}-${{ matrix.goarch }}
          path: dist/*
          if-no-files-found: error

  release:
    name: Publish GitHub release
    needs: [validate, build]
    runs-on: ubuntu-latest
    permissions:
      contents: write
    env:
      GH_TOKEN: ${{ github.token }}
      TAG: ${{ needs.validate.outputs.version }}
    steps:
      - uses: actions/download-artifact@v4
        with:
          pattern: dist-*
          path: dist
          merge-multiple: true

      - name: Create checksums
        working-directory: dist
        run: sha256sum *.tar.gz *.zip > checksums.txt

      - name: Create release
        run: |
          prerelease=""
          [[ "$TAG" == *-* ]] && prerelease="--prerelease"
          gh release create "$TAG" dist/* \
            --repo "$GITHUB_REPOSITORY" \
            --title "$TAG" \
            --generate-notes \
            $prerelease
