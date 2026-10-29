# Chunkis

Chunkis is a Fabric mod for Minecraft 1.21.11 (Java 21) that makes **CIS (Chunk Information Storage)** the authoritative persistence format for the chunks it owns.

It is not a world editor or a backup system. Its job is to capture a complete chunk snapshot, store it compactly and safely, restore it without turning the restore into new gameplay edits, and let vanilla send the restored chunk to clients.

## What happens to one chunk

1. Fabric mixins record changes in a `ChunkDelta` attached to the live `WorldChunk`.
2. `GlobalChunkTracker` keeps only deltas with an explicit Chunkis ownership claim.
3. On save, the chunk's blocks are copied on the server thread and encoded on background save workers, then written to `chunkis/regions/r.<x>.<z>.cis`.
4. On load, the entry is decoded off the server thread and vanilla receives finished block containers. Recently unloaded chunks reload from memory without decoding.
5. `ChunkRestorer` applies block entities, metadata and entities to the live chunk.
6. Vanilla's `ChunkDataS2CPacket` delivers the restored chunk to singleplayer and remote clients.

## Current storage contract

- CIS format version: **12**.
- A block payload is authoritative: an omitted block position restores as air.
- Sparse replay data without a persisted vanilla base or a full block baseline is rejected instead of saved unsafely.
- Chunks that are still generating are kept in `chunkis/unfinished/` instead of being generated again.
- Existing vanilla MCA data is imported before integrated-server startup; retiring a source region first creates a verified `.backup`.

## Start here

- [[Architecture]]: module boundaries and the runtime flow.
- [[System Overview]]: behavior at startup, save, load, client delivery and shutdown.
- [[Storage Format]]: files, region layout, the v12 codec, compression and corruption handling.
- [[Delta and Ownership Model]]: when a delta is authoritative and may suppress vanilla writes.
- [[Load and Restore Pipeline]]: how a stored entry becomes a live `WorldChunk`.
- [[Migration and Versioning]]: CIS upgrades and vanilla MCA import.
- [[Configuration]]: optional JVM properties.
- [[Debugging]]: commands and investigation workflow.
- [[Performance and Benchmarks]]: results against vanilla and the regression check.
- [[Public API]]: reading Chunkis state from other mods.
- [[Developer Guide]]: entry points, validation and contribution rules.

## Build

```bash
./gradlew build    # unit tests, checkstyle and the Fabric game tests
```

Chunkis is developed with AI assistance; every change is reviewed and owned by a human. See [CONTRIBUTING.md](https://github.com/Liparakis/Chunkis/blob/HEAD/CONTRIBUTING.md) for the contribution rules.
