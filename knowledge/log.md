# Update Log

## 2026-12-01
* **Update**: Migrated the bundle to OKF v0.3. The root `index.md` now declares `okf_version: "0.3"` with a title, a description, and a license, and every source that points outside the bundle is a GitHub URL.
* **Update**: Brought [mikersays-plugins overview](overview.md) and [Validate the marketplace](validation.md) up to date with the 13 plugins, 23 skills, and the current checks in `scripts/validate.py`.
* **Creation**: Added [Plugin catalog](plugin-catalog.md) and [Marketplace layout decisions](decisions/marketplace-layout.md).

## 2026-11-26
* **Creation**: Added the `shared-browser` plugin (one skill, a bash CLI, and a container) and its design decisions; the validator now covers 13 plugins and 23 skills.

## 2026-11-24
* **Update**: Updated the `okf` plugin to 2.0.0 for OKF v0.3: `okf.py`, the condensed spec, and all four skills. This bundle still declares 0.2.

## 2026-11-22
* **Update**: Added the `lipsync` plugin (five skills, eight scripts) on the branch `pixel-narrator`; the validator now covers 12 plugins and 21 skills.

## 2026-10-07
* **Creation**: Seeded overview, validation, and design-philosophy concepts.
* **Initialization**: Created the mikersays-plugins bundle (OKF v0.2).
