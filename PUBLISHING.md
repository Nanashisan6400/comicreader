# Release publishing checklist

## V1.0.5

- Repository: `Nanashisan6400/comicreader` (public)
- Tag/release: `v1.0.5`
- Debian package: `comicreader_1.0.5_amd64.deb`
- SHA-256: `4fe6c29921f192a3db8d8d07182372fb64cad3b0a979771162db8967e2368ecf`
- Target: Ubuntu 26.04, amd64

V1.0.5 fixes the two-buffer preloader so hidden pages decode before promotion. It also displays a dismissible diagnostic when an SMB archive or page cannot be opened. The README documents installation, upgrade, package removal, and optional user-data cleanup.

Publish the source tree and project documentation in the repository. Attach the `.deb` as a GitHub Release asset rather than putting build output in the source tree. Keep `LICENSE` and `THIRD_PARTY_NOTICES.md` with the release. The source for bundled LGPL components is under `app/vendor/rar/sources/`.

Before uploading, exclude local state and internal files: `.git`, `.venv`, `dist/`, `build/`, `*.egg-info`, Python caches, `.DS_Store`, local databases/logs, `.env*`, `AGENTS.md`, `HANDOFF.md`, `REQUIREMENTS.md`, and `docs/phase0-validation.md`. Do not upload comics, credentials, connection details, or user data.

For a manual browser upload, update the public repository documentation/source archive, create the `v1.0.5` release, and attach the Debian package and source archive. Verify the release asset checksum against the value above after upload.
