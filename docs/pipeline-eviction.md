# Pipeline eviction: design and plan

Status: design, not implemented. No code changed yet.

## Problem

A host pipeline a draw asked for is kept in `Pending::made`
(`crates/larp-gpu/src/pipeline/make.rs:286`), a `OnceLock` that cannot be emptied.
Once made, its driver code stays in the card's memory for the whole run and lies
in no pool (`crates/larp-gpu/src/cardmem.rs:472`). The summary line reports it as
`pipelines = made + loaded` (`cardmem.rs:474`).

A run of 44 minutes on a 6 GB card counted 2778 pipelines at start and 6537 at
the end. About 1.5 GB at roughly 230 KB each. The count only grows.

`LARP_LAZY_PIPELINES` does not help: it changes when a pipeline is made, not how
many are kept. Pipelines no draw ever asked for are already released
(`make.rs:511`), so both lazy and normal runs start from the same kept count.

## Goal

Free the code of pipelines that no draw has used for a while, and only while the
card is over its target. Reload on the next draw from the blob on disk.

## Changes in `make.rs`

Fields of `Pending`:

| Field | Type | Why |
| --- | --- | --- |
| `answer` | `OnceLock<Refused>` | keeps the permanent "cannot be made" answer, as today |
| `live` | `RwLock<Option<Arc<HostPipeline>>>` | the PSO that eviction may take back |
| `users` | `AtomicU32` | draws holding it now; `u32::MAX` means "being evicted" |
| `last_ask` | `AtomicU64` | frame of the last draw that used it (`asked` keeps the first ask) |

`make()` keeps its keep/release decision. Only the store changes:
`*live.write() = Some(Arc::new(pso))` in place of `made.set`.

`ready()`:

1. `users.fetch_add(1)`; if the old value was `u32::MAX`, retry.
2. If `live` holds a PSO: clone the `Arc`, store the frame in `last_ask`,
   `users.fetch_sub(1)`, return the `Arc`.
3. If `answer` is refused, return `None`.
4. Otherwise `start(p, REQUESTED)` and wait as today, then go to step 2.

### API change

`crates/larp-gpu/src/pipeline.rs` returns a reference with a free lifetime:

```rust
pub(crate) fn host_pipeline<'a>(this: This) -> Option<&'a host::HostPipeline>
```

That is sound only while nothing is ever dropped. It must become
`Option<Arc<HostPipeline>>`, and so must `peek_host_pipeline` and
`quad_pipeline`. `draw.rs` is the only caller, about 15 sites, all of which use
the pipeline inside one function.

Cost on the draw path: one `fetch_add`, one `fetch_sub`, one `Arc` clone, one
uncontended `RwLock` read. To be measured, not assumed.

## Not releasing a PSO a submitted list still uses

1. D3D12 gives the command list its own COM reference at `SetPipelineState`.
   Dropping our `Arc` cannot destroy the object while a list or the GPU holds
   it. The memory returns after the last reference, so the card figure lags.
2. The evictor takes a slot only when `users` goes `0 -> u32::MAX` by
   compare-exchange. A draw in flight makes it fail. It then takes the write
   lock, sets `live = None`, releases the lock, and drops the `Arc`.
3. Frame lag: never evict a pipeline whose `last_ask` is inside the frames
   still in flight (for example `frame - last_ask < 120`). Evict only when
   `cardmem::figures()` reports `used > target()`.

## What may be evicted

Never: compute pipelines, cull and bake pipelines (`lasting()`: losing one
breaks hair strands and the sky's cache, see the comment on `waits_for_all`),
and refused pipelines.

Order: oldest `last_ask` first. Cap per sweep: 24 pipelines or about 32 MB.

## When it runs

A new low-priority thread `pipeline-evict`, woken every 5 s. It does nothing
while the queue is not empty or while the card is under its target.

Knobs, both off by default in the first test:

- `LARP_PIPELINE_EVICT_MB`: budget per sweep, `0` turns eviction off.
- `LARP_PIPELINE_IDLE_S`: idle window, default 30.

Neither is in the launcher's `MANAGED_LARP_ENV_KEYS`, so both pass through to
the game.

## Reload on the next draw

The path exists:

- `ready()` finds `live == None` and an answer that is not refused, and calls
  `start(p, REQUESTED)`.
- `push` blocks only `QUEUED` when `warmed` is set (`make.rs:1799`), never
  `REQUESTED`, so the released pipeline is queued again.
- The worker runs `make()`, `blobs::unless_on_disk`, `Found::Blob` and the load
  path (`crates/larp-gpu/src/pipeline/blobs.rs:679`), milliseconds from disk.
- If the blob is missing, the shaders are translated and compiled, and the draw
  waits by the existing rules.

## Measurement

Counters: `EVICTED`, `EVICTED_BYTES`, `RELOADED`, `RELOAD_MS`, `EVICT_BUSY`,
`EVICT_UNDER_TARGET`.

Add to the card memory summary: `pipelines_live=` (slots holding a PSO),
`evicted=`, `reloads=`, `reload_ms=`. Keep `pipelines=` as it is.

## Risks

- A missed `users` decrement means a dangling reference. Every read path,
  including `peek()` and diagnostics-only helpers, must count or return an
  owned `Arc`.
- Reload storm if play cycles through more pipelines than the idle window
  holds. Guard: never evict a pipeline asked for in the last N frames, and cap
  evictions per minute.
- Some of the 1.5 GB may be driver memory that is not returned. If `card_mb`
  does not fall after ten minutes of eviction, the lever is dead.

## Plan

### Step 1: storage and API, eviction off

- Replace `made` with `answer` + `live` + `users` + `last_ask` in `make.rs`.
- Change `ready`, `peek` and the three wrappers in `pipeline.rs` to return
  `Arc`.
- Adapt the `draw.rs` call sites.
- Add a debug env that force-evicts one named pipeline, to prove the reload.
- Check: `cargo build --release`, then one run. Gameplay must be identical and
  the forced reload must not show a visual fault.

### Step 2: eviction on, small budget

- Add the `pipeline-evict` thread, the two knobs, and the counters.
- Run with `LARP_PIPELINE_EVICT_MB=64` and `LARP_PIPELINE_IDLE_S=60`.
- Check: 44 minutes, same route as the baseline. Watch `pipelines_live`,
  `card_mb`, `dropped`, and hitches with `LARP_HITCH_MS=100`.

### Step 3: judgement

- Accept only if `card_mb` falls and hitches do not rise.
- If `card_mb` holds, report that the driver does not return the memory and
  stop.

Estimated size: about 120 lines in `make.rs`, 15 in `pipeline.rs`, 15 in
`draw.rs`, plus the thread and counters.
