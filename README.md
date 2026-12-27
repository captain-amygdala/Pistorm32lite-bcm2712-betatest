# PiStorm32-lite — Raspberry Pi 5 / Compute Module 5 (BCM2712) Beta Test Package

Welcome to the **PiStorm32-lite Raspberry Pi 5 / CM5 (BCM2712)** Beta Test Package!

This repository contains all **live-hardware-verified** binaries and step-by-step instructions to run **Emu68** on a **Raspberry Pi 5** (C0 and D0 stepping) or **Compute Module 5 / CM5 Lite** with **PiStorm32-lite**, including:

- **Emu68 BCM2712 Kernel** (`Emu68-pistorm5.gz` — `v1.1.0-beta.2` + CM5 Wi-Fi antenna switch & SDCD_N override, built-in PiStorm32-lite FPGA bitstream)
- **VideoCore VII HDMI RTG** (`VideoCore.card` / `VideoCore5.card 2.0` — unified VC4/VC6/VC7 driver with Mitchell-Netravali scaling & hardware GIC-400 VSync IRQ @ 60 Hz)
- **VideoCore VII 3D Acceleration** (`ogles3.library` + `ogles2.library` + `v3dglslc3` — OpenGL ES 3.1 / 2.0)
- **Onboard Gigabit Ethernet** (`rp1eth.device 2.9` — up to ~945 Mbit/s with lwIP/netdev, ~140–270 Mbit/s with Roadshow SANA-II)
- **Onboard Dual-Band WiFi** (`wifipi.device 0.4` + `WiFiCTL` + Broadcom/Cypress firmware — unified Pi 3/4/5, 2.4 GHz & 5 GHz, `country=` parser, keep-awake fix)
- **USB 3.0 / 2.0 Host** (`xhci.device 6.4` — onboard RP1 USB ports for Poseidon)
- **USB-C OTG Host + Glitch-Free USB Audio** (`dwc2usb.device 0.14` — LemaruX v0.14 + BCM2712 GIC-400 IRQ & C3-paced split-transaction support, half CPU load on 1 ms HID devices, 256 KB bulk transfers)
- **PCIe NVMe SSD** (`nvme.device 1.7` + `bcmpcie.library 2.6` + `openpci.library 45.13` + `gic400.library 1.11` in ROM + `nvmeadm` / `nvmeinfo`)
- **Pi 5 / CM5 Thermal Fan Control** (`BCM2712Fan 1.0` — automatic PWM temperature ramp)

> **Important:** This is a **beta test** release. Please back up your AmigaOS partitions before installing or upgrading!

> **Required — Pi 5 / CM5 Bootloader EEPROM >= 2025-01:** Brand-new Pi 5 and CM5 boards often ship with an older factory bootloader EEPROM (e.g. September 2024) that lacks the **RP1 PIO firmware** required by the PiStorm32-lite split-bus driver. If your EEPROM is too old, Emu68 will display a large red **`!! PI 5 / CM5 EEPROM TOO OLD !!`** banner on the splash screen and halt. Update the EEPROM once using **Raspberry Pi Imager** (*Choose OS → Misc utility images → Bootloader (Pi 5 family) → SD Card Boot*) or under Raspberry Pi OS / Ubuntu with `sudo rpi-eeprom-update -a && sudo reboot`.

> [!CAUTION]
> **POWER SUPPLY (PSU) & COOLING ARE ESSENTIAL — READ THIS FIRST!**
>
> A **strong, low-resistance Amiga power supply** and **proper cooling** are **mandatory** for Pi 5 / CM5 (BCM2712 + RP1). A Pi 5 / CM5 draws much higher current spikes than a Pi 3/4 — and **hot silicon draws up to 40–50% more current** due to thermal leakage. **Weak PSUs or high-resistance power cables are the #1 cause of boot failures and mysterious crashes!**
> - **Typical weak-PSU symptoms (often mistaken for software/HDMI bugs):**
>   - Amiga RGB shows **green → yellow screen and dies** on cold boot — or boots only when the HDMI monitor is turned off at power-on.
>   - **Sudden black HDMI screen** while **only the 5V LED on the CM4-to-CM5 adapter board stays lit** → the **CM5 has shut itself down due to undervoltage (DA9091 PMIC UVLO protection)**.
>   - Random freezes, unstable HDMI, or USB/NVMe dropouts under load.
> - **Do not trust a PSU label or a multimeter measured *at the PSU*:** Voltage drops across the power cable, power switch, Amiga mainboard traces, and edge connector under load (Ohm's law!). Always check the **actual voltage arriving at the Pi 5 / CM5 PMIC** directly under AmigaOS using **`C:Pi5Diag`** (`EXT5V_V`).
> - **Avoid converted PC ATX power supplies (potentially dangerous on an Amiga!):** PC ATX PSUs are engineered around **12V** as their main rail (built for high-wattage PC GPUs/CPUs, with the primary regulation feedback loop on 12V and 5V treated as a secondary/auxiliary rail). An Amiga loads **5V** heavily while drawing almost nothing on **12V** — on many (especially cheap or flashy "1000W RGB") ATX PSUs this causes severe cross-load issues: the **5V rail sags** under load while **12V drifts out of spec** (risking damage to Amiga hardware), and high-amp ATX rails offer poor fault protection for thin Amiga traces. Use a **quality PSU built specifically for 5V-primary Amiga loads** instead.
> - **Built-in ACT LED Warning Blink Codes** (visible even if the screen goes black):
>   - **Off when idle, lit on SD access:** Normal operation
>   - **Fast 10 Hz strobe (wild rapid blinking):** **Undervoltage throttling active** — 5V rail at the Pi 5 / CM5 is sagging under load!
>   - **Double-blink every second (2× short flash, pause):** **Thermal throttling active** (≥ 80 °C) — improve cooling!

---

## Package Contents

```text
Pistorm32lite-bcm2712-betatest/
├── README.md                              This installation & user guide
├── sd_card/                               Copy ALL files here to your FAT32 boot partition
│   ├── Emu68-pistorm5.gz                  Emu68 BCM2712 kernel (built-in PiStorm32-lite firmware)
│   ├── config.txt                         Ready-to-use Raspberry Pi 5 / CM5 boot configuration
│   ├── cmdline.txt                        Default Emu68 kernel command line
│   ├── bcm2712-rpi-5-b.dtb                Device Tree Blob — Pi 5 (C0 stepping)
│   ├── bcm2712d0-rpi-5-b.dtb              Device Tree Blob — Pi 5 (D0 stepping)
│   ├── bcm2712-rpi-cm5-cm5io.dtb          Device Tree Blob — CM5 (eMMC)
│   ├── bcm2712-rpi-cm5l-cm5io.dtb         Device Tree Blob — CM5 Lite (microSD)
│   └── overlays/
│       ├── emu68.dtbo                     Optional Emu68 overlay (e.g. `dtoverlay=emu68,ppc_enable` for PowerPC JIT)
│       ├── vc5-hdmi.dtbo                  Optional HDMI0 resolution override overlay (EDID override)
│       └── videocore.dtbo                 Optional RTG VRAM size overlay (e.g. `dtoverlay=videocore,mem=64`)
└── amiga/                                 AmigaOS 3.x drivers (mirrors your SYS: drawer layout)
    ├── Tools/
    │   ├── VC5Diag                        HDMI/DVI & Picasso96 diagnostic tool (double-click or Shell)
    │   └── VC5Diag.info                   Workbench icon for VC5Diag
    ├── C/
    │   ├── BCM2712Fan                     Automatic Pi 5 / CM5 active cooler PWM fan control
    │   ├── DhryPPC                        Dhrystone 2.1 benchmark: 68k JIT (Core 0) vs. PowerPC JIT (Core 3)
    │   ├── Pi5Diag                        Live PMIC voltage/current (EXT5V/HDMI_V), throttle & HDMI register tool
    │   ├── WiFiCTL                        WiFi scanner & WPA/WPA2 connection manager
    │   ├── nvmeadm                        NVMe drive info, SMART health & management tool
    │   └── nvmeinfo                       Quick PCIe NVMe controller summary tool
    ├── S/
    │   └── wpa_supplicant.conf.example    Example WiFi config (copy to S:wpa_supplicant.conf)
    ├── L/
    │   └── pfs3aio                        PFS3 All-In-One 20.0 filesystem (for NVMe / large disks)
    ├── Libs/
    │   ├── Picasso96/
    │   │   ├── VideoCore.card             Unified RTG driver v2.0 (VC4/VC6/VC7, GIC-400 VSync IRQ)
    │   │   └── VideoCore5.card            Drop-in copy of VideoCore.card v2.0 for existing VideoCore5 monitors
    │   ├── bcmpcie.library                BCM2712 PCIe root complex library v2.6 (Gen2 & Gen3)
    │   ├── gic400.library                 BCM2712 interrupt controller library v1.10
    │   ├── openpci.library                OpenPCI compatibility wrapper v45.13
    │   ├── ogles3.library                 OpenGL ES 3.1 / 2.0 library for VideoCore VII (V3D 7.1)
    │   ├── ogles2.library                 Zero-overhead ogles2.library -> ogles3.library forwarder
    │   └── v3dglslc3                      Native m68k GLSL shader compiler for V3D 7.1
    ├── Storage/
    │   └── DOSDrivers/
    │       └── NVME0.example              Example PFS3AIO mountlist for NVMe SSD (inactive until copied to DEVS:DOSDrivers/NVME0)
    └── Devs/
        ├── Monitors/
        │   └── VideoCore5.info            Monitor icon & tooltypes (copy your P96 monitor stub as VideoCore5)
        ├── Firmware/                      Broadcom/Cypress WiFi firmware for wifipi.device
        ├── NetInterfaces/
        │   ├── RP1ETH                     Roadshow DHCP config for rp1eth.device
        │   └── WIFIPI                     Roadshow DHCP config for wifipi.device
        ├── Networks/
        │   ├── rp1eth.device              Onboard RP1 Gigabit Ethernet driver v2.9
        │   └── wifipi.device              Onboard WiFi driver (2.4 GHz & 5 GHz)
        ├── USBHardware/
        │   ├── xhci.device                RP1 USB 3.0 / 2.0 host driver v6.4 (Poseidon)
        │   └── dwc2usb.device             USB-C OTG host driver v0.12 (Poseidon, USB Audio)
        ├── Picasso96Settings.p96v2.example Pre-configured P96 2.x modes (1080p/720p/1280x1024)
        └── nvme.device                    NVMe SSD block driver v1.7
```

---

## Step 1: Prepare the microSD Card (or CM5 eMMC)

Unlike Raspberry Pi 3/4, the **Raspberry Pi 5 and CM5 boot directly from their onboard EEPROM** — legacy Pi 3/4 firmware files (`start4.elf`, `fixup4.dat`) are **not** needed.

1. Format the **first partition** of your microSD card (or CM5 eMMC) as **FAT32** (256 MB – 1 GB is plenty).
2. Copy **all files** from `sd_card/` directly into the root of that FAT32 partition:
   - `Emu68-pistorm5.gz`
   - `config.txt`
   - `cmdline.txt`
   - All four `bcm2712-*.dtb` files *(the Pi 5 / CM5 EEPROM automatically picks the exact DTB for your board and silicon revision)*
3. Copy your legally owned Amiga Kickstart ROM (e.g. **Kickstart 3.1** or **3.2.x**, 512 KB) to the root of the FAT32 partition and name it **`kick.rom`**.
   - *Want to boot from your Amiga's physical ROM chips instead?* Simply delete or comment out (`#`) the `initramfs kick.rom` line in `config.txt`.
4. Your AmigaOS hard-disk partition (`0x76` / RDB) stays on the second partition of the SD card / eMMC as usual.

---

## Step 2: Install the AmigaOS 3.x Drivers

Once your Amiga boots into Workbench, copy the files from `amiga/` into the matching drawers on your `SYS:` partition.

### Quick Copy Table

| From (`amiga/...`) | Copy To on AmigaOS | What It Does |
| :--- | :--- | :--- |
| `Libs/Picasso96/VideoCore5.card` | `LIBS:Picasso96/` | Pi 5 (C0/D0) & CM5 HDMI RTG graphics driver |
| `Devs/Monitors/VideoCore5` (+ `.info`) | `DEVS:Monitors/` | Picasso96 monitor icon & driver |
| `Libs/bcmpcie.library` | `LIBS:` | PCIe controller library (needed by NVMe) |
| `Libs/gic400.library` | `LIBS:` | Interrupt controller library (needed by PCIe, USB, NVMe) |
| `Libs/openpci.library` | `LIBS:` | OpenPCI compatibility library |
| `Libs/ogles3.library` | `LIBS:` | VideoCore VII OpenGL ES 3.1 / 2.0 3D driver |
| `Libs/ogles2.library` | `LIBS:` | `ogles2.library` forwarder for existing GLES2 apps |
| `Libs/v3dglslc3` | `LIBS:` | GLSL shader compiler (remember `Protect LIBS:v3dglslc3 +e`!) |
| `Devs/Networks/rp1eth.device` | `DEVS:Networks/` | Onboard Gigabit Ethernet driver |
| `Devs/Networks/wifipi.device` | `DEVS:Networks/` | Onboard WiFi driver |
| `Devs/NetInterfaces/RP1ETH`, `WIFIPI` | `DEVS:NetInterfaces/` | Roadshow DHCP interface configs |
| `Devs/Firmware/*` | `DEVS:Firmware/` | WiFi chip firmware files |
| `Devs/USBHardware/xhci.device` | `DEVS:USBHardware/` | Onboard USB 3.0 / 2.0 ports (Poseidon) |
| `Devs/USBHardware/dwc2usb.device` | `DEVS:USBHardware/` | USB-C OTG port & USB Audio (Poseidon) |
| `Devs/nvme.device` | `DEVS:` | PCIe NVMe SSD driver |
| `L/pfs3aio` | `L:` | PFS3 All-In-One 20.0 filesystem |
| `C/BCM2712Fan`, `DhryPPC`, `WiFiCTL`, `nvmeadm`, `nvmeinfo` | `C:` | Utilities (remember `Protect C:<name> +e`!) |
| `Tools/VC5Diag` (+ `.info`) | `SYS:Tools/` | HDMI/DVI & Picasso96 diagnostic tool (double-click from Workbench!) |

> **Tip:** If you copy the files from a PC/Mac onto FAT32 or via archive, make sure executable files in `C:`, `SYS:Tools/VC5Diag`, and `LIBS:v3dglslc3` have the AmigaOS execute (`+e`) flag set:
> ```amiga
> Protect C:WiFiCTL +e
> Protect C:BCM2712Fan +e
> Protect C:nvmeadm +e
> Protect C:nvmeinfo +e
> Protect SYS:Tools/VC5Diag +e
> Protect LIBS:v3dglslc3 +e
> ```

---

## Feature Setup Guides

### 1. HDMI RTG Display (`VideoCore5.card 1.2` — Picasso96 2.x & 3.x)

- **Prerequisite:** **Picasso96** (either **P96 3.x** from iComp or the free **P96 2.0** from Aminet) must be installed (`LIBS:Picasso96/rtg.library`, `emulation.library`, etc.).
- Copy `amiga/Libs/Picasso96/VideoCore5.card` to `LIBS:Picasso96/` and `amiga/Devs/Monitors/VideoCore5.info` to `DEVS:Monitors/`.
- Create the monitor executable by copying any existing P96 monitor file from **your own** P96 installation:
  ```amiga
  Copy DEVS:Monitors/Picasso96 DEVS:Monitors/VideoCore5
  ; (or Copy DEVS:Monitors/uaegfx DEVS:Monitors/VideoCore5  — or PicassoIV / VideoCore)
  ```
- Reboot your Amiga, open **Prefs → ScreenMode**, and choose a `VideoCore5` resolution (e.g. `1920x1080` or `1280x720`, 32-bit BGRA).

#### Using Free Picasso96 2.x (Aminet `driver/video/Picasso96.lha`)

`VideoCore5.card 1.2` automatically detects **Picasso96 2.x** (`rtg.library v40.x`) and switches to legacy `uaegfx` BoardID compatibility — no special ToolTypes required!

1. Install **Picasso96 2.0** from Aminet (`driver/video/Picasso96.lha`).
2. Copy `amiga/Libs/Picasso96/VideoCore5.card` → `LIBS:Picasso96/` and `amiga/Devs/Monitors/VideoCore5.info` → `DEVS:Monitors/`.
3. Copy your P96 2.x monitor file to `DEVS:Monitors/VideoCore5`:
   ```amiga
   Copy DEVS:Monitors/Picasso96 DEVS:Monitors/VideoCore5
   ; (or Copy DEVS:Monitors/uaegfx DEVS:Monitors/VideoCore5)
   ```
   *(Do **not** mix a P96 3.x monitor file with P96 2.x!)*
4. **Screen modes (ready-made, no `Picasso96Mode` needed):**
   - Copy `amiga/Devs/Picasso96Settings.p96v2.example` → `DEVS:Picasso96Settings` *(pre-configured with `1920x1080`, `1280x1024`, `1280x720`, etc. attached to `uaegfx`)*.
   - *(Or if you keep your own `DEVS:Picasso96Settings`, run `AttachSettings uaegfx` from the Picasso96 2.0 archive.)*
5. **For Full HD (`1920x1080`) on P96 2.x:**
   - Download **`Picasso96FixV2.lha`** from Aminet (`util/boot/Picasso96FixV2.lha`), copy `Picasso96FixV2` to `C:` (`Protect C:Picasso96FixV2 +e`), and add `C:Picasso96FixV2` to `S:Startup-Sequence` right after loading monitors (or in `S:User-Startup`).
6. Reboot, open **Prefs → ScreenMode**, pick your resolution (e.g. `1920x1080` or `1280x1024`, 24/32-bit), and click **Save**.
7. *Troubleshooting:* Double-click **`SYS:Tools/VC5Diag`** on Workbench — it checks P96 2.x/3.x, monitor stub, `VideoCore5.card`, and HDMI/EDID automatically.

#### Optional: Overriding Physical HDMI0 Resolution (`dtoverlay=vc5-hdmi`)

On Raspberry Pi 5 / CM5, legacy `config.txt` HDMI options (`hdmi_group`, `hdmi_mode`, `hdmi_force_hotplug`) are ignored by the Pi 5 EEPROM bootloader. By default, Emu68 uses the native resolution reported by your monitor's EDID on **HDMI0**.

If your monitor/TV/capture card reports an unwanted EDID mode (e.g. 4K@30 or a quirky aspect ratio) or you want to force a specific physical HDMI0 resolution, make sure `overlays/vc5-hdmi.dtbo` is copied to your FAT32 boot partition and add one line to `config.txt`:

```ini
# Force 1280x720@60 (HDMI):
dtoverlay=vc5-hdmi,width=1280,height=720,refresh=60

# Force 1280x1024@50 in pure DVI mode (for DVI monitors / HDMI-to-DVI adapters):
dtoverlay=vc5-hdmi,width=1280,height=1024,refresh=50,dvi=1

# Keep monitor's EDID resolution, but force pure DVI mode (no HDMI InfoFrames/audio packets):
dtoverlay=vc5-hdmi,dvi=1
```

- `VideoCore5.card` automatically detects the active physical HDMI0 resolution and scales all Picasso96 modes onto it (just like Pi 4 RTG — no Amiga-side changes required).
- **Works even without HPD / EDID (cheap HDMI switches):** When `width` and `height` are set, Emu68 brings up the BCM2712 HDMI0 PHY, CSC, PixelValve, and HVS Channel 0 from scratch even if the monitor/switch did not assert HPD at boot (Pi 5 replacement for `hdmi_force_hotplug=1`).
- **Supported & live-verified HDMI0/DVI modes (all 13 resolutions in both 50 Hz & 60 Hz = 26 modes):**
  - **4:3 / 5:4:** `640x480@50/60`, `800x600@50/60`, `1024x768@50/60`, `1280x1024@50/60`
  - **HD-Ready / 16:9:** `1280x720@50/60`, `1360x768@50/60`, `1366x768@50/60`, `1600x900@50/60`, `1920x1080@50/60`
  - **16:10:** `1280x800@50/60`, `1440x900@50/60`, `1680x1050@50/60`, `1920x1200@50/60`
- *Note:* If you force a small physical HDMI0 output like `640x480` or `800x600`, make sure your Picasso96 Workbench ScreenMode is at most 2× larger (e.g. `640x480` or `800x600` instead of `1920x1080`), as the BCM2712 HVS hardware scaler supports up to 2× downscaling.

---

### 2. 3D Acceleration — OpenGL ES 3.1 / 2.0 (`ogles3.library` + `ogles2.library` + `v3dglslc3`)

1. Copy `ogles3.library`, `ogles2.library`, and `v3dglslc3` into `LIBS:`.
2. Set the execute bit on the shader compiler:
   ```amiga
   Protect LIBS:v3dglslc3 +e
   ```
3. Create a shader cache drawer on a fast partition (e.g. `Work:` or your NVMe SSD) and add the assign to `S:User-Startup`:
   ```amiga
   MakeDir Work:ogles3_cache
   Assign OGLES3Cache: Work:ogles3_cache
   ```
4. **First launch:** The first time you start a 3D game/demo (such as *Quake III Arena*, *Doom 3*, or *glmark2*), `LIBS:v3dglslc3` compiles its GLSL shaders natively on the 68k CPU and caches them in `OGLES3Cache:`. Subsequent launches load instantly!
5. **`ogles2.library` apps:** The included 624-byte `LIBS:ogles2.library` forwards directly to `ogles3.library` with zero overhead, so existing `ogles2` titles work out of the box.

---

### 3. Networking Overview — SANA-II & `netdev` (Unified Dual-Mode Drivers)

Both **`rp1eth.device 2.9`** (Gigabit Ethernet) and **`wifipi.device 0.4.1`** (WiFi) are **unified dual-mode drivers** — a single binary automatically supports **both** AmigaOS networking ABIs with no separate builds required:

| TCP/IP Stack | Driver Mode Used | Typical Throughput (`rp1eth.device`) | Notes |
| :--- | :--- | :--- | :--- |
| **Roadshow**, **AmiTCP**, **MiamiDX** | **SANA-II v2** (automatic) | ~140 Mbit/s TX / ~265 Mbit/s RX | Standard plug-and-play AmigaOS TCP/IP stacks |
| **lwIP `bsdsocket.library`** (zero-copy) | **`netdev` v1** (automatic) | **~945 Mbit/s TX / ~940 Mbit/s RX** | Direct zero-copy ring API for full Gigabit line rate |

Simply install `DEVS:Networks/rp1eth.device` and/or `DEVS:Networks/wifipi.device` once — the driver detects automatically whether your TCP/IP stack opens it via **SANA-II** or **`netdev`**.

#### Wired Gigabit Ethernet (`rp1eth.device 2.9`)

- Copy `Devs/Networks/rp1eth.device` to `DEVS:Networks/` and `Devs/NetInterfaces/RP1ETH` to `DEVS:NetInterfaces/`.
- With **Roadshow**, DHCP starts automatically on reboot (or manually from the Shell via `AddNetInterface DEVS:NetInterfaces/RP1ETH`).
- With **lwIP (`bsdsocket.library`)**, point your lwIP interface config to `DEVS:Networks/rp1eth.device` Unit `0` — `netdev` zero-copy mode engages automatically.
- **What's fixed in Beta v2.9:** Eliminates the Gigabit TX stall under sustained load and maintains zero dropped packets in both SANA-II and `netdev` modes.

---

### 4. Onboard WiFi (`wifipi.device 0.4.1` + `WiFiCTL` + `wpa_supplicant.conf`)

1. Copy the WiFi files to your AmigaOS partition:
   - `Devs/Networks/wifipi.device` → `DEVS:Networks/`
   - `Devs/NetInterfaces/WIFIPI` → `DEVS:NetInterfaces/`
   - All files in `Devs/Firmware/` → `DEVS:Firmware/`
   - `C/WiFiCTL` → `C:` *(run `Protect C:WiFiCTL +e`)*
2. Copy `S/wpa_supplicant.conf.example` to **`S:wpa_supplicant.conf`** and edit it for your region and router.

#### Configuring `S:wpa_supplicant.conf` & Country Code (`country=`)

```ini
country=DE

network={
    ssid="MyWiFiNetwork"
    psk="MySecretPassword"
    priority=10
}
```

- **`country=XX` (Important!):** Set this to your **2-letter ISO 3166-1 alpha-2 country code** (for example `DE`, `US`, `GB`, `AT`, `CH`, `FR`, `NL`, `IT`, `ES`, `SE`, `PL`, `CA`, `AU`, `JP`).
  - `wifipi.device` reads `country=` from `S:wpa_supplicant.conf` when initializing the WiFi chip to load the matching Broadcom/Cypress regulatory domain (CLM).
  - **Why this matters:** Using the correct country code unlocks your region's legal **5 GHz channels** (including DFS channels 52–64 and 100–140), **80 MHz VHT** channel widths for maximum speed, and **2.4 GHz channels 12–13** (used in Europe and Japan). If your router broadcasts on a 5 GHz DFS channel or channel 12/13 and `country=` is wrong, your network may not appear in scans or may only connect on slow 2.4 GHz.
  - If `country=` is omitted, `wifipi.device` defaults to `DE`.
- **Supported `network={ ... }` options:**
  - `ssid="..."` — Your WiFi network name (required)
  - `psk="..."` — Your WPA / WPA2 passphrase
  - `priority=10` — Higher number is tried first when multiple `network={}` blocks are listed
  - `key_mgmt=NONE` — Use instead of `psk` for open (unencrypted) networks
  - `scan_ssid=1` — Enable probing for hidden SSIDs
  - `disabled=1` — Temporarily skip a network block without deleting it

#### Testing & Auto-Connect at Boot

- Test from the AmigaOS Shell:
  ```amiga
  WiFiCTL SCAN
  WiFiCTL CONFIG S:wpa_supplicant.conf
  WiFiCTL STATUS
  ```
- To connect automatically on every boot, add this to `S:User-Startup`:
  ```amiga
  If Exists C:WiFiCTL
    C:WiFiCTL CONFIG S:wpa_supplicant.conf QUIET
    C:AddNetInterface DEVS:NetInterfaces/WIFIPI QUIET
  EndIf
  ```

---

### 5. USB 3.0 & USB-C OTG (`xhci.device` & `dwc2usb.device`)

- **Prerequisite:** **Poseidon** USB stack (e.g. Poseidon 4.5).
- Make sure `LIBS:gic400.library` is installed!
- Copy both `xhci.device` and `dwc2usb.device` to `DEVS:USBHardware/`.
- Open **Prefs → Trident**:
  - Add `DEVS:USBHardware/xhci.device` (Unit 0) for the onboard **USB 3.0 / 2.0 Type-A ports**.
  - Add `DEVS:USBHardware/dwc2usb.device` (Unit 0) for the **USB-C OTG port** (great for USB Audio DACs/headsets, hubs, HID keyboards/mice, USB flash drives, and USB Ethernet).
- **USB Audio Hub Recommendation:**
  - `dwc2usb.device 0.12` includes hardware-paced split transactions for **glitch-free 48 kHz stereo USB Audio** even under heavy simultaneous USB traffic.
  - **Recommended USB hubs:** VIA Labs (`VL817` / `2109:2817`) and Terminus (`FE1.1s`) hubs work cleanly.
  - **Avoid:** **Genesys Logic `GL850G` / `05E3:0610`** hubs have a known hardware Transaction Translator bug that causes audio clicks/distortion with isochronous USB audio on all DWC2 hosts.

---

### 6. PCIe NVMe SSD (`nvme.device 1.7` + `bcmpcie.library 2.6`)

- Make sure `LIBS:bcmpcie.library`, `LIBS:gic400.library`, `LIBS:openpci.library`, `DEVS:nvme.device`, and `L:pfs3aio` are copied.
- Check that your NVMe drive is detected from the Shell:
  ```amiga
  nvmeinfo
  nvmeadm units
  nvmeadm smart
  ```
- Partition your SSD using **HDToolBox** (set `SCSI_DEVICE_NAME=nvme.device` in HDToolBox's icon tooltypes), **or** copy `Storage/DOSDrivers/NVME0.example` to `DEVS:DOSDrivers/NVME0`, adjust `HighCyl` to match your SSD size, and format with PFS3AIO.
- **PCIe Gen2 vs. Gen3:** `config.txt` enables Gen3 (`dtparam=pciex1_gen=3`) by default. If your PCIe HAT or cable is unstable at Gen3, simply comment out `dtparam=pciex1_gen=3` in `config.txt` to run at Gen2.

---

### 7. Active Cooler Fan Control (`BCM2712Fan`)

- If you use the official **Raspberry Pi 5 Active Cooler** (or any 4-pin PWM fan connected to the Pi 5 / CM5 fan header), copy `C/BCM2712Fan` to `C:` and add to `S:User-Startup`:
  ```amiga
  If Exists C:BCM2712Fan
    Run >NIL: C:BCM2712Fan
  EndIf
  ```
- Running `BCM2712Fan` in a Shell prints the live SoC temperature and current PWM duty cycle (default automatic ramp: 35%–100% between 45 °C and 72 °C).

---

## Troubleshooting & Reporting Feedback

- **Sudden HDMI blackout / random freezes / hangs on boot? Check Power & Cooling first (`C:Pi5Diag`)!**
  - **Only the 5V LED on the CM4 adapter board (where the CM5 is plugged in) is lit, and HDMI is black:** The CM5's onboard **DA9091 PMIC** has **disabled/shut down the CM5 due to undervoltage (UVLO)**. Because of voltage drop across power cables, Amiga mainboard traces, and the edge connector, the voltage arriving at the CM5 under load can be much lower than at the PSU — and running the CM5 hot without proper cooling increases current draw by up to 40–50%, accelerating brownouts.
  - **Watch the green ACT LED** (built-in Emu68 hardware monitor, zero overhead):
    - **Normal:** OFF when idle, ON during SD card reads/writes.
    - **Wild 10 Hz rapid strobe:** Active **undervoltage throttling** — improve your 5V power supply / power path to the Amiga & PiStorm32-lite.
    - **Double-blink (2× short flash per second):** Active **thermal throttling** (≥ 80 °C) — add/improve heatsink or active cooler.
  - **Run `C:Pi5Diag`** from an AmigaOS Shell to inspect the **live DA9091 PMIC ADC** (`EXT5V_V`, `HDMI_V`, `VDD_CORE_A`), temperature, clocks, and sticky throttle flags:
    ```amiga
    Pi5Diag                               ; Quick health, EXT5V_V/HDMI_V & throttle check
    Pi5Diag DUMP PMIC >DH0:pi5diag.txt    ; Full 26-channel PMIC ADC + HVS/PV0/HDMI0 register dump
    Run >NIL: Pi5Diag WATCH LOG=DH0:pi5.log ; Background watcher — flushes full dump to disk on any throttle event
    ```
- **HDMI / DVI or Picasso96 issues? Run `VC5Diag` first!**
  - Double-click **`SYS:Tools/VC5Diag`** on Workbench (or run `SYS:Tools/VC5Diag >RAM:vc5diag.txt` from a Shell to save a support report).
  - It checks your Pi 5/CM5 silicon stepping, HDMI0 & HDMI1 Hot-Plug Detect (flags if plugged into HDMI1!), live monitor EDID over DDC, active resolution/Hz/HDMI-vs-DVI signal, `vc5-hdmi` overlay, `VideoCore5.card`, `VideoCore5.info` `BOARDTYPE`, `ENVARC:Sys/screenmode.prefs`, and active Workbench mode — and prints plain-English fix instructions.
- **Black screen on HDMI:** Make sure you copied **all four** `bcm2712-*.dtb` files to the FAT32 boot partition and installed **`VideoCore5.card 1.1`** (check with `Version FULL LIBS:Picasso96/VideoCore5.card`).
- **PCIe / USB / NVMe not starting:** Verify `LIBS:gic400.library` and `LIBS:bcmpcie.library` are installed in `LIBS:`.
- **3D shaders fail to compile:** Check `T:ogles3.log`, confirm `Protect LIBS:v3dglslc3 +e` was run, and confirm `OGLES3Cache:` points to an existing writable drawer.
- **Reporting bugs:** Please open a GitHub issue with:
  1. Your board (**Pi 5 C0**, **Pi 5 D0**, **CM5**, or **CM5 Lite**)
  2. Your Amiga model and Kickstart / AmigaOS version
  3. Output of `SYS:Tools/VC5Diag >RAM:vc5diag.txt` (for display issues) or `Version FULL` for the affected driver

---

## Changelog

- **2026-12-25 (`v0.2.7-beta`) — PowerPC Warm-Reboot Fix, Chained PPC JIT (+10%), Verified `VC_MEM` Fix & Splash Text Fix**
  - Updated **`sd_card/Emu68-pistorm5.gz`** (`git:7b15b75`, based on latest upstream `michalsc/Emu68` `1_1_wip` `4074953`):
    - **Fixed PowerPC JIT (`dtoverlay=emu68,ppc_enable`) warm-reboot hangs & green screens** on `Ctrl+LAmiga+RAmiga`, `ColdReboot()`, and AmigaOS 3.2 / CaffeineOS `LoadModule` boot reboots: Emu68 now cleanly pauses CPU 3 via `PPCState::INT.RESET`, masks ARM IRQs while resetting the Amiga & Split-Bus, flushes the entire PPC JIT TLSF pool & caches (`4074953`), and restarts the PPC kernel cleanly at `0xfff00100` (live-verified across consecutive warm reboots with `C:DhryPPC` `VERIFY: PASS`).
    - **Upstream Chained PPC JIT & PPC updates (`4074953`):** Includes Michal's new chained PowerPC JIT (**~2,550 DMIPS** Dhrystone 2.1 on CM5 @ 2.4 GHz, +10.6% over `v0.2.6-beta`), `lswx`/`stswx` instructions, full PPC JIT TLSF flush on restart, and merged BCM2712 upstream PRs (#391, #392, #393, #394).
    - **Verified `VC_MEM` / `1920×1200` fix cleanly baked into release binary:** Confirmed `vc4-mem` at `0x3C000000..0x3CFFFFFF` and Split-Bus DMA at `0x3D000000`, strictly below Pi 5 / CM5 `VC_MEM` (`0x3DB00000+`). (An older build had accidentally remained in `v0.2.6-beta`'s `Emu68-pistorm5.gz`.)
    - **Fixed boot-splash version string wrap-around glitch:** Removed the `[cpu:seconds]` timestamp prefix from the splash screen version line so it aligns cleanly in the bottom-right corner without wrapping onto the bottom-left.
- **2026-12-25 (`v0.2.6-beta`) — Upstream `1_1_wip` Rebase, WiFi Warm-Reboot Fix, 1920×1200/4K Fix, `mailbox.resource` & PowerPC JIT**
  - Updated **`sd_card/Emu68-pistorm5.gz`**:
    - Rebased cleanly onto latest upstream `michalsc/Emu68` `1_1_wip` (`01876a6`), including the new 32-bit `address_space.h` allocator while preserving 100% binary compatibility with all existing BCM2712 AmigaOS drivers.
    - **Fixed `VC_MEM` overlap (`0x3DB00000..0x3FBFFFFF`) causing Amiga green/yellow crashes & VPU lockups on `1920×1200`, `2560×1440`, and `4K` monitors:** Moved Emu68's uncached Split-Bus DMA ring, telemetry, fan, and `vc4-mem` strictly below `0x3DB00000` (`vc4-mem` at `0x3C000000`, Split-Bus DMA at `0x3D000000`), capped the VPU boot-splash framebuffer to `1280×720` whenever display resolution exceeds `1920×1080`, and removed unnecessary VPU clock changes in `bcm2712_hdmi.c`. Live-verified on native `1920×1200@60` (`154 MHz`).
    - **Enabled stock `mailbox.resource 1.1` in ROM:** Exposes `/emu68/bcm2712-mbox` (`0xF4013880`) via `/aliases/mailbox` so AmigaOS tools requiring `mailbox.resource` work out-of-the-box on Pi 5 / CM5.
    - **Fixed WiFi (`wifipi.device` / `WiFiCTL`) failing after Amiga warm reboot (`Ctrl+LAmiga+RAmiga` / `ColdReboot()`):** Emu68 now power-cycles CYW43455 `WL_ON` (BCM2712 GIO bank 0 bit 28) during the existing 100 ms `/RESET` hold on both reset paths, eliminating `SDHCI_CMD_TIMEOUT (0x00018000)` after warm reboots with zero added boot delay.
    - **Experimental PowerPC JIT support (Core 3):** Wakes Cortex-A76 CPU 3 via `PSCI_CPU_ON` when `/emu68/enable-ppc` is enabled (`dtoverlay=emu68,ppc_enable` in `config.txt`), exposing Emu68's built-in `powerpc.library 17.15` (~2,300 DMIPS Dhrystone 2.1 on CM5 @ 2.4 GHz).
  - Added **`sd_card/overlays/videocore.dtbo`** and commented `#dtoverlay=videocore,mem=64` example in **`sd_card/config.txt`** (enables >16 MB RTG VRAM for 1080p 32-bit triple buffering; up to 128–256 MB safe).
  - Added **`sd_card/overlays/emu68.dtbo`** and optional commented `dtoverlay=emu68,ppc_enable` entry in **`sd_card/config.txt`** (`powerpc.library 17.15` is built directly into the Emu68 ROM — no separate file in `LIBS:` needed).
  - Added **`amiga/C/DhryPPC`** — Dhrystone 2.1 benchmark comparing 68k JIT (Core 0) vs. PowerPC JIT (Core 3) with identical state verification (run `Protect C:DhryPPC +e` then `DhryPPC`).
  - Moved **`amiga/Devs/DOSDrivers/NVME0.example`** → **`amiga/Storage/DOSDrivers/NVME0.example`** so extracting the Amiga archive directly to `SYS:` no longer triggers AmigaOS `Mount DEVS:DOSDrivers/~(#?.info)` PFS3 errors on systems without a formatted NVMe SSD.
- **2026-12-20 (`v0.2.5-beta`) — `ColdReboot()` & Keyboard Reset (`Ctrl+LAmiga+RAmiga`) Reliability Fixes**
  - Updated **`sd_card/Emu68-pistorm5.gz`**:
    - Fixed software **`ColdReboot()`** and hardware **Keyboard Reset (`Ctrl+LAmiga+RAmiga`)** hangs on Pi 5 / CM5:
      - Masks & clears all peripheral **GIC-400 SPIs** (NVMe, RP1ETH, xHCI, DWC2, SDIO2) and clears `INT64` on both reset paths so stale device IRQs cannot storm Kickstart before `gic400.library` reloads.
      - Enforces a 100 ms minimum `/RESET` hold, waits for `/KBRESET` HIGH + 150 ms settle, and runs a fresh Split-Bus (`PIO0` + `DMAC CH2` + FPGA) resync after every reset.
      - Flushes the M68k JIT cache (`JIT_EPOCH` + I-cache) and exits `JITLoop` cleanly on M68k `RESET`.
      - Skips redundant VPU mailbox `init_display()` on `RESET` on BCM2712 to avoid conflicts with active `VideoCore5` HVS display lists.
- **2026-12-19 (`v0.2.4-beta`) — Stability Hotfix (Upstream Emu68 #381 Heap-Corruption Fix & Stock Upstream JIT)**
  - Updated **`sd_card/Emu68-pistorm5.gz`**:
    - Merged upstream `michalsc/Emu68` `1_1_wip` through `422a50b` — fixes [michalsc/Emu68#381](https://github.com/michalsc/Emu68/issues/381) (translation buffer overflow / silent TLSF heap corruption with chained exits).
    - Reverted custom non-upstream indirect `RTS`/`JSR`/`JMP` chaining & Cortex-A76 flag tweaks from `v0.2.3-beta` to restore 100% stock upstream JIT stability.
    - Retains the inverted ACT LED polarity fix (`brcm-emmc-bcm2712.device` + `ps_housekeeper`) and zero-mailbox undervoltage/thermal ACT LED blink alerts.
- **2026-12-19 (`v0.2.3-beta`) — Power/Thermal ACT LED Alerts, Inverted ACT LED Fix, `Pi5Diag 1.2` & Upstream JIT Optimizations**
  - Updated **`sd_card/Emu68-pistorm5.gz`**:
    - Fixed reversed ACT/HDD LED polarity in `brcm-emmc-bcm2712.device` (now OFF when idle, ON during SD activity).
    - Added zero-mailbox throttle monitor in `ps_housekeeper` with live ACT LED alert patterns (**10 Hz fast strobe** for undervoltage throttling, **double-blink** for thermal throttling ≥ 80 °C).
    - Merged upstream `michalsc/Emu68` `1_1_wip` (PR #372/#373 JIT exit chaining, correctness fixes) plus BCM2712 Cortex-A76 tuning & indirect `RTS`/`JSR`/`JMP` chaining.
  - Added **`amiga/C/Pi5Diag`** (v1.2): reads live DA9091 PMIC ADC (`EXT5V_V`, `HDMI_V`, `VDD_CORE_A`, all 26 channels), clocks, temperature, throttle flags, and dumps HVS/PixelValve0/HDMI0/PHY registers (`WATCH LOG=...` supported).
- **2026-12-12 (`v0.2.2-beta`) — Automatic Picasso96 2.x (Aminet) Support & `VC5Diag 1.1`**
  - Updated **`VideoCore5.card 1.2`**: automatically detects Picasso96 2.x (`rtg.library < v42`) and switches to `BT_uaegfx` / `S3ViRGE` compatibility (live-verified on Aminet P96 2.0 `rtg.library 40.3945` up to `1920x1080` with `Picasso96FixV2`); P96 3.x (`v42+`) remains 100% unchanged (`BT_PiStorm`).
  - Removed commercial iComp P96 3.x monitor binary (`amiga/Devs/Monitors/VideoCore5`) — users copy their own P96 2.x/3.x monitor stub alongside `VideoCore5.info`.
  - Added pre-configured `amiga/Devs/Picasso96Settings.p96v2.example` (1080p/720p/1280x1024 ready for P96 2.x).
  - Updated **`VC5Diag 1.1`**: detects P96 2.x vs. 3.x, flags mismatched P96 3.x monitor stubs on P96 2.x, and handles HDMI splitter `HPD=0` cleanly.
- **2026-12-11 (`v0.2.1-beta`) — `VC5Diag 1.0` HDMI & Picasso96 Diagnostic Tool**
  - Added beginner-friendly **`Tools/VC5Diag`** + **`VC5Diag.info`** Workbench icon (double-click or Shell).
  - Checks HPD on HDMI0 & HDMI1, live monitor EDID over BCM2712 DDC I2C, active output resolution/Hz/HDMI-vs-DVI, `vc5-hdmi` overlay, `VideoCore5.card`, `VideoCore5.info` ToolTypes, `ENVARC:Sys/screenmode.prefs`, and active Workbench screen with plain-English fix hints.
- **2026-12-11 (`v0.2.0-beta`) — `vc5-hdmi.dtbo` DVI Mode, 50 Hz & HD-Ready Support**
  - Added pure **DVI mode** (`dvi=1`) to `dtoverlay=vc5-hdmi` (works both with custom modes and standalone on EDID resolutions).
  - Expanded HDMI0/DVI boot modeset to **26 live-verified modes** (all 13 resolutions in both **50 Hz** and **60 Hz**, including HD-Ready `1360x768`, `1366x768`, `1280x800`, and `1280x1024`).
  - Supports forcing HDMI0 output even when HPD/EDID is missing at boot (HDMI switches / adapters).
- **2026-12-10 — `vc5-hdmi.dtbo` Initial Release & EEPROM Warning**
  - Added `overlays/vc5-hdmi.dtbo` and baremetal BCM2712 HDMI0 boot modeset (C0 & D0); `VideoCore5.card` HVS scaler unchanged.
  - Added large red on-screen warning banner on the Emu68 splash screen if the Pi 5 / CM5 bootloader EEPROM is too old (`< 2025-01`, missing RP1 PIO firmware).
  - Replaced stale kernel in `sd_card/Emu68-pistorm5.gz` with verified release build (restores full 2.4 GHz clock boost, splash screen, and SD boot stability).
- **2026-12-09 — Initial Beta Test Package**
  - First complete Pi 5 (C0/D0) & CM5 / CM5 Lite package: Emu68 kernel, `VideoCore5.card 1.1`, `ogles3.library` / `ogles2.library` / `v3dglslc3`, `rp1eth.device 2.9` (SANA-II + `netdev`), `wifipi.device 0.4.1`, `xhci.device 6.4`, `dwc2usb.device 0.12`, `nvme.device 1.7`, and `BCM2712Fan 1.0`.
