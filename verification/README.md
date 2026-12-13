# 复现与版本核对

此版本保留了 [Lean 回执 e829de4b92e0](https://isitsolved.com/lean/receipts/e829de4b92e0) 对应的 150 份文件。它们都在 [lean](../lean/) 中。系统构建了 `HobbsSolution`，检查的两个名字是 `Hobbs.claw_free_power_cycle` 和 `Hobbs.hobbs`。题面等价性检查位于独立的下游模块 `StatementCheck`。

## 核对原始工程

[原始 ZIP](https://files.isitsolved.com/files/69dd73590abe73c132a54c3640f4a3547afc6e2adcc7c226631dd08c85b77e58/Hobbs-Lean-round2.zip) 的 SHA-256 为 `69dd73590abe73c132a54c3640f4a3547afc6e2adcc7c226631dd08c85b77e58`。这个值只对应原始 ZIP。GitHub 自动提供的整个仓库压缩包还包含项目介绍、校验说明和回执，哈希会不同。

使用 Git、elan 管理的 Lean 和 Lake，以及 Python 3.12。Lean 固定为 4.33.1，Mathlib 固定为 `0df444a360eaa60ab8c11dca51a86af692955474`。首次准备依赖需要网络。在仓库根目录执行以下命令。

```sh
cd lean
python -B -S -X utf8 Verify.py check
lake exe cache get
lake build HobbsSolution
lake env lean StatementCheck.lean
```

第一项检查 149 条文件摘要和 111 个本地证明模块的依赖。成功后可继续构建并检查题面。要单独复现内核重放，请依次执行[原始说明](../lean/README.md)中的顺序构建、题面检查和重放命令。请在工作副本中构建，保留原有日志便于比较。

## What the receipt covers

The original ZIP digest above identifies the uploaded Lean archive. The repository adds explanatory files outside that archive. The receipt concerns the two named theorems. The additional statement comparison, local kernel replay and generator checks are described in the [original English guide](../lean/README.en.md). The [public claim](https://isitsolved.com/claims/4584) is a separate record. Reviewers are invited to compare the formal statement with [the source of the question](https://arxiv.org/pdf/1109.5398#page=2).
