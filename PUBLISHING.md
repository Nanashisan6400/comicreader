# Release publishing checklist

## V1.0.6

- Repository: `Nanashisan6400/comicreader` (public)
- Tag/release: `v1.0.6`
- Debian package: `comicreader_1.0.6_amd64.deb`
- SHA-256: `9c7c03ee977631242ef145931b6a79889194a895099c8bc4fd2a201e09f4fb92`
- Target: Ubuntu 26.04, amd64

V1.0.6 centers single pages and spreads when the viewport aspect ratio leaves unused space, including after window resizing. It only reports load errors for the page currently being shown, and selects the IBus Mozc Japanese engine when the tablet library search field is touched, when IBus is available.

Publish the source tree and project documentation in the repository. Attach the `.deb` and source archive to the GitHub Release. Keep `LICENSE` and `THIRD_PARTY_NOTICES.md` with the release. The source for bundled LGPL components is under `app/vendor/rar/sources/`.

Before uploading, exclude local state and internal files: `.git`, `.venv`, `dist/`, `build/`, `*.egg-info`, Python caches, `.DS_Store`, local databases/logs, `.env*`, `AGENTS.md`, `HANDOFF.md`, `REQUIREMENTS.md`, and `docs/phase0-validation.md`. Do not upload comics, credentials, connection details, or user data.

For a manual browser upload, update the public repository documentation/source archive, create the `v1.0.6` release, and attach the Debian package and source archive. Verify the Debian release asset digest against the SHA-256 above after upload.

## macOS Apple Silicon source preview (2026-12-06)

- Target verified: Apple M4, macOS 27.2.1 (26B131).
- The source preview and local PyInstaller build instructions may be published as a source archive.
- Do not attach or publish the locally generated `.app`: it contains unused GPLv3-only Qt components and currently lacks the required Qt license texts/notices and corresponding-source/relinking package. See `THIRD_PARTY_NOTICES.md` and `platforms/macos/README.md`.
- The local `.app` is ad-hoc signed, not Developer ID signed or notarized. RAR/CBR, Intel Macs, and a minimum macOS version are not confirmed.
- For manual upload, update the README and third-party notices, add the macOS source/build files to a clean source archive, and release that archive as a source-only preview. Do not use local Git.
