# Meilleur Commander Gateway Releases

This repository distributes binary-only Gateway and Project Worker releases for Linux hosts and Unraid. The packages include the self-hosted Gateway WebUI and its host recovery-plane helpers. They contain no source repository, credentials, customer data, or native desktop client installers.

## Current release

Gateway **2.2.20** is the current Public Latest for supported x86_64 Debian/Ubuntu Linux VM and Unraid hosts and the first release whose catalog is signed with Sigstore instead of RSA. A gateway accepts it when its kit brings the Sigstore verifier (from 2.2.16 with cosign and TrustedRoot in the kit) and the verifier starts on the host; a gateway without such a verifier gets no update and its Update Center reports "Katalog nicht erreichbar oder Signatur ungültig" (install a kit from 2.2.16 or later first). Once a gateway has accepted a Sigstore catalog, it accepts only Sigstore catalogs. In the MCP console, the traffic tab gains the "Ablauf" view with a count of log rows, a quick block from a log row (offered when it newly refuses at least one observed call; otherwise the preview names the reason), a tool card in "Objekte", and rule numbers that open the rule while it still exists. 2.2.19 can keep reading and using the data stored by 2.2.20 (measured with the downgrade probe); going back uses the known-good image kept on the host, a separate operating step the probe does not cover. Rolling back to older versions is not tested and not recommended. Installation on PROD remains an explicit owner action.

Correction to the 2.2.20 `INSTALL.md` asset: the signed catalog covers the kits (SHA-256, size and URL) and the Gateway and Worker image digests. The platform-release manifest and `SHA256SUMS` are neither signed nor listed in the catalog; compare them with the [SHA-256 inventory](docs/SHA256SUMS-2.2.20.txt). The release assets are immutable, so this correction lives here.

- [Gateway 2.2.20 official public release](https://github.com/Meilleur-Tech/Meilleur-Commander-Gateway-Releases/releases/tag/v2.2.20)
- [Gateway 2.2.20 release notes](docs/RELEASE-NOTES-2.2.20.md)
- [Gateway 2.2.20 SHA-256 asset inventory](docs/SHA256SUMS-2.2.20.txt)
- [Installation and upgrade](docs/INSTALLATION.md)
- [Troubleshooting](docs/FEHLERBEHEBUNG.md)
- [Security and compatibility](docs/SICHERHEIT-UND-KOMPATIBILITAET.md)

## Gateway 2.2.21 release candidate

Gateway **2.2.21** is in preparation and not yet in the signed catalog; it is signed with Sigstore like 2.2.20.

- [Gateway 2.2.21 release notes](docs/RELEASE-NOTES-2.2.21.md)

## Previous releases

Gateway **2.2.19** remains available at its immutable [release tag](https://github.com/Meilleur-Tech/Meilleur-Commander-Gateway-Releases/releases/tag/v2.2.19), with [release notes](docs/RELEASE-NOTES-2.2.19.md) and [SHA-256 inventory](docs/SHA256SUMS-2.2.19.txt).

Gateway **2.2.18** remains available at its immutable [release tag](https://github.com/Meilleur-Tech/Meilleur-Commander-Gateway-Releases/releases/tag/v2.2.18), with [release notes](docs/RELEASE-NOTES-2.2.18.md) and [SHA-256 inventory](docs/SHA256SUMS-2.2.18.txt).

Gateway **2.2.17** remains available at its immutable [release tag](https://github.com/Meilleur-Tech/Meilleur-Commander-Gateway-Releases/releases/tag/v2.2.17), with [release notes](docs/RELEASE-NOTES-2.2.17.md) and [SHA-256 inventory](docs/SHA256SUMS-2.2.17.txt).

Gateway **2.2.16** remains available at its immutable [release tag](https://github.com/Meilleur-Tech/Meilleur-Commander-Gateway-Releases/releases/tag/v2.2.16), with [release notes](docs/RELEASE-NOTES-2.2.16.md) and [SHA-256 inventory](docs/SHA256SUMS-2.2.16.txt).

Gateway **2.2.15** remains available at its immutable [release tag](https://github.com/Meilleur-Tech/Meilleur-Commander-Gateway-Releases/releases/tag/v2.2.15), with [release notes](docs/RELEASE-NOTES-2.2.15.md) and [SHA-256 inventory](docs/SHA256SUMS-2.2.15.txt).

Gateway **2.2.14** remains available at its immutable [release tag](https://github.com/Meilleur-Tech/Meilleur-Commander-Gateway-Releases/releases/tag/v2.2.14), with [release notes](docs/RELEASE-NOTES-2.2.14.md) and [SHA-256 inventory](docs/SHA256SUMS-2.2.14.txt).

Gateway **2.2.13** remains available at its immutable [release tag](https://github.com/Meilleur-Tech/Meilleur-Commander-Gateway-Releases/releases/tag/v2.2.13), with [release notes](docs/RELEASE-NOTES-2.2.13.md) and [SHA-256 inventory](docs/SHA256SUMS-2.2.13.txt).

Gateway **2.2.12** remains available at its immutable [release tag](https://github.com/Meilleur-Tech/Meilleur-Commander-Gateway-Releases/releases/tag/v2.2.12), with [release notes](docs/RELEASE-NOTES-2.2.12.md) and [SHA-256 inventory](docs/SHA256SUMS-2.2.12.txt).

Gateway **2.2.11** remains available at its immutable [release tag](https://github.com/Meilleur-Tech/Meilleur-Commander-Gateway-Releases/releases/tag/v2.2.11), with [release notes](docs/RELEASE-NOTES-2.2.11.md) and [SHA-256 inventory](docs/SHA256SUMS-2.2.11.txt).

## Supported Gateway packages

The Gateway release provides two separate platform kits: Linux VM (`linux-vm`, x86_64 Debian/Ubuntu hosts with Docker) and Unraid (`unraid`). The kits contain Gateway and Project Worker OCI images built from the same reviewed source. There are no Windows, macOS, or Linux desktop client packages in these Gateway releases. Native client installers and their own release channels are separate products and approvals.

When a release is public, download its immutable assets from the matching GitHub release tag and verify `SHA256SUMS` before use. Gateways with the Update Center fetch the signed catalog from this repository; installation requires an explicit owner action and uses the host recovery plane, a pre-update backup, health and identity checks, and automatic rollback on activation failure.

## Gateway 2.2.1

[Gateway 2.2.1 is publicly published, immutable, and signed](https://github.com/Meilleur-Tech/Meilleur-Commander-Gateway-Releases/releases/tag/v2.2.1). The optional MCP client remains disabled by default. The beta update catalog is at [latest.json](latest.json); from 2.2.20 its signature is the Sigstore bundle [latest.json.sigstore.json](latest.json.sigstore.json) instead of `latest.json.sig`.

- [Binding owner release contract](CHANNEL.md)
