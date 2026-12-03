# wheel. - Playtest Download & Guide

**wheel.** is a physics-driven backcountry singletrack riding game set in Lake Tahoe and Moab Slickrock, built around surfing dirt and sandstone, reading natural mountain terrain, and finding downhill flow from alpine timber down to granite slabs and the shoreline.

---

## Download & Install (Windows 10 / 11)

### **[Download `wheel_installer.exe` (Windows Installer & Auto-Updater)](https://github.com/play-wheel/wheel-releases/releases/latest/download/wheel_installer.exe)**

1. **Run `wheel_installer.exe`:** Download the lightweight installer above (`~285 KB`) and open it.
   - *Windows SmartScreen tip:* Because this is an independent playtest build, Windows may show *"Windows protected your PC"*. Click **More info** -> **Run anyway**.
2. **Click Install:** The installer streams and verifies the latest game build automatically and creates a **`wheel.`** shortcut on your Desktop and Start Menu (`%LocalAppData%\Programs\wheel` - no administrator rights required).
3. **Automatic Updates:** Whenever you launch **`wheel.`** from your Desktop shortcut, it automatically checks for new playtest releases and updates in one click.

---

## Download & Install (macOS - Apple Silicon & Intel Universal)

No Xcode Command Line Tools or Python installation required. Choose whichever install method you prefer:

### Option A: Clickable Installer App (Recommended for Finder)
### **[Download `wheel_macos_installer.zip` (`Install wheel.app`, ~250 KB)](https://github.com/play-wheel/wheel-releases/releases/latest/download/wheel_macos_installer.zip)**

1. **Unzip & Open `Install wheel.app`:** Double-click `wheel_macos_installer.zip` in Finder, then double-click **`Install wheel.app`**.
   - *macOS Sequoia (15+) & Sonoma note:* Because this is an independent unsigned playtest build, macOS will block the first launch with *"Apple could not verify Install wheel.app"*. Click **Done**, then open **System Settings -> Privacy & Security**, scroll to the bottom, and click **Open Anyway** next to `Install wheel.app`.
2. **Live Progress & Setup:** Click **Install & Play**. A progress window streams and SHA-256-verifies the latest Universal build, clears Gatekeeper quarantine on `wheel.app` automatically, installs **`wheel.app`** to **`/Applications/wheel.app`** (or `~/Applications/wheel.app` on non-admin accounts), and adds a **`wheel`** shortcut on your Desktop so you never lose it.
3. **Automatic Updates on Launch:** Whenever you launch **`wheel.app`** from Applications, Spotlight (`Cmd + Space` -> `wheel`), or your Desktop shortcut, it checks for new playtest releases automatically and lets you click **Update Now** or **Play Anyway**.

### Option B: One-Line Terminal Install (Fastest - Zero Gatekeeper Prompts)
Open **Terminal** (`Cmd + Space` -> `Terminal`) and paste:
```bash
curl -fsSL https://github.com/play-wheel/wheel-releases/releases/latest/download/wheel_macos_installer.command | bash
```
- Uses only built-in macOS tools (`curl`, `shasum`, `ditto`, `xattr`, `codesign`), shows a live download progress bar, installs to `/Applications/wheel.app`, creates a Desktop shortcut, and launches **`wheel.`** immediately.

- **[View Latest Patch Notes & Release History](https://github.com/play-wheel/wheel-releases/releases)**

---

## Quick Playtest Tips

- **Controller Strongly Recommended:** Analog stick steering and triggers give full control over lean, carving, and speed scrubbing (Keyboard + Mouse is also supported).
- **In-Game Menu (`Esc` or `Start`):** Switch trails (Lake Tahoe & Moab Slickrock), riders, board builds, camera framing, time of day, HDR display output, and graphics presets (`Low` through `Ultra`).
- **Start Menu Update Notice:** When a newer playtest build is live, a subtle **Update Available** badge appears in the top bar of the Start Menu.
- **Drop Playtest Pins (`F9`):** Spot something cool or weird on the trail? Press **`F9`** anytime during a ride to drop a spatial playtest note at your exact trail coordinates.

---

## System Requirements (Windows & macOS)

| Component | Windows Minimum / Recommended | macOS Minimum / Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 64-bit / Windows 11 (23H2+) | macOS 12 Monterey+ / macOS 14 Sonoma / 15 Sequoia+ |
| **CPU / SoC** | `Core i5-10400` / `Ryzen 5 3600` (Rec: `5800X3D` / `i7-13700K`+) | Apple Silicon **`M1`** (Rec: **`M2 Pro` / `M3` / `M4`**+) or Intel Core i7 |
| **Memory** | `12 GB` RAM (`16 GB+` recommended) | `16 GB` Unified Memory (`18-24 GB+` recommended for Ultra) |
| **GPU / API** | `6 GB+` VRAM (`GTX 1660S` / `RTX 3070`+) - **Direct3D 12** / **Vulkan** | Apple Family GPU - Native **Metal** Forward+ (XDR / HDR supported) |
| **Displays** | `16:9`, `21:9` & `32:9` Ultrawide, SDR & HDR10 | Retina, Liquid Retina XDR (EDR/HDR), `16:9` / `21:9` / `32:9` |
| **Storage** | `4 GB` SSD space | `4 GB` SSD space |

---

## Troubleshooting

- **Vulkan Compatibility Mode (Windows):** `wheel.` runs on **Direct3D 12** by default on Windows and automatically falls back to **Vulkan** if D3D12 startup fails. You can also launch **`wheel. (Vulkan Compatibility)`** directly from your Windows Start Menu (`PlayWheel` folder).
- **macOS Sequoia Gatekeeper Prompt:** If macOS blocks launching `Install wheel.app` or a manually moved `wheel.app`, open **System Settings -> Privacy & Security -> Open Anyway**, or run `xattr -cr /Applications/wheel.app` (or `~/Applications/wheel.app`) in Terminal once.
- **Finding `wheel.app` on macOS:** Check **`/Applications/wheel.app`**, your Desktop **`wheel`** shortcut, or press `Cmd + Space` and type `wheel`. (Non-admin accounts install to `~/Applications/wheel.app`.)
- **Startup & Crash Logs:** Engine logs are saved to `%APPDATA%\Godot\app_userdata\wheel.\logs\godot.log` on Windows and `~/Library/Application Support/Godot/app_userdata/wheel./logs/godot.log` on macOS.
- **Repairing Game Files:** Re-run `wheel_installer.exe` (Windows), `Install wheel.app` (macOS), or the one-line Terminal command anytime to verify or repair your installation via SHA-256.
- **Intel 13th/14th-Gen `i9-13900K` / `i9-14900K` DX12 Shader Crash:** Ensure your motherboard BIOS is updated (`Intel microcode 0x12B+` with Intel Default Settings) and your NVIDIA/AMD GPU drivers are current.
