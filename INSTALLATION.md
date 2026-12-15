# Installing ROAD SYNDICATE

## Android

**There is no APK available yet.**

After an official APK is published:

1. Open the [Releases page](https://github.com/LANC3R-AU/ROAD-SYNDICATE-RELEASES/releases) and select a version.
2. Download its `.apk` asset from the official GitHub Release.
3. Check the SHA-256 checksum against the checksum provided in the same release.
4. Open the APK on your Android device. Android may ask you to allow your browser or file manager to install apps from that source.
5. Install and launch ROAD SYNDICATE. Turn off permission to install unknown apps for the browser or file manager afterwards if you do not need it.

Only install releases from this repository. Do not disable Play Protect or other system security features to install the app.

### Verifying a downloaded APK

On Windows PowerShell:

```powershell
Get-FileHash .\RoadSyndicate.apk -Algorithm SHA256
```

On macOS or Linux:

```bash
shasum -a 256 RoadSyndicate.apk
```

Compare the complete hash with the SHA-256 value in the release notes or checksum file. Filenames may vary between releases.

### Updating

Download and install the newer signed APK over the existing installation. **An update must use the same application ID and signing key.** Uninstalling before updating can remove locally stored app information. Back up important information as appropriate.

### Troubleshooting

- If Android says the app is not installed, verify download integrity, available storage, Android compatibility and signing continuity.
- If sign-in or crew features fail, check whether the release notes say backend services are operational.
- If the installation is blocked, review Android's security message rather than disabling protection indiscriminately.
- Report reproducible issues through [Support](SUPPORT.md).

## iPhone and iPad

There is no supported iOS installation channel at present. GitHub cannot bypass Apple's code-signing or provisioning requirements.
