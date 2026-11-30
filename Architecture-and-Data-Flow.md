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

Playback resolves the selected item against the active profile and provider. Relay constructs candidate stream URLs and hands them to Media3. `BufferPlan` sets both read-ahead durations and a device-tier buffer byte cap (32 MB on low-RAM devices, 64 MB on standard TVs so 4K streams keep more than the 15-second minimum buffer without growing past 100 MB, and Media3's default on fast phones/tablets) and logs when the byte cap limits buffering. Live recovery can reconnect or try another configured server. Live pause and rewind use a local recording buffer when available. Film and episode progress feeds **Continue watching** and completed episodes can feed **Up next**. Android TV’s own Continue watching integration uses eligible adult-profile items.

## Memory and caching

- **Image cache (`RelayApp` + `MemoryTrim`):** Coil's RAM cache scales by device tier (12% on low-RAM devices, 16% on standard TVs, 20% on fast devices) with a 250 MB disk cache.
- **Split-level memory trimming (`onTrimMemory`):** Pressing Home on a TV sends `TRIM_MEMORY_UI_HIDDEN`, which drops only cheap caches (programme guide caches and small Home library rows) so returning to Movies or Series avoids a multi-second rebuild. Under real memory pressure (`TRIM_MEMORY_RUNNING_LOW`, `TRIM_MEMORY_RUNNING_CRITICAL`, or `TRIM_MEMORY_BACKGROUND` and above), Relay also clears the Movies/Series row caches, language rows, and cached category grids.
- **External XMLTV guides (`XmltvGuide`):** Guides are parsed while streaming (256 MB cap) and cached to disk via streaming JSON writes to avoid holding the full guide as a single string in memory.

| Layer | Source entry point |
| --- | --- |
| Runtime wiring & memory trim | [RelayApp.kt](https://github.com/ghoshs89/TV-Relay/blob/main/app/src/main/java/dev/relay/tv/RelayApp.kt), [MemoryTrim.kt](https://github.com/ghoshs89/TV-Relay/blob/main/app/src/main/java/dev/relay/tv/data/MemoryTrim.kt) |
| Provider requests | [XtreamApi.kt](https://github.com/ghoshs89/TV-Relay/blob/main/app/src/main/java/dev/relay/tv/data/XtreamApi.kt) |
| Catalog, indexing, metadata | [Catalog.kt](https://github.com/ghoshs89/TV-Relay/blob/main/app/src/main/java/dev/relay/tv/data/Catalog.kt) |
| Playback admission & buffering | [Playback.kt](https://github.com/ghoshs89/TV-Relay/blob/main/app/src/main/java/dev/relay/tv/player/Playback.kt), [BufferPlan.kt](https://github.com/ghoshs89/TV-Relay/blob/main/app/src/main/java/dev/relay/tv/player/BufferPlan.kt) |
| Preferences and profile state | [Store.kt](https://github.com/ghoshs89/TV-Relay/blob/main/app/src/main/java/dev/relay/tv/data/Store.kt) |
