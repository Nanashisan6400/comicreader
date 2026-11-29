# Changelog

## 1.0.5 — 2026-11-29

- Fixed the hidden preloader so it decodes pages before the buffer is shown.
- Kept both buffers in the visible scene with the inactive surface transparent, avoiding a Qt Quick invisible-image loading deadlock.
- Added a dismissible on-screen error card for SMB open and image decode failures.

## 1.0.4 — 2026-11-29

- Added a two-buffer reader surface that keeps the current page visible until the next image is decoded.
- Switched two-page spreads atomically after both pages are ready and preloads the next displayed view.
- Scales decoded images to the viewport to limit memory use and reduce visible decode-time flicker.

## 1.0.3 — 2026-11-29

- Added SMB 2/3 library connections with read-only browsing and ZIP/CBZ access.
- Added library indexing, search, scan cancellation, and location removal.
- Added resume of the previous book and page, plus opening the next book/folder.
- Added persisted reader and display preferences.
- Improved spread navigation and right-to-left controls.
- Added tablet full-screen behavior and updated application icon.
- Bundled the LGPL-2.1 `unar` helper and its Ubuntu amd64 runtime libraries for local RAR/CBR reading.
- Prepared the Ubuntu 26.04 amd64 Debian package.

## 1.0.2 and earlier

Development versions. See the project history and release artifacts for details.
