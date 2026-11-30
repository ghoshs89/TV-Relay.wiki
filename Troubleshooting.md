# Troubleshooting

| Symptom | Check first |
| --- | --- |
| Login rejected | Confirm the exact Xtream server address and credentials with the provider. Check whether that server expects the VPN to be on or off. An HTML portal or account dashboard is a different endpoint from the Xtream provider API. |
| Channels appear while Movies or Series are blank | Allow the initial catalog load to finish. Retry a refresh and check whether your provider lists films and series for the account. |
| Programme guide is empty or shifted | Verify the provider guide or custom XMLTV URL. Check the guide offset only after comparing a known programme against the expected local time. |
| One stream stalls or will not start | Try another title on the same device. Record whether the failure is isolated to one stream, one provider server, or every stream. Check the app’s diagnostics for the selected host, `Buffer plan:` / `Buffer byte cap reached` lines, and player error. |
| App closes or reloads rows on a 2 GB TV | Turn on **Settings → About & diagnostics → Save detailed logs** and look for `onTrimMemory(...)` and `Buffer byte cap reached` lines. Returning after pressing Home on the TV should keep Movies and Series rows cached (`CHEAP_ONLY`); `ALL_CACHES` means Android reported active memory pressure. |
| A title is missing on a kids profile | Check the child’s birth year, certificate, and approval. For Live TV, check the profile’s channel allowlist. |
| Sync reports a token or repository error | Check the configured private repository and token expiry. Confirm that the token targets that exact repository and grants **Contents: Read and write**. |
| Play on TV cannot find a device | Open Relay on the TV, select a profile, and verify that both devices are paired to the same household and on the same local network. Guest Wi-Fi and client isolation may prevent discovery. |
| Android rejects an upgrade | Confirm that the APK is the official release, the package uses the same signing key, and the installed version is older. A sideloaded build can prompt Google Play Protect to scan it. Follow the result shown by Android. |
| The beta does not appear in Update | Check **Settings → About & diagnostics → Update channel** and choose **Stable and beta pre-releases**. |

## Report a reproducible issue

Include the Relay version, Android version, device model, screen or playback type, exact steps, and the visible error. For a TV navigation problem, include the sequence of remote buttons. For buffering or memory issues, note whether other streams work on the same server, whether the issue occurs on a second device, and include any `Buffer byte cap reached` or `onTrimMemory` lines from the detailed log. Remove credentials, private repository links, pairing URLs, and provider addresses from anything you share. [Open an issue](https://github.com/ghoshs89/TV-Relay/issues)
