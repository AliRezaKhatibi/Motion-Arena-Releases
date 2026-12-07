# Installation guide

There is no public APK available yet. The following instructions apply **only after** an official compatible release becomes available.

1. Open the [official releases page](https://github.com/AliRezaKhatibi/Motion-Arena-Releases/releases).
2. Confirm the version, device architecture, published checksum and release notes.
3. Download the official APK. Do not use modified third-party builds.
4. Verify the SHA-256 digest using one of the commands below.
5. Follow Android's normal installation prompts and obtain the app only from trusted sources.
6. Grant camera access only when you want camera-based exercise tracking.

## Verify the downloaded APK

Replace `app.apk` with the actual downloaded file name.

```powershell
Get-FileHash .\app.apk -Algorithm SHA256
```

```bash
# Linux
sha256sum app.apk
# macOS
shasum -a 256 app.apk
```

Compare all 64 hexadecimal characters with the SHA-256 published on the official release page. Do not install a file with a different digest or if the expected digest is unavailable. A matching digest checks file integrity relative to that published value; it does not replace checking the publisher and app signing identity.

Minimum target: Android 9 (API 28), ARM64. Camera-free manual practice is separate from automatic scoring. Release availability, compatibility and performance are subject to final device tests.
