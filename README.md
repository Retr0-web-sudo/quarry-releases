# Quarry — official downloads and updates

Quarry is a game by UNRhime (formerly CeaserTech). This repository hosts the published game packages, patch packs and version manifests. The development source is maintained separately.

## Choose the correct download

The current release series is **0.10.x (base b2)**. GitHub may show a patch as its latest release, but a patch pack is not a standalone game.

| What you need | Official release | Asset | Size (approx.) |
| --- | --- | --- | ---: |
| Full base b2 game | [0.10.0](https://github.com/Retr0-web-sudo/quarry-releases/releases/tag/v0.10.0) | [Quarry-b2.zip](https://github.com/Retr0-web-sudo/quarry-releases/releases/download/v0.10.0/Quarry-b2.zip) | 767 MB |
| Latest b2 patch | [0.10.5](https://github.com/Retr0-web-sudo/quarry-releases/releases/tag/v0.10.5) | [Quarry-0.10.5-patch.pck](https://github.com/Retr0-web-sudo/quarry-releases/releases/download/v0.10.5/Quarry-0.10.5-patch.pck) | 62.9 MB |

- For a new installation, start with the full ZIP asset in the 0.10.0 release. Extract it before launching the game.
- For an existing b2 installation, use the game's update mechanism if available. Each patch release publishes a matching manifest that identifies its base version, expected file and checksum. Do not rename or blindly stack patch packs.
- The b1 series (0.9.x) is a different base and its patches should not be mixed with b2.
- GitHub's generated source code ZIP is only a copy of this distribution repository, not the game.

[Browse all releases and their notes](https://github.com/Retr0-web-sudo/quarry-releases/releases) · [Latest version manifest](https://github.com/Retr0-web-sudo/quarry-releases/releases/download/v0.10.5/manifest.json)

## Verify the download

Compare the SHA-256 hash of your downloaded file with the value published in its matching manifest:

| Asset | SHA-256 |
| --- | --- |
| Quarry-b2.zip | `50c0c1fd9c2538ec8a9a8271ff6701983053df6ca28bb380ed0d6da6daa96768` |
| Quarry-0.10.5-patch.pck | `5407f053493fa58ee1e8c1380f081e88bbc2aa0975abfa8a0527792ede41e8c3` |

On Windows, open PowerShell in your download folder:

```powershell
Get-FileHash -Algorithm SHA256 ".\Quarry-b2.zip"
```

On Linux:

```sh
sha256sum Quarry-b2.zip
```

If the result does not match, download the asset again using the official release page. These values identify the published asset bytes; this guide does not replace your system's security checks.

## Report a problem

[Open an issue](https://github.com/Retr0-web-sudo/quarry-releases/issues/new) with the game version, base (b1 or b2), operating system, relevant hardware specifications, and steps to reproduce the error. Screenshots and error messages are helpful; leave out account credentials and unrelated personal files.
