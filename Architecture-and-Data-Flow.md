# Architecture and data flow

Relay is a Kotlin Android app. Jetpack Compose renders the library and settings. AndroidX Media3 handles playback. The provider remains the source for the catalog, programme guide, and media streams.

```mermaid
flowchart LR
    Login["Provider sign-in"] --> Api["Xtream API and server selection"]
    Api --> Raw["Cached provider lists"]
    Raw --> Index["Prepared catalog and lookup indexes"]
    Guide["Provider guide or XMLTV"] --> Browse["Profile-filtered browsing"]
    Index --> Browse
    Meta["Optional TMDB and MDBList metadata"] --> Browse
    Browse --> Access["Playback admission"]
    Access --> Player["Media3 player"]
    Api --> Player
    Player --> Store["Local progress and viewing time"]
    Store -. "Optional" .-> Sync["Encrypted household sync"]
    Store --> Browse
```

## Sign-in to library

1. Relay checks the Xtream credentials against the provider’s account endpoint. It retains the configured server list and orders candidates using VPN preference and recent host health.
2. The catalog loads six lists covering channels, films, series, and their categories. It can start from prepared on-device data or use cached provider JSON to rebuild the indexes.
3. Language, title versions, channel variants, and ordering are derived locally. A refresh builds replacement data while the previous successful catalog remains usable. The UI can show channels before the on-demand library finishes.
4. On demand, Relay looks up episode details and programme data. Optional metadata enrichment can add artwork, certificates, lists, and scores. The profile and category filters determine what can be shown and played.

## Playback to progress

Playback resolves the selected item against the active profile and provider. Relay constructs candidate stream URLs and hands them to Media3. Live recovery can reconnect or try another configured server. Live pause and rewind use a local recording buffer when available. Film and episode progress feeds **Continue watching** and completed episodes can feed **Up next**. Android TV’s own Continue watching integration uses eligible adult-profile items.

| Layer | Source entry point |
| --- | --- |
| Runtime wiring | [RelayApp.kt](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/app/src/main/java/dev/relay/tv/RelayApp.kt) |
| Provider requests | [XtreamApi.kt](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/app/src/main/java/dev/relay/tv/data/XtreamApi.kt) |
| Catalog, indexing, metadata | [Catalog.kt](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/app/src/main/java/dev/relay/tv/data/Catalog.kt) |
| Playback admission | [Playback.kt](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/app/src/main/java/dev/relay/tv/player/Playback.kt) |
| Preferences and profile state | [Store.kt](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/app/src/main/java/dev/relay/tv/data/Store.kt) |
