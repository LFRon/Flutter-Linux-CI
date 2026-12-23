# Flutter Linux CI

Builds patched Linux Flutter SDKs from the latest stable Flutter release for:

- Linux x64 (`ubuntu-24.04`, host SDK archive)
- Linux arm64 (`ubuntu-24.04-arm`, native arm64 engine + arm64 SDK cache)

## Workflow

Workflow: `.github/workflows/build-flutter-linux-sdk.yml`

It is only triggered manually with `workflow_dispatch`. There are no `push`,
`pull_request`, or `schedule` triggers.

### What it does

1. Resolves the latest Flutter stable release (or a version supplied as an
   input) from the official Flutter release metadata.
2. Runs one job on x64 and one on arm64 in parallel.
3. Checks out the matching Flutter source tag in a temporary build directory
   and applies `patches/linux-high-refresh.patch`.
4. Runs minimal `gclient sync` for Linux engine dependencies.
5. Builds only `flutter/shell/platform/linux:flutter_linux_gtk` for
   debug/profile/release with `--enable-fontconfig --prebuilt-dart-sdk --no-lto`.
6. Replaces the three `libflutter_linux_gtk.so` files in the SDK cache with the
   patched libraries and updates the patched source files.
7. Verifies the libraries contain the high-refresh patch and runs
   `flutter --version`.
8. Packages each SDK as a `.tar.gz` preserving permissions and uploads it as a
   workflow artifact with a 14 day retention period.

The x64 SDK starts from the official Linux x64 SDK archive. The arm64 SDK uses
the official release source plus official arm64 Dart SDK and arm64 engine
artifacts, and rebuilds the Flutter tool snapshot on the arm64 runner. The
non-Linux platform artifacts from the SDK archive are left untouched.

### Manual run

From the GitHub Actions page: **Actions → Build Flutter Linux SDK (High Refresh) → Run workflow**.

Or from the CLI:

```bash
gh workflow run build-flutter-linux-sdk.yml --repo LFRon/Flutter-Linux-CI --ref main
```

Optional input:

- `flutter_version`: default `latest`; or a specific stable version such as
  `3.50.4`.

The resulting SDKs are downloaded as:

```text
flutter-linux-<version>-stable-high-refresh-linux-x64.tar.gz
flutter-linux-<version>-stable-high-refresh-linux-arm64.tar.gz
```
