This page describes the live system. Chunkis manages persistence only for chunk state it has explicitly claimed; vanilla stays available for everything else.

## Startup

`ChunkisMod.onInitialize()` installs the API, registers commands and registers server and world lifecycle hooks. For integrated worlds, `MinecraftClientMixin` runs `PreLaunchMigrationCoordinator` before the server starts.

For each dimension, pre-launch migration checks for vanilla `region/*.mca`, external `entities/*.mca` and existing CIS data:

- a new world starts under Chunkis authority;
- existing CIS data makes CIS authoritative, and stale vanilla sources are removed;
- otherwise vanilla MCA is imported before normal loading begins;
- any chunk that fails to migrate aborts startup instead of continuing with a partly migrated world.

## During play

`WorldChunk` carries a `ChunkDelta` through `ChunkisDeltaDuck`. Mutation hooks update it; `GlobalChunkTracker` keeps dirty, owned deltas by `(dimension, chunkX, chunkZ)`. The tracker refuses to let a weaker incoming delta replace an authoritative one. It is a runtime cache, not the durable source of truth.

## Save

`ChunkSaveCoordinator` decides each save and returns a `SaveOutcome`: Chunkis handles it, or vanilla does.

- A chunk that is settled and safe to snapshot is claimed and saved as a CIS entry.
- A chunk that is still generating or not yet post-processed is kept in the unfinished-chunk store as vanilla serializes it, so its next load continues instead of regenerating.
- After a load, a delta whose blocks match the stored entry **releases** its block instructions, because the loaded chunk already holds them. A later save copies the chunk's section containers on the server thread and encodes them on a background save worker (`AsyncCisSaveWorker`).
- If the blocks haven't changed since the last write (compared by a content fingerprint), the stored block part is reused and only block entities, entities and metadata are encoded.

After a successful write the delta is marked saved at the current CIS version. On shutdown, `ChunkisMod` sweeps remaining dirty deltas, flushes pending async saves and closes portal indexes before static state is cleared.

## Load and restore

Load picks the strongest available state and builds load NBT for vanilla. Blocks are decoded off the server thread and handed to vanilla as finished `PalettedContainer`s, so vanilla doesn't parse block NBT. Chunks unloaded recently reload from an in-memory copy of their blocks (`RecentChunkBlocks`) without decoding, after checking that the stored entry still matches. See [[Load and Restore Pipeline]].

Restoration runs with mutation suppression, so replaying a snapshot never creates a new dirty delta. Invalid block-entity type ids are skipped and logged as bad persisted data instead of crashing the restore.

## Entities and clients

`EntityReplayCoordinator` replays stored entities server-side, once per restore. The client receives the restored chunk through vanilla's `ChunkDataS2CPacket`; `ChunkHolderMixin` only makes sure pending entities are replayed before vanilla sends the chunk.

## Primary entry points

- `fabric/.../ChunkisMod.java`: initialization and shutdown ordering.
- `fabric/.../mixin/storage/ThreadedAnvilChunkStorageMixin.java`: load source resolution, synthetic NBT and the save hook.
- `fabric/.../mixin/storage/ChunkSerializerMixin.java`: carries the delta and preloaded blocks across vanilla chunk conversion.
- `fabric/.../world/tracking/save/ChunkSaveCoordinator.java`: the save decision and capture.
- `fabric/.../world/restoration/core/ChunkRestorer.java`: live chunk restoration.
- `fabric/.../world/tracking/state/GlobalChunkTracker.java`: live owned-delta tracking.
- `storage/.../io/CisStorage.java`: encode, compress, region I/O and decode.
