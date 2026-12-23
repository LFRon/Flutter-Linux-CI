# Flutter Linux CI

Builds a patched Linux x64 Flutter SDK from the latest stable Flutter release.

## Workflow

Workflow: `.github/workflows/build-flutter-linux-sdk.yml`

It is only triggered manually with `workflow_dispatch`. There are no `push`,
`pull_request`, or `schedule` triggers.

### What it does

1. Resolves the latest Flutter stable release (or a version supplied as an
   input) from the official Flutter release metadata.
2. Checks out the matching Flutter source tag in a temporary build directory.
3. Applies `patches/linux-high-refresh.patch`.
4. Runs minimal `gclient sync` for Linux engine dependencies.
5. Builds only `flutter/shell/platform/linux:flutter_linux_gtk` for
   debug/profile/release with `--enable-fontconfig --prebuilt-dart-sdk --no-lto`.
6. Replaces the three `libflutter_linux_gtk.so` files in the official Linux
   SDK cache with the patched libraries and updates the patched source files.
7. Verifies the libraries contain the high-refresh patch and runs
   `flutter --version`.
8. Packages the SDK as a `.tar.gz` preserving permissions and uploads it as a
   workflow artifact with a 14 day retention period.

The official SDK's Dart SDK, Flutter tool, and non-Linux artifacts are left
untouched, so the unpacked SDK behaves like a normal Linux-host Flutter SDK.

### Manual run

From the GitHub Actions page: **Actions → Build Flutter Linux SDK (High Refresh) → Run workflow**.

Or from the CLI:

```bash
gh workflow run build-flutter-linux-sdk.yml --repo LFRon/Flutter-Linux-CI --ref main
```

Optional input:

- `flutter_version`: default `latest`; or a specific stable version such as
  `3.50.4`.

The resulting SDK is downloaded as:

```text
flutter-linux-<version>-stable-high-refresh-linux-x64.tar.gz
```
