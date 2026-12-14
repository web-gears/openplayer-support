# Security Policy

## Reporting a Vulnerability

Please **do not** open public GitHub issues for security vulnerabilities.

Instead, report security issues privately using **GitHub Private Vulnerability Reporting** under the **Security → Advisories** tab of this repository:
[https://github.com/web-gears/openplayer-support/security/advisories](https://github.com/web-gears/openplayer-support/security/advisories)

When reporting an issue, please include:
- Affected platform (Android, Android Auto, Android Automotive OS, iOS / CarPlay, or `openplayer.org`)
- App version and server backend (Jellyfin or Navidrome)
- Steps to reproduce or proof-of-concept
- Potential security impact and any suggested remediation

We aim to acknowledge reports within 72 hours and coordinate a fix before any public disclosure.

## Supported Versions

Only the latest released version on Google Play / Apple App Store receives security updates.

## Security & Privacy Architecture

- **Direct Self-Hosted Connections:** OpenPlayer communicates directly with the Jellyfin or Navidrome server URL configured by the user. There are no third-party analytics, ad SDKs, or telemetry backends.
- **Credential Storage:** Server credentials are encrypted at rest using hardware-backed Android Keystore (`AES/GCM/NoPadding`, excluded from cloud backups) on Android/AAOS and the iOS Keychain on Apple platforms.
- **Party Jam Links:** Invite URLs (`https://openplayer.org/jam#...`) keep session parameters inside the URL `#fragment` so browsers do not transmit them to `openplayer.org` servers. Only share Party Jam QR codes or links with trusted guests.
