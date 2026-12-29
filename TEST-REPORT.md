# Freddy Stream Studio Remote — Android test artifact report

**Build status: testing only.** This report concerns the exact Android version 1.4 / version code 5 artifact in this repository, not a verified native end-to-end product release.

## Artifact identity

- Package: `com.freddysoftware.streamremote`
- Visible name: Freddy Stream Studio Remote
- Minimum Android API: 28 (Android 9); target API: 34
- Manifest network permission: `android.permission.INTERNET`; no microphone or camera permission
- APK size: 1,070,075 bytes
- APK SHA-256: `ed9e20101a7b29bb32002f6ab1076bfe92e2454bf6c31cb2271eb58b6f32c0ea`
- APK signer certificate SHA-256: `605e05eeb20a18a4fb8e430b3e10f5d062ebb4ee9ea80883da735f94e59220ad`

The signer is a project-generated private **testing** certificate. APK Signature Scheme v3 verification succeeded. This is not a claim of Google Play approval, public-trust code signing, device compatibility beyond the stated build requirements or independent security certification. Previous Remote previews used different test keys, requiring uninstall/reinstall rather than disabling Android signature checks.

## Completed checks

| Check | Result |
|---|---|
| Native Java compilation, Android packaging, APK integrity and signature verification | Passed |
| Exact dependency SHA-256 verification of pinned OkHttp, Okio and Kotlin libraries | Passed |
| Discovery candidate validator | Passed: correct DNS-SD type, RFC1918 IPv4 address, valid port, optional correct version/path TXT fields; invalid and public addresses rejected |
| Discovery list logic | Passed: duplicate suppression, bounded candidates, lost/reset service handling, stale result rejection |
| Trusted endpoint validator | Passed: literal private WSS IPv4 required; malformed/encoded paths, query, fragment, credentials and public hosts rejected |
| Remembered certificate policy | Passed: exact canonical endpoint match; explicit opt-in plus verified TLS and authenticated pairing gate; changed pin rejected before explicit Forget; individual record removal and bounded records |
| Credential scope review | V5 code stores only verified public certificate fingerprints keyed by exact canonical private WSS endpoint in app-private preferences; no saved pairing codes or server session tokens |
| Prior shared protocol test (localhost, desktop remote test harness) | Passed: TLS with verified test certificate, untrusted certificate rejection, invalid auth rejection, one-time pairing, read/volume/mute state and bidirectional changes, allowlisted control operations, local-only bind. This is not V5 phone-to-desktop hardware validation. |
| Earlier V3 Android UI | User physically opened the earlier test APK; the disclosed screenshot shows actual disconnected interface. V5 retains the console layout. |

## Still to verify on physical devices

- V5 installation and all UI interactions on supported Android models.
- Real private-LAN DNS-SD discovery between Android and compatible Windows Rev105/106 / Linux route40 desktop test builds.
- Trusted certificate pin verification, fresh code pairing, saved-pin reuse, Forget and changed/expired certificate handling with the matching desktop implementation.
- Gain/mute changes and desktop/MIDI updates using actual sound hardware; source and unsupported channel state.
- Phone/tablet rotation, smaller-screen scrolling and accessibility.
- Device-specific firewall and guest Wi-Fi isolation behaviour.

No public desktop release or live hardware certification is implied. The separate browser/Cloudflare pilot is not part of this Android APK and still needs its distinct deployment and device verification.
