# Authentication and privacy

Relay uses separate credentials for the media provider, local profile access, and optional household sync. Each has a different purpose and destination.

| Access boundary | Credential | Destination and role |
| --- | --- | --- |
| Xtream provider | Server URL, username, password | Provider authentication, catalog, programme guide, and playback. Relay saves the account in Android private app preferences. |
| Profiles and parent controls | Parent PIN and optional profile PIN | Local access decisions such as leaving a locked kids profile or changing protected settings. |
| Phone companion | Temporary local URL shown by Relay | Same-network browser access to the library, diagnostic logs and backup files. |
| Household sync | Fine-grained GitHub token plus household encryption key | The token authorizes the private repository. The household key encrypts and authenticates the sync document on the device. |
| Optional metadata | TMDB or MDBList API credentials | Requests to the configured metadata service. Provider playback continues independently. |
| APK updates | Package name, version, and signing certificate | Relay checks the downloaded package before handing installation to Android. |

## What crosses the network

- **Provider traffic.** Xtream URLs may carry the provider credentials. With an HTTP-only provider, those requests have no TLS protection. Prefer an HTTPS URL when your provider offers one.
- **Phone companion.** Relay serves a temporary HTTP page on the local network. The URL carries a session token. Open it on a trusted network, use only the QR or address displayed on your TV, and close the companion when finished.
- **Sync.** Relay writes an encrypted document to your household’s private repository. The enabled sync data can include the provider account alongside profiles and viewing state. In the prerelease following 2.0.288, API keys and configured add-on links are device-local. Treat the repository token, encryption key, and exported pairing link as credentials.
- **Diagnostics.** Diagnostic upload is optional and depends on build configuration. Relay scrubs sensitive fields from diagnostic logs before upload. Optional anonymous usage reporting has its own control under **Privacy & usage**.
- **Backups.** Standard backups omit source credentials. An opt-in export encrypts the entire backup, including the selected API keys and configured links, with AES-256-GCM and a key derived from the password. Both formats exclude IPTV passwords, PINs, sync tokens and pairing secrets.
- **Source setup.** Relay uses a fresh local pairing session. Compare the six-digit code on both screens and confirm on the TV before applying the encrypted payload. The QR code contains the connection address.

[Provider authentication](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/app/src/main/java/dev/relay/tv/data/XtreamApi.kt) · [Companion scopes](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/app/src/main/java/dev/relay/tv/companion/CompanionScope.kt) · [Update verification](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/app/src/main/java/dev/relay/tv/update/Updater.kt)
