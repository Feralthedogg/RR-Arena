# RR-Arena

Pure RR arena allocator and byte-packed string pool for RR 8.

Module path: `github.com/Feralthedogg/RR-Arena`

`RR-Arena` is a small library for projects that want:

- bump-style numeric arena allocation
- mark/rewind region lifetimes
- chunk chaining without copy-on-grow
- logical alignment for slot-based layouts
- compact string interning backed by raw bytes

Best fit:

- compiler frontends and parsers
- IR builders and symbol tables
- workloads with many short-lived numeric buffers
- projects that want region-style allocation without leaving RR

## Why RR-Arena

RR code often ends up rebuilding temporary vectors, ad hoc maps, and duplicated
strings while constructing intermediate state. `RR-Arena` gives you two simple
tools for that:

- a chunked bump allocator for numeric storage
- a byte-packed string pool for deduplicated text

The goal is not to emulate a raw systems-language allocator exactly. The goal
is to make RR-side infrastructure code more explicit, cheaper to rewind, and
easier to reason about.

## Design Goals

- Pure RR only. No native extension, no external build step, no runtime loader.
- Stable source shape. The implementation is intentionally conservative so it
  keeps working across RR's current lowering pipeline.
- Cheap growth. Arena chunks chain instead of copying old chunks on every grow.
- Compact pooled text. Strings are stored as raw bytes rather than widened
  numeric codepoint slots.
- Predictable rewind. Both arena storage and pooled strings support mark/rewind
  workflows.

## Status

This package is implemented in pure RR.

- `arena_align(...)` is a logical alignment helper over 8-byte numeric slots
- it does not guarantee real hardware pointer alignment
- `string_pool_*` stores strings as raw bytes, so pooled strings are compact

## Layout

```text
RR-Arena/
  rr.mod
  src/lib.rr
  examples/arena_smoke.rr
  examples/string_pool_smoke.rr
```

## Quick Start

Install the module:

```bash
RR install github.com/Feralthedogg/RR-Arena@latest
```

Import from RR code:

```rr
import "github.com/Feralthedogg/RR-Arena"
```

```rr
import "github.com/Feralthedogg/RR-Arena"

fn main() {
  let arena = arena_new(64L)
  let pushed = arena_push(arena, 1.0)
  arena = pushed.arena

  let block = arena_alloc_slice(arena, [2.0, 3.0, 4.0])
  arena = block.arena

  print(arena_snapshot(arena))
  return 0L
}

print(main())
```

String pooling:

```rr
import "github.com/Feralthedogg/RR-Arena"

fn main() {
  let pool = string_pool_new(64L)

  let a0 = string_pool_intern(pool, "alpha")
  pool = a0.pool

  let a1 = string_pool_intern(pool, "alpha")
  pool = a1.pool

  print(a0.id)
  print(a1.id)
  print(a1.inserted)
  print(string_pool_get(pool, a0.id))
  return 0L
}

print(main())
```

## Run Examples

From this repository root:

```bash
RR examples/arena_smoke.rr -o /tmp/arena_smoke.R -O2
Rscript --vanilla /tmp/arena_smoke.R

RR examples/string_pool_smoke.rr -o /tmp/string_pool_smoke.R -O2
Rscript --vanilla /tmp/string_pool_smoke.R
```

## API Overview

Arena construction and stats:

- `arena_new(requested_capacity)`
- `arena_default()`
- `arena_stats(arena)`
- `arena_capacity(arena)`
- `arena_current_capacity(arena)`
- `arena_used(arena)`
- `arena_remaining(arena)`
- `arena_total_remaining(arena)`
- `arena_chunk_count(arena)`
- `arena_mark_depth(arena)`

Arena allocation and access:

- `arena_alloc(arena, len)`
- `arena_alloc_aligned(arena, len, alignment_bytes)`
- `arena_alloc_slice(arena, values)`
- `arena_alloc_slice_aligned(arena, values, alignment_bytes)`
- `arena_push(arena, value)`
- `arena_push_aligned(arena, value, alignment_bytes)`
- `arena_store(arena, span, values)`
- `arena_load(arena, span)`
- `arena_get(arena, span, offset)`
- `arena_first(arena, span)`
- `arena_set(arena, span, offset, value)`
- `arena_fill(arena, span, value)`
- `arena_snapshot(arena)`

Arena lifetime control:

- `arena_align(arena, alignment_bytes)`
- `arena_alignment_slots(arena, alignment_bytes)`
- `arena_alignment_padding(arena, alignment_bytes)`
- `arena_mark(arena)`
- `arena_rewind(arena, mark_value)`
- `arena_rewind_last(arena)`
- `arena_reset(arena)`

Span helpers:

- `arena_contains(arena, span)`
- `arena_span_stop(span)`
- `arena_span_global_start(span)`
- `arena_span_global_stop(span)`
- `arena_chunk_alignment_mod(arena, chunk_id, alignment_bytes)`

String pool:

- `string_pool_new(requested_capacity)`
- `string_pool_default()`
- `string_pool_count(pool)`
- `string_pool_find(pool, text)`
- `string_pool_contains(pool, text)`
- `string_pool_intern(pool, text)`
- `string_pool_get(pool, pool_id)`
- `string_pool_span(pool, pool_id)`
- `string_pool_mark(pool)`
- `string_pool_rewind(pool, mark_record)`
- `string_pool_stats(pool)`

## Semantics

### Arena

- The arena is a bump allocator over `numeric` chunks.
- When the current chunk fills, a new chunk is attached.
- Existing chunks are not copied during growth.
- `span` records are stable handles into a specific chunk.
- `arena_snapshot(...)` includes logical alignment padding, so zeros may appear.

### Alignment

- Alignment is computed in logical slot units.
- With `slot_bytes = 8`, `arena_align(arena, 16L)` means “next allocation starts on an even numeric slot”.
- This is useful for deterministic layout modeling inside RR.

### String Pool

- Strings are interned as raw bytes via `charToRaw(...)`.
- Re-interning the same string returns the existing id and span.
- `string_pool_get(...)` reconstructs text with `rawToChar(...)`.
- `string_pool_mark(...)` / `string_pool_rewind(...)` let you roll back a batch of interned strings.

## Packaging Notes

- `Build/` is ignored and treated as generated output.
- `rr.mod` includes `description`, `license`, and `homepage` metadata for registry indexing.
- The package layout is ready for `RR publish` style flows once the repo exists at the module path above.

Project docs:

- `README.md` for package usage
- `CHANGELOG.md` for release history
- `LICENSE` for distribution terms

## Release Checklist

Before tagging a release:

1. Run both example programs with `-O0` and `-O2`.
2. Re-run a string-pool rewind smoke check if intern/rewind code changed.
3. Verify `rr.mod` metadata still matches the repository URL and license.
4. Update `CHANGELOG.md`.
5. Publish from a clean worktree.

## Limitations

- No hardware pointer alignment guarantee.
- Numeric arena storage is still `numeric`, so it models slot layouts, not raw native structs.
- The library is designed around RR's current lowering behavior, so source style is intentionally conservative.
