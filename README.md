# pgremlin releases

Downloads and release notes for pgremlin. This repository holds release files only; the
source code is not published here.

## Install

The command line (`goblin`), on macOS or Linux:

```sh
curl -fsSL https://pgremlin.com/install.sh | sh
```

The installer fetches the wheel from pgremlin.com and checks it against `SHA256SUMS`.
Instructions for every platform are at https://pgremlin.com/install.html.

## Desktop app

Each release below carries the desktop app (PGdaedalus) for macOS (Apple silicon) and for
Linux (`.deb`, amd64 and arm64), with `SHA256SUMS` for every file. Check a download with:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

## How a version is released

A version is published only after a release gate passes on that exact commit: the full test
suite, lint and type checks, an acceptance run of the installed wheel on macOS and on Linux,
every public claim matched to a passing test, and an adversarial review of the changes with
no unresolved defect. Versions that were tagged but held back by the gate are not listed here.

## Contact

Security reports and questions: hello@pgremlin.com. Website: https://pgremlin.com.
