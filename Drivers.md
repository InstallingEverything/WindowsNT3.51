# Windows NT 3.51 Drivers

This page collects driver guidance for Windows NT 3.51, with a focus on VMWare and other virtual machine environments.

## Contents

- [Graphics](#graphics)
- [Audio](#audio)

## Graphics

The disc includes the **AnaPa Corp VBE Miniport** driver (`vbemp.sys` + `framebuf.dll`), a generic
driver built on the VESA BIOS Extensions (VBE) interface. It works wherever the VM exposes a
VBE-compatible video BIOS, which covers VMware Workstation's and VirtualBox's default virtual
video adapters — no VMware-specific SVGA driver is needed.

### Driver files

Located on the disc at `Drivers\Graphics\NT35X`:

- `OEMSETUP.INF` — the setup script Control Panel reads to install the driver.
- `vbemp.sys` — the miniport driver.
- `framebuf.dll` — the display DLL it depends on.

The driver supports 8/15/16/24/32-bit color at 640x480, 800x600, 1024x768, and 1280x1024.

### Installation

1. Open **Control Panel** in the guest, then **Display**.
2. On the **Settings** tab, click **Change Display Type**, then **Change...** next to Adapter Type.
3. Click **Other...** (Have Disk) and browse to `Drivers\Graphics\NT35X` on the mounted disc.
4. Select the **AnaPa Corp VBE Miniport** entry matching the resolution and color depth you want
   (e.g. `AnaPa Corp VBE Miniport 1024x768x16`). Match this to a mode your VM's display actually
   supports — an unsupported mode can leave the guest with a blank or garbled screen on reboot.
5. When prompted for the source path, confirm the same `Drivers\Graphics\NT35X` folder so Setup
   can copy `vbemp.sys` and `framebuf.dll`.
6. Click **OK**/**Close** and restart the VM when prompted.

After reboot, the guest should come up at the resolution and color depth you selected.

### Notes

- If you need a different resolution or color depth later, repeat the steps above and pick a
  different option — there's no separate control panel applet for it, it's part of the driver's
  install options.
- If the screen stays blank after reboot, revert to the VGA driver (same **Change Display Type**
  dialog) and try a lower resolution or color depth.

## Audio

These instructions are tested with VMWare Workstation and enable Sound Blaster compatibility for Windows NT 3.51.

### VMWare setup

1. Shut down the VM.
2. Open the VM's `.vmx` file in a text editor.
3. Add or update the following line:

   ```
   sound.virtualDev = "sb16"
   ```

4. Save the file and restart the VM.

### Windows NT 3.51 driver installation

1. Open Control Panel in the guest.
2. Go to `Drivers`, then click `Add`.
3. Choose `Creative Labs Sound Blaster 1.X, Pro, 16`.
4. If prompted, insert the Windows NT 3.51 installation disc and browse to `D:\i386` (replace `D:` with the guest CD-ROM drive letter).
5. Leave `IRQ Address` at `220` and continue.
6. Set `MPU401 IRQ Address` to `Disabled`.
7. Click `OK` and allow Windows to restart.

After reboot, audio should be available in the NT 3.51 guest.

### Notes

- These audio steps are known to work in VMWare; VirtualBox support may require a different virtual sound device.
- If audio does not appear after reboot, verify the `.vmx` file entry and the selected Sound Blaster driver in NT.

