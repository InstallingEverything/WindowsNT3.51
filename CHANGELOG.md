# Changelog

All notable changes to this project are documented here. See the [Releases](../../releases) page
for the ISO download matching each version.

## [Unreleased]

- Added [CHECKSUMS.md](CHECKSUMS.md) with the SHA-256 hash for the release ISO.
- Added a recommended install order to [README.md](README.md), plus a Known Issues /
  Troubleshooting section.
- Added [Updates.md](Updates.md) documenting the post-Service Pack 5 hotfixes included on the ISO.
- Added [LICENSE](LICENSE) (MIT, for this project's own content) and a disclaimer covering the
  bundled third-party Microsoft files.
- Added [CONTRIBUTING.md](CONTRIBUTING.md) and this changelog.
- Documented the Graphics driver (AnaPa Corp VBE Miniport) install steps in
  [Drivers.md](Drivers.md), which was previously a placeholder.
- Clarified [ServicePacks.md](ServicePacks.md): noted Service Pack 1 isn't on the release ISO,
  fixed two KB formatting typos, and added a note on the legacy `Q`-prefix KB format.
- Expanded [VMware.md](VMware.md): added the 1-processor/no-ACPI requirement, pinned the VMware
  Workstation version used, explained why IDE is used over VMware's recommended SCSI, and added a
  Contents section.
- Corrected [Updates.md](Updates.md): the Q190288 (PRIV) hotfix was wrongly listed as a manual
  install — it actually uses the standard `hotfix.exe`. The real second exception is Q163852
  (Pentium CMPXCHG8B), which uses its own `khcopy.exe`. Also replaced the placeholder "RPC fix"
  descriptions for Q159176/Q162567 with their actual KB titles.
- Fixed [README.md](README.md) to match: the Installation section no longer claims every hotfix
  ships its own `hotfix.exe`, and the Known Issues table gained a row for the multi-core/ACPI VM
  hang, matching the guidance already in VMware.md.
- Renamed `VMWare.md`/`Images/VMWare/` to `VMware.md`/`Images/VMware/` and corrected the
  "VMWare" → "VMware" misspelling throughout.
- Fixed two inaccurate cross-references in [CONTRIBUTING.md](CONTRIBUTING.md): the hotfix entry
  format it prescribed only matched Updates.md's dash separator, not ServicePacks.md's colon; and
  it pointed to a non-existent "Compatibility" section in Drivers.md instead of README.md's.
- Softened a VMware.md claim that NT 3.51's installer lacks SCSI drivers for VMware's virtual
  SCSI controller — unverifiable without the actual install media, and likely wrong (NT 3.51 does
  ship an inbox BusLogic driver). Replaced with the verifiable reason IDE is used in this guide.

## [V1.0] - 2025-03-23

Initial release.

### Included
- **Service Packs:** 2, 3, 4, 5 — see [ServicePacks.md](ServicePacks.md).
- **Post-SP5 hotfixes:** Q154174, Q153296, Q143478, Q108261, Q163852, Q190288, Q157171, Q159176,
  Q162567, Q143474, Q161644, Q142641, Q179129, Q150815 — see [Updates.md](Updates.md).
- **Drivers:** AnaPa Corp VBE Miniport graphics driver (works under VMware and VirtualBox via
  their VESA BIOS Extensions support) and Sound Blaster audio setup instructions — see
  [Drivers.md](Drivers.md).

[Unreleased]: ../../compare/V1.0...HEAD
[V1.0]: ../../releases/tag/V1.0
