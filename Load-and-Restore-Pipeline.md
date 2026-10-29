The load path turns a stored entry into a live server `WorldChunk` without recording the replay as a new gameplay change.

## Source selection

`ThreadedAnvilChunkStorageMixin` resolves state in order of availability:

1. currently tracked runtime state;
2. the unload cache;
3. a completed CIS prefetch;
4. a `CisStorage` load.

The first three save disk work but never weaken ownership rules. A clean cached delta is dropped before it can override stronger stored state. Region reads take only that region file's own lock, so loads of different regions and concurrent saves don't queue behind each other.

For an authoritative world, a chunk with no CIS entry is next looked up in the unfinished-chunk store, then in vanilla's region files.

## Decoding

- The stored entry's block part is hashed. If `RecentChunkBlocks` holds the blocks that block part was written from, the decoder skips the blocks and the delta is filled from those containers.
- Otherwise the blocks are decoded. Context-coded dense sections each have their own stream and decode in parallel when a chunk has several.
- `PreloadedBlockSections` turns the decoded blocks into finished `PalettedContainer`s off the server thread and attaches them to the load NBT, so vanilla's deserializer uses them instead of parsing block NBT.

## Vanilla deserialization bridge

Minecraft still builds the initial chunk through its normal deserializer. `CisNbtUtil.buildLoadChunkNbt(...)` chooses the baseline:

- **persisted-base NBT** when the delta carries a preserved vanilla base;
- **synthetic NBT** when a full CIS baseline supplies the chunk contents itself. Stored heightmaps, biomes, light and pending ticks are included, so the server thread doesn't rebuild them.

`ChunkSerializerMixin` attaches the decoded delta to the proto chunk and carries restore suppression through the conversion to `WorldChunk`.

## Live restoration

`ChunkRestorer.restore(...)` runs on the server thread.

- **Preloaded chunks** (the common case): the blocks are already in place, so the restorer applies block entities, metadata and entities. A clean delta then releases its block instructions, since the chunk holds them.
- **Other chunks**: the restorer clears the block grid to air, applies saved block states directly to the sections, restores block entities with valid type ids, recalculates section counts and refreshes lighting and heightmaps.

The clear to air is deliberate: an omitted block entry means air, and leaving generated terrain behind would break the snapshot contract. Restored chunks are relit from their real blocks.

## Entity handling

Entity payloads are removed from synthetic vanilla load NBT. `EntityReplayCoordinator` is the only server-side materializer for CIS-owned entities, which avoids loading them twice. Each stored entity is scheduled for replay once per reload, and `ChunkHolderMixin` repeats the guard right before vanilla sends a full chunk.

## Client delivery

After restore, vanilla serializes the live chunk as `ChunkDataS2CPacket`. There is no Chunkis-specific client payload.

## Failure behavior

- A block-entity-only sparse payload without a persisted base or full baseline is rejected before restore.
- An invalid persisted block-entity `id` is skipped with context instead of being passed to Minecraft's deserializer.
- A cached copy that no longer matches the stored entry is discarded and the entry is decoded instead.
- Restore never prunes saved blocks because current world generation happens to match; generation is not a stable baseline.
