# text-rope

[English](README.md) | 简体中文

纯 Lin 零依赖平衡 **AVL Piece-Tree** 大文本编辑核（面向 `lin-pad`、`lin-office`、`lin-workspace`、`lin-diagram`）。100% 纯安全 Lin（零 `unsafe`、零 FFI、零 GC 循环指针）。

## 安装

```toml
[dependencies]
"lin-community/text-rope" = "0.1.4"
```

需要 Lin `>=0.22.0`。

## 核心能力

- **模块化 Arena 索引平衡 AVL Piece-Tree（`src/piece_tree.lin`、`src/avl.lin`、`src/split.lin`、`src/edit.lin`）**：
  - 不可变 `origBuf` + 只追加 `addBuf`，加载时按 `INIT_CHUNK_BYTES = 16384` 分块建树，开箱即享 `O(log N)` 行号映射与中段分裂性能。
  - 扁平 `List[PieceNode]` Arena + `freeList` 回收复用 + 零分配栈上 `Array[I64, 64]` 路径更新与回收。
  - 基于 Adams/Blelloch 平衡 `SplitTree` / `JoinTrees`，保证 `Insert`/`Delete`/`ByteToLineCol`/`LineToByte`/`SliceBytes` 均为 `O(log P)`。
  - 自动合并相邻连续 `addBuf` 片段，顺序输入保持极少节点数。
- **UTF-8 边界安全与行号映射（`src/utf8.lin`、`src/query.lin`）**：
  - `IsCharBoundary`/`SnapFloorBoundary`/`SnapCeilBoundary` 确保插删与切片绝不劈开中文或 4 字节 Emoji。
  - 精确支持 LF（`\n`）与 CRLF（`\r\n`），包括跨 Piece 边界拆分的 `\r|\n`。
- **跨片段流式 KMP 检索（`src/search.lin`）**：
  - `Find` / `FindAll` 无缝跨越任意 Piece 边界，最坏 `O(N + M)`（防正则/回溯 DoS，`MAX_FIND_MATCHES = 100000` 上限）。
- **有界 `O(1)` 环形缓冲 Undo / Redo（`src/history.lin`）**：
  - 增量记录编辑操作（绝不每步拷贝全文），满 `MAX_UNDO_STEPS = 4096` 时 `O(1)` 淘汰最旧记录；文档硬上限 `MAX_DOC_BYTES = 256 MiB`。

## 基准测试

实测环境：`aarch64-macos`、`Lin 0.22.0`、`lin bench --opt speed --time 100ms --samples 3 .`（100% 纯安全 Lin、**`0 unsafe`**，10 万行 2.4 MB 文档）：

| 基准项 | `0.1.3` (`pre_opt`) | `0.1.4` | 变化 | 吞吐率 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchInsertMid100kLines` | `1.4 us` (`27 B / 1a`) | **`1.3 us`** | **`-7.0%`** | - | **`25 B`** | **`1`** |
| `BenchDeleteMid100kLines` | `1.4 us` (`106 B / 1a`) | **`1.2 us`** | **`-7.7%`** | - | **`100 B`** | **`1`** |
| `BenchLineToByte100kLines`（3 次查询） | `6.8 us` (`0 B / 0a`) | **`6.3 us`** | **`-7.8%`** | - | **`0 B`** | **`0`** |
| `BenchSlice4KB` | `371.1 ns` (`10.28 GB/s`) | **`325.2 ns`** | **`-12.4%`** | **`11.73 GB/s`** | `4.0 KB` | **`1`** |
| `BenchUndoRedo1k` | `3.7 ms` (`0 B / 0a`) | **`3.1 ms`** | **`-16.3%`** | - | **`0 B`** | **`0`** |

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
