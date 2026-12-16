# TetherLink

Share your phone's internet with your PC — a self-hosted replacement for apps like PdaNet+,
with no trial timer and no license. Both ends are written in Rust.

- **Android app** — a foreground service that runs an HTTP `CONNECT` proxy on port `8888` and a
  SOCKS5 proxy on port `1080`. The networking core is Rust (`libtetherlinkd.so`), wrapped by a thin
  Java shell for the Android lifecycle and UI.
- **Windows client** — a single-file Rust/egui app that finds the phone over adb, forwards the proxy
  ports, runs a byte-counting relay on `127.0.0.1:8890`, and sets/restores the Windows system proxy
  (WinINET). It health-checks the link end to end, re-creates adb forwards when they vanish,
  reconnects on drop, and restores the previous proxy settings when you disconnect or close it.

## Downloads

Get the two files from the [latest release](../../releases/latest):

| File | What it is |
|---|---|
| `TetherLink-2.2.0-win-x64.exe` | Windows client (no installer, no dependencies) |
| `TetherLink-2.2.0.apk` | Android app (`arm64-v8a` + `x86_64`) |

## How it works

```
[Windows apps] -> WinINET proxy 127.0.0.1:8890
                    -> relay (byte counters, end-to-end health check)
                    -> adb forward tcp:8888
                    -> phone: Rust proxy (HTTP CONNECT + SOCKS5)
                    -> mobile data / Wi-Fi
```

Traffic leaves through the phone, so the carrier sees ordinary phone traffic rather than USB
tethering. No root is required on the phone.

## Quick start

1. Enable **USB debugging** on the phone and connect the cable.
2. Install the APK, open **TetherLink**, and tap **Start service**. Keep the notification alive.
3. Run `TetherLink-2.2.0-win-x64.exe` and press **Connect**.

The client can also push the APK to `Download/` if the app is missing, open the app on the phone
(`am start-foreground-service` first, then the activity), and detect the phone IP for LAN mode.

### Reliability

- The Windows proxy is written **only after** the whole chain answers a real `CONNECT`
  (`relay -> adb forward -> phone proxy`). If the phone does not answer, your settings are untouched.
- If the client ever dies while connected, the next start detects the leftover proxy
  (`127.0.0.1:8890`) and restores your normal internet settings automatically.
- The watchdog probes the relay (exactly the path browsers use), re-creates adb forwards when the
  adb server restarts, and relaunches the phone service before giving up.

### Modes

- **Auto** — USB when adb sees the phone, otherwise LAN.
- **USB (adb)** — works even when the phone's native USB tethering is off.
- **LAN (RNDIS/hotspot)** — uses the phone's IP, e.g. `10.199.100.185:8888`.

## Limitations

- Coverage is at the **system proxy** level: browsers, Edge/Chrome, Office and most WinINET apps.
  Apps that ignore the Windows proxy need the SOCKS5 endpoint directly: `127.0.0.1:1080`.
- There is no TUN/full-tunnel mode yet.
- Fresh installs of the APK are sideloaded. Some OEM ROMs (e.g. MIUI/HyperOS) block **adb installs**
  until *Developer options → Install via USB* is enabled; installing by tapping the APK in a file
  manager works when the ROM allows unknown sources for that app. **Updates are fine**: `adb install -r`
  works once the app is installed.

## Build from source

Windows client (Rust ≥ 1.75, MSVC): `cargo build --release` in the desktop crate.

Android core: `cargo build --release --target aarch64-linux-android` (and `x86_64-linux-android`)
with an NDK r27 toolchain; the resulting binary is packed as `lib/arm64-v8a/libtetherlinkd.so`
next to the thin Java shell and signed with `apksigner`.

## License

MIT — see [LICENSE](LICENSE).
