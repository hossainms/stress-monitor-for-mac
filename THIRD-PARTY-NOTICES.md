# Third-party notices

Stress Monitor for Mac's own code uses no third-party libraries. The app includes a copy of the Python runtime so
that nothing else has to be installed. That runtime, and the libraries built into it, belong to their respective
owners and are provided under the licenses below.

The runtime is an unmodified build of CPython 3.13 from the python-build-standalone project
(https://github.com/astral-sh/python-build-standalone), release 20261211, with unused parts removed (tests, the
Tk graphical toolkit, the `dbm` database module, the package installer, headers, and documentation). No source code of these components
has been changed. The Apple silicon and Intel builds of the runtime are joined into single files so that one app
runs on both.

The full text of each license is in the `third-party` folder beside this file.

| Component | Used for | License | Full text |
| --- | --- | --- | --- |
| CPython (Python Software Foundation) | The Python runtime and standard library | Python-2.0 (PSF License), CNRI-Python | `LICENSE.cpython.txt` |
| OpenSSL | Cryptography support in the runtime | Apache-2.0 | `LICENSE.openssl-3.txt` |
| SQLite | Database support in the runtime | Public domain (blessing) | `LICENSE.sqlite.txt` |
| zlib | Compression | Zlib | `LICENSE.zlib.txt` |
| zlib-ng | Compression | Zlib | `LICENSE.zlib-ng.txt` |
| bzip2 | Compression | bzip2-1.0.6 | `LICENSE.bzip2.txt` |
| XZ Utils (liblzma) | Compression | 0BSD | `LICENSE.liblzma.txt` |
| libffi | Foreign function interface | MIT | `LICENSE.libffi.txt` |
| Expat | XML parsing | MIT | `LICENSE.expat.txt` |
| mpdecimal | Decimal arithmetic | BSD-2-Clause | `LICENSE.mpdecimal.txt` |
| ncurses | Terminal handling | X11 | `LICENSE.ncurses.txt` |
| libedit | Line editing | BSD-3-Clause | `LICENSE.libedit.txt` |
| libuuid | Unique identifiers | BSD-3-Clause | `LICENSE.libuuid.txt` |

These components are provided by their owners "as is", without warranty of any kind. Their names and marks
belong to their owners, who do not endorse Stress Monitor for Mac.

"Python" is a registered trademark of the Python Software Foundation.
