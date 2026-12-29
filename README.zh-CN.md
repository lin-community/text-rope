# text-rope

[English](README.md) | 简体中文

纯 Lin 零依赖平衡 **AVL Piece-Tree** 大文本编辑核（面向 `lin-pad`、`lin-office`、`lin-workspace`、`lin-diagram`）。100% 纯安全 Lin（零 `unsafe`、零 FFI、零 GC 循环指针）。

## 安装

```toml
[dependencies]
"lin-community/text-rope" = "0.1.0"
```

需要 Lin `>=0.22.0`。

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

实测环境：`aarch64-macos`、`lin 0.22.0-dev`、`lin bench --samples 5 --compare p3_base .`（10 万行 2.4 MB 文档）：

| 基准项 | 优化前 (`p3_base`) | 优化后 | 变化 | 吞吐率 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchInsertMid100kLines` | `15.4 us` | `2.8 us` | **`-81.6%`** | - | `53 B`（原 `369 B`） | `2`（原 `4`） |
| `BenchDeleteMid100kLines` | `1.5 us` | `2.8 us` | `+87.0%` | - | `84 B`（原 `397 B`） | `2`（原 `4`） |
| `BenchLineToByte100kLines`（3 次查询） | `2.7 ms` | `24.7 us` | **`-99.1%`** | - | `0 B` | `0` |
| `BenchSlice4KB` | `450.1 ns` | `531.8 ns` | `+18.2%` | **`7.17 GB/s`** | `4.0 KB` | `2` |
| `BenchUndoRedo1k` | `4.6 ms` | `4.3 ms` | **`-7.6%`** | - | `8.1 KB`（原 `306.3 KB`） | **`0`（原 `2003`）** |

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
