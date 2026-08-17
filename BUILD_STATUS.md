# Build status — 2026-08-17

## Validated in the current workspace

- `scripts/validate-source.py`: passed.
- All XML manifests/resources: parsed successfully.
- GitHub Actions YAML: parsed successfully.
- All shell scripts: `bash -n` passed.
- Native portable launcher: host `g++ -std=c++17 -Wall -Wextra -Werror -fsyntax-only` passed.
- All Java sources: javac parser scan passed (semantic Android symbols require `android.jar`).

## Not available in the current workspace

The workspace does not contain Gradle, Android SDK Platform 36, Android Build Tools, NDK, CMake or
Ninja. Consequently no APK, Android arm64 ELF or installable Magisk ZIP is represented as locally
compiled here.

`.github/workflows/build.yml` installs the exact missing toolchain and publishes:

1. signed/installable LSPosed APK;
2. NDK arm64 launcher;
3. Magisk ZIP containing the daemon dex APK and arm64 launcher;
4. final release ZIP with checksums.

Do not rename the source archive as a Magisk module. Use the CI artifacts or run
`scripts/build-local.sh` with the dependencies listed in `README.md`.
