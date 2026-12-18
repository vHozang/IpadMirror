# PadMirror

**AirPlay Screen Mirroring receiver from iPad to Windows — low-latency video and audio.**

[![Release](https://img.shields.io/github/v/release/vHozang/IpadMirror)](https://github.com/vHozang/IpadMirror/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078d4)](https://github.com/vHozang/IpadMirror/releases/latest)
[![License](https://img.shields.io/github/license/vHozang/IpadMirror)](LICENSE)
[![Build](https://img.shields.io/badge/build-MSVC%20%2B%20Qt%206%20%2B%20GStreamer-6a9fb5)](docs/build.md)

> 🇻🇳 [Phiên bản tiếng Việt bên dưới](#tiếng-việt) — README song ngữ.

---

## What is PadMirror?

PadMirror is a **native Windows AirPlay Screen Mirroring receiver**. Your iPad mirrors its screen to your PC over the local network, with hardware-decoded video and gapless audio. The UxPlay receiver is compiled **directly into** `PadMirror.exe` — no external `uxplay.exe`, no localhost RTP relay, no OBS.

```text
iPad
  → AirPlay / RAOP on the LAN
  → UxPlay native receiver (embedded in PadMirror.exe)
  → GStreamer
      • H.264/H.265 → D3D11 hardware decode & render
      • AAC-ELD/ALAC → libfdk-aac / GStreamer → WASAPI2
  → Qt Widgets UI (video rendered to a native HWND)
```

### Highlights

- ⚡ **Low latency** — hardware D3D11 decode/render path, audio decoded in-process by libfdk-aac
- 🧩 **Single binary** — receiver, mDNS, RTSP, pairing and rendering are all embedded
- 🔇 **Full audio** — AAC-ELD and ALAC support through WASAPI2
- 🖥️ **Simple UI** — Qt Widgets; F11/double-click for fullscreen, Esc to exit
- 🛠️ **Named receiver & FPS advertise** — rename the receiver, advertise 30/60 FPS, volume/mute, keep-awake while streaming, auto-fullscreen on connect

## Quick start

1. Download **`PadMirrorSetup.exe`** (installer) or **`PadMirror-portable.zip`** from [Releases](https://github.com/vHozang/IpadMirror/releases/latest).
2. Install (or unzip) and start **PadMirror**. Wait for the **Ready** state.
3. On the iPad: **Control Center → Screen Mirroring → PadMirror**.

> Screen Mirroring must always be started from the iPad — a receiver cannot initiate the session on its own.

### Requirements

| Requirement | Detail |
| --- | --- |
| OS | Windows 10 or Windows 11, x64 |
| GPU | Driver supporting GStreamer D3D11 H.264/H.265 decoding |
| Network | iPad and PC on the **same LAN/VLAN**, AP/client isolation **off** |
| Windows profile | Network set to `Private`; firewall must allow inbound `PadMirror.exe` |

The installer and portable package bundle Qt, the GStreamer plugins needed, the MSVC runtime and `libfdk-aac-2.dll` — no extra downloads at runtime.

### Wi-Fi troubleshooting

- Turn off **AP/client isolation** on the router; avoid guest networks.
- Keep the Windows network profile on **Private**.
- VPNs, Hyper-V/WSL virtual adapters or multiple NICs can make mDNS pick the wrong interface — disable unused adapters while diagnosing.
- The optional firewall helper (`dependencies\configure-airplay-firewall.ps1`) adds a rule for `PadMirror.exe` on Private/Domain networks — in the installer it is an **opt-in** task requiring UAC.

More: [Wi-Fi, discovery & firewall guide](docs/wifi.md) (Vietnamese).

## Build from source

Requirements: Windows 10/11 x64, PowerShell 5.1+, Python 3 in `PATH`, internet on first run. The build script provisions a portable MSVC 2022 toolchain, Qt 6.8.3, CMake/Ninja, GStreamer MSVC and Inno Setup automatically — no Visual Studio or vcpkg needed.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\build-windows.ps1
```

Outputs:

```text
build\windows-x64\stage\PadMirror.exe
build\windows-x64\stage\PadMirrorRuntimeCheck.exe
dist\PadMirror-portable.zip
dist\PadMirrorSetup.exe
dist\SHA256SUMS.txt
```

The script also runs unit tests, validates the staged runtime (decoders, D3D11/WASAPI sinks) and rejects forbidden payloads (USB drivers, libusb/UsbDk, external receivers) before packaging.

### Core tests (no Qt/GStreamer needed)

```bash
cmake -S . -B build/core -DPADMIRROR_BUILD_APP=OFF -DPADMIRROR_BUILD_TESTS=ON
cmake --build build/core
ctest --test-dir build/core --output-on-failure
```

Manual build details and dependency layout: [docs/build.md](docs/build.md) (Vietnamese).

## Project layout

```text
src/                    Application and AirPlay backend (C++20, Qt 6 Widgets)
  airplay/              UxPlay-derived receiver wired into the app
  app/                  MainWindow, settings, diagnostics, logging
  support/              Receiver config/identity shared with tests
third_party/
  uxplay-native/        UxPlay receiver, Playfair, llhttp, mDNS responder (vendored)
  libplist/             Apple property-list core (vendored, static)
ui/                     (archived) legacy QML views from earlier milestones
scripts/                build-windows.ps1, firewall helper, logo generator
installer/              Inno Setup script (PadMirror.iss)
tests/                  Receiver config & identity tests
docs/                   Architecture, build, Wi-Fi, latency guides (Vietnamese)
```

## Diagnostics & logs

The **Diagnostics** view shows receiver state, client, codec/resolution, sample rate and the log folder. Logs rotate at 4 MiB (one `.1` backup kept) under PadMirror's App Local Data directory:

- `padmirror.log` — Qt/application log
- `gstreamer.log` — native UxPlay/GStreamer stderr

## Scope (V1)

No recording, screenshots, filters, HDR, remote control, second display, multi-device, OBS integration or a 120 FPS target. 30/60 FPS is what the receiver *advertises*; actual FPS depends on the iPad, content, network, decoder and display.

## Documentation

| Document | Content |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | Runtime architecture and backend layout |
| [docs/build.md](docs/build.md) | Dependencies, manual build, packaging details |
| [docs/wifi.md](docs/wifi.md) | Network setup, mDNS discovery, firewall |
| [docs/latency-testing.md](docs/latency-testing.md) | Latency and stability measuring |
| [LICENSES/THIRD_PARTY.md](LICENSES/THIRD_PARTY.md) | Full third-party notices |

*(Documentation is written in Vietnamese.)*

## License

PadMirror is licensed under **GPL-3.0-or-later** — required by the GPLv3 UxPlay-derived receiver and Playfair code linked into the executable. Third-party components (OpenSSL, libplist, llhttp, mdnsd, GStreamer, Qt, fdk-aac) keep their own licenses; see [LICENSES/THIRD_PARTY.md](LICENSES/THIRD_PARTY.md) for the full inventory.

Copyright © 2026 Vũ Ngọc Hoàng.

---

<a id="tiếng-việt"></a>
## Tiếng Việt

**PadMirror là trình nhận AirPlay Screen Mirroring từ iPad trên Windows 10/11 x64**, tối ưu cho hình ảnh và âm thanh trực tiếp độ trễ thấp. Receiver UxPlay được biên dịch trực tiếp vào `PadMirror.exe` — không chạy `uxplay.exe`, không relay RTP qua localhost, không cần OBS.

### Cách hoạt động

```text
iPad → AirPlay/RAOP trong LAN → UxPlay native trong PadMirror.exe → GStreamer
  • H.264/H.265 → D3D11 hardware decode/render
  • AAC-ELD/ALAC → libfdk-aac / GStreamer → WASAPI2
→ Qt Widgets UI, video render vào HWND native
```

### Cài đặt & sử dụng

1. Tải **`PadMirrorSetup.exe`** (hoặc bản portable) tại [Releases](https://github.com/vHozang/IpadMirror/releases/latest).
2. Mở PadMirror, chờ trạng thái **Ready**.
3. Trên iPad: **Control Center → Screen Mirroring → PadMirror**.
4. **F11** hoặc double-click vùng video để fullscreen; **Escape** để thoát.

Yêu cầu: Windows 10/11 x64, GPU hỗ trợ D3D11 H.264/H.265, iPad và PC **cùng mạng LAN** (tắt AP/client isolation), network profile **Private**, firewall cho phép `PadMirror.exe`. Installer/portable đã tự chứa Qt, GStreamer, MSVC runtime và `libfdk-aac-2.dll`.

### Build từ mã nguồn

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\build-windows.ps1
```

Script tự provision MSVC portable, Qt 6.8.3, CMake/Ninja, GStreamer và Inno Setup — không cần cài Visual Studio hay vcpkg. Kết quả gồm app, runtime check, bản portable, installer và `SHA256SUMS.txt`.

### Phạm vi V1

Không có recording, screenshot, filter, HDR, remote control, second display, multi-device, OBS integration hay mục tiêu 120 FPS. Mức 30/60 FPS là khả năng quảng bá; FPS thực tế do iPad, nội dung, mạng, decoder và màn hình quyết định.

### Giấy phép

PadMirror phân phối theo **GPL-3.0-or-later** do liên kết mã nguồn gốc UxPlay GPLv3 và Playfair. Chi tiết các thành phần thứ ba: [LICENSES/THIRD_PARTY.md](LICENSES/THIRD_PARTY.md).

Copyright © 2026 Vũ Ngọc Hoàng.
