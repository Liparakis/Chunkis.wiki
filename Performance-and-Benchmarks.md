Chunkis is measured against vanilla with a stress benchmark that runs as a Fabric game test. This page covers what it measures, the current results, and how to check a change for regressions.

## The scenario

The benchmark loads a fixed 64×64-chunk area of natural terrain, then repeats a round:

1. **Unload** every chunk.
2. **Reload** every chunk.
3. **Edit** 10% of the chunks.
4. **Save** the world.

The first round warms up; the later rounds are measured. With vanilla storage enabled, the same scenario runs against vanilla, which gives the baseline. The area is the same every run: the game test server places tests at a random position, and comparing different terrain across runs made earlier numbers unreliable.

## What it reports

| Metric | Meaning |
|---|---|
| Tick time p50 / p90 / p99 | Server tick duration; p99 shows the lag spikes players notice |
| Late ticks | Ticks that started more than 10% after their scheduled time |
| Chunk unload / reload time | How long chunks take to unload and become available again |
| CPU, server-thread CPU | Total process CPU and the server thread's share |
| Per-tick server CPU | Server-thread CPU time of each tick, which tells a tick that computed from one that waited |
| Retained heap | Memory still in use after a full garbage collection |
| Disk | Size of the storage directories |

## Current results

Chunkis compared with vanilla, from 3 alternating runs of each:

| Metric | Chunkis | Vanilla | Change |
|---|---|---|---|
| Disk | 42.6 MB | 61.5 MB | −31% |
| Retained heap | 968 MB | 1335 MB | −27% |
| Chunk unload (median) | 304 ms | 411 ms | −26% |
| Tick p99 | 280 ms | 368 ms | −24% |
| Total CPU | 64.9 s | 71.3 s | −9% |
| Chunk reload (median) | 1142 ms | 1143 ms | even |
| Tick p50 | 31.8 ms | 32.1 ms | even |
| Tick p90 | 47.4 ms | 45.1 ms | +5% |

Chunkis spreads save work evenly across ticks, while vanilla does it in fewer, larger spikes. That's why vanilla's worst ticks are much longer, but on a quiet machine its median tick can be a little shorter. Absolute numbers depend on the machine; compare ratios, not milliseconds.

## Checking a change

```bash
tools/stress/bench.sh --save-baseline   # once, on the commit you started from
tools/stress/bench.sh                   # on your change
tools/stress/bench.sh --quick           # a few minutes; large regressions only
```

`bench.sh` alternates Chunkis and vanilla runs, so a machine that slows down partway through a session affects both sides equally. `guard.py` then compares the result with the baseline:

- Timing metrics are compared as Chunkis ÷ vanilla ratios from the same session, which cancels out most background load.
- Disk and heap are compared as Chunkis's own values, which barely vary between runs.
- Each metric has its own margin: 5% for disk and heap, 8% for tick p50, p90 and CPU, and wider for the noisy tail metrics.

It exits with an error when a metric slips past its margin. The baseline is stored in the untracked `benchmarks/` folder and only applies to the machine that recorded it.

## Getting reliable numbers

- **Close games and other heavy programs.** The benchmark measures the whole machine; a game running alongside made tick times about 15% slower.
- **Don't trust a single run.** Even on the fixed area, p99 tick times vary by about 10% between runs.
- **Profile before optimizing.** Add `-PchunkisStressJfr=<file>.jfr` to record a Java Flight Recorder profile of a run.

## Running it by hand

```bash
./gradlew :fabric:runGameTest -PchunkisStress=true -PchunkisStressNatural=true \
  -PchunkisStressSize=64 -PchunkisStressRounds=2 -PchunkisStressTouchedPercent=10 \
  -PgametestFilter=chunkis-gametest:stress_bench_game_test_round_trip_reload_and_edits
```

Add `-PchunkisStressVanilla=true` for the vanilla run. Each run writes a JSON report to `fabric/build/run/gameTest/chunkis-stress/`. Delete `fabric/build/run/gameTest/world` between runs.
