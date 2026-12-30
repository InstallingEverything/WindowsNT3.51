# Windows NT 3.51 Updates, Fixes and More

<p align="center">
  <img src="Images/NT351W.jpg" alt="Windows NT 3.51">
</p>

A curated set of updates, service packs, drivers, and installation guidance for Windows NT 3.51.

<p align="center">
  <a href="https://github.com/InstallingEverything/WindowsNT3.51/compare/V1.0...main"><img src="https://img.shields.io/github/commits-since/InstallingEverything/WindowsNT3.51/V1.0?style=plastic&label=Commits" alt="Commits since release"></a>
  <a href="https://github.com/InstallingEverything/WindowsNT3.51/releases/tag/V1.0"><img src="https://img.shields.io/github/v/release/InstallingEverything/WindowsNT3.51?display_name=release&style=plastic&label=Release" alt="Latest release"></a>
  <a href="https://github.com/InstallingEverything/WindowsNT3.51/releases"><img src="https://img.shields.io/github/downloads/InstallingEverything/WindowsNT3.51/total?style=plastic&label=Downloads" alt="Total downloads"></a>
</p>

> Maintainer note: the Commits/Release badges reference tag `V1.0` directly — bump it to the new
> tag (and the compare link) when publishing a new release.

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Installation](#installation)
  - [Recommended Install Order](#recommended-install-order)
- [Contents](#contents)
- [Verifying Your Download](#verifying-your-download)
- [Compatibility](#compatibility)
- [Known Issues / Troubleshooting](#known-issues--troubleshooting)
- [License & Disclaimer](#license--disclaimer)
- [Contributing](#contributing)

## Overview

This project provides an ISO containing service packs, post-SP5 hotfixes, and drivers for
Windows NT 3.51, primarily targeting virtual machine environments.

## Getting Started

> **Important:** It is strongly recommended to take a VM snapshot before proceeding.

1. Download the ISO from the [Releases](../../releases) page.
2. Mount it in your VM or burn it to a CD.
3. The disc has no autostart menu — open it in File Manager/Explorer and run the pieces you need
   directly from its folders (`SP`, `POST_SP5`, `Drivers`).

See the [VMware Usage Guide](VMware.md) for a tested, step-by-step VM configuration.

## Installation

The disc is organized into three top-level folders:

- **`SP`** — Service Packs 2 through 5, one subfolder per version.
- **`POST_SP5`** — post-SP5 hotfixes, one subfolder per fix. Most include their own `hotfix.exe`;
  two don't — see the install method notes in [Updates.md](Updates.md).
- **`Drivers`** — graphics and audio drivers.

### Recommended Install Order

Installing these out of order is a common source of broken installs. Follow this order:

1. **Service Pack 5** ([ServicePacks.md](ServicePacks.md)) — install first; apply directly after
   a clean NT 3.51 install, no need to install SP2–4 first.
2. **Post-SP5 hotfixes** ([Updates.md](Updates.md)) — apply after SP5 is in place.
3. **Drivers** ([Drivers.md](Drivers.md)) — install last, after the OS and all updates are in
   place.

Reboot after each major step (service pack, hotfix batch, driver install) before continuing.

## Contents

| Section | Description |
|---|---|
| [VMware Usage Guide](VMware.md) | Tested VM setup for installing NT 3.51 |
| [Service Packs](ServicePacks.md) | Official Microsoft service packs (SP2–SP5) |
| [Updates](Updates.md) | Post-SP5 hotfixes |
| [Drivers](Drivers.md) | Graphics and audio drivers |
| [Changelog](CHANGELOG.md) | What changed between releases |

## Verifying Your Download

Each release ISO's SHA-256 checksum is published in [CHECKSUMS.md](CHECKSUMS.md). Verify your
download before mounting it:

```powershell
# Windows (PowerShell)
Get-FileHash .\NT3.51.iso -Algorithm SHA256
```

```bash
# Linux / macOS
sha256sum NT3.51.iso
```

Compare the result against the value listed for that release in [CHECKSUMS.md](CHECKSUMS.md).

## Compatibility

The included drivers have been tested with:

- VMware Workstation (VBE graphics driver, plus Sound Blaster audio setup)
- VirtualBox (VBE graphics driver is expected to work via its VESA BIOS support; audio setup is
  VMware-specific and untested)

## Known Issues / Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| VM hangs or blue-screens during setup/boot on a modern host | NT 3.51 has no native multi-core/ACPI support | Configure the VM with **1 processor core** before installing — see [VMware.md](VMware.md). |
| `STOP 0x0000007B INACCESSIBLE_BOOT_DEVICE`, or setup can't see the virtual disk | Wrong virtual disk controller selected for the VM | Use an **IDE** virtual disk controller at `IDE 0:0`, as a single-file virtual disk — see [VMware.md](VMware.md). NT 3.51's installer does not recognize SATA/NVMe controllers. |
| Setup hangs, or Service Pack install fails partway through | Virtual disk too large, or not stored as a single file | Use a ~2 GB disk stored as a single file (per [VMware.md](VMware.md)); larger disks can cause issues. |
| Display stuck at 16 colors / low resolution after install | The generic VGA driver is all that's installed by default | Install the AnaPa Corp VBE Miniport driver from [Drivers.md](Drivers.md) and pick a resolution/color depth your VM supports. |
| No sound detected | Default NT 3.51 install has no sound driver, and VMware's virtual sound device isn't enabled by default | Follow the VMware `.vmx` edit and in-guest Sound Blaster driver install steps in [Drivers.md](Drivers.md). |
| Hotfix install fails or reports a version mismatch | Hotfix installed out of order, or without the matching Service Pack level first | Follow the [Recommended Install Order](#recommended-install-order) — Service Pack 5 first, then post-SP5 hotfixes. |
| Downloaded ISO won't mount or looks corrupted | Incomplete or corrupted download | Verify the file against [CHECKSUMS.md](CHECKSUMS.md) and re-download if it doesn't match. |

Hit something not listed here? Open an issue with your VM platform, host CPU, and the exact point
of failure.

## License & Disclaimer

This project's own content — documentation and curation — is licensed under the
[MIT License](LICENSE).

The service packs, hotfixes, and drivers bundled on the release ISO are the property of
Microsoft Corporation (and, for individual drivers, their respective vendors) and are
redistributed here unmodified, for archival and VM-compatibility purposes only. This project is
not affiliated with, endorsed by, or sponsored by Microsoft. All trademarks belong to their
respective owners. These files are provided "as is," with no warranty of any kind — use at your
own risk, and always test in a disposable VM or snapshot first.

If you are a rights holder and have concerns about any file distributed here, please open an issue.

## Contributing

Want to submit a new hotfix, service pack note, or driver? See [CONTRIBUTING.md](CONTRIBUTING.md).

---

*Compiled and maintained by [Installing Everything](https://github.com/InstallingEverything).*
