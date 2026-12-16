# PadMirror — agent guide

Guidance for AI agents working in this repository. The product is **PadMirror**; the repo folder (`MirrorScreen`) and the remote (`IpadMirror`) use other names. All three mean the same project.

## What this is

PadMirror V1 is a **Windows 10/11 x64 AirPlay Screen Mirroring receiver** for iPad with exactly one runtime path:

    iPad → AirPlay/RAOP over LAN → UxPlay native receiver compiled into PadMirror.exe
         → GStreamer (D3D11 H.264/H.265 decode + render; AAC-ELD/ALAC → WASAPI2)
         → Qt Widgets UI

It is distributed under GPL-3.0-or-later because it links UxPlay-derived GPLv3 code. That is not a choice.

**Never reintroduce** (a hard product decision, and the release scanner enforces it): USB/QuickTime capture, drivers (`.sys`/`.inf`), libusb/UsbDk/Zadig, the Python USB bridge, the loopback HTTP API, an external `uxplay.exe`, RTP relay, OBS integration, QML/Qt Quick, or a second transport/media pipeline. V1 also has no recording, screenshots, filters/HDR, remote control, multi-device or 120 FPS target.

## Git

- **`Stable`** (capital S) is the working branch and the one on origin. `main` is also on origin but predates the AirPlay-only rewrite and is far behind. Confirm the target with the user before opening a PR; the default target may be `main`.
- A lowercase `stable` ref still exists in this clone as a packed ref at an older commit (`29e8d84`). On Windows the loose `Stable` ref shadows it, so `git log stable` shows the `Stable` commit. Always type `Stable`, and never run `git branch -d stable` here: both names resolve to the same ref file.
- This clone's remote-tracking refs can be stale (`git branch -r` showed only `origin/main` while `origin/Stable` existed). Check the remote itself with `git ls-remote --heads origin` before reasoning about what is on origin.
- 100+ `worktree-agent-*` branches live in `.claude/worktrees/` in this clone only, not on origin, and they swamp `git branch -a`. They belong to agent tooling: filter them out (`| grep -v worktree-agent`) and do not delete them unprompted.
- Recent commits follow Conventional Commits in English: `feat(ui): …`, `perf(media): …`, `feat(airplay): …`.

## Build and test

No formatter, linter or typecheck is configured; the compiler is the gate (`/W4 /permissive- /EHsc` on PadMirror targets, `/W0` on vendored C). Run `git diff --check` before finishing.

Portable unit tests — no Qt/GStreamer needed, any OS:

```bash
cmake -S . -B build/core -DPADMIRROR_BUILD_APP=OFF -DPADMIRROR_BUILD_TESTS=ON
cmake --build build/core
ctest --test-dir build/core --output-on-failure
ctest --test-dir build/core --output-on-failure -R receiver_config_test   # one test
```

Full Windows build (PowerShell, from the repo root):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\build-windows.ps1 -SkipInstaller  # fast loop
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\build-windows.ps1                 # release; final verification needs this
```

Before it builds, the script provisions MSVC 2022 x64, Qt 6.8.3, CMake/Ninja, GStreamer 1.28.5 MSVC and Inno Setup into `D:\PadMirrorTools` and `%LOCALAPPDATA%` (downloads on first run, writes user env vars `QTDIR`, `GSTREAMER_ROOT_X86_64`, `PADMIRROR_MSVC_ROOT`). It then rebuilds `build\windows-x64\stage` from scratch and overwrites `dist\`. It puts its own CMake/Ninja on PATH, so do not assume `cmake` is on PATH in a plain shell.

- `-InstallMissing:$false` skips provisioning when the roots already exist (quote the argument in Git Bash).
- Staged runtime checks: `.\build\windows-x64\stage\PadMirrorRuntimeCheck.exe` and `.\build\windows-x64\stage\PadMirror.exe --check-runtime`. Expect `OK` and `USB=NOT_INCLUDED`.
- Manual build with dependencies already present: see `docs/build.md`.
- The unit tests cover config normalization and identity/MAC generation only. They say nothing about iPad compatibility.

## Architecture

Sources are listed explicitly in CMake, so a new file needs a line in the `CMakeLists.txt` that owns it.

- `src/support` → `padmirror_support`: `ReceiverConfig`, `ReceiverIdentity`. **No Qt, no GStreamer.** The only target built with `-DPADMIRROR_BUILD_APP=OFF`, and the only one tests link against.
- `third_party/libplist` → `padmirror_libplist`: vendored C core.
- `third_party/uxplay-native` → `padmirror_uxplay_native`: vendored UxPlay C (RAOP/RTSP, pairing/crypto, mDNS, GStreamer renderers) plus PadMirror's MSVC glue in `msvc/`.
- `src/airplay` → `padmirror_airplay`: `UxPlayReceiver`, the RAII C++ wrapper over the native API (`extern "C"` callbacks named `ux*`).
- `src/app` → `padmirror_app_support`: Qt Widgets — `AirPlayController`, `ApplicationSettings`, `MainWindow`, `SettingsDialog`, `DiagnosticsDialog`, `Logging`, `RuntimeDependencies`.
- `src/main.cpp` → `padmirror_app` = `PadMirror.exe`. `src/runtime_check_main.cpp` → `padmirror_runtime_check` = `PadMirrorRuntimeCheck.exe`, which recompiles `app/RuntimeDependencies.cpp` with only Qt6::Core + GStreamer. Keep that file free of Widgets/airplay dependencies.

Dependencies point downward only (`app` → `airplay` → `support`); `support` must never include the layers above it. Namespaces mirror the directories: `padmirror::support`, `padmirror::airplay`, `padmirror::app`. Includes are rooted at `src/` (`"app/SettingsDialog.h"`, `"support/ReceiverConfig.h"`).

## Runtime rules

- **Threads.** Native callbacks run on UxPlay's threads and never touch widgets. `AirPlayController` hops to the Qt event loop with `QMetaObject::invokeMethod(..., Qt::QueuedConnection)`; volume/mute cross threads through atomics in `ReceiverContext`. Diagnostics snapshots are throttled to 4 Hz in `ReceiverContext::updateDiagnostics` (250 ms) to cut event-loop overhead; state changes are not throttled. Keep that split.
- **Start order** (`UxPlayReceiver::start`): normalize config → GStreamer → audio renderer → video renderer → `raop_init` → bind listener → `dnssd_init` → register `_raop._tcp`, then `_airplay._tcp` **last**, so iPads never discover a dead listener. Every failure path calls `releaseLocked()`, which tears down in reverse. Preserve both orders.
- **Settings.** Persisted via `QSettings` (`receiver/*`, `network/bindAddress`, `audio/*`, `behavior/*`) and always passed through `normalizeReceiverConfig()` on load and save. `receiverRestartRequired()` decides whether a change restarts the receiver (name, quality profile, bind address, max FPS) or applies live (volume, mute, the rest).
- `maxFps` is forced to 60 and the FPS selector is disabled: V1 advertises one cadence. A `bindAddress` that is empty, `"auto"` or invalid means auto-select; otherwise it is an IPv4 literal. Auto-selection skips virtual/VPN adapters (`lib/mdnsd/mdnsd.c`).
- **Logging.** `installLogging()` sends Qt messages to `padmirror.log` and redirects native stderr to `gstreamer.log`, both under Qt's `AppLocalDataLocation` (4 MiB rotation, one `.1` backup). The console stays quiet unless `PADMIRROR_VERBOSE_LOG=1`. Use `qDebug`/`qInfo`/`qWarning` in C++; `logger_log`/`fprintf(stderr)` in C.
- **UI.** Qt Widgets only. Video renders into the HWND of a `WA_NativeWindow` child widget via `d3d11videosink`. Closing the window hides it to the system tray; quitting is done from the tray menu, which stops the receiver first. F11 or double-click toggles fullscreen; Escape leaves it.

## Media pipeline

Current values live in `third_party/uxplay-native/renderers/` and in `initializeVideoRenderer` (`src/airplay/UxPlayReceiver.cpp`):

    video: appsrc → h264parse config-interval=-1 disable-passthrough=true → d3d11h264dec
                 → d3d11convert → queue max-size-buffers=1 leaky=downstream → d3d11videosink sync=false
    audio: appsrc (leaky downstream, 80 ms) → queue leaky=downstream (40 ms)
                 → audioconvert (F32LE) → audioresample quality=6 → volume → audioconvert → level
                 → wasapi2sink low-latency=true buffer-time=40000 latency-time=10000 sync=false

- The H.265 pipeline is the same video launch string with `h264` replaced by `h265`, so keep those substrings intact when editing it.
- AAC-ELD (AOT-39) is decoded in-process by a dynamically loaded `libfdk-aac-2.dll` **before** appsrc; `avdec_aac` cannot decode it. ALAC uses `avdec_alac`.
- The only leaky video queue sits **after** the decoder. Never drop encoded access units before the parser/decoder: it breaks the prediction chain.
- Both sinks run `sync=false` on a REALTIME clock; A/V timing is re-anchored by hand (`videoClockOffset` in `uxVideoProcess`, audio NTP re-anchoring and a 150 ms lead cap in `audio_renderer.c`). Flush/reset must clear that accounting.
- Set decoder low-latency properties only when the element actually exposes them; they vary by GStreamer/driver version.
- Change a value here ⇒ update `docs/architecture.md` in the same change.

## Packaging and licensing

- `Assert-NoForbiddenPayload` in `scripts/build-windows.ps1` fails the release if the stage contains a directory named `usb`, `quicktime`, `capture-driver`, `UsbDk`, `usb-bridge`, `obs-plugin`, `qml` or `QtQml`; any `.sys`/`.inf`, `libusb*.dll`, `wintun.dll` or `uxplay.exe`; or a `uxplay` directory outside `licenses\UxPlay`. Innocent names trip it too.
- A new GStreamer element must be covered by the `$requiredPlugins` manifest in the build script **and** by the factory checks in `RuntimeDependencies::missingComponents()`, otherwise the staged runtime check fails.
- `scripts/configure-airplay-firewall.ps1` and the installer firewall task (unchecked by default, needs UAC) modify Windows Firewall. Never run the helper from build or test automation.
- Vendored code keeps its upstream license headers; the UxPlay baseline and local-modification scope are recorded in `third_party/README.md`. Changing a dependency version or the plugin manifest means re-checking `LICENSES/`: `LICENSES/THIRD_PARTY.md` lists what must ship and why.

## Gotchas

- `third_party/uxplay-native/lib/CMakeLists.txt` and `renderers/CMakeLists.txt` are unused upstream leftovers. Only `third_party/uxplay-native/CMakeLists.txt` is buildable, so add native sources there. (`mux_renderer.c` is not compiled.)
- The ABI is fixed: MSVC 2022 x64, Qt 6.8.3 `msvc2022_64`, GStreamer 1.28.5 MSVC, OpenSSL from the GStreamer bundle. Never mix MinGW Qt/GStreamer into MSVC targets.
- `libfdk-aac-2.dll` is not provisioned by `install-build-dependencies.ps1`. The build copies it from `<ToolsRoot>\msys64\{ucrt64,mingw64}\bin` (`D:\PadMirrorTools` by default) and only **warns** when it is missing; the staged runtime check then fails. A new machine needs that DLL copied over or MSYS2 installed.
- The raw output in `build\windows-x64\src\` is not self-contained (no bundled GStreamer plugins). Run and test from `build\windows-x64\stage\`.
- **Docs lag code.** `docs/architecture.md`, `.claude/CLAUDE.md` and `README.md` still describe the older pipeline (3-buffer video queue, non-leaky 200 ms audio queue, `wasapi2sink low-latency=false`) and a 30/60 FPS option. The values in this file come from the current source. `docs/plans/` and `docs/specs/` (dated English design docs) are current for the newest features.
- README and `docs/*.md` prose are in Vietnamese; code comments, UI strings, commits and design docs are in English.
- A `spec-gate` hook from the spec plugin may be active. When it is, Bash is limited to read-only commands (`git push` included), edits outside `specs/` need an approved spec, and spec documents must be written through a `spec:planner` subagent. Follow its message or ask the user; never route around it. Only the user can switch it off (`/spec:gate off`).

## Before calling work done

1. Portable tests pass.
2. Full Windows build and CTest pass, without `-SkipInstaller` for final verification.
3. Both staged runtime checks pass.
4. `git diff --check` is clean.
5. The staged app goes start → Ready → stop → restart → fullscreen → tray hide/quit, with no firewall mutation.
6. iPad end-to-end behaviour (H.264/H.265, AAC-ELD, reconnect, rotation, long-session A/V sync) needs real hardware. If none is available, say so explicitly rather than implying it was tested.

Also read when relevant: `docs/build.md`, `docs/wifi.md`, `docs/latency-testing.md`, `third_party/README.md`, `LICENSES/THIRD_PARTY.md`.
