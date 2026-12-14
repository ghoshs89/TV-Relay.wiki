# Install and get started

These steps and navigation controls describe **1.0.182**, the Wiki’s reference prerelease. [Latest stable release](https://github.com/ghoshs89/TV-Relay/releases/latest)

1. Download **Relay-1.0.182.apk** to your Android device or transfer it to your TV. Open it with Android’s package installer. If Android asks, allow the app opening the APK to install unknown apps. Use the APK from the project’s official release page. [APK and release notes](https://github.com/ghoshs89/TV-Relay/releases/tag/v1.0.182)
2. Open Relay and enter the Xtream server URL, username, and password from your IPTV provider. On a TV, use **Send from my phone** if you prefer entering them in a browser on the same network. Keep provider credentials private. [Authentication and privacy](Authentication-and-Privacy)
3. Choose a profile. On the first load, Relay fetches the provider’s library. Channels can become available before Movies and Series finish loading.
4. Open **Live TV** and tune a channel, or select a film or series and press **Play**. Use **Guide grid** in Live TV for the programme timeline. Catch-up depends on the channel’s archive support.
5. To receive newer betas in the app, open **Settings → About & diagnostics → Update channel** and choose **Stable and beta pre-releases**. This option is per device.

## Find your way around

| Task | Android TV and Google TV | Android phone |
| --- | --- | --- |
| Switch screen | Move left into the sidebar. Select the destination, then press Right to return to the content. | Use the bottom navigation bar and its overflow menu for additional sections. |
| Switch profile | Select the profile at the top of the sidebar. | Use the profile control in the app. |
| Browse films and series | Move between rows with Up and Down, then left and right through a row. Use **See all** for its grid. | Scroll the rows and tap a title or **See all**. |
| Resume | Open **Continue watching** on Home. **Up next** suggests the episode after one you finished. | The same Home sections are available by touch. |

On TV, Back first closes an open panel. From the main content it returns focus to the sidebar. Relay asks before closing from Home. [Remote controls](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/README.md#remote-controls)

## Set up sources from your phone

In the prerelease following 2.0.288, open **Settings → Library & guide → Set up sources with a phone** on your TV. Scan the QR code with your phone camera, or open the same setting in phone Relay and select the TV. If device discovery is unavailable, enter the IP address and port displayed on the TV.

Compare the six digits. On the phone, paste or pick the TorBox, TMDB, and MDBList keys and Stremio manifest links you want to send. Tap **Test connections**, then **Send to TV**. Review the selected categories and choose **Apply to this TV** on the receiving screen. The TV closes the setup session after five minutes.

## Back up profiles and settings

Use **Settings → Backup & phone → Back up to a file** to export profiles, favourites, viewing history, and settings. Standard files exclude API keys and configured add-on links.

On Android 8 or later, enable **Include API keys and add-on credentials**, choose which credentials to save, and set a password. On a TV, you can prepare an encrypted backup under **Phone companion** and download it from the phone page. Keep the password handy for restore. During restore, select which credential categories to replace on the device.
