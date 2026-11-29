# Third-party archive components

The Ubuntu amd64 V1 package includes the following unchanged Ubuntu 26.04 binaries and supporting libraries. The application invokes `unar` as a separate helper process; users do not need to install or configure a separate archive command. Keep these notices and the corresponding source files when redistributing the package.

## unar / XADMaster

- Binary package: Ubuntu `unar` 1.10.8+ds1-9build1.
- License: GNU LGPL 2.1. The license and copyright notices are in `app/vendor/rar/LICENSES/`.
- Corresponding source package files (`.dsc`, upstream source, Debian packaging) are included under `app/vendor/rar/sources/unar/1.10.8+ds1-9/`.
- Upstream source: https://github.com/MacPaw/XADMaster

## Runtime libraries included for Ubuntu 26.04

- `libgnustep-base.so.1.31` from `libgnustep-base1.31` 1.31.1-4ubuntu2; LGPL notices are included. Corresponding source is published in the Ubuntu `gnustep-base` source package: https://archive.ubuntu.com/ubuntu/pool/universe/g/gnustep-base/
- `libobjc.so.4` from `libobjc4` 16-20260322-1ubuntu1; GCC runtime notices are included. Corresponding source is published in the Ubuntu `gcc-16` source package: https://archive.ubuntu.com/ubuntu/pool/universe/g/gcc-16/

The helper and the two libraries are supplied as separate executable/shared-library files. The application communicates with the helper through its command-line interface and does not link the helper into the application process. The application itself is not relicensed by this notice. Distributors must keep these notices and provide the corresponding source for the exact bundled versions, including any local changes.

See `docs/rar-backend.md` for backend limits and verification status.

## Python SMB and credential-store dependencies

- `smbprotocol` 1.17.0 (runtime constraint: `>=1.16,<2`) provides SMB 2/3 client access. License: MIT. Upstream: https://github.com/jborean93/smbprotocol
- `keyring` 25.7.0 (runtime constraint: `>=25.7,<26`) accesses the operating system's credential service. License: MIT. Upstream: https://github.com/jaraco/keyring
- The source tree uses these as Python dependencies rather than vendoring their code. Any standalone distribution must include the exact dependency license texts and any applicable transitive notices. Secret storage depends on a working desktop Secret Service backend on Linux.

## Qt for Python runtime

- The V1 `.deb` bundles PySide6-Essentials 6.12.0 and shiboken6 6.12.0 from the PyPI wheels. The wheels declare `LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only`; this package is distributed under the LGPL 3.0 option. Qt shared libraries are dynamically loaded from the bundled Python package. The LGPL 3.0 text is installed at `/usr/share/doc/comicreader/licenses/LGPL-3.0.txt`.
- Upstream licensing overview: https://doc.qt.io/qtforpython-6/ and https://doc.qt.io/qt-6/licensing.html. Qt for Python sources: https://code.qt.io/cgit/pyside/pyside-setup.git/ . Qt sources and per-module licenses are available from https://code.qt.io/ and the Qt download archive. Qt for Python also lists incorporated third-party notices at https://doc.qt.io/qtforpython-6/licenses.html.
- The application does not statically link Qt. The bundled third-party Python package metadata/license files are retained under `/opt/comicreader/python-packages/`. Keep this notice and the LGPL text when redistributing the `.deb`; distributors should also provide corresponding source access for the bundled versions.
