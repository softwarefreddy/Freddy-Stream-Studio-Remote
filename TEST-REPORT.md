# Freddy Stream Studio Remote 1.5 — verification report

## Android release
- Package: com.freddysoftware.streamremote
- App version: 1.5 (code 6), Android 9+ (min API 28), target API 34
- APK: Freddy-Stream-Studio-Remote.apk
- SHA-256: `2658907c1c99760e3a2f7544c4d5d50751207bfd9459663cd3a52f261fc2da54`
- Size: 1,287,019 bytes
- Locally generated Android test signing certificate SHA-256: `da725179572a327454b12c45ddff1d1fbfb4b5ff93126c9b856fbc385620f66a` (distinct from desktop TLS fingerprint and previous Android signing identity)
- Build: Android SDK 35, build-tools 36.0.0, Java 25/JBR; javac source/target 8, D8 min API 28.

## Passed
- Exact V5 source baseline hash verification.
- Existing DNS-SD validation: bounded candidates; private literal IPv4; valid service/port/TXT; deduplication; stale/lost/reset results.
- Existing saved pin validation: exact canonical endpoint; rejects credentials/public destinations/unsafe paths; opt-in and verified TLS plus authentication; changed remembered pin rejected until explicit Forget; bounded local records.
- 18 strict QR parsing and synthetic QR image encode/decode round-trip checks, including duplicate/unknown fields, version, malformed endpoint, invalid fingerprint/code and input-length rejection.
- Java source, aapt2 Android resources and D8 output compiled successfully.
- Android APK zipalignment and APK Signature Scheme v3 verified.
- Maintainer confirmed the matching Windows and Android phone test working. No universal compatibility claim.

## Limitations
Other Android devices, camera orientations and Linux hardware configurations require device-specific validation. No independent security certification or Play Store distribution. Native remote does not transmit or capture any audio. Camera is optional for on-device QR scanning, manual pairing remains. The desktop software must be a compatible build with corrected six-role mapping. Earlier Android variants used different private signing identities; this update requires one uninstall/reinstall and fresh pairing.

## Release
The exact verified bytes are published under the clean public name and prior release is retained for rollback. See [current release](https://github.com/softwarefreddy/Freddy-Stream-Studio-Remote/releases/tag/v1.5.0).

