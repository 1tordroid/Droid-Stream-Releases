# Verify your Droid Stream download

Droid Stream is built from a **private source repository**. This public repository only hosts the **official, signed releases** (APKs, checksums and release notes). It has no source code.

You can check that an APK you downloaded is the real one like this.

## 1. Signing certificate (most important)

Every official APK is signed with this certificate (SHA-256):

```
76fb06dd1d36edb89ce3ed058c5c520bffcb36eb2667b4707b487138f650d2be
```

With colons: `76:FB:06:DD:1D:36:ED:B8:9C:E3:ED:05:8C:5C:52:0B:FF:CB:36:EB:26:67:B4:70:7B:48:71:38:F6:50:D2:BE`

Check it with `apksigner` from the Android SDK build-tools:

```
apksigner verify --print-certs Droid-Stream-X.Y.Z-arm64-v8a-release.apk
```

The line `Signer #1 certificate SHA-256 digest` must match the value above. If it doesn't, don't install the file.

Android protects you too: it refuses to install an update over the official app if the update is signed with a different key.

## 2. Checksums

Each release has a `SHA256SUMS` file. Check your download against it:

```
sha256sum -c SHA256SUMS --ignore-missing
```

On Windows: `certutil -hashfile Droid-Stream-X.Y.Z-arm64-v8a-release.apk SHA256`. The SHA-256 of each APK is also listed in the release notes.

## 3. GitHub attestation (5.9.12 and older)

A workflow in this repository recorded a signed attestation for the APKs of releases up to 5.9.12. Releases from 6.0 on do not have one: use the certificate and the checksums above. For an older APK, check it with the [GitHub CLI](https://cli.github.com/):

```
gh attestation verify Droid-Stream-X.Y.Z-arm64-v8a-release.apk -R 1tordroid/Droid-Stream-Releases
```

To be clear about what this proves: the file was attested by this repository's `attest-release.yml` workflow when the release was published here, and hasn't been changed since. It does **not** prove which source code it was built from, because the source is private.

## 4. VirusTotal

You can upload the APK yourself at [virustotal.com](https://www.virustotal.com), or look up its SHA-256 there. A result shows only after someone has had the file analysed.

## Official download sources

Only download Droid Stream from:

- This repository's [Releases](https://github.com/1tordroid/Droid-Stream-Releases/releases)
- The website: [droidstream.tordroid.com](https://droidstream.tordroid.com)

Never install a Droid Stream APK from any other site, mirror, group or file-sharing link. Copies from elsewhere are not official and may be modified and unsafe.
