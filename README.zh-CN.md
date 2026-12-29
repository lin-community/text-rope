# text-rope

[English](README.md) | 简体中文

纯 Lin 零依赖平衡 **AVL Piece-Tree** 大文本编辑核（面向 `lin-pad`、`lin-office`、`lin-workspace`、`lin-diagram`）。100% 纯安全 Lin（零 `unsafe`、零 FFI、零 GC 循环指针）。

## 安装

```toml
[dependencies]
"lin-community/text-rope" = "0.1.2"
```

需要 Lin `>=0.22.0-rc.1`。

## 核心能力

- **Arena 索引平衡 AVL Piece-Tree（`src/piece_tree.lin`）**：
  - 不可变 `origBuf` + 只追加 `addBuf`，加载时按 `INIT_CHUNK_BYTES = 16384` 分块建树，开箱即享 `O(log N)` 行号映射与中段分裂性能。
  - 扁平 `List[PieceNode]` Arena + `freeList` 回收复用 + 零分配栈上 `Array[I64, 64]` 路径更新与回收。
  - 基于 Adams/Blelloch 平衡 `SplitTree` / `JoinTrees`，保证 `Insert`/`Delete`/`ByteToLineCol`/`LineToByte`/`SliceBytes` 均为 `O(log P)`。
  - 自动合并相邻连续 `addBuf` 片段，顺序输入保持极少节点数。
- **UTF-8 边界安全与行号映射（`src/utf8.lin`）**：
  - `IsCharBoundary`/`SnapFloorBoundary`/`SnapCeilBoundary` 确保插删与切片绝不劈开中文或 4 字节 Emoji。
  - 精确支持 LF（`\n`）与 CRLF（`\r\n`），包括跨 Piece 边界拆分的 `\r|\n`。
- **跨片段流式 KMP 检索**：
  - `Find` / `FindAll` 无缝跨越任意 Piece 边界，最坏 `O(N + M)`（防正则/回溯 DoS，`MAX_FIND_MATCHES = 100000` 上限）。
- **有界 `O(1)` 环形缓冲 Undo / Redo**：
  - 增量记录编辑操作（绝不每步拷贝全文），满 `MAX_UNDO_STEPS = 4096` 时 `O(1)` 淘汰最旧记录；文档硬上限 `MAX_DOC_BYTES = 256 MiB`。

## 基准测试

实测环境：`aarch64-macos`、`Lin 0.22.0-rc.1`、`lin bench . --opt speed --samples 5 --time 200ms`（100% 纯安全 Lin、**`0 unsafe`**，10 万行 2.4 MB 文档）：

| 基准项 | 基线 (`0.1.1`) | 优化后 (`0.1.2`) | 加速比 | 吞吐率 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchLineToByte100kLines`（3 次查询） | `15.6 us` (`0 B / 0a`) | **`5.9 us`** | **`2.64×`** | - | **`0 B`** | **`0`** |
| `BenchInsertMid100kLines` | `3.0 us` (`53 B / 2a`) | **`1.3 us`** | **`2.31×`** | - | **`20 B`** | **`1`** |
| `BenchDeleteMid100kLines` | `2.9 us` (`95 B / 2a`) | **`1.3 us`** | **`2.23×`** | - | **`58 B`** | **`1`** |
| `BenchSlice4KB` | `540.9 ns` (`7.05 GB/s`, `4.0 KB / 2a`) | **`337.4 ns`** | **`1.60×`** | **`11.31 GB/s`** | `4.0 KB` | **`1`** |
| `BenchUndoRedo1k` | `4.4 ms` (`4.3 KB / 0a`) | **`3.6 ms`** | **`1.22×`** | - | **`0 B`** | **`0`** |

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
