# WineASIO

WineASIO provides an ASIO to JACK driver for WINE, enabling professional Windows audio applications to run seamlessly on Linux with low-latency performance.

ASIO (Audio Stream Input/Output) is the industry-standard Windows low-latency audio driver, commonly used by DAWs, virtual instruments, and audio production software. WineASIO bridges ASIO calls to JACK, allowing you to integrate Windows applications into a native Linux audio workflow with PipeWire/JACK.

**Compatible Applications:** FL Studio, Native Instruments Kontakt, EZkeys, UVI Workstation, Reaper, and many other professional audio programs.

### Professional Audio Production Setup

The screenshot below demonstrates a complete Linux audio production environment with WineASIO seamlessly integrating Windows software into the native JACK/PipeWire audio infrastructure:

- **MOTU M4 JACK Settings** (left) - Running with optimized low-latency configuration (~10.7ms at 48kHz, 256 frames, 2 periods)
- **Patchance** (bottom-left) - Visualizing real-time audio routing between WineASIO, PipeWire, and hardware interfaces
- **Native Instruments Kontakt 7** (right) - Professional sample library running flawlessly with excellent sound quality via WineASIO

This setup proves that Linux is a fully viable platform for professional audio production, combining the power of open-source tools with industry-standard Windows audio software.

<p align="center">
  <img src="screenshot.png" alt="MOTU M4 JACK Settings, Patchance routing, and Kontakt 7 via WineASIO" width="800">
</p>

*Complete audio production setup: MOTU M4 JACK Settings, Patchance showing WineASIO routing, and Native Instruments Kontakt 7 running via Wine 11*

---

## Wine 11 Support (v1.4.2)

**WineASIO now fully supports Wine 11, including 32-bit applications!**

Wine 11 (released January 13, 2026) introduced a new DLL architecture that separates PE (Windows) code from Unix code. This required a complete rewrite of WineASIO's build system and internal architecture.

### Important: Wine 11 WoW64 & Multiarch Architecture

Wine 11 supports two common packaging and runtime architectures for 32-bit applications:

1. **Multiarch WoW64 (Common on Ubuntu / Debian / WineHQ packages)**:
   The Wine prefix retains a 32-bit Unix side (`i386-unix/`). The 32-bit PE DLL (`wineasio.dll`) loads a 32-bit Unix shared library (`wineasio.so` in `i386-unix/`). In this mode, `-malign-double` is automatically applied to guarantee binary struct ABI alignment between 32-bit Linux and 32-bit Windows.
2. **Pure New WoW64 (Upstream / Experimental)**:
   There is no 32-bit Unix side. Both 32-bit and 64-bit PE DLLs thunk to a 64-bit Unix library (`wineasio.so` in `x86_64-unix/`).

`Makefile.wine11` **automatically detects** your installation (by checking for the existence of `$(WINE_PREFIX)/lib/wine/i386-unix`) and selects the correct compiler flags and installation targets.

```
Multiarch: 32-bit PE (wineasio.dll) → 32-bit Unix (i386-unix/wineasio.so)
Pure WoW64: 32-bit PE (wineasio.dll) → WoW64 Thunking → 64-bit Unix (x86_64-unix/wineasio.so)
```

### Wine Version Compatibility

| Wine Version | Build Method | Status |
|--------------|--------------|--------|
| Wine 11.x | `make -f Makefile.wine11` | Fully supported |
| Wine 10.2+ | `make -f Makefile.wine11` | Fully supported |
| Wine 10.0-10.1 | `make` (legacy) | Supported |
| Wine 6.x-9.x | `make` (legacy) | Supported |

---

## Quick Start: Deployment & Scripts Workflow

WineASIO provides automated management scripts for setting up the audio subsystem, installing libraries, and registering prefixes.

### Recommended Workflow & Execution Order

To achieve a trouble-free setup (especially avoiding soundcard conflicts and 32-bit WoW64 library issues), follow this recommended sequence:

```
┌────────────────────────────────────────────────────────┐
│ Step 1: Audio Subsystem Setup (Run Once per Machine)   │
│ sudo ./setup-pipewire-jack.sh                          │
│ • Disables & blocks jackdbus auto-activation           │
│ • Configures global PipeWire-JACK via dynamic linker   │
└───────────────────────────┬────────────────────────────┘
                            │
┌───────────────────────────▼────────────────────────────┐
│ Step 2: System Installation & Driver Registration      │
│ sudo ./install.sh                                      │
│ • Auto-detects Wine (multiarch vs pure WoW64)          │
│ • Installs 64-bit & 32-bit PE DLLs and Unix .so        │
│ • Installs PyQt GUI control panel                      │
│ • Registers drivers in default user WINEPREFIX         │
└───────────────────────────┬────────────────────────────┘
                            │
┌───────────────────────────▼────────────────────────────┐
│ Step 3: (Optional) Register Additional Wine Prefixes   │
│ wineasio-register                                      │
│ or ./install.sh --register-only -p /path/to/prefix     │
└───────────────────────────┬────────────────────────────┘
                            │
┌───────────────────────────▼────────────────────────────┐
│ Step 4: Verification & Configuration                   │
│ ./install.sh --verify                                  │
│ wineasio-settings                                      │
└────────────────────────────────────────────────────────┘
```

---

### Script Reference & Parameter Details

#### 1. `setup-pipewire-jack.sh` (or `disable-jackdbus.sh`)
**Purpose:** Prepares your Linux audio subsystem for WineASIO by resolving conflicts between traditional `jackd2`/`jackdbus` and PipeWire.

* **Usage:** `sudo ./setup-pipewire-jack.sh [OPTIONS]`
* **Options:**
  | Option | Description |
  | :--- | :--- |
  | `--all` | *(Default)* Perform all actions: stop jackdbus, mask systemd, block D-Bus auto-activation, and configure system-wide ldconfig for PipeWire-JACK. |
  | `--status` | Display current operational status of jackdbus, D-Bus overrides, ldconfig resolution, and PipeWire daemon. |
  | `--disable-jackdbus` | Only stop running jackdbus processes and block auto-spawn via systemd mask and D-Bus override. |
  | `--global-jack` | Only configure `/etc/ld.so.conf.d/pipewire-jack.conf` and update dynamic linker cache. |
  | `--restore`, `--revert` | Completely undo all changes and restore distribution default JACK configuration. |
  | `-h`, `--help` | Show usage and help information. |

* **Example:**
  ```bash
  # Recommended one-time setup:
  sudo ./setup-pipewire-jack.sh

  # Check subsystem status anytime:
  ./setup-pipewire-jack.sh --status
  ```

---

#### 2. `install.sh`
**Purpose:** Comprehensive deployment, system installation, and WINEPREFIX registration tool. Can be used on developer machines or target machines using prebuilt binaries.

* **Usage:** `./install.sh [OPTIONS]` (Run with `sudo` for system installation)
* **Options:**
  | Option | Description |
  | :--- | :--- |
  | `--all` | *(Default)* Complete installation: Wine detection, dependency checks, copying DLL/SO, GUI setup, prefix registration, and verification. |
  | `--install-only` | Only install libraries and GUI to Wine system directories (requires `sudo`). Does not modify user prefix. |
  | `--register-only` | Only register WineASIO in target WINEPREFIX (run as normal user without `sudo`). |
  | `--verify` | Inspect system files and verify Wine registry keys (`HKLM\Software\ASIO\WineASIO` & WOW6432Node). |
  | `--unregister` | Unregister WineASIO COM classes and delete registry entries from target prefix. |
  | `--package` | Package existing prebuilt binaries, scripts, and documentation into a standalone deployment tarball (`wineasio-deploy-YYYYMMDD.tar.gz`). |
  | `-p`, `--prefix <DIR>` | Specify target WINEPREFIX (Default: `$HOME/.wine` or `$WINEPREFIX`). |
  | `-w`, `--wine-dir <DIR>` | Specify Wine installation prefix (e.g., `/opt/wine-staging`, `/opt/wine-stable`, or `/usr`). |
  | `-h`, `--help` | Show command-line options. |

* **Examples:**
  ```bash
  # Standard installation for system + default user prefix:
  sudo ./install.sh

  # Register WineASIO in a custom gaming / DAW prefix:
  ./install.sh --register-only -p ~/.wine-daw

  # Verify an existing prefix:
  ./install.sh --verify -p ~/.wine-daw

  # Create a portable installer bundle to copy to another PC:
  ./install.sh --package
  ```

---

#### 3. `wineasio-register`
**Purpose:** Lightweight convenience command to quickly register WineASIO inside any Wine prefix.

* **Usage:** `wineasio-register [OPTIONS]` or `env WINEPREFIX=... wineasio-register`
* Internally forwards to `install.sh --register-only`.

---

#### 4. `Makefile.wine11`
**Purpose:** Build system for Wine 11+ and Wine 10.2+ (PE/Unix split architecture).

* **Usage:** `make -f Makefile.wine11 [TARGET]`
* **Targets:**
  | Target | Description |
  | :--- | :--- |
  | `all` | *(Default)* Build both 64-bit and 32-bit PE DLLs and Unix .so files. |
  | `64` | Build only 64-bit `wineasio64.dll` and `wineasio64.so`. |
  | `32` | Build only 32-bit `wineasio.dll` and `wineasio.so` (with `-malign-double` and `-static-libgcc`). |
  | `install` | Install PE DLLs, Unix SOs, and GUI to system Wine directory, and register in prefix. |
  | `install64` | Install 64-bit files to system. |
  | `install32` | Install 32-bit files to system (auto-detects `i386-unix` vs `x86_64-unix`). |
  | `install-gui` | Build and install PyQt settings GUI and launchers. |
  | `register` | Register built-in DLLs via `regsvr32` in the current WINEPREFIX. |
  | `verify` | Check installed files and registry entries. |
  | `clean` | Remove build artifacts from `build_wine11/`. |

---

### Deploying to Other Computers (Portable Package)

You can package prebuilt binaries into a standalone, portable deployment tarball that can be transferred and installed on another machine **without requiring compilers or dev packages** (e.g. `mingw-w64`):

```sh
# 1. On your build machine, create a deployment bundle:
./install.sh --package

# 2. Transfer the generated 'wineasio-deploy-YYYYMMDD.tar.gz' to the target PC.

# 3. On the target PC, extract and install:
tar -xzvf wineasio-deploy-*.tar.gz
cd wineasio-deploy-*
sudo ./setup-pipewire-jack.sh
sudo ./install.sh
```

If the target machine runs 32-bit audio applications (e.g., OpenMPT 32-bit, S-YXG100, FL Studio 32-bit), ensure 32-bit JACK support is installed:
```sh
# Ubuntu / Debian / Mint:
sudo apt install pipewire-jack:i386
```

---

## Building for Wine 11+

### Prerequisites

```sh
# Ubuntu/Debian
sudo apt install gcc-mingw-w64 wine-stable wine-stable-dev

# Fedora
sudo dnf install mingw64-gcc mingw32-gcc wine-devel

# Arch Linux
sudo pacman -S mingw-w64-gcc wine wine-staging
```

**No JACK development package is required.** WineASIO does not include any JACK
header and does not link against libjack; it resolves the library at runtime
with `dlopen("libjack.so.0")` and declares the handful of JACK types it needs
itself. This holds for both build paths (`asio_unix.c` for Wine 11+,
`jackbridge.c` for the legacy build). JACK is a **runtime** dependency — you
need a running JACK server and `libjack.so.0` present, nothing at compile time.

**Building against a custom or specific Wine installation** (e.g., `/opt/wine-stable` or a self-built Wine): point `WINE_PREFIX` at your installation and put its `bin/` on `PATH` so its `winebuild` is picked up. If the Wine headers reside in a separate directory (e.g., when `wine-stable-dev` is not installed under `$(WINE_PREFIX)/include`), also pass `WINE_INCLUDE_DIR`:

```sh
PATH=/opt/wine-stable/bin:$PATH \
make -f Makefile.wine11 all WINE_PREFIX=/opt/wine-stable

# Optional: override Wine header path separately from WINE_PREFIX
PATH=/opt/wine-stable/bin:$PATH \
make -f Makefile.wine11 all WINE_PREFIX=/opt/wine-stable WINE_INCLUDE_DIR=/path/to/wine/include
```

### Build Commands (Wine 11+)

Build both 32-bit and 64-bit versions:

```sh
make -f Makefile.wine11 all
```

Build only 64-bit:

```sh
make -f Makefile.wine11 64
```

Build only 32-bit:

```sh
make -f Makefile.wine11 32
```

### Installation (Wine 11+)

```sh
sudo make -f Makefile.wine11 install
```

This will:
- Copy `wineasio64.dll` to Wine's 64-bit PE directory
- Copy `wineasio64.so` to Wine's 64-bit Unix directory  
- Copy `wineasio.dll` to Wine's 32-bit PE directory
- Copy `wineasio.so` to Wine's 32-bit Unix directory
- Register the driver with Wine

### Manual Installation (Wine 11+)

For custom Wine installations, specify the Wine prefix:

```sh
sudo make -f Makefile.wine11 install WINE_PREFIX=/path/to/wine
```

Default paths for Wine 11:

```sh
# 64-bit
sudo cp build_wine11/wineasio64.dll /opt/wine-stable/lib/wine/x86_64-windows/
sudo cp build_wine11/wineasio64.so /opt/wine-stable/lib/wine/x86_64-unix/

# 32-bit (note: Unix .so goes to x86_64-unix, NOT i386-unix!)
sudo cp build_wine11/wineasio.dll /opt/wine-stable/lib/wine/i386-windows/
sudo cp build_wine11/wineasio.so /opt/wine-stable/lib/wine/x86_64-unix/
```

**Note:** In Wine 11 WoW64, there is NO `i386-unix/` directory. All Unix libraries are 64-bit.

### Registration (Wine 11+)

After installation, register the driver:

```sh
# 64-bit
wine regsvr32 wineasio64.dll

# 32-bit (use syswow64 regsvr32 for WoW64)
wine ~/.wine/drive_c/windows/syswow64/regsvr32.exe wineasio.dll
```

Or use the Makefile:

```sh
make -f Makefile.wine11 register
```

### Verify Installation

```sh
make -f Makefile.wine11 verify
```

This checks:
- All DLL and SO files are in place
- Registry entries are correct

---

## Building for Wine 10.1 and Earlier (Legacy)

### Build Commands

```sh
# 32-bit
make 32

# 64-bit
make 64
```

### Installation (Legacy)

```sh
# 32-bit
sudo cp build32/wineasio32.dll /usr/lib/i386-linux-gnu/wine/i386-windows/
sudo cp build32/wineasio32.dll.so /usr/lib/i386-linux-gnu/wine/i386-unix/

# 64-bit
sudo cp build64/wineasio64.dll /usr/lib/x86_64-linux-gnu/wine/x86_64-windows/
sudo cp build64/wineasio64.dll.so /usr/lib/x86_64-linux-gnu/wine/x86_64-unix/
```

**Note:** Wine paths vary between distributions. Adjust paths accordingly.

---

## Registering WineASIO

After installing, register WineASIO in your Wine prefix:

```sh
wineasio-register
# or
./install.sh --register-only
```

### Custom Wine Prefix

```sh
env WINEPREFIX=~/my-daw-prefix wineasio-register
# or
./install.sh --register-only --prefix ~/my-daw-prefix
```

---

## Configuration

WineASIO is configured via the Windows registry (`HKEY_CURRENT_USER\Software\Wine\WineASIO`).  
Every option can be overridden by its environment variable, which takes precedence over the registry: `on`/`off` (or `1`/`0`) for switches, decimal numbers for counts and sizes. A value in another format is ignored.

### Available Options

| Registry Key | Default | Environment Variable | Description |
|--------------|---------|---------------------|-------------|
| Number of inputs | 16 | `WINEASIO_NUMBER_INPUTS` | Number of JACK input ports |
| Number of outputs | 16 | `WINEASIO_NUMBER_OUTPUTS` | Number of JACK output ports |
| Autostart server | 0 (off) | `WINEASIO_AUTOSTART_SERVER` | Let libjack start a JACK server if none is running |
| Connect to hardware | 1 (on) | `WINEASIO_CONNECT_TO_HARDWARE` | Auto-connect to physical ports |
| Fixed buffersize | 1 (on) | `WINEASIO_FIXED_BUFFERSIZE` | Buffer size controlled by JACK |
| Preferred buffersize | 1024 | `WINEASIO_PREFERRED_BUFFERSIZE` | Preferred buffer size (power of 2) |
| Client name | WineASIO | `WINEASIO_CLIENT_NAME` | JACK client name (at most 63 characters) |
| Output buffering | 0 | `WINEASIO_OUTPUT_BUFFERING` | Periods between the host's `bufferSwitch()` and JACK output (0–2), see below |

### Output buffering

- `0` (default): the JACK process callback waits for the host's `bufferSwitch()` and sends its output in the same cycle. Lowest latency; the host has to finish within one period, otherwise JACK reports an xrun, as for any JACK client.
- `1`: the output of a `bufferSwitch()` leaves one period later. The host processes in parallel with the next JACK cycle and has one more period of headroom.
- `2`: two periods later, the timing of WineASIO 1.4.0 to 1.5.0.

At 128 frames / 48 kHz the three settings add 0, 2.67 and 5.33 ms of output latency. `GetLatencies()` includes these periods, so hosts compensate recordings correctly. JACK's DSP load only contains the host's processing with `0`; with `1` and `2` that processing runs outside the JACK cycle and does not appear in the reading.

### GUI Control Panel (Wine 11)

A PyQt5/PyQt6 control panel is included for configuring WineASIO settings and managing PipeWire integration. When you click "Show ASIO Panel" in your DAW (e.g., FL Studio, Reaper, OpenMPT), WineASIO launches the native Linux settings GUI.

**How it works:**
1. Your DAW calls the ASIO `ControlPanel()` function
2. WineASIO's Unix-side code uses `fork()/exec()` to launch `wineasio-settings`
3. The Python/PyQt GUI reads and writes settings to the Wine registry, through the `regedit` of the Wine installation that runs the DAW (found from the DAW process); started any other way, it uses the `regedit` in `PATH`
4. **PipeWire Real-time & Persistent Control**: The panel allows directly selecting the global PipeWire sample rate (`Auto (System Default)`, `44100`, `48000`, `88200`, `96000`, `192000`). Upon saving, it dynamically updates the system clock rate and quantum (buffer size) via `pw-metadata`, and automatically persists the sample rate to `~/.config/pipewire/pipewire.conf.d/10-clock.conf` so it survives reboots (selecting `Auto (System Default)` removes that file).

The panel sets every option in the table above except Client name. Below the options it lists the `WINEASIO_*` variables set in its environment in a format the driver accepts, since these take precedence over what the panel saves; opened from the DAW, that is the DAW's environment.

**Launch manually:**

```sh
# From Linux terminal
wineasio-settings

# From Wine (using Windows launcher)
wine /usr/share/wineasio/wineasio-settings64.exe
```

**Requirements:**
- PyQt5 or PyQt6: `pip install PyQt5` or `pip install PyQt6`

---

## MIDI Support

WineASIO handles **audio only** (ASIO). For MIDI with Windows applications under Wine, use Wine's built-in MIDI support:

### How Wine MIDI Works

Wine's `winealsa.drv` provides Windows MIDI API support via ALSA MIDI. To use MIDI devices with JACK:

```sh
# Start the ALSA-to-JACK MIDI bridge
a2jmidid -e &

# List available MIDI ports
jack_lsp | grep -i midi
```

You should see your MIDI devices as `a2j:` ports:
```
a2j:Kurzweil KM88 [16] (capture): [0] Kurzweil KM88 (USB MIDI)
a2j:Kurzweil KM88 [16] (playback): [0] Kurzweil KM88 (USB MIDI)
a2j:WINE midi driver [129] (playback): [0] WINE ALSA Input
```

### Connecting MIDI Devices to Wine Applications

Use `jack_connect`, QjackCtl, or Carla to route MIDI from your hardware to Wine:

```sh
# Connect a hardware MIDI keyboard to Wine
jack_connect "a2j:Your Keyboard (capture)" "a2j:WINE midi driver (playback)"
```

The MIDI devices will then appear in your Windows DAW's MIDI settings.

---

## Troubleshooting

### Settings GUI doesn't open

1. Ensure `wineasio-settings` is in PATH: `which wineasio-settings`
2. Check PyQt is installed: `python3 -c "from PyQt5.QtWidgets import QApplication"`
3. Try launching manually: `wineasio-settings`

### Wine 11: "Unix library not found"

Ensure both PE and Unix libraries are installed:

```sh
# Check files exist
ls -la /opt/wine-stable/lib/wine/x86_64-windows/wineasio64.dll
ls -la /opt/wine-stable/lib/wine/x86_64-unix/wineasio64.so
```

### Wine 11: DLL not loading

Make sure the DLL is marked as a Wine builtin:

```sh
sudo winebuild --builtin /opt/wine-stable/lib/wine/x86_64-windows/wineasio64.dll
```

`Makefile.wine11` already does this for both architectures after linking. Note
that it swallows failures (`2>/dev/null || true`), so if the driver is not
picked up, verify the marker is actually there:

```sh
strings wineasio64.dll | grep -c 'Wine builtin DLL'   # must be 1, not 0
```

### 32-bit: regsvr32 fails with exit 3 (LoadLibrary failed)

Symptom, visible with `WINEDEBUG=+loaddll`:

```
err:module:import_dll Library libgcc_s_dw2-1.dll (which is needed by
L"C:\windows\syswow64\wineasio.dll") not found
```

`i686-w64-mingw32-gcc` links the GCC runtime dynamically by default, and
`libgcc_s_dw2-1.dll` does not exist in any Wine prefix — so the DLL cannot even
be loaded, long before any ASIO call happens. The 64-bit build is unaffected,
which is why this only shows up with 32-bit plugin hosts under WoW64.

Fixed since the `-static-libgcc` change in `Makefile.wine11`. If you build
32-bit outside that Makefile, add the flag yourself and check that both
variants import the same libraries:

```sh
x86_64-w64-mingw32-objdump -p wineasio.dll | grep 'DLL Name'
# expected: ADVAPI32.dll, KERNEL32.dll, msvcrt.dll — and nothing else
```

### JACK not connecting / PipeWire-JACK

1. If using PipeWire, ensure `pipewire-jack` (and `pipewire-jack:i386` for 32-bit apps) is installed.
2. **Disable `jackdbus` & Enable Global PipeWire-JACK:**
   If `jackd2` or `jackdbus` is installed on your Linux distribution, D-Bus may automatically activate `jackdbus auto`, which attempts to take over hardware soundcards directly and causes PipeWire-JACK / WineASIO to fail or hang.
   To permanently disable `jackdbus` and enable **global system-wide PipeWire-JACK** (so all 64-bit and 32-bit apps automatically use PipeWire without needing `pw-jack`):
   ```sh
   sudo ./setup-pipewire-jack.sh
   ```
   To check status:
   ```sh
   ./setup-pipewire-jack.sh --status
   ```
3. WineASIO automatically prioritizes PipeWire's `libjack.so.0` path (`/usr/lib/.../pipewire-0.3/jack/libjack.so.0`) to avoid conflicts with traditional inactive `jackd` sockets (`status=0x11`).
4. To configure PipeWire's default sample rate persistently across reboots (e.g., 44.1 kHz), select it in `wineasio-settings` (which writes `~/.config/pipewire/pipewire.conf.d/10-clock.conf` automatically), or create the file manually:
   ```spa-json
   context.properties = {
       default.clock.rate          = 44100
       default.clock.allowed-rates = [ 44100 48000 88200 96000 192000 ]
   }
   ```
5. Check running ports with `jack_lsp` (or `pw-jack jack_lsp`).

### 32-bit apps: crash on playback (`c0000409`) or sample rate reads 0 Hz

Symptom: In 32-bit DAWs (such as OpenMPT 32-bit), WineASIO initializes, but crashing occurs on playback or selecting WineASIO gives:
```
wineasio:err: Unhandled exception code c0000409
```
This is caused by a struct ABI alignment mismatch between 32-bit Linux (where `double` aligns to 4 bytes in SysV i386 ABI) and 32-bit Windows (where `double` aligns to 8 bytes). This offset error caused `GetSampleRate()` to return `0.000000 Hz`, triggering division-by-zero crashes in DAWs.

**Fix:** `Makefile.wine11` compiles 32-bit multiarch Unix libraries with `-malign-double`, and all cross-boundary pointer fields in `unixlib.h` (including `asio_create_buffers_params.buffer_infos` and `asio_future_params.opt`) use fixed-width `UINT64` so 32-bit PE ↔ 64-bit Unix calls under Pure New WoW64 (such as Wine 11.0 `wine-stable` on Ubuntu 26.04+) have identical 32/64-bit struct layouts.

### 32-bit apps not finding WineASIO (`status 0xc0000135`)

Depending on your Wine distribution:
- **On Multiarch Wine (Ubuntu/Debian)**: `wineasio.so` must be 32-bit ELF and installed in `i386-unix/`.
- **On Pure WoW64 Wine**: `wineasio.so` must be 64-bit ELF and installed in `x86_64-unix/`.
- `Makefile.wine11` handles this automatically during `make -f Makefile.wine11 install32`.
- DLLs are copied to both Wine's library directory and WINEPREFIX's `system32` / `syswow64`.

---

## Technical Details (Wine 11 Architecture)

Wine 11 requires a split PE/Unix architecture:

| Component | Description | Built With | Install Location |
|-----------|-------------|------------|------------------|
| `wineasio64.dll` | 64-bit PE DLL (Windows code) | mingw-w64 `-m64` | `x86_64-windows/` |
| `wineasio64.so` | 64-bit Unix library (JACK interface) | gcc `-m64` | `x86_64-unix/` |
| `wineasio.dll` | 32-bit PE DLL (Windows code) | mingw-w64 `-m32` | `i386-windows/` |
| `wineasio.so` (Multiarch) | 32-bit Unix library (with `-malign-double`) | gcc `-m32 -malign-double` | `i386-unix/` |
| `wineasio.so` (Pure WoW64) | 64-bit Unix library for 32-bit PE | gcc `-m64` | `x86_64-unix/` |

The PE DLL handles:
- COM/ASIO interface
- Registry configuration
- Host application callbacks

The Unix SO handles:
- PipeWire/JACK connection and audio processing
- Real-time audio callbacks
- Buffer management

Communication between PE and Unix uses Wine's `__wine_unix_call` interface.

---

## File Structure

```
wineasio/
├── asio_pe.c           # PE-side code (Wine 11)
├── asio_unix.c         # Unix-side code (Wine 11)
├── unixlib.h           # Shared interface definitions
├── Makefile.wine11     # Wine 11+ build system
├── Makefile            # Legacy build system
├── asio.c              # Legacy combined code
├── wineasio.def        # Export definitions
├── gui/                # PyQt control panel
│   ├── settings.py     # Main settings GUI
│   └── ui_settings.py  # UI definitions
├── docs/               # Documentation
│   ├── DEVELOPMENT.md              # Developer guide
│   ├── WINE11_PORTING.md           # Wine 11 porting details
│   ├── WINE11_WOW64_ARCHITECTURE.md
│   └── WINE11_WOW64_32BIT_SOLUTION.md
├── tests/              # Test programs
│   └── test_asio_*.c
└── docker/             # Docker build environment
```

---

## Change Log

See [CHANGELOG.md](https://github.com/giang17/wineasio/blob/master/CHANGELOG.md) for the full changelog.

---

## Contributing

Contributions are welcome! Please test with:
- Wine 11.x (new architecture)
- Various DAWs (FL Studio, Reaper, Ableton, Bitwig, etc.)
- Both 32-bit and 64-bit applications

---

## Legal

Copyright (C) 2006 Robert Reif  
Portions copyright (C) 2007 Ralf Beck  
Portions copyright (C) 2007 Johnny Petrantoni  
Portions copyright (C) 2007 Stephane Letz  
Portions copyright (C) 2008 William Steidtmann  
Portions copyright (C) 2010 Peter L Jones  
Portions copyright (C) 2010 Torben Hohn  
Portions copyright (C) 2010 Nedko Arnaudov  
Portions copyright (C) 2011 Christian Schoenebeck  
Portions copyright (C) 2013 Joakim Hernberg  
Portions copyright (C) 2020-2023 Filipe Coelho  
Portions copyright (C) 2026 Wine 11 Port Contributors

The WineASIO library code is licensed under LGPL v2.1, see COPYING.LIB for more details.
The WineASIO settings UI code is licensed under GPL v2+, see COPYING.GUI for more details.

### ASIO SDK Note

WineASIO does **not** require the Steinberg ASIO SDK to build. All ASIO interface definitions (structures, constants, enums) are implemented independently in this project. This is legally permissible as APIs and interfaces are not copyrightable.

Older documentation (e.g., wiki pages from 2011) may mention downloading `asio.h` from Steinberg - this is no longer necessary. Additionally, Steinberg has since released the ASIO SDK under GPLv3 (the "Open Source" variant), making it compatible with open source projects.

ASIO is a trademark of Steinberg Media Technologies GmbH.
