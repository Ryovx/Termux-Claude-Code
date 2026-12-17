# Changelog

All notable changes to this installer are recorded here. Versions follow
semantic versioning for the installer script; the Claude Code package it
installs is chosen at install time and is not versioned by this project.

## 2.1.0 - 2026-12-17

License compliance fix. No change to how the Claude Code package is selected:
the installer still resolves the latest published version from npm on every
run.

### Fixed

- The musl runtime archive the installer downloaded contained the musl loader
  and libraries but no `LICENSE` or `COPYRIGHT` file, so an installed runtime
  carried no notice of its own licensing. The installer now downloads
  `musl-on-termux-aarch64-with-notices.zip`, which contains both files at the
  top level, and verifies it against a pinned SHA-256 before extracting.
- The installer now refuses to finish if `LICENSE` or `COPYRIGHT` is missing
  from the extracted runtime.
- A runtime installed by an earlier version has no license files, so the
  installer now treats it as incomplete and refreshes it instead of reporting
  it as already present.
- The vendor package is installed only if it still ships its own `LICENSE.md`.
  `package.json` declares `SEE LICENSE IN LICENSE.md`; a package that arrived
  without that file is rejected rather than installed silently.

### Notes

- The vendor package is downloaded from the npm registry at install time. Its
  license terms are Anthropic's, not this project's, and the file is kept in
  place inside the installed package.
- The SHA-256 constants in `install.sh` refer to published release assets.
  If an asset is ever re-uploaded, both the constant and `SCRIPT_VERSION` must
  change together.

## 2.0.0

Initial tagged release of the installer.
