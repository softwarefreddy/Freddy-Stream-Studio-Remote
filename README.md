# Freddy Stream Studio Remote

![Freddy Stream Studio Remote — Android test build, with an actual disconnected preview of the previous V3 mixer](feature-banner.png)

**Your desktop mixer, in your hand.** Freddy Stream Studio Remote is a local-first Android companion for Freddy Stream Studio. It is designed to let creators adjust desktop channel volume and mute from their phone or tablet without sending audio through the phone or relying on a hosted mixer service.

> **TESTING ONLY — please read before installing.** This Android preview requires a compatible Freddy Stream Studio desktop test build. Native phone-to-desktop pairing and live hardware testing are still in progress. The older publicly released Studio installers do not contain this matching Remote Control service.

[Download the Android testing APK](https://github.com/softwarefreddy/Freddy-Stream-Studio-Remote/releases/download/remote-testing-1/Freddy-Stream-Studio-Remote-Testing.apk) · [SHA-256 checksum](SHA256SUMS.txt) · [Test report](TEST-REPORT.md)

## What this release includes

- **Six-channel mixer:** Game, Chat, Media, Aux, Stream Mix and Mic.
- **Touch controls:** drag a channel fader, adjust gain with plus/minus buttons or mute/unmute it. The desktop must confirm that a channel is available for remote control; unsupported controls stay disabled.
- **Console-inspired interface:** colour-coded channels, distinctive icons, circular confirmed volume readouts, illuminated fader rails and a compact mixer-first layout. Portrait typically uses a three-by-two grid, while wider landscape/tablet displays can fit all six in one row; narrower screens scroll.
- **Local discovery:** optionally discover Freddy Studio service announcements on your private network. Selecting a result only fills its address; it does not authenticate the computer or connect automatically.
- **Secure local pairing:** connect with a TLS-protected WebSocket, independently verify the desktop's SHA-256 certificate fingerprint and use its fresh one-time pairing code.
- **Remember trusted studios:** opt in to remembering a verified certificate fingerprint for that exact private network endpoint after successful pairing. Trusted studios may be selected or forgotten individually. Every new connection still requires a fresh pairing code.
- **Desktop-confirmed state:** the app polls confirmed mixer state while visible and coalesces fast slider changes. Unknown values show as unavailable instead of fabricated audio meters.

Remote effects editing, changing physical output devices, streaming audio to the phone, a cloud relay and iPhone/iPad browser control are not part of this APK.

## Requirements

| Component | Requirement |
|---|---|
| Phone or tablet | Android 9 or newer (API 28+) |
| Desktop | Matching Freddy Stream Studio **Windows Rev105/106** or **Linux route40** trusted-identity/remote-control test build |
| Network | Both devices on the same trusted private Wi-Fi/LAN, with the desktop's selected private IPv4 address reachable |
| Pairing | The desktop's displayed secure address, complete SHA-256 certificate fingerprint and current one-time code |

A compatible desktop public release is **pending**. If you do not already have the matching desktop test build, installing the phone APK alone will not let you control your computer. See the [Freddy Software download hub](https://github.com/softwarefreddy/softwarefreddy) for public desktop release announcements.

## Install the test APK

1. Download [Freddy-Stream-Studio-Remote-Testing.apk](https://github.com/softwarefreddy/Freddy-Stream-Studio-Remote/releases/download/remote-testing-1/Freddy-Stream-Studio-Remote-Testing.apk) from this repository, not an unknown mirror.
2. Confirm the SHA-256 checksum listed below or in [SHA256SUMS.txt](SHA256SUMS.txt).
3. **If you previously installed V1–V4 of the testing app, uninstall that earlier Remote app first.** These builds used different private testing signing keys. Android correctly prevents an in-place update signed by a different key; uninstalling the earlier Remote removes its app data. Your Freddy Studio desktop installation is unaffected.
4. Open the downloaded APK on Android and use the normal Android installation flow. If the device blocks sideloading, follow the Android installation prompt for this specific source or choose not to install. Do not disable device-wide security protections.
5. Launch **Freddy Stream Studio Remote**.

The APK carries a locally generated **private testing signature**, verified for the exact file identified here. It has not been published on Google Play or independently security-certified. An Android signing signature is separate from the desktop connection certificate fingerprint.

**Current artifact:** app version 1.4 (version code 5)

| File | SHA-256 |
|---|---|
| Freddy-Stream-Studio-Remote-Testing.apk | `ed9e20101a7b29bb32002f6ab1076bfe92e2454bf6c31cb2271eb58b6f32c0ea` |

On desktop, you can calculate the file's SHA-256 without running it:

**Windows PowerShell**
```powershell
Get-FileHash .\Freddy-Stream-Studio-Remote-Testing.apk -Algorithm SHA256
```

**Linux/macOS**
```sh
sha256sum Freddy-Stream-Studio-Remote-Testing.apk
# macOS: shasum -a 256 Freddy-Stream-Studio-Remote-Testing.apk
```

## Connect your phone to your studio

### 1. Start Remote Control on your desktop

- Open a matching Freddy Stream Studio test build on Windows or Linux.
- Go to **Settings → Remote Control**.
- Select your computer's private LAN IPv4 address and enable the secure remote service. The remote stays disabled by default.
- If available, enable the optional local discovery advertisement.
- Keep the displayed **WSS address, certificate SHA-256 fingerprint and fresh one-time pairing code** visible on the desktop.

### 2. Find or enter the address on Android

1. Open the phone app and choose **Connection**.
2. Tap **Discover Studio Computers → Discover on local network** if you want to find advertised studios on your LAN. Select your own studio from the list, or enter the exact address manually.
3. Example address (replace with yours): `wss://192.168.1.10:8769/mixer`.

Discovery only provides candidate addresses. A matching studio name is **not** proof of identity. It cannot auto-approve a certificate, exchange a pairing code or establish a connection. Discovery stops when you leave the connection tab, pause the app, begin pairing or press **Stop discovery**.

### 3. Verify and pair

1. Compare every digit of the desktop's **64-hexadecimal-character SHA-256 certificate fingerprint** with the one you enter on Android.
2. Enter the desktop's current **24-hexadecimal-character one-time pairing code**.
3. Optionally check **Remember verified certificate after successful pairing**.
4. Tap **Pair securely**. Return to the Mixer tab once the secure connection is confirmed.

On each new connection you must use a fresh one-time pairing code. If the desktop supplies a remembered certificate identity for the same address, the optional saved fingerprint can eliminate re-entering that fingerprint, but it does not eliminate TLS verification or pairing. 

### 4. Adjust your mix

Use the channel's fader or the plus/minus buttons to change gain, and **Mute** to toggle mute on supported channels. Gain percentages report desktop-confirmed values, not microphone intensity or a simulated audio meter. The desktop retains control of the audio routing, FX and output devices.

### 5. Disconnect, reset or forget a studio

Tap **Disconnect** on Android when finished, or disable the remote service on the desktop to revoke its active session. Remembered fingerprints are optional and stored in app-private preferences, tied to the exact private IPv4 address, port and path. The app does not save pairing codes or authentication tokens over restarts.

If the desktop's certificate changes or expires, do not bypass the verification error. On the phone's **Connection** tab use **Forget trusted studio / verify again**, then compare the new fingerprint with the desktop and pair using a fresh code. An address or port change is treated as a different endpoint. You can forget each saved studio from the trusted list separately.

## Privacy and network boundaries

- Native remote control is intended for the same trusted private LAN. There is no required cloud account, remote subscription or Freddy-hosted relay for this connection.
- **Do not forward the native remote port to the public Internet.** Use only the selected private address. If your firewall needs permission, follow the operating system's trusted-private-network rules rather than disabling the firewall.
- The app requests Android's Internet permission for local network communication. It does **not** request microphone, camera or file-access permission.
- TLS validates the independently verified certificate fingerprint. No certificate trust bypass or insecure HTTP fallback is provided.
- Optional browser access, including any owner-managed Cloudflare setup, belongs to a separate desktop/browser pilot and requires an appropriately trusted TLS path and owner-supplied account/configuration. It is **not** the native Android connection. This APK neither creates cloud billing nor shares a Cloudflare account or tunnel.

## What if it does not connect?

| Symptom | What to check |
|---|---|
| No studios found | Check the matching desktop test build and its discovery advertisement, the same private LAN and local network permissions/firewall. Use the exact displayed WSS address manually if discovery is unavailable. Guest networks may isolate devices. |
| Fingerprint mismatch / certificate error | Compare the full fingerprint with the desktop, and ensure its current certificate is valid for the exact private address. Forget outdated trusted records and verify again; do not accept a different certificate without checking. |
| Pairing code rejected | Generate a fresh code from your compatible desktop service. Codes are one-time and time-limited. |
| Channel reads Offline or No data | Check the desktop remote connection and assigned audio source. The app leaves unavailable controls disabled rather than displaying invented gain. |
| Android refuses to update | Uninstall the previous Remote test APK before installing this build because the earlier test signing keys differ. |

## Interface preview

<img src="android-mixer-preview.png" width="390" alt="Actual Freddy Stream Studio Remote V3 Android screen, disconnected; six offline channel controls and no data displayed.">

*Actual Android screenshot from a previous V3 test, cropped to exclude Android system bars. V5 retains this mixer layout and adds the trust/discovery workflow. This is deliberately shown disconnected; it is not evidence of a completed V5 live audio test.*

For verified results and current limits, see [TEST-REPORT.md](TEST-REPORT.md).

## Support and feedback

Freddy is an independent software project developed in British Columbia, Canada. If you test the remote with a compatible desktop build, feedback about the Android version, desktop operating system, and observed issue helps improve it. Do not post pairing codes, private device addresses, tokens, private keys or other sensitive details in public issues.

- [Freddy Software website](https://freddysoftware.com/)
- [Project and desktop download hub](https://github.com/softwarefreddy)
- [Video demonstrations](https://www.youtube.com/@FreddySoftware)
- [Support development on Ko-fi](https://ko-fi.com/freddyai)

## Third-party acknowledgements

This repository shares the test APK and supporting documentation and graphics. It does not publish the Freddy Remote application source or a private signing key. Third-party components retain their original licence terms. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for bundled dependencies, licence texts and upstream source links.
