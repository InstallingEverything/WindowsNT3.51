# Post-Service Pack 5 Updates

Hotfixes released after Service Pack 5, the last official Windows NT 3.51 service pack. Each one
is applied with the `hotfix.exe` utility bundled alongside it, except where noted.

## Contents

- [System Updates](#system-updates)
- [Notes](#notes)

## System Updates

- Q108261 - Windows NT hangs on shutdown with certain PCMCIA devices.
- Q142641 - Internet Server unavailable due to malicious SYN flood attacks.
- Q143474 - Restricts information available to anonymous logon users.
- Q143478 - STOP 0x0000000A in TCPIP.SYS when receiving out-of-band (OOB) data ("WinNuke").
- Q150815 - Windows NT may fail to boot on some Toshiba laptops.
- Q153296 - Write cache on IDE/ATAPI disks is not flushed on shutdown.
- Q154174 - Invalid ICMP datagram fragments hang Windows NT and Windows 95.
- Q157171 - Complex filled shapes near the bottom of a page print incorrectly (PostScript driver).
- Q159176 - Exchange Server store stops responding under high CPU usage; ships in the same
  hotfix package as Q162567.
- Q161644 - STOP 0x0000000A in SFMSRV.SYS when copying a file to a Macintosh volume.
- Q162567 - Telnet to port 135 causes 100 percent CPU usage; ships in the same hotfix package as
  Q159176.
- Q163852 - Invalid operand with a locked CMPXCHG8B instruction on certain Pentium CPUs.
- Q179129 - STOP 0x0000000A or 0x00000019 from a modified Teardrop attack ("Teardrop2"); supersedes
  the ICMP, OOB, and Land hotfixes.
- Q190288 - "SecHole" lets non-administrative users gain debug-level access.

## Notes

- Q179129 (Teardrop2) supersedes Q154174 (ICMP) and Q143478 (OOB) — installing it alone covers all
  three fixes.
- Most hotfixes above are installed by placing the hotfix's files in a temporary folder and running
  `hotfix /install`, then rebooting. Two use a different method instead — follow the README
  included with each:
  - The PostScript fix (Q157171) has no `hotfix.exe`; it's a manual copy of `PSCRIPT.DLL` into
    the printer driver directory.
  - The Pentium CMPXCHG8B fix (Q163852) uses its own `khcopy.exe` utility instead of `hotfix.exe`,
    since it replaces files in use at boot (the kernel and HAL).
- Always test in a VM snapshot before installing updates on a live system.
