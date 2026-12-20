# Go release instructions

Use the [minimal CLI workflow](README.md#usage) or copy the
[GUI and CLI example](examples/caller-release.yml) to the caller's
`.github/workflows/release.yml`. Pin the reviewed workflow commit in place
of `@v1` until that tag includes the new inputs.

## Configure the PCD converter

- Keep `windows-gui: true` so launching pcdgui.exe does not open a console.
  Supply the multi-resolution ICO for both commands. The workflow replaces
  embedded icons in the release executables. Use `WithTitle(desktopName)`
  with a package-level string variable to accept the configured title.
- Enable `goyui-close-veto` only with a pinned GoYUI containing the patch
  for the selected GoGPU version. The workflow patches a temporary copy
  and builds from the module root so `./photoeditor` remains resolvable.
- Keep both `second-main-package` and `second-binary-name` for the console
  command. Remove all `second-*` inputs for GUI-only builds. Leave `second-ldflags` at its
  default to inject the tag into `main.version`.
- Check the PNG path and [Linux installation steps](README.md#linux-desktop-installation).
  Put shared files in `release-assets/common/` and platform files in
  `release-assets/<goos>/`. Each executable gets its own archive.

## Verify before rollout

Run actionlint and publish a trial tag from a disposable caller pinned to
the new commit. Check an existing CLI caller and both example modes.

| Mode | Linux tarballs | Windows ZIPs | Checksum entries |
| --- | ---: | ---: | ---: |
| GUI only | 2 | 1 | 3 |
| GUI and CLI | 4 | 2 | 6 |

Download all assets into one directory and run `sha256sum -c checksums.txt`.
Check both GUI tarballs for the launcher and icon. On Windows, launch the
GUI from Explorer, confirm no console appears and cancel a close with unsaved
changes. Run `pcdgopng.exe -version` in a terminal and check the tag.
A missing icon, incompatible patch or failed CLI build must block publication.

After verification, update v1 and pin the reviewed SHA in pcdgopng.
Remove its redundant packaging jobs and any unused release-only script
switch. Keep the local developer build script.
