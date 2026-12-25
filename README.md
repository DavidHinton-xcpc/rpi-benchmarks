# rpi-benchmarks

归档 rpi 生态入口内存/并发/插件/host 横评的报告、截图与原始 JSON 数据。

- 可执行工具与方法说明分别在 `bigfish1913/pi-rust` 的 `scripts/bench-entries/` 与 `pi-rust/rpi-docs` 的方法文档中。
- 当前公开网页也同步发布在 `DavidHinton-xcpc/pi-rust` 的 `gh-pages` 分支 `rpi-perf-2026-12/`。

## 2026-12 入口内存横评

- 主报告：`reports/2026-12-entry-memory/index.html`
- opencode 内存复核：`reports/2026-12-entry-memory/opencode-memory-recheck.html`
- 截图：`shots/2026-12-entry-memory/`
- 聚合数据：`data/2026-12-entry-memory/summary.json`
- 原始每轮 JSON：`data/2026-12-entry-memory/raw/`

任务与口径：`shop_tdd` 合成夹具（5 个 pytest 外部验收），模型 `teleai/Xing4.1-Preview`（thinking=low），Linux cgroup v2 `memory.peak` + 200ms `/proc` 进程树采样。详细方法见 `pi-rust/rpi-docs`《入口内存与并发基准方法》。
