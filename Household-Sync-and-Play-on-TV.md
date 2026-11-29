# Household sync and Play on TV

Household sync keeps selected records consistent across your devices. **Play on TV** is a separate local-network command. The receiving TV plays the media directly from its provider.

## Set up and pair

1. Create a separate private GitHub repository for your household. Use a fine-grained token restricted to that repository with **Contents: Read and write**.
2. On the first device, open **Settings → Account & sync**, then **Turn on sync**. Use the phone page to enter the repository and token.
3. Open **Add a screen** on that device. On the new device, choose **Join sync from another screen**. Select the existing screen and confirm that both show the same six-digit code. The pairing flow uses an ephemeral ECDH exchange and a sealed transfer. Treat manually exported pairing links as secrets.
4. Confirm the new device appears in sync status. If a token expires, replace it for the existing sync configuration.

## Read, merge, and write

```mermaid
sequenceDiagram
    participant A as Relay device A
    participant G as Household GitHub repository
    participant B as Relay device B
    A->>A: Record a local change
    A->>G: Read the encrypted sync document and its revision
    A->>A: Decrypt and reconcile local and remote records
    A->>G: Conditionally write the encrypted merged document
    B->>G: Read on the next sync
    B->>B: Merge and apply changes locally
```

The document is compressed and sealed with AES-256-GCM before upload. Sync merges records according to their type. Favourites and history updates are reconciled per item, deletions are represented explicitly, and kids viewing time is aggregated across devices. Shared settings sync by field. Device-specific options, including the update channel, stay local. If a concurrent write wins, Relay can reconcile from the newer remote document. Devices keep operating locally during an outage. [Sync rules and shared settings](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/README.md#sync-between-screens) · [Sync engine](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/app/src/main/java/dev/relay/tv/sync/SyncEngine.kt)

## Hand off playback

With Relay open on the TV and both devices on the same network, choose **Play on TV** on the phone. The phone discovers TVs in the paired household and sends a sealed command with an item identifier and playback position. The TV checks freshness and duplicate requests, resolves the item from its own library, and checks the active profile before playback. Provider credentials and stream URLs stay out of the handoff payload. [Playback handoff](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/app/src/main/java/dev/relay/tv/sync/PlayOnTv.kt)
