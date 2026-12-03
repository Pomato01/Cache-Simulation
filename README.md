# Cache Simulator

A trace-driven simulator for a set-associative CPU cache with LRU replacement and a write-back policy. It reads a trace of memory accesses, simulates what the cache would do on each one, and reports total accesses, hits, misses, and writebacks.

The simulator does not store real data. It tracks only which blocks are resident in the cache and their state (valid, dirty, tag), which is all that is needed to count hits, misses, and writebacks.

## Project layout

| File | Purpose |
|------|---------|
| `cachesim.c` | Simulator core: initialization, per-access logic, cleanup, statistics, trace parsing, and `main` |
| `cachesim.h` | Cache data structures (`cache_block_t`, `cache_set_t`), the `addr_t` / `counter_t` typedefs, and access-type macros |
| `lrustack.c` | LRU recency tracking for a single cache set |
| `lrustack.h` | `lru_stack_t` definition and the LRU interface |
| `lrustacktest.c` | Standalone test driver for the LRU stack |

## Building

```bash
make
```

This compiles every source file with `g++` into an executable named `cachesim`. Because the makefile uses a C++ compiler, the code must be valid C++ as well as C. In particular, every `malloc` needs an explicit cast, for example `(cache_block_t*) malloc(...)`.

For more diagnostics while developing:

```bash
g++ -Wall -Wextra -g *.c -o cachesim
```

## Running

```bash
./cachesim <trace> <block size (bytes)> <cache size (bytes)> <ways>
```

Example: a 64 KB, 2-way cache with 32-byte blocks:

```bash
./cachesim gcc_trace2.txt 32 65536 2
```

All three numeric parameters are powers of two.

### Trace format

Each line of the trace has three fields:

```
<access type> <address (hex)> <instruction address (hex)>
```

Access types:

| Value | Macro | Meaning |
|-------|-------|---------|
| 0 | `MEMREAD` | Data read |
| 1 | `MEMWRITE` | Data write |
| 2 | `IFETCH` | Instruction fetch |

Only the access type and the address affect the simulation.

### Output

One line of comma-separated statistics:

```
accesses, hits, misses, writebacks
```

The invariant `accesses = hits + misses` always holds.

## How it works

### Cache geometry

Given block size `B`, cache size `C`, and associativity `W`:

```
num_sets        = C / (B * W)
num_offset_bits = log2(B)
num_index_bits  = log2(num_sets)
```

A physical address is split into three fields:

```
| tag                | index (num_index_bits) | offset (num_offset_bits) |
```

- **Offset** selects a byte within a block. The simulator never needs it.
- **Index** selects which set to look in.
- **Tag** identifies the block within that set.

Special cases fall out naturally: a direct-mapped cache has `W = 1`, and a fully associative cache has `num_sets = 1` and therefore zero index bits.

### Data structures

```
cache  ->  array of num_sets cache_set_t
              ├─ size    = ways
              ├─ blocks  -> array of `ways` cache_block_t { tag, valid, dirty }
              └─ stack   -> lru_stack_t { size, used -> int[ways] }
```

`tag` is an `addr_t` (64 bits) so large addresses are not truncated.

### Access algorithm

For each access:

1. Increment `accesses`.
2. Compute the index and tag, and select the set.
3. **Hit** (a valid block in the set has a matching tag): increment `hits`, promote that way to MRU, and set `dirty` if the access is a write. Nothing else happens.
4. **Miss:** increment `misses`, then choose a victim:
   - the first invalid way, if the set is not yet full;
   - otherwise the LRU way from the LRU stack.
5. If the victim is valid and dirty, increment `writebacks` (its contents must be written back to memory before being replaced).
6. Install the new block: set the tag, `valid = 1`, and `dirty = 1` only if the access is a write. Promote the way to MRU.

Instruction fetches are treated as reads and never set the dirty bit.

### LRU stack

The LRU stack does not hold cache data. It holds the way numbers `0..ways-1` of one set, ordered by recency of use. There is one stack per set.

- `used[0]` is the most recently used way.
- `used[size-1]` is the least recently used way.
- `init_lru_stack(size)` fills the array with `0..size-1`.
- `lru_stack_get_lru` returns `used[size-1]` without modifying anything.
- `lru_stack_set_mru(n)` finds `n`, shifts the entries ahead of it back by one slot, and places `n` at index 0.
- `lru_stack_cleanup` frees the `used` array, then the stack struct.

Example for one 4-way set:

```
start            [0, 1, 2, 3]
set_mru(2)   ->  [2, 0, 1, 3]
set_mru(3)   ->  [3, 2, 0, 1]
get_lru()    ->  1   (evict way 1, then set_mru(1) -> [1, 3, 2, 0])
```

## Memory management

All heap memory is allocated in `cachesim_init` and `init_lru_stack`, and released in `cachesim_cleanup`:

1. For each set: `lru_stack_cleanup(stack)` (frees `used`, then the struct) and `free(blocks)`.
2. `free(cache)`.

Check for leaks with:

```bash
valgrind --leak-check=full ./cachesim <trace> <block> <size> <ways>
```

## Testing

- **LRU stack alone:** build and run `lrustacktest.c` to exercise `set_mru` and `get_lru` without involving the cache. Note that `lrustacktest.c` has its own `main`, so it cannot be compiled together with `cachesim.c`.
- **Hand-checked traces:** write a tiny trace by hand (a few reads to the same block, then reads that conflict in one set) and verify the counts against a manual calculation.
- **Edge configurations:** try `ways = 1` (direct-mapped) and a fully associative cache (`cache size = block size * ways`).

## Implementation notes and pitfalls

- Compute masks with `1ULL`, not `1`. A plain `1` is a 32-bit `int`, so shifts of 32 or more bits are undefined behavior.
- `malloc` does not zero memory. Always initialize `valid`, `dirty`, and the LRU `used` array.
- The loop that searches for a hit must `return` after a hit so the miss path is not also executed.
- Writebacks are counted only when evicting a block that is both valid and dirty.
- The `clean` target should use `rm -f *.o cachesim` and must not list source files such as `lrustacktest.c`.

