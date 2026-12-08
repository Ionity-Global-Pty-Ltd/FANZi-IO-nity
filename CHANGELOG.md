# Changelog

All notable changes to **FANZi IO-nity** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [4.7.0] - 2026-12-08

### Added
- Pump guard: stopped pump (>= 500 RPM, then < 200 RPM for three polls), coolant warm 45 °C / hot 50 °C (2 °C hysteresis),
  flow < 20 L/h after >= 40 L/h. Emergency sets controllable fans to 100 %, pauses AI Auto-Fan and Autopilot, restores on
  recovery. Cooling loop tiles (coolant, pump, flow).
- Cooler inventory (USB scan) with driven / board header / maker's app classification. FANZi never commands coolers it
  has no driver for.
- System monitor on the Sensors tab (storage, motherboard, cooling temperatures). Storage sensors enabled; memory SPD stays
  off (shared SMBus with RAM lighting).
- RGB owner per device (FANZi / its own app / off), saved per device; OpenRGB and MAXSUN Sync honour it on every write.
- Windows Dynamic Lighting: read state, mark shared devices, hand to FANZi / give back; optional follow-Windows colour.
- Take-over ledger: lighting services and apps closed by FANZi are restarted on exit (default on).
- Take-over recognises Artemis RGB, Project Aurora, JackNet RGB Sync, Govee Desktop, Nanoleaf Desktop.

### Changed
- RGB tab: glass cards, owner-coloured device rings, owner chips, hover lift.

### Known
- Not verified on real AIO hardware; "follow the vendor app" colour is not possible (vendor apps do not expose colours).
- No macOS packages in this release (build runners unavailable).

## [4.6.0] - not released separately (in 4.7.0)

### Added
- AEDi Autopilot: one switch, Quiet / Balanced / Cool, drives CPU fan and system fans from combined CPU + GPU heat.
- RGB Simple view for everyone; automatic take-over of lighting-only apps; minimisable AEDi side bar.

### Fixed
- False anomaly alerts, Zero-RPM curve forced 100 %, Game Mode stuck on, Game session clock, e-mail settings not saved
  (password now DPAPI-protected), crash left fans at last duty, AEDi search opened wrong tabs.

### Changed
- Avalonia 11.3.23, CommunityToolkit.Mvvm 8.4.2.

## [4.5.1] - not released separately (in 4.7.0)

### Added
- Update now: in-place update from the latest release, SHA-256 verified; automatic check switch.
- MIT licence, third-party notices, code-signing policy (SignPath Foundation, applied for).

## [4.5.0] - 2026-11-11

### Fixed
- An AIO pump could be picked as the CPU fan ("any pump" / fastest-spinning channel) and driven by AI Auto-Fan, profiles
  and the dashboard slider. Pumps are now classified (whole-word name, USB cooler, RPM signature, user role), read-only by
  default, handed back to the BIOS / device curve and clamped to 60 %..cap when unlocked.
- RGB RAM froze on PCs running a vendor lighting app: OpenRGB scanned and wrote the motherboard SMBus next to it. With an
  SMBus owner running, OpenRGB now starts with its SMBus RAM / board detectors off and FANZi writes nothing to that bus.
- System fan speed was missing from the dashboard and HUD.

### Added
- Fans: role picker per channel, System fans group, Apply all, All to Auto, lock reason + Unlock, Pump protection card.
- RGB: RAM / onboard lighting owner (Automatic / vendor app / FANZi); zone segments (1-8, five patterns, reverse, per-zone
  brightness, speed, second colour, Copy to all, Reset); Apply / Revert mode; Simple view; Auto switch.
- AEDi lighting: scene hysteresis and dwell, 1.5 s cross-fade, 45-minute night-dimming ramp.
- WISP (Aura Wisp) as an additional Ionity application: Tools -> Ionity apps card with install detection (NSIS, registry,
  portable via Locate WISP.exe...), version, running state, Launch / Close, Get WISP link (ionity.digital/#wisp).
- Unseen WISP monitor: 10 s background check (no UI) that logs WISP start/stop/crash; optional Keep WISP running relaunch
  with 45 s back-off (%APPDATA%\FANZI\wisp-keep.flag, wisp-path.txt).

### Changed
- FANZi never stops another RGB app on its own; the banner offers it as an explicit choice.
- Vendor shells (Armoury Crate, MSI Center, Gigabyte Control Center) alone no longer count as owners of RAM lighting.
- Pairs with WISP 1.3.1, whose Case RGB page now auto-connects to the OpenRGB server FANZi runs (no connection form).

## [4.4.0] - 2026-10-21

### Added
- AEDi Cooling Fingerprint: per-machine thermal-resistance model (T = T0 + R*P per CPU-fan band), daily trend, cleaning
  forecast, fan RPM-per-duty wear detection; dashboard card; Re-learn.
- AEDi Self-Doctor: 30 s self-checks with auto-repair (sensor driver reopen, RGB reconnect, MaxsunSyncService restart, memory
  compaction), UI-hang and error-storm detection, diagnostics bundle (redacted) to Documents\FANZi\Diagnostics.
- RAM and MAXSUN board LEDs through MaxsunSyncService (ENE HAL) when MAXSUN Sync is installed.
- Fans tab: Use BIOS fan settings (default on) for motherboard headers.

### Changed
- Installer: detects the installed FANZi (registry InstallLocation), upgrades in place, closes a running FANZi gracefully,
  replaces locked files safely, keeps the start-with-Windows choice.
- OpenRGB no longer writes ENE DRAM controllers while MAXSUN Sync owns them.

## [4.3.3] - 2026-10-20

### Fixed
- RAM: when both SMBus host ports read plausible LED counts, drive the sticks through the **lowest** port (0) instead of the
  highest. A clean OpenRGB detection on AMD FCH (1022:790B) registers the DIMM controllers on port 0 only; the port 1 copies
  did not reach the sticks (Patriot DDR5 RGB in A2 / B2, ENE 0x71 / 0x73, MAXSUN MS-iCraft X870M).

### Changed
- Portable README and release notes: power-cycle guidance for ENE controllers locked by older versions.

## [4.3.2] - 2026-10-20

### Fixed
- RAM mirrors: every stick is driven through **one** SMBus host port per adapter (the two PIIX4 ports share the bus wires and
  OpenRGB serialises per port), never split across ports.

## [4.3.1] - 2026-10-20

4.3.0 re-issued with Windows, macOS and Linux in one release (the 4.3.0 release could only carry the Windows assets).

### Fixed
- **RGB RAM stops accepting colours until a reboot (ENE DDR5).** OpenRGB on AMD boards registers each ENE DRAM stick twice,
  once per SMBus host port (PawnIO SMBus PIIX4 0 and 1) at the same address. FANZi streamed colours through both entries; two
  host ports interleaving register writes into one ENE controller corrupt its register pointer (LED count then reads 0 / 249 /
  257). Now exactly one entry per stick is driven (`SmbusMirrorResolver`); the other is listed as *Mirror — not driven*.
- SMBus-attached devices receive at most one frame per 200 ms and never an unchanged frame; USB / HID devices still stream at 30 fps.
- Control report and diagnostics explain *mirror* and *0 LEDs — layout not read yet* instead of "effects-only".

### Added
- **Re-sync RAM** (RGB tab → RAM LIGHTING): re-applies Direct mode and re-sends the colour — recovers a stuck stick without rebooting.
  **Try SMBus port N / Auto** overrides the automatic port pick (saved in settings).
- **Typing FX** (RGB tab): Ripple, Pulse, Line, Area, Fireworks, Typewriter, Matrix rain, Typing heat — rendered per LED at 30 fps.
  Keyboard keys light where you hit them (OpenRGB LED names / matrix map, ANSI layout fallback); *All devices* maps the same
  animation onto RAM, GPU, strips, mouse and monitor. FX speed, background level, live WPM, demo burst. Only key codes are polled.
- **Bench tab** (Thermal Bench): baseline → all-core load (30 / 60 / 120 / 300 s, thread count) → cooldown at 1 Hz; 0–100 score and
  grade from rise, ramp speed, plateau stability, fan lag and recovery (throttling penalty above 85 / 90 °C); verdict, before/after
  comparison, temperature + fan chart, session history, CSV export. Safety stop at 95 °C.
- Settings → Modules: Bench tab switch.

## [4.2.0] - 2026-10-18 (pre-release, Windows)

### Fixed
- Your colour / effect / theme choice wins: a manual pick pauses Smart Ambient (Thermal Guardian still alerts).
- Devices OpenRGB detects late (RAM, GPU, USB — up to ~30 s after start) and devices that first report 0 LEDs are picked up.
- Other RGB software is detected by process *and* Windows service (SignalRGB, iCUE, Armoury Crate, MSI Center, Razer, NZXT,
  L-Connect, Polychrome …) with **Stop & disable autostart**.

### Added
- Native hardware & driver scan: GPU board partner from the PCI subsystem ID, motherboard RGB family, kernel drivers
  (PawnIO, WinRing0, inpoutx64, RTCore64, AsIO), SMBus host controller, USB RGB controllers, installed RGB software.
- Dashboard HUD strip (CPU / GPU temperature and load, CPU fan, RAM, health, profiles, AEDi and RGB status on one row).
- RGB tab decluttered into collapsible sections; Take control and the RGB switch in the header.

## [4.1.1] - 2026-10-13

### Added
- Native macOS (Apple silicon, Intel) and Linux (x64, arm64) builds, packaged by CI; OpenRGB SDK endpoint (host / port, remote PCs),
  Auto-detect, Take control with a per-device control report, Copy diagnostics.

## [4.1.0] - 2026-10-11

### Added
- **Tools tab** - every button runs a real Windows tool with live output and progress in a built-in console (Cancel stops it):
  - **Disk Optimizer (defrag & TRIM):** each drive with media type (SSD / HDD), bus, free space and model; per drive
    Analyse (fragmentation % + Windows' advice), Optimise (TRIM on SSD, defragment on HDD), Defrag (HDD), ReTrim (SSD),
    or Optimise all.
  - **Drive Health (S.M.A.R.T.):** health status, temperature, wear, power-on hours, read/write errors and a verdict.
  - **System Repair:** restore point, SFC scan & repair, DISM check / scan / restore health, component store clean-up,
    CHKDSK online scan.
  - **Network fixes:** flush DNS, release & renew IP, reset Winsock, reset TCP/IP, sync clock.
  - **Quick fixes:** restart Explorer, refresh icon cache, restart audio, reset Windows Update, memory diagnostic.
  - **Power & Gaming:** power plans, unlock Ultimate Performance, Game Mode, hardware-accelerated GPU scheduling,
    hibernation on/off.
- **Thermal frame:** running temperature line around the window and a title-bar temperature chip.
- Living colour aura behind the gauges; rounded Ionity icon for app, tray and installer.
- Sign in with Google (preview) to keep profiles in Google Drive (needs `google_oauth.json`).

### Changed
- **Real-time motion (4.0.3):** numbers, gauges and load bars glide from one real reading to the next over the measured
  poll interval instead of jumping; history charts scroll continuously.
- AEDi search and quick ping know the Tools tab ("defrag", "sfc", "smart"…).

## [4.0.2] - 2026-10-11

### Changed
- **Heat colours on graphs and load bars: LOW 0 % = blue, HOT 100 % = red.** The thermal-history charts, the overlay
  sparkline, every load bar (CPU / GPU load, RAM, fan / pump) and the load tiles of the sensor heatmap now use one heat
  scale: blue → royal blue → violet → crimson → red. Temperature charts map 30 °C → blue and 95 °C → red.
- **Load bars show their value by colour.** The fill is the heat gradient up to the current value, so its tip is the
  heat colour of the load (a 20 % bar ends blue, a 95 % bar ends red).
- **Peaks are orange.** Each chart marks its highest sample with an orange dot, a dashed guide line and a "▲ 96°" label;
  "max" in the header is orange. When the live value sets a **new peak**, the live dot turns orange and the header shows
  "▲ NEW PEAK"; on load bars the fill tip flares orange and an orange tick keeps the 60 s peak visible after the value drops.
  The heat scale has no orange in it, so a peak is never confused with a load.
- **Tasks, Network and Power update every 0.5 s.** The panels sync on their own 0.5 s live-sync loop (was 2 s / every
  poll / 3 s), independent of the hardware poll, and their lists are diffed in place (no Clear()+Add()), so rows move in
  small smooth steps. The network history keeps 120 samples (60 s).

## [4.0.1] - 2026-10-11

### Fixed
- **OpenRGB SDK never reconnected after "Restart OpenRGB".** OpenRGB opens its SDK port only after hardware detection
  (30 s+ with PawnIO SMBus scans), but FANZi gave up after 18 s, and its port probe waited on a thread-pool thread that
  was busy — so it kept reporting "not listening" while the server was up. The probe now reads the Windows TCP listener
  table (instant, no connection, no thread pool); start-up waits up to 60 s for the port; Restart stops every OpenRGB
  instance, relaunches and reconnects.
- **Orphaned OpenRGB instances.** A second OpenRGB left behind by an older FANZi (or one whose port bind failed) kept
  holding the SMBus / USB devices. FANZi now stops every OpenRGB process except the one serving the SDK port.
- **RGB frames piling up.** A new hardware frame was queued every 100 ms even while OpenRGB was slow; the queued writes
  blocked on the service lock and starved the thread pool, which lagged the whole app. Now one frame is in flight at most,
  a busy service drops the frame, and a device query that OpenRGB never answers is abandoned after 10 s.
- **Laggy dashboard.** The dashboard waited for the slowest panel (process list, power) before showing new sensor
  values. It now never waits: finished panel data is applied in the same pass, unfinished data on the next tick.
  Polling runs on a fixed **1 s** cadence (installs on the old 3 s default are moved to 1 s; a value you chose is kept),
  the process list refreshes every 2 s, power every 3 s, and the game-process scan every 5 s.
- Process handles leaked by the game detector and the network panel are released every sample.

## [4.0.0] - 2026-10-11

### Overview
RGB Studio, Overlay Studio and one live heartbeat for the whole app. Built and verified on the same rig as 3.0
(MAXSUN MS-iCraft X870M, 2 × Patriot DDR5 RGB (ENE DRAM), ZOTAC RTX 3080 AMP Holo, ViewSonic XG270QG).

### Added
- **RGB Studio (RGB tab redesign).** Rotating rainbow hero orb, RGB-outlined cards, and buttons painted in their own colours:
  effect chips (Static, Breathe, Rainbow, Wave, Thermal, CPU load, Performance, Strobe, Dual flash), theme pills drawn with
  each theme's colours, 16 one-click colour swatches, R/G/B sliders in their channel colour and a Swap button.
- **AEDi Lighting AI** (runs offline, no cloud):
  - *Describe a mood* — type "calm ocean", "red galaxy", "fast cyberpunk party", "south africa"… and AEDi builds the effect,
    colours, speed and brightness (27 scenes, 23 colour words, speed / brightness / static modifiers; unknown words get a stable unique palette).
  - *Smart Ambient* — idle → calm breathing, busy → load-paced, game detected → performance, hot → temperature colours.
  - *Thermal Guardian* (on by default) — CPU ≥ 92 °C or GPU ≥ 86 °C turns every device into a red/amber alert until it has cooled 6 °C.
  - *Night dimming* — 22:00–06:30 brightness capped at 35 %.
  - *AEDi suggest* — picks a theme from time of day, load, temperature and game mode.
  - *AI colour harmony* — Complementary, Analogous, Triadic, Split and Monochrome partners for the primary colour.
- **Deep hardware scan.** Cross-checks OpenRGB against Windows: installed DIMMs vs RGB RAM controllers, fan headers that report
  RPM vs fan/ARGB controllers, the motherboard, GPUs, USB devices from 30 RGB vendors and the PawnIO driver — and explains every
  gap (e.g. fan LEDs on a board OpenRGB has no driver for stay on the BIOS effect).
- **Device cards** with type icons (RAM, GPU, Monitor, …), numbered identical sticks ("ENE DRAM · stick 1/2"), live colour strip
  and an **Identify** button that flashes one device white.
- **Overlay Studio.** Show/hide every overlay row (CPU / GPU gauges, CPU history, fan, CPU load, GPU load, **RAM**, **network ↓/↑**,
  health, clock), size 80–160 %, 8 accent presets including **RGB Sync** (follows the live lighting), snap to any screen corner,
  reset. Available in Settings and in the overlay's right-click menu.
- **Overlay button in the title bar** (▣ Overlay, lit while the overlay is open) next to Ctrl+O and the tray menu.

### Fixed
- **Overlay reliability.** The overlay sizes itself to its content, is clamped back onto a visible screen every time it is shown
  (unplugged monitor / resolution change), re-asserts always-on-top, and any failure is logged and shown instead of "nothing happens".
- **Stuttering lists.** Tasks, Network and Power rebuilt their lists with Clear()+Add() on three separate timers (2 s / 2 s / 3 s),
  so rows flashed, scroll position jumped and nothing matched the dashboard. All panels now update **in place** (keyed diff) and on
  **one shared heartbeat** with the dashboard: data is collected in parallel with the sensor poll and applied in the same UI pass.
- The RGB device list no longer flashes on every 15 s watchdog refresh.
- **Upgrading while FANZi runs.** Starting v4 while an older FANZi sits in the tray used to bring the old window back. The newer
  build now asks older instances to exit (v4+ shut down cleanly, restoring automatic fan control) and replaces them.

### Changed
- **Outlined tabs**: every tab has a rounded outline; the selected tab gets the accent-gradient outline and a soft glow.
- Version 4.0.0 everywhere (app, installer, Inno script, READMEs, wiki). 569 unit tests + 3 render suites pass.

## [3.0.0] - 2026-10-11

### Overview
RGB control now reaches every OpenRGB-supported device in the PC, including single-colour GPUs, RGB RAM and monitors.
Verified on real hardware: ZOTAC RTX 3080 AMP Holo, two Patriot DDR5 sticks (ENE DRAM) and a ViewSonic XG270QG.

### Fixed
- **GPU and other mode changes never applied.** OpenRGB.NET 3.1.1 sends direction `0xFFFFFFFF` for modes without a direction, and OpenRGB 1.0 silently rejects those mode packets. Devices stayed in their own effect, and single-colour GPUs never changed colour. FANZi now sends mode changes itself with a correct packet (`OpenRgbModeWriter`) and reads every device back to confirm the change.
- **Single-colour devices** with no per-LED mode, such as ZOTAC RTX 30 GPUs, are now driven through their Static mode colour, at most every 120 ms and only when the colour changes. A mode named "Static" whose colours are mode-specific is no longer mistaken for per-LED.
- A device reporting **0 LEDs** (a RAM stick OpenRGB could not read) no longer drops the OpenRGB connection in a loop. It is listed with "No LEDs reported".
- The in-app **update check** now uses this repository. The 140 MB download streams to a `.part` file with a size check instead of hitting a 15 s timeout, and version strings like "2.1", "v2.1.1" and "2.1.1+commit" compare correctly. A title-bar badge appears when an update is available.
- **OpenRGB errors are visible.** LED write failures are logged and shown as "Connection lost" instead of being dropped silently. Shutdown waits at most 2 s for OpenRGB.

### Added
- FANZi runs OpenRGB with its own config folder (`%LOCALAPPDATA%\FANZI\OpenRGB\config`) with `Server → legacy_workaround` on. It also enables that flag in your own OpenRGB config, keeping a backup. A server that still refuses mode changes is restarted once automatically.
- **Install PawnIO** button: downloads the signed PawnIO driver from github.com/namazso, verifies the signature with WinVerifyTrust and installs it silently. RAM and motherboard RGB need this driver.
- **Conflicting RGB software** warning: SignalRGB, iCUE, Armoury Crate / Aura, MSI Center, RGB Fusion, Razer Synapse, NZXT CAM, G HUB, L-Connect, ZOTAC FireStorm / Spectra and ASRock Polychrome are detected, and a **Close them** button closes them.
- Each device row shows how it is controlled: "Per-LED · Direct", "Single colour · Static" or "Effects only".
- An opt-in hardware test sets every device to red, green and blue and reads the result back from OpenRGB. 527 unit tests pass.

### Includes v2.2.0
Thermal history charts, the interactive fan-curve editor, the sensor heatmap, themed alerts, animated numbers with a Reduce-motion setting, keyboard shortcuts and accessibility improvements.

## [2.1.0] - 2026

### Overview
Current public release. AI Thermal Intelligence, Smart Fan Control, RGB Lighting &
System Health Monitoring, powered by the AEDi AI Engine.

### Notes
- Component: `Fanzi.FanControl`
- Build reference: `3d240445dffde758ba5c0382d4ffbe1d6b359592`

## [Launcher 1.1.0 & Web Studio] - 2026-08-05

### Added
- **Web Control Dashboard & Studio (`web/`):** Interactive browser control panel built with HTML, Vanilla CSS, and JavaScript featuring telemetry gauges, interactive canvas fan curve editing (AEDi AI Automatic vs Manual mode), ARGB Fan channel LED count simulator, and launcher pre-flight diagnostic monitoring. Strictly follows the `#1A1A1A` dark-mode theme, `#FFFFFF` text, `#3366FF` accent color palette, and 8-bit structured design system by Johan Wilhelm van Antwerp (Antwerp Designs — [www.ionity.today](https://www.ionity.today)).
- **`-WebDashboard` Launcher Switch:** Added `-WebDashboard` parameter to `launcher/Launch-FanziIOnity.ps1` to open the web control dashboard automatically on startup.

### Enhanced
- **Pre-flight RGB Process Sanitization:** Launcher now automatically detects and terminates orphaned `OpenRGB.exe` processes prior to launching `Fanzi.FanControl.exe`, clearing TCP port `6742` and eliminating `SocketException 995` connection deadlocks.
- **Vendor Service Conflict Detection:** Launcher actively scans for conflicting proprietary RGB background services (`LightingService`, `iCUEService`, `MSICenterService`, `RGBFusion`, `Razer Synapse Service`) that lock SMBus/I2C/USB fan controllers.
- **ARGB Fan Header Channel Sizing Documentation:** Added comprehensive setup guides in the wiki for multi-LED addressable ARGB fans (ASUS AURA ARGB, MSI JRAINBOW, Gigabyte D_LED, Corsair Commander, Razer Chroma Hubs).

## [Launcher 1.0.0] - 2026-08-05

### Added
- New [`launcher/`](launcher) companion tool (`Launch-FanziIOnity.ps1` /
  `Launch-FanziIOnity.bat`), source-available, distributed alongside the
  closed-source app:
  - Self-elevates to administrator (required for hardware/RGB/fan access)
  - Checks GitHub Releases for a newer build and self-updates the local exe
  - Supervises the running process and automatically restarts it on
    unexpected exit, bounded by a restart budget (default: 5 restarts / 10 min)
  - Logs all launch/update/crash/restart events to
    `%APPDATA%\FANZI\launcher-logs\`

### Fixed / Mitigated
- Verified and documented the RGB pipeline end-to-end (OpenRGB engine →
  ASUS AURA controller); confirmed color control works correctly.
- Mitigated the historical crash-loop pattern seen in local crash logs
  (`UnobservedTaskException` / `SocketException (995)` around the OpenRGB SDK
  connection, ~345 occurrences 2026-07-30 to 2026-08-01, none observed since)
  — the launcher's supervised restart now recovers automatically from this
  class of crash instead of leaving the app down.

---

_For detailed release notes and prior versions, see the [Wiki → Changelog](../../wiki/Changelog)
and the [Releases](../../releases) page._
