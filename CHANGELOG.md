# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
follows [Semantic Versioning](https://semver.org/). A release's number is
the plugin's own; the plugin interface it uses is in `manifest.json` and in
the release notes.

## [Unreleased]

### Security

- **serde_json 1.0.157** (RUSTSEC-2026-0649, RUSTSEC-2026-0650): a JSON value from untrusted input could overflow the stack, and a `RawValue` read from a map skipped validation.
- **serde 1.0.230**: the version we used (serde 1.0.229, with serde_core and serde_derive) was yanked from crates.io.

## [0.4.1] - 2026-12-07

### Added

- **The manifest names the manual** (mateusrdp/oxiguitar-ai#29): its new `manual` key gives the address of this plugin's manual, https://mateusrdp.github.io/oxiguitar-tuxguitar/, where OxiGuitar's AI assistant reads how to use the plugin. Older versions of OxiGuitar ignore the key. The SDK is at its tag, `v0.29.0` (plugin interface 3.3), whose manifest check knows the key; the plugin still asks for interface 3.0.

## [0.4.0] - 2026-11-29

### Changed

- **Plugin interface 3.0** (mateusrdp/oxiguitar#358): the manifest asks for `"3.0"` and the SDK is at its tag, `v0.25.0`. Interface 3.0 keeps one version of every message and nothing for older plugins. The reader and writer use the one score and the one reader and writer trait it has; nothing changes in what they read and write. It needs OxiGuitar 0.25 or later, which no longer loads plugins built for interface 2.

## [0.3.0] - 2026-11-29

### Changed

- **Plugin interface 2.0** (mateusrdp/oxiguitar#346): the manifest asks for `"2.0"` and the SDK is at the tag `v0.24.0`. Interface 2.0 is 1.16 without the plugin UI OxiGuitar drew itself; nothing else changes for this plugin. It needs OxiGuitar 0.24 or later, which no longer loads plugins built for interface 1.

### Documentation

- **The manual's Requirements say OxiGuitar 0.23 or later**, which reads plugin files as archives (mateusrdp/oxiguitar#347); they named the release that brought the plugin interface the plugin asks for.

## [0.2.0] - 2026-11-25

### Changed

- **The plugin file is a tar archive** (mateusrdp/oxiguitar#347): `build-oxp.sh` packs `manifest.json` first and the library second (`plugin.so`, `plugin.dll` or `plugin.dylib`), as OxiGuitar 0.23 and later read plugin files, which older OxiGuitars can't load. The SDK is at OxiGuitar v0.23.0 (interface 1.16). `scripts/test-all.py` 1.1.0, as in every repository.

### Added

- **Every test with one command** (mateusrdp/oxiguitar#273): `scripts/test-all.py` builds and runs all of this repository's tests on your own corpus (`--corpus DIR` or `OXIGUITAR_CORPUS`), and tests the plugin against the newest OxiGuitar release, with a progress bar, a summary to paste into an issue and a log to diagnose from. The manual has a Features page naming the tests of every feature (CI checks it) and a Testing page.

### Changed

- **CI outlasts a slow Ubuntu mirror**: it installs packages with `scripts/apt-install.sh`, the same file as in every OxiGuitar repository. apt is stopped only when its downloads have not grown for 2 minutes, then tried again on the next mirror; while they grow, it may take as long as it needs (24 Nov 2026: fixed 5-minute tries failed jobs on mirrors at 80 to 185 kB/s).
- **The manual explains the ideas behind the plugin** (its overview, with pictures), shows how to use it with screenshots, says in Architecture and strategy what it can't do yet, what is left out on purpose and where help is wanted, and has a Credits page listing every project it uses, with links and thanks. The README has a plain-words introduction and a Credits section.

## [0.1.1] - 2026-11-16

### Added

- **A Flatpak extension**, `io.github.mateusrdp.OxiGuitar.Plugin.tuxguitar`, in
  the release and in OxiGuitar's Flatpak repository, for OxiGuitar
  installed as a Flatpak. 0.1.0 was released without it: its release was
  built before the packaging gained Flatpak extensions.

## [0.1.0] - 2026-11-09

### Added

- **The TuxGuitar plugin** (`tuxguitar.oxp`, id `oxiguitar.tuxguitar`, #223 and #171 in OxiGuitar): opens and saves TuxGuitar 2's files (`.tg`, a ZIP holding `version.txt` and `content.xml`), recognised by the `version.txt` they hold. Our own code, ported from TuxGuitar's (LGPL-2.1), on roxmltree, quick-xml and zip. Format 2.x is read (a newer minor version with a note in the import log) and 2.0 written, as TuxGuitar 2 writes it; TuxGuitar 1.x's binary files are not read. What either side can't hold is named in the import log or before saving. Needs OxiGuitar 0.18 or later (plugin interface 1.7).
- TuxGuitar's own test files and its schema of the format as fixtures, under their LGPL-2.1 notice, checked against what TuxGuitar's tests say they hold; what the plugin writes validates against the schema.
