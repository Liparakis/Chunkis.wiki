Other mods can read Chunkis's runtime state through `io.liparakis.chunkis.api.ChunkisApi`. The API is read-oriented: it exposes what Chunkis holds, but it doesn't bypass the normal save and load pipeline.

The API exists for other mods. Chunkis doesn't use it internally, which is intentional: it must not be removed as dead code.

## Getting the API

```java
ChunkisApi api = ChunkisApi.getInstance();
```

`getInstance()` throws `IllegalStateException` if called before Chunkis has initialized. Call it from your mod's server-side code, after mod initialization.

## Methods

| Method | Returns |
|---|---|
| `getStorage(ServerWorld world)` | The world's `CisStorage`. Chunkis owns it: never close it. |
| `getDelta(Chunk chunk)` | The `ChunkDelta` attached to the chunk, if any. This is the live object, not a copy. |
| `hasChunkisData(Chunk chunk)` | Whether the chunk carries a non-empty attached delta. |

`hasChunkisData` checks the delta's shape, not whether anything is persisted. A chunk whose delta only carries a persistence anchor (see [[Delta and Ownership Model]]) can matter to Chunkis even when this returns `false`.

## Rules

- **Call it from the server thread.** The returned storage and delta are live runtime state and aren't safe for mutation from other threads.
- **Treat returned objects as Chunkis-owned.** Read them, but don't modify them. Changing a delta directly can bypass ownership and dirty tracking, and corrupt what gets saved.
- **Change chunks the normal way.** Set blocks through the world as usual; Chunkis records the change and saves it.

## Example

```java
ServerWorld world = server.getOverworld();
WorldChunk chunk = world.getChunk(chunkX, chunkZ);
ChunkisApi api = ChunkisApi.getInstance();

if (api.hasChunkisData(chunk)) {
    api.getDelta(chunk).ifPresent(delta -> LOGGER.info("Chunk {} is tracked by Chunkis", chunk.getPos()));
}
```
