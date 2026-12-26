# Axioo Hype 7 AMD X8 — Hackintosh EFI (macOS Tahoe 26.7.3)

A clean, tested **OpenCore 1.0.8 EFI** for the **Axioo Hype 7 AMD X8** (AMD Ryzen 7 6800H / Radeon 680M) running **macOS Tahoe 26.7.3** (Darwin 25.6.0).

![macOS Tahoe 26.7.3 on Axioo Hype 7 AMD X8](assets/desktop-tahoe.jpg)

> [!CAUTION]
> **IMPORTANT — READ BEFORE BOOTING:** All personal SMBIOS identifiers (`MLB`, `SystemSerialNumber`, `SystemUUID`, and `ROM`) in `EFI/OC/config.plist` have been replaced with generic Dortania `Sample.plist` placeholders. **You MUST generate your own unique SMBIOS using GenSMBIOS** before signing into iCloud/Apple services or using this EFI daily.

---

## 1. Hardware Specifications

| Component | Hardware | Driver / Configuration |
| :--- | :--- | :--- |
| **Laptop** | Axioo Hype 7 AMD X8 | SMBIOS `MacBookPro16,2` |
| **CPU** | AMD Ryzen 7 6800H (8C/16T, Zen 3+ Rembrandt) | AMD Vanilla + Tahoe 26.x patches, `AMDRyzenCPUPowerManagement.kext`, `SMCAMDProcessor.kext`, `ForgedInvariant.kext`, `RestrictEvents.kext` |
| **iGPU** | AMD Radeon 680M (RDNA 2, Metal 3, 2 GB VRAM) | `RembrandtGPU.kext` + `RBAMDFramebuffer.kext` ([Radeonized v2.0.1](https://github.com/FranciumOS-org/Radeonized)) |
| **Display** | 14" 1920x1200 @ 60 Hz (Innolux eDP) | Full Metal 3 acceleration + `BrightnessKeys.kext` |
| **Audio** | Conexant / Senary SN6140 (`0x14f11f87`) | SN6140-patched `AppleALC.kext` + `SimpleHDA.kext`, `alcid=21`, `AZAL -> HDEF` |
| **Wi-Fi & Bluetooth** | MediaTek MT7921 (`14c3:7961` / `0e8d:7961`) | `AirportMtkWlan.kext` + `AirportMtkBtFw.kext` + `AirportMtkBtPatcher.kext` (v2.4.3 Full Suite, `-mtkawdlforce`) |
| **Trackpad** | PixArt HID-over-I2C (`093A:0255`) | `VoodooI2C` (master) + `VoodooI2CHID` + `VoodooInput` 1.1.7, `-vi2c-force-polling` |
| **Keyboard** | Built-in PS/2 Keyboard | `VoodooPS2Controller` + `VoodooPS2Keyboard`, `ps2rst=0 ps2kbdonly=1` |
| **USB & Webcam** | 5x AMD Rembrandt XHCI + Integrated UVC Camera | `USBToolBox.kext` + `UTBMap.kext` + `XhciNudge.kext` (`xhcinudge=1`) |
| **Battery** | ACPI `BAT0` / `EC0` | `SMCBatteryManager.kext` + `ECEnabler.kext` + laptop-safe `SSDT-EC.aml` |
| **macOS Target** | **macOS Tahoe 26.7.3** (Build `25G342`) | OpenCore `1.0.8` |

---

## 2. Feature Status

### Working
- **Full Metal 3 GPU Acceleration (2 GB VRAM)** via [Radeonized v2.0.1](https://github.com/FranciumOS-org/Radeonized) (`RembrandtGPU.kext` + `RBAMDFramebuffer.kext`) — includes PAT write-combining speed fix, hardware mouse cursor, OpenGL fix, and auto panel refresh rate detection
- **Native Wi-Fi 6, Bluetooth Continuity & AirDrop (`awdl0`)** on MediaTek MT7921 (works through the native macOS menu & Settings via AirportMtkWlan v2.4.3 Full Suite + `-mtkawdlforce`)
- **Audio & Microphone** (internal speakers, 3.5 mm headphone jack, internal mic) with proper volume slider & 0% mute (`alcid=21`)
- **Battery Percentage & Power Source Reporting** (`SMCBatteryManager` + `ECEnabler`)
- **Trackpad Multi-Touch Gestures** (including two finger secondary click) & **Built-in Keyboard + Brightness Hotkeys**
- **Lag-Free USB Ports** with proper Internal (`255`) Bluetooth mapping and no 60s busy timeouts (`UTBMap.kext` + `XhciNudge.kext`)
- **Integrated Webcam (UVC)**
- **macOS TCC Privacy Prompts** (Microphone / Camera / Screen Recording work normally via `AMFIPass.kext` v1.4.1 + `-amfipassbeta`, replacing `amfi=0x80`)
- **Accurate `AMD Ryzen 7 6800H` CPU Name** in *About This Mac* (`RestrictEvents.kext`)

### Known Issues
- **Direct HDMI Output Unsupported (USB-C / DP Experimental):** Built-in HDMI ports wired directly to the laptop are not supported by Radeonized. Radeonized v2.0.1 enables experimental USB-C / DisplayPort external display output (720p/1080p up to 100 Hz) by default; disable with `-rbgpunoextdisp` if needed. **Workaround for HDMI:** Use a **USB-to-HDMI DisplayLink adapter** with the *DisplayLink Manager* app.
- **S0ix Modern Standby / System Sleep Unstable:** AMD Ryzen mobile S0ix sleep/wake is unreliable on macOS. **Workaround:** Disable system sleep and use **Display Sleep** only (see Post-Install below).

---

## 3. Minimum EFI Requirements to Boot into macOS Recovery

All of the ACPI tables and kexts below are already included in this repository's `EFI/OC/`, or can be generated from scratch using **SSDTTime** if you are building/customizing your own EFI for **AMD Rembrandt (Ryzen 7 6800H / 7735H)** on **macOS Tahoe 26.7.3**:

### 1. Required ACPI SSDTs (Generated via SSDTTime)
- **`SSDT-PLUG-ALT.aml`**: Required for CPU power management / processor enumeration on AMD Rembrandt boards.
- **`SSDT-USBX.aml`**: Provides USB power properties for macOS.
- **`SSDT-EC.aml`**: Creates a laptop-safe dummy Embedded Controller required for macOS to boot (without disabling the real `EC0` device needed for battery reporting).
- **`SSDT-XOSI.aml`** *(paired with the `_OSI` to `XOSI` ACPI patch)*: Enables I2C touchpad detection in macOS Recovery and Desktop.

### 2. Required Kexts for Recovery Boot
- **`Lilu.kext` & `VirtualSMC.kext`**: Core patching engine and SMC emulator required to boot macOS.
- **`VoodooI2C.kext` + `VoodooI2CHID.kext`**: Enables the PixArt I2C touchpad during Recovery and Desktop.
- **`VoodooPS2Controller.kext`**: Enables the built-in laptop keyboard during Recovery and Desktop.
- **`USBToolBox.kext` + `UTBMap.kext`**: Required USB port mapping for booting into the installer *(once booted into macOS, mapping with `USBMap.kext` is recommended for finer post-install port tuning)*.

---

## 4. Step-by-Step Installation Guide

### Step 1: BIOS Settings
Enter BIOS (`F2` / `Del` on power-on) and configure:
- **Secure Boot:** `Disabled`
- **Fast Boot:** `Disabled`
- **UMA Frame Buffer Size (iGPU VRAM):** Set to **`2 GB`** or **`4 GB`** (if exposed in BIOS/AMD CBS)
- **SATA / NVMe Mode:** `AHCI`

### Step 2: Create the USB Installer
1. Use a USB flash drive of at least **16 GB** (or **32 GB** for a full offline installer).
2. Format it as **GPT (GUID Partition Map)** with a **FAT32** partition (e.g., labeled `OPENCORE`).
3. Download the **macOS Tahoe 26.7.3** recovery image via [`macrecovery.py`](https://github.com/acidanthera/OpenCorePkg/tree/master/Utilities/macrecovery) (`com.apple.recovery.boot/`) — or build an offline installer with [`gibMacOS`](https://github.com/corpnewt/gibMacOS) + [`UnPlugged`](https://github.com/corpnewt/UnPlugged) (recommended to avoid download drops).
4. Copy the entire **`EFI`** folder from this repository to the root of your FAT32 USB partition (`OPENCORE/EFI`).

### Step 3: Generate Your Own SMBIOS (Mandatory)
1. Download and run [**GenSMBIOS**](https://github.com/corpnewt/GenSMBIOS).
2. Choose **Generate SMBIOS** and enter:
   ```text
   MacBookPro16,2
   ```
3. Open `EFI/OC/config.plist` in **ProperTree** or **OCAT**, navigate to `PlatformInfo -> Generic`, and replace the placeholders with your generated values:
   - `MLB`
   - `SystemSerialNumber`
   - `SystemUUID`
   - `ROM` (6-byte hex MAC address, e.g. `AABBCCDDEEFF`)
4. Keep `SystemProductName` as **`MacBookPro16,2`** and `ProcessorType` as **`3841`**.
5. *(First-time install only)*: Temporarily disable **`RembrandtGPU.kext`** (`Enabled = false` under `Kernel -> Add`) during installation and your first desktop login to prevent a WindowServer login loop before `RBAMDFramebuffer.kext` is installed in `/Library/Extensions/`. You may also temporarily add `-v` to `boot-args` for verbose troubleshooting.

### Step 4: Install macOS Tahoe
1. Boot from your `OPENCORE` USB via the BIOS Boot Menu (`F7` / `F11` / `F12`).
2. At the OpenCore Picker, press **Spacebar** and run **Reset NVRAM** once.
3. Select the macOS Tahoe Recovery / Installer entry.
4. Open **Disk Utility** -> **View -> Show All Devices** -> erase/format your target partition or SSD (at least 80–100 GB) as **APFS** with **GUID Partition Map**.
5. Quit Disk Utility, launch **Install macOS Tahoe** (or `UnPlugged.command`), and follow the installer until you reach the macOS Desktop.

---

## 5. Post-Install Guide

### 1. Enable Radeon 680M Metal 3 Acceleration (Radeonized)
Once logged into the macOS Desktop:
1. Download **`Radeonized-0.1.1.zip`** from [FranciumOS-org/Radeonized](https://github.com/FranciumOS-org/Radeonized/releases) and unzip it.
2. Install `RBAMDFramebuffer.kext` into `/Library/Extensions/` via Terminal:
   ```bash
   sudo cp -R /path/to/RBAMDFramebuffer.kext /Library/Extensions/
   sudo chown -R root:wheel /Library/Extensions/RBAMDFramebuffer.kext
   sudo chmod -R 755 /Library/Extensions/RBAMDFramebuffer.kext
   sudo kmutil install --update-all --check-rebuild
   ```
3. If macOS prompts in **System Settings -> Privacy & Security** to approve the system extension, click **Allow** and wait for the Auxiliary Kernel Collection rebuild to finish.
4. Re-enable **`RembrandtGPU.kext`** (`Enabled = true`) in `EFI/OC/config.plist` and reboot.
5. Verify Metal 3 acceleration in *About This Mac* (**AMD Radeon 680M 2048 MB**) or in Terminal:
   ```bash
   ioreg -rl -c RembrandtGPUPeer
   ```

### 2. Disable System Sleep (Required for AMD S0ix Stability)
Run these commands in **Terminal** to disable unstable system sleep while keeping automatic Display Sleep:

```bash
sudo pmset -a sleep 0
sudo pmset -a hibernatemode 0
sudo pmset -a standby 0
sudo pmset -a autopoweroff 0
sudo pmset -a powernap 0
sudo pmset -a proximitywake 0
sudo pmset -b displaysleep 5
sudo pmset -c displaysleep 10
```

*(Optional, if macOS still attempts to sleep on lid close/idle)*:
```bash
sudo pmset -a disablesleep 1
```

### 3. Performance & App Tips
- **Smoother Tahoe Finder UI:** Open **System Settings -> Accessibility -> Display** and enable **Reduce transparency** to keep Finder and window compositing snappy.
- **Google Chrome (No Glitches / Smooth Scrolling):**
  1. Go to **Settings -> Performance** and **disable Energy Saver**.
  2. Open `chrome://flags`:
     - **Disable** `Skia Graphite` (`#skia-graphite` -> Disabled)
     - **Enable** `Override software rendering list` (`#ignore-gpu-blocklist` -> Enabled)
  3. Relaunch Chrome.
- **Microsoft Teams:**
  - Install using the **official `.pkg` installer** from Microsoft.
  - **DO NOT** run `amdfriend` or manually re-sign `Microsoft Teams.app` — doing so breaks its code signature and causes crashes/TCC permission failures.

### 4. Migrating `EFI/OC` to Your Internal SSD (Safe for Windows/Linux Dual-Boot)
To boot macOS without keeping the USB flash drive plugged in:
1. Mount your internal SSD's **EFI System Partition (ESP)** (using `MountEFI` on macOS or `udisksctl mount` on Linux).
2. Copy **ONLY the `EFI/OC` folder** into `<ESP>/EFI/OC`.
   - **DO NOT** delete or overwrite `EFI/Microsoft`, `EFI/BOOT`, or any Linux bootloader folders (`EFI/systemd`, `EFI/grub`, `EFI/arch`).
3. Register an `OpenCore` UEFI boot entry:
   - **From Linux (adjust `--disk` and `--part` to match your ESP from `lsblk`):**
     ```bash
     sudo efibootmgr --create --disk /dev/nvme0n1 --part 3 --label "OpenCore" --loader '\EFI\OC\OpenCore.efi'
     ```
   - **From Windows:** Use **EasyUEFI** or **Bootice** to create a UEFI boot entry pointing to `\EFI\OC\OpenCore.efi`.
4. Reboot, unplug the USB drive, and select **OpenCore** from your BIOS Boot Menu.

---

## 6. Troubleshooting & Installation Roadblocks

Below are the exact boot and installer issues encountered on the **Axioo Hype 7 AMD X8 (Ryzen 7 6800H / Rembrandt)** with **macOS Tahoe 26.7.3** and how they are solved in this EFI:

### 1. Stuck at `#[EB|LOG:EXITBS:START]` on Boot
- **Cause:** AMD Rembrandt memory map requires MMIO devirtualization during `ExitBootServices`.
- **Fix:** Enable **`DevirtualiseMmio`** (`<true/>`) and **`SetupVirtualMap`** (`<true/>`) under **`Booter -> Quirks`** in `EFI/OC/config.plist` (already enabled in this repo, along with `ProvideMaxSlide = 128` to prevent intermittent KASLR slide collisions).

### 2. Trackpad Not Working in macOS Recovery / Installer
- **Cause:** Without proper ACPI device routing and USB mapping, the I2C touchpad fails to initialize in Recovery.
- **Fix:**
  - Generate and load the required ACPI SSDTs via **SSDTTime**: `SSDT-PLUG-ALT`, `SSDT-USBX`, `SSDT-EC`, and `SSDT-XOSI` (along with the `_OSI` to `XOSI` ACPI patch).
  - Pair them with `VoodooI2C.kext` (+ `VoodooI2CHID.kext` and `-vi2c-force-polling`), `VoodooPS2Controller.kext`, and `USBToolBox.kext` + `UTBMap.kext` (already configured in this EFI; after reaching macOS, you can further refine USB mapping with `USBMap` / `USBToolBox`).

### 3. Installer Stuck / Crashing at *"About 12 minutes remaining"*
- **Cause:** Once `DevirtualiseMmio` is enabled, macOS attempts to write NVRAM variables during the *"12 minutes remaining"* stage (and during shutdown/restart). Without `MmioWhitelist` protection, it touches reserved chipset/APIC physical flash memory addresses (`0xFD000000`, `0xFEE00000`, `0xFEE01000`), causing the installer to hang/crash or triggering a shutdown page fault.
- **Fix:** Protect those physical MMIO regions by finding their exact addresses in your OpenCore debug log (`opencore-YYYY-MM-DD-HHMMSS.txt` — look for `OCABC: MMIO devirt` entries) and adding them under **`Booter -> MmioWhitelist`** in `EFI/OC/config.plist` (already configured in this repo for BIOS 1.02):
  ```xml
  <key>MmioWhitelist</key>
  <array>
      <dict>
          <key>Address</key>
          <integer>4244635648</integer> <!-- 0xFD000000 (verify in your OC debug log) -->
          <key>Comment</key>
          <string>AMD Chipset MMIO 0xFD000000</string>
          <key>Enabled</key>
          <true/>
      </dict>
      <dict>
          <key>Address</key>
          <integer>4276092928</integer> <!-- 0xFEE00000 (verify in your OC debug log) -->
          <key>Comment</key>
          <string>AMD Local APIC 0xFEE00000</string>
          <key>Enabled</key>
          <true/>
      </dict>
      <dict>
          <key>Address</key>
          <integer>4276097024</integer> <!-- 0xFEE01000 (verify in your OC debug log) -->
          <key>Comment</key>
          <string>AMD System Reserved 0xFEE01000</string>
          <key>Enabled</key>
          <true/>
      </dict>
  </array>
  ```

---

## 7. Credits

Big thanks to the open-source Hackintosh community projects that made this possible:
- **[Acidanthera](https://github.com/acidanthera)** — OpenCore, Lilu, VirtualSMC, SMCBatteryManager, AppleALC, RestrictEvents, BrightnessKeys, VoodooPS2, VoodooInput
- **[FranciumOS-org / Radeonized](https://github.com/FranciumOS-org/Radeonized) & [NootInc / ChefKissInc](https://github.com/ChefKissInc)** — `RembrandtGPU.kext`, `RBAMDFramebuffer.kext`, and `ForgedInvariant.kext`
- **[AMD OS X](https://github.com/AMD-OSX/AMD_Vanilla)** — AMD Vanilla Kernel Patches
- **[Dortania](https://dortania.github.io/OpenCore-Install-Guide/)** — OpenCore Install Guide, `AMFIPass.kext`, and documentation
- **[Arxusion](https://github.com/Arxusion/AirportMtkWlan)** — `AirportMtkWlan` & `AirportMtkBt` (MediaTek MT7921/MT7922)
- **[laobamac](https://github.com/laobamac/SimpleHDA)** — `SimpleHDA.kext` & macOS Tahoe 26.4+ kernel patches
- **[VoodooI2C Team](https://github.com/VoodooI2C/VoodooI2C)** — `VoodooI2C` & `VoodooI2CHID`
- **[USBToolBox](https://github.com/USBToolBox)** — `USBToolBox.kext` & USB mapping utility
- **[averycblack / 1Revenger1](https://github.com/averycblack/ECEnabler)** — `ECEnabler.kext`
- **[QiRanChenk](https://github.com/QiRanChenk/MECHREVO-WUJIE15XA-8745HS-Hackintosh)** — SN6140-patched `AppleALC.kext`
- **[bbbbrt](https://github.com/bbbbrt/mechrevo-wujie14pro-7840hs-780m-hackintosh-efi)** — `XhciNudge.kext`
