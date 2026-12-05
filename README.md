# Ace Shield releases

Installers and signed update files for **Ace Shield**: AI intrusion defense and malware blocking for macOS, Windows and Linux.

Get the latest version from [Releases](../../releases/latest):

| System | File |
| --- | --- |
| macOS | `AceShield-<version>.pkg` |
| Windows | `AceShield-Setup-<version>-windows-x64.exe` (or `-arm64`) |
| Linux | `aceshield-<version>-linux-<arch>.tar.gz`, then run `./install.sh` |

Every release includes `manifest.json`, signed with the publisher's Ed25519 key (`manifest.json.sig`), and `SHA256SUMS.txt`. Ace Shield verifies the signature, checksum and size before it installs an update.

The source code is not published here.
