# TetherLink

Share your phone's internet with your PC — a self-hosted replacement for apps like PdaNet+,
with no trial timer and no license. Both ends are written in Rust.

- **Android app** — a foreground service that runs an HTTP `CONNECT` proxy on port `8888` and a
  SOCKS5 proxy on port `1080`. The networking core is Rust (`libtetherlinkd.so`), wrapped by a thin
  Java shell for the Android lifecycle and UI.
- **Windows client** — a single-file Rust/egui app that finds the phone over adb, forwards the proxy
  ports, runs a byte-counting relay on `127.0.0.1:8890`, and sets/restores the Windows system proxy
  (WinINET). It health-checks the link by speaking a real `CONNECT`, reconnects on drop, and restores
  the previous proxy settings when you disconnect or close it.

## Downloads

Get the two files from the [latest release](../../releases/latest):

| File | What it is |
|---|---|
| `TetherLink-2.1.1-win-x64.exe` | Windows client (no installer, no dependencies) |
| `TetherLink-2.1.1.apk` | Android app (`arm64-v8a` + `x86_64`) |

## How it works

```
[Windows apps] -> WinINET proxy 127.0.0.1:8890
                    -> relay (byte counters, health check)
                    -> adb forward tcp:8888
                    -> phone: Rust proxy (HTTP CONNECT + SOCKS5)
                    -> mobile data / Wi-Fi
```

Traffic leaves through the phone, so the carrier sees ordinary phone traffic rather than USB
tethering. No root is required on the phone.

## Quick start

1. Enable **USB debugging** on the phone and connect the cable.
2. Sideload the APK, open **TetherLink**, and tap **Start service**. Keep the notification alive.
3. Run `TetherLink-2.1.1-win-x64.exe` and press **Connect**.

The client can also push the APK to `Download/` if the app is missing, open the app on the phone,
and pick the phone IP automatically for LAN mode.

### Modes

- **Auto** — USB when adb sees the phone, otherwise LAN.
- **USB (adb)** — works even when the phone's native USB tethering is off.
- **LAN (RNDIS/hotspot)** — uses the phone's IP, e.g. `10.199.100.185:8888`.

## Limitations

- Coverage is at the **system proxy** level: browsers, Edge/Chrome, Office and most WinINET apps.
  Apps that ignore the Windows proxy (Telegram Desktop, some launchers/games) need the SOCKS5
  endpoint directly: `127.0.0.1:1080`.
- There is no TUN/full-tunnel mode yet.
- The APK is sideloaded. Some OEM ROMs (e.g. MIUI/HyperOS) block adb installs until
  *Developer options → Install via USB* is enabled; installing by tapping the APK in the file
  manager always works if the ROM allows unknown sources for that app.
- The Android build in this release was validated with the device's own `PackageParser` and the
  system installer, but installs were blocked on the test device by a ROM policy, so the on-device
  runtime test of the APK is pending.

## Build from source

Windows client (Rust ≥ 1.75, MSVC): `cargo build --release` in the desktop crate.

Android core: `cargo build --release --target aarch64-linux-android` (and `x86_64-linux-android`)
with an NDK r27 toolchain; the resulting binary is packed as
`lib/arm64-v8a/libtetherlinkd.so` next to the thin Java shell and signed with `apksigner`.

## License

MIT — see [LICENSE](LICENSE).
