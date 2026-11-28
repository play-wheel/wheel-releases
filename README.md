# wheel. - Playtest Download & Guide

**wheel.** is a physics-driven backcountry singletrack riding game set in Lake Tahoe and Moab Slickrock, built around surfing dirt and sandstone, reading natural mountain terrain, and finding downhill flow from alpine timber down to granite slabs and the shoreline.

---

## Download & Install (Windows 10 / 11)

### **[⬇ Download `wheel_installer.exe` (Windows Installer & Auto-Updater)](https://github.com/play-wheel/wheel-releases/releases/latest/download/wheel_installer.exe)**

1. **Run `wheel_installer.exe`:** Download the lightweight installer above (`~285 KB`) and open it.
   - *Windows SmartScreen tip:* Because this is an independent playtest build, Windows may show *"Windows protected your PC"*. Click **More info** -> **Run anyway**.
2. **Click Install:** The installer streams and verifies the latest game build automatically and creates a **`wheel.`** shortcut on your Desktop and Start Menu (`%LocalAppData%\Programs\wheel` - no administrator rights required).
3. **Automatic Updates:** Whenever you launch **`wheel.`** from your Desktop shortcut, it automatically checks for new playtest releases and updates in one click.

---

## Download & Install (macOS - Apple Silicon & Intel Universal)

### **[⬇ Download `wheel_macos_installer.command` (macOS Universal Installer & Updater)](https://github.com/play-wheel/wheel-releases/releases/latest/download/wheel_macos_installer.command)**

- **One-Command Terminal Install / Update (Fastest):** Open **Terminal** and paste:
  ```bash
  curl -fsSL https://github.com/play-wheel/wheel-releases/releases/latest/download/wheel_macos_installer.command | bash
  ```
- **Or via Finder:** Download `wheel_macos_installer.command` above, right-click -> **Open** (or run `chmod +x ~/Downloads/wheel_macos_installer.command && ~/Downloads/wheel_macos_installer.command`). It streams, SHA-256-verifies, and installs **`wheel.app`** into `~/Applications/wheel.app` (clearing Gatekeeper quarantine automatically, no administrator password required).

- **[View Latest Patch Notes & Release History](https://github.com/play-wheel/wheel-releases/releases)**

---

## Quick Playtest Tips

- **Controller Strongly Recommended:** Analog stick steering and triggers give full control over lean, carving, and speed scrubbing (Keyboard + Mouse is also supported).
- **In-Game Menu (`Esc` or `Start`):** Switch trails (Lake Tahoe & Moab Slickrock), riders, board builds, camera framing, time of day, HDR display output, and graphics presets (`Low` through `Ultra`).
- **Drop Playtest Pins (`F9`):** Spot something cool or weird on the trail? Press **`F9`** anytime during a ride to drop a spatial playtest note at your exact trail coordinates.

---

## System Requirements (Windows & macOS)

| Component | Windows Minimum / Recommended | macOS Minimum / Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 64-bit / Windows 11 (23H2+) | macOS 12 Monterey+ / macOS 14 Sonoma+ |
| **CPU / SoC** | `Core i5-10400` / `Ryzen 5 3600` (Rec: `5800X3D` / `i7-13700K`+) | Apple Silicon **`M1`** (Rec: **`M2 Pro` / `M3` / `M4`**+) or Intel Core i7 |
| **Memory** | `12 GB` RAM (`16 GB+` recommended) | `16 GB` Unified Memory (`18-24 GB+` recommended for Ultra) |
| **GPU / API** | `6 GB+` VRAM (`GTX 1660S` / `RTX 3070`+) - **Direct3D 12** / **Vulkan** | Apple Family GPU - Native **Metal** Forward+ (XDR / HDR supported) |
| **Displays** | `16:9`, `21:9` & `32:9` Ultrawide, SDR & HDR10 | Retina, Liquid Retina XDR (EDR/HDR), `16:9` / `21:9` / `32:9` |
| **Storage** | `4 GB` SSD space | `4 GB` SSD space |

---

## Troubleshooting

- **Vulkan Compatibility Mode (Windows):** `wheel.` runs on **Direct3D 12** by default on Windows and automatically falls back to **Vulkan** if D3D12 startup fails. You can also launch **`wheel. (Vulkan Compatibility)`** directly from your Windows Start Menu (`PlayWheel` folder).
- **macOS Gatekeeper Prompt:** If macOS blocks launching an unsigned playtest `.app` moved manually, run `xattr -cr ~/Applications/wheel.app` in Terminal once.
- **Startup & Crash Logs:** Engine logs are saved to `%APPDATA%\Godot\app_userdata\wheel.\logs\godot.log` on Windows and `~/Library/Application Support/Godot/app_userdata/wheel./logs/godot.log` on macOS.
- **Repairing Game Files:** Re-run `wheel_installer.exe` (Windows) or `wheel_macos_installer.command` (macOS) anytime to verify or update your installation via SHA-256.
- **Intel 13th/14th-Gen `i9-13900K` / `i9-14900K` DX12 Shader Crash:** Ensure your motherboard BIOS is updated (`Intel microcode 0x12B+` with Intel Default Settings) and your NVIDIA/AMD GPU drivers are current.
