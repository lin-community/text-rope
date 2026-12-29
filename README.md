# text-rope

English | [简体中文](README.zh-CN.md)

Pure-Lin zero-dependency balanced **AVL Piece-Tree** rope for large-document editing (`lin-pad`, `lin-office`, `lin-workspace`, `lin-diagram`). 100% pure safe Lin (zero `unsafe`, zero FFI, zero GC pointer cycles).

## Installation

```toml
[dependencies]
"lin-community/text-rope" = "0.1.2"
```

Requires Lin `>=0.22.0-rc.1`.

## Features

- **Arena-Indexed Balanced AVL Piece-Tree (`src/piece_tree.lin`)**:
  - Immutable `origBuf` + append-only `addBuf` with `INIT_CHUNK_BYTES = 16384` initial chunking for immediate `O(log N)` line lookups and fast mid-document splits.
  - Flat `List[PieceNode]` arena with `freeList` recycling and zero-alloc stack `Array[I64, 64]` traversal/coalescing paths.
  - Adams/Blelloch balanced `SplitTree` / `JoinTrees` guaranteeing `O(log P)` `Insert`, `Delete`, `ByteToLineCol`, `LineToByte`, and `SliceBytes`.
  - Adjacent contiguous `addBuf` piece coalescing keeps sequential typing compact.
- **UTF-8 Safety & Line Indexing (`src/utf8.lin`)**:
  - `IsCharBoundary`, `SnapFloorBoundary`, `SnapCeilBoundary` guarantee multi-byte CJK and 4-byte emoji sequences are never split mid-character.
  - Accurate `LineCount`, `LineToByte`, `ByteToLineCol`, and `LineText` handling both LF (`\n`) and CRLF (`\r\n`), including `\r|\n` split across adjacent pieces.
- **Cross-Piece Streaming KMP Search**:
  - `Find(pattern, fromByte)` and `FindAll(pattern, maxMatches)` match seamlessly across arbitrary piece boundaries in `O(N + M)` worst-case time (DoS-safe, capped at `MAX_FIND_MATCHES = 100000`).
- **Bounded `O(1)` Ring-Buffer Undo / Redo**:
  - Incremental edit records (never snapshots full document text) with `O(1)` circular ring-buffer eviction capped at `MAX_UNDO_STEPS = 4096` and document cap `MAX_DOC_BYTES = 256 MiB`.

## Benchmarks

Measured with `lin bench . --opt speed --samples 5 --time 200ms` on `aarch64-macos` (`Lin 0.22.0-rc.1`, 100% pure safe Lin, **`0 unsafe`**, 100k-line 2.4 MB document):

| Benchmark | Baseline (`0.1.1`) | Optimized (`0.1.2`) | Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchLineToByte100kLines` (3 lookups) | `15.6 us` (`0 B / 0a`) | **`5.9 us`** | **`2.64×`** | - | **`0 B`** | **`0`** |
| `BenchInsertMid100kLines` | `3.0 us` (`53 B / 2a`) | **`1.3 us`** | **`2.31×`** | - | **`20 B`** | **`1`** |
| `BenchDeleteMid100kLines` | `2.9 us` (`95 B / 2a`) | **`1.3 us`** | **`2.23×`** | - | **`58 B`** | **`1`** |
| `BenchSlice4KB` | `540.9 ns` (`7.05 GB/s`, `4.0 KB / 2a`) | **`337.4 ns`** | **`1.60×`** | **`11.31 GB/s`** | `4.0 KB` | **`1`** |
| `BenchUndoRedo1k` | `4.4 ms` (`4.3 KB / 0a`) | **`3.6 ms`** | **`1.22×`** | - | **`0 B`** | **`0`** |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
