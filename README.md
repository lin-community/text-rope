# text-rope

English | [简体中文](README.zh-CN.md)

Pure-Lin zero-dependency balanced **AVL Piece-Tree** rope for large-document editing (`lin-pad`, `lin-office`, `lin-workspace`, `lin-diagram`). 100% pure safe Lin (zero `unsafe`, zero FFI, zero GC pointer cycles).

## Installation

```toml
[dependencies]
"lin-community/text-rope" = "0.1.4"
```

Requires Lin `>=0.22.0`.

## Features

- **Modular Arena-Indexed Balanced AVL Piece-Tree (`src/piece_tree.lin`, `src/avl.lin`, `src/split.lin`, `src/edit.lin`)**:
  - Immutable `origBuf` + append-only `addBuf` with `INIT_CHUNK_BYTES = 16384` initial chunking for immediate `O(log N)` line lookups and fast mid-document splits.
  - Flat `List[PieceNode]` arena with `freeList` recycling and zero-alloc stack `Array[I64, 64]` traversal/coalescing paths.
  - Adams/Blelloch balanced `SplitTree` / `JoinTrees` guaranteeing `O(log P)` `Insert`, `Delete`, `ByteToLineCol`, `LineToByte`, and `SliceBytes`.
  - Adjacent contiguous `addBuf` piece coalescing keeps sequential typing compact.
- **UTF-8 Safety & Line Indexing (`src/utf8.lin`, `src/query.lin`)**:
  - `IsCharBoundary`, `SnapFloorBoundary`, `SnapCeilBoundary` guarantee multi-byte CJK and 4-byte emoji sequences are never split mid-character.
  - Accurate `LineCount`, `LineToByte`, `ByteToLineCol`, and `LineText` handling both LF (`\n`) and CRLF (`\r\n`), including `\r|\n` split across adjacent pieces.
- **Cross-Piece Streaming KMP Search (`src/search.lin`)**:
  - `Find(pattern, fromByte)` and `FindAll(pattern, maxMatches)` match seamlessly across arbitrary piece boundaries in `O(N + M)` worst-case time (DoS-safe, capped at `MAX_FIND_MATCHES = 100000`).
- **Bounded `O(1)` Ring-Buffer Undo / Redo (`src/history.lin`)**:
  - Incremental edit records (never snapshots full document text) with `O(1)` circular ring-buffer eviction capped at `MAX_UNDO_STEPS = 4096` and document cap `MAX_DOC_BYTES = 256 MiB`.

## Benchmarks

Measured with `lin bench --opt speed --time 100ms --samples 3 .` on `aarch64-macos` (`Lin 0.22.0`, 100% pure safe Lin, **`0 unsafe`**, 100k-line 2.4 MB document):

| Benchmark | `0.1.3` (`pre_opt`) | `0.1.4` | Delta | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchInsertMid100kLines` | `1.4 us` (`27 B / 1a`) | **`1.3 us`** | **`-7.0%`** | - | **`25 B`** | **`1`** |
| `BenchDeleteMid100kLines` | `1.4 us` (`106 B / 1a`) | **`1.2 us`** | **`-7.7%`** | - | **`100 B`** | **`1`** |
| `BenchLineToByte100kLines` (3 lookups) | `6.8 us` (`0 B / 0a`) | **`6.3 us`** | **`-7.8%`** | - | **`0 B`** | **`0`** |
| `BenchSlice4KB` | `371.1 ns` (`10.28 GB/s`) | **`325.2 ns`** | **`-12.4%`** | **`11.73 GB/s`** | `4.0 KB` | **`1`** |
| `BenchUndoRedo1k` | `3.7 ms` (`0 B / 0a`) | **`3.1 ms`** | **`-16.3%`** | - | **`0 B`** | **`0`** |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
