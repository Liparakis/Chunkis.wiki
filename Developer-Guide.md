Project rules for people and AI agents live in [`AGENTS.md`](https://github.com/Liparakis/Chunkis/blob/HEAD/AGENTS.md); the contribution rules are in [`CONTRIBUTING.md`](https://github.com/Liparakis/Chunkis/blob/HEAD/CONTRIBUTING.md). This page is the map for finding your way around.

## Repository map

| Area | Start with | Responsibility |
|---|---|---|
| data model | `common/.../core/ChunkDelta.java` | chunk payload shape and codec contracts |
| codec | `common/.../core/codec/CisEncoder.java`, `CisDecoder.java` | the v12 payload, context-coded dense sections |
| format constants | `common/.../core/model/CisConstants.java` | CIS version and encoding constants |
| storage | `storage/.../io/CisStorage.java` | encode, compress, read, write, clear |
| region layout | `storage/.../io/region/RegionFile.java` | 32×32 region allocation and compaction |
| migration | `migration/.../migrator/CisStorageMigrator.java` | versioned storage rewrite |
| tracking | `fabric/.../world/tracking/state/GlobalChunkTracker.java` | live owned dirty deltas |
| saving | `fabric/.../world/tracking/save/ChunkSaveCoordinator.java` | save decision, capture, async save workers |
| save safety | `fabric/.../world/tracking/ownership/DeltaPersistenceGuard.java` | rejects payloads that can't be reconstructed |
| load/restore | `fabric/.../world/restoration/core/ChunkRestorer.java` | applies stored state to `WorldChunk` |
| vanilla bridge | `fabric/.../mixin/storage/ThreadedAnvilChunkStorageMixin.java` | load source resolution, synthetic NBT |
| MCA import | `fabric/.../integration/migration/offline/PreLaunchMigrationCoordinator.java` | pre-launch authority takeover |
| public API | `fabric/.../api/` | API for other mods; unused inside Chunkis on purpose |

## Change rules

### Changing `ChunkDelta` or its codec

Ask whether the change alters stored bytes or how they're read. If it does, and the format version has been released, bump the CIS version, add a `CisVersionMap` edge, keep decoding the old layout, and add a focused codec or migration test. Don't rely on Java field order or an undocumented layout.

### Changing save ownership

Trace every caller of the ownership predicate. A new field must not accidentally suppress vanilla writes. Keep `ChunkDeltaOwnership` and `DeltaPersistenceGuard` aligned: a payload that establishes ownership also needs a safe restore baseline.

### Changing restore behavior

Keep mixins thin and move decisions into plain classes. Restore runs on the server thread; don't mutate chunk sections, block entities or entities asynchronously. After direct section writes, section counts must match the final palette state.

### Changing network behavior

Restored chunks use vanilla's `ChunkDataS2CPacket`. Don't add another full-chunk client channel unless vanilla demonstrably can't sync one narrowly defined piece of state; document it and test it against a remote client.

## Validation

```bash
./gradlew build    # Windows: gradlew.bat build
```

`build` compiles every module and runs the unit tests, checkstyle and the Fabric game tests. Delete `fabric/build/run/gameTest/world` before running the game tests again; a leftover world makes tests that create chunks fail. For runtime changes, also test a real world through first load, edit, save, restart, reload and visibility on a remote client.

## Performance

`tools/stress/bench.sh` runs the stress benchmark (a fixed 64×64-chunk area of natural terrain, unloaded, reloaded, edited and saved) for Chunkis and vanilla alternately, then `guard.py` compares the result with a baseline saved on the same machine. Run it for changes to saving, loading, the codec or storage, on an otherwise idle machine. See [[Performance and Benchmarks]] for the scenario, current results and how to read them.

## Contributing and AI use

AI-assisted contributions are welcome. A human reviews all code, the pull request explains what changed, how and why, and the person opening it must be able to explain the changes themselves. Chunkis itself is developed with AI assistance under the same rules.

## Review checklist

- Does the change keep unknown or auxiliary metadata, or state explicitly what is dropped?
- Can a sparse payload rebuild terrain without relying on current world generation?
- Do errors include chunk coordinates, dimension or path, and the operation?
- Are writes and write suppression still gated by explicit ownership?
- Are docs and migration tests updated when the persistence contract changes?
