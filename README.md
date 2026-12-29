# text-rope

English | [简体中文](README.zh-CN.md)

Pure-Lin zero-dependency balanced **AVL Piece-Tree** rope for large-document editing (`lin-pad`, `lin-office`, `lin-workspace`, `lin-diagram`). 100% pure safe Lin (zero `unsafe`, zero FFI, zero GC pointer cycles).

## Installation

```toml
[dependencies]
"lin-community/text-rope" = "0.1.0"
```

Requires Lin `>=0.22.0`.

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

Measured with `lin bench --samples 5 --compare p3_base .` on `aarch64-macos` (`lin 0.22.0-dev`, 100k-line 2.4 MB document):

| Benchmark | Baseline (`p3_base`) | Optimized | Delta | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchInsertMid100kLines` | `15.4 us` | `2.8 us` | **`-81.6%`** | - | `53 B` (was `369 B`) | `2` (was `4`) |
| `BenchDeleteMid100kLines` | `1.5 us` | `2.8 us` | `+87.0%` | - | `84 B` (was `397 B`) | `2` (was `4`) |
| `BenchLineToByte100kLines` (3 lookups) | `2.7 ms` | `24.7 us` | **`-99.1%`** | - | `0 B` | `0` |
| `BenchSlice4KB` | `450.1 ns` | `531.8 ns` | `+18.2%` | **`7.17 GB/s`** | `4.0 KB` | `2` |
| `BenchUndoRedo1k` | `4.6 ms` | `4.3 ms` | **`-7.6%`** | - | `8.1 KB` (was `306.3 KB`) | **`0` (was `2003`)** |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
