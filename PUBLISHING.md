# Release publishing checklist

## V1.0.3

- Repository: `Nanashisan6400/comicreader` (public)
- Tag/release: `v1.0.3`
- Debian package: `comicreader_1.0.3_amd64.deb`
- SHA-256: `ef67311df212bf8f8cc910e79e0aa10f56eabee8b4c25a8c5b663c0e7adff902`
- Target: Ubuntu 26.04, amd64

Publish the source tree and project documentation in the repository. Attach the `.deb` as a GitHub Release asset rather than putting build output in the source tree. Keep `LICENSE` and `THIRD_PARTY_NOTICES.md` with the release. The source for bundled LGPL components is under `app/vendor/rar/sources/`.

Before uploading, exclude local state and internal files: `.git`, `.venv`, `dist/`, `build/`, `*.egg-info`, Python caches, `.DS_Store`, local databases/logs, `.env*`, `AGENTS.md`, `HANDOFF.md`, `REQUIREMENTS.md`, and `docs/phase0-validation.md`. Do not upload comics, credentials, connection details, or user data.

For a manual browser upload, create the public repository, upload the allowlisted project files, then create the `v1.0.3` release and attach the Debian package. Verify the release asset checksum against the value above after upload.
