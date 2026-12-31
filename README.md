# Freddy Stream Studio Remote

![Freddy Stream Studio Remote — companion mixer](feature-banner.png)

**Your desktop mixer, in your hand.** Native Android companion to Freddy Stream Studio, with secure private-network pairing and six live channel controls.

[**Download Freddy Stream Studio Remote 1.5**](https://github.com/softwarefreddy/Freddy-Stream-Studio-Remote/releases/latest/download/Freddy-Stream-Studio-Remote.apk) · [Release notes](https://github.com/softwarefreddy/Freddy-Stream-Studio-Remote/releases/tag/v1.5.0) · [SHA-256 checksum](https://github.com/softwarefreddy/Freddy-Stream-Studio-Remote/releases/latest/download/SHA256SUMS.txt)

## Current release

| | |
|---|---|
| App | **1.5** (Android version code 6) |
| Android | 9 or newer (API 28+) |
| Desktop | Matching Freddy Stream Studio **v1.0.4** update for Windows/Linux; see [desktop downloads](https://github.com/softwarefreddy/softwarefreddy/releases) |
| Network | Reachable private IPv4 over trusted LAN or an existing private VPN |
| APK SHA-256 | `2658907c1c99760e3a2f7544c4d5d50751207bfd9459663cd3a52f261fc2da54` |

Phone-to-Windows operation has been confirmed on the maintainer's setup. Other devices and Linux hardware configurations still need validation. The exact APK was compiled locally, verified and signed with the owner's Android test identity; it is not Google Play certified. See [test report](TEST-REPORT.md).

## Features

- **Six-channel mixer:** Game, Chat, Media, Aux, Stream Mix and Mic. Matching desktop updates support those six roles even with extra Monitoring configured.
- **Touch controls:** drag a fader, adjust gain with plus/minus buttons, mute/unmute supported channels. Unknown or unavailable state stays disabled rather than fabricated.
- **Console-inspired layout:** colour-coded channel cards, circular confirmed volume readouts, portrait and landscape reflow.
- **Quick QR pairing:** scan the desktop QR using your phone camera, compare the complete SHA-256 fingerprint, then explicitly tap Pair securely. Paste pairing text or manually enter address, fingerprint and current code if needed.
- **Local discovery:** optionally discover advertised Freddy desktop addresses. Discovery never authenticates or connects automatically.
- **Verified certificate:** TLS connection checks the exact independently verified fingerprint. Optionally remember a verified certificate for that exact endpoint after successful pairing. Every new connection requires a fresh code.

The app controls gain and mute, not audio playback/transfer, remote commands, microphone capture, routing or FX. No hosted relay, cloud account or subscription is required for native remote control.

## Install or upgrade

1. Download [Freddy-Stream-Studio-Remote.apk](https://github.com/softwarefreddy/Freddy-Stream-Studio-Remote/releases/latest/download/Freddy-Stream-Studio-Remote.apk).
2. Verify the file against [SHA256SUMS.txt](https://github.com/softwarefreddy/Freddy-Stream-Studio-Remote/releases/latest/download/SHA256SUMS.txt). For example, Windows PowerShell: `Get-FileHash .\Freddy-Stream-Studio-Remote.apk -Algorithm SHA256`; Linux: `sha256sum Freddy-Stream-Studio-Remote.apk`.
3. **Upgrading from earlier Android Remote previews?** Uninstall the old phone app once, then install this APK and re-pair. The earlier signing identities differ; Android properly refuses an in-place update. Uninstall removes old app data, not your desktop mixer settings.
4. Install through Android's normal per-source installation flow. Do not disable device-wide security protections.

## Connect and pair

### Desktop

1. Update Freddy Stream Studio to a matching v1.0.4 Windows/Linux build when available.
2. Go to **Settings → Remote Control**.
3. Select the computer's appropriate private IPv4 address (not the phone's) and enable secure remote. The service is off by default.
4. Keep the current pairing QR, exact address, certificate fingerprint and current one-time pairing code visible. Never share the QR/code publicly.

### Android QR

1. Launch **Freddy Stream Studio Remote** and choose **Connection**.
2. Tap **Scan desktop QR**; grant the camera permission if you choose. Frames are decoded locally, never stored or uploaded.
3. Scan the QR from your own desktop. Compare the entire displayed fingerprint against the desktop. Tap the matching-fingerprint confirmation only if it matches.
4. Tap **Pair securely**. Return to Mixer and test a supported fader at a safe level; unsupported channels remain disabled.

### Manual or VPN fallback

If camera permission is declined, unavailable or discovery does not cross your existing private VPN:

1. Enter the exact desktop WSS address, such as `wss://192.168.1.10:8769/mixer` (replace with your own); or paste pairing text from your desktop with **Paste pairing text**.
2. Compare all 64 hexadecimal fingerprint digits. Enter the fresh 24-digit one-time code from the desktop.
3. Optionally remember the verified fingerprint after successful pairing, then tap **Pair securely**.

A saved pin is tied to the exact address. If the certificate changes, do not bypass the error: forget the saved studio only after independently verifying the new certificate, then use a fresh code. No pairing codes or session tokens are saved across restarts.

## Troubleshooting

| Symptom | What to check |
|---|---|
| No discovery results | Use the displayed private WSS address manually; discovery is LAN-only in typical networks. Confirm the desktop service is enabled and reachable on your trusted LAN/VPN. |
| Certificate mismatch | Compare the entire fingerprint; a changed remembered certificate requires deliberately forgetting and verifying again. No trust bypass. |
| Pair code expired | Obtain a fresh code and QR from your desktop. |
| Connected but all channels unavailable | Install the **matching desktop update**; earlier builds may not support the six-role map when more channels are configured. |
| Some channels unavailable | Check whether the corresponding desktop source is enabled; unavailable controls stay disabled for safety. |
| Android refuses update | Uninstall the earlier Remote preview and install the current APK; previous APK signing identities differ. |

## Privacy

Do not forward the native remote port to the public Internet. Only trusted private LAN or owner-managed private VPN destinations should be used. Optional discovery advertises only the enabled studio's address. Camera access is requested solely when the QR scanner is opened; no frames leave the phone. Remote controls do not transfer audio. The app does not request microphone or file access. Manual entry remains supported.

Version 1.5 preserves the existing authenticated protocol and certificate validation, adds QR scanning, and provides clearer mixer availability status.

## Interface

<img src="android-mixer-preview.png" width="390" alt="Actual earlier Android mixer screen, disconnected, with the six channel cards.">

*The image is an earlier actual disconnected layout reference. Version 1.5 retains the layout and adds QR pairing; it is not an image of a live connected 1.5 session.*

## Previous versions

[Earlier Remote preview and rollback assets](https://github.com/softwarefreddy/Freddy-Stream-Studio-Remote/releases/tag/remote-testing-1) remain available, but use the current matching desktop/Android versions together.

## Links

- [Freddy Software](https://freddysoftware.com/)
- [Desktop download hub](https://github.com/softwarefreddy/softwarefreddy)
- [YouTube](https://www.youtube.com/@FreddySoftware)
- [Support Freddy on Ko-fi](https://ko-fi.com/freddyai)

This repository publishes the app APK, documentation, graphics and third-party notices. The signing key and personal pairing data are never included. [Third-party notices and source links](THIRD-PARTY-NOTICES.md).

