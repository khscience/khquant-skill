# 综合数据管理（v3.5.0+）

v3.5.0 在数据管理器里新增三个入口，命令行对应 `kh data hub`。低于 v3.5.0 没有这些功能，先用 `kh version` 确认。

| GUI 入口 | 做什么 | 命令行 |
|---|---|---|
| 统一数据下载 | 按用户排好的数据源顺序补数据，只补本地真实缺的日期；前一个源补上的，后面的源不再重复取 | `kh data hub download` / `kh data hub sources` |
| 数据体检与维护 | 一键体检（只读）列出问题清单；无损空间整理，留底备份，确认后再清理 | `kh data hub scan` / `audit` / `estimate` / `optimize` / `backups` |
| 数据库全景 | 只读统计品种、市场、股票池覆盖、时间跨度、复权覆盖和占用空间 | `kh data hub overview` |

所有 `kh data hub` 子命令都支持 `--data-root <目录>`（默认用设置里的 `duckdb_data_path`）和 `--json`。

## 命令一览

```bash
# 只读查询（可直接执行）
kh data hub status                       # 数据目录、中心元数据库、已索引库数、除权记录数、最近扫描/同步时间
kh data hub sources [--check-live]       # 各数据源是否可用、支持周期、顺延顺序（Key/Token 脱敏）
kh data hub overview [--top 30] [--no-pools] [--html report.html]   # 数据库全景
kh data hub estimate [--top 30]          # 预估可释放空间
kh data hub actions show 600519.SH       # 单只证券的除权事件、预编译系数、来源分歧
kh data hub reconcile [--codes x] [--sample 20] [--periods 1d]      # 抽样对比现算复权与库里预存复权列
kh data hub backups list                 # 空间整理留底备份

# 体检：先 scan 建索引，audit 只体检已索引的库
kh data hub scan [--full] [--markets SH,SZ,BJ]
kh data hub audit [--rules all]

# 会写入，需确认
kh data hub download [--pool local_existing] [--codes x] [--periods 1d] [--mode incremental|range] [--start x] [--end x] [--sources x] [--dry-run]
kh data hub actions sync [--source auto] [--codes x | --pool hs300] [--mode incremental|full]

# 改动文件，必须确认
kh data hub optimize [--level l0+l1] [--dry-run] [--pilot 10]
kh data hub backups clean [--older-than-days N] [--dry-run]
```

`kh data hub` 不带子命令只打印用法，返回 1。

### download：统一数据下载

- `--pool` 默认 `local_existing`（本地已有的全部证券），也可以 `hs300`、`zz500`、`a`、`etf`、`manual` 等，或直接 `--codes`。
- `--periods`：`1d`、`5m`、`1m`、`tick`，逗号分隔，默认 `1d`。
- `--mode incremental`（默认）只补缺口；`--mode range` 配合 `--start/--end` 核对指定区间。`--force` 强制重写指定区间。
- `--sources` 临时覆盖顺延顺序，可选 `tdx_client`（通达信桌面端）、`ths`（同花顺）、`tdx_cloud`（通达信后台 Key）、`qmt`（MiniQMT）、`tushare`、`baostock`、`http`。默认顺序就是这个顺序。不写时用 GUI 里保存的顺序和勾选。
- `tdx_cloud` 和 `tushare` 是收费源：GUI 第一次打开默认不勾，即使已配置；用户勾过一次后沿用上次的勾选。
- `--dry-run` 只规划缺口和顺延链路，不请求、不写库。建议大任务先跑一次。
- 下载完成后默认同步除权记录（见下文），`--no-sync-actions` 关闭。
- 输出会列出“未补齐”的证券和缺的天数。

### audit：7 项只读体检

规则名（`--rules` 逗号分隔，默认 `all`）：

| 规则 | GUI 显示 |
|---|---|
| `adjust_break` | 复权价格断层 |
| `stale_front` | 前复权已过期 |
| `missing_actions` | 分红除权待补 |
| `period_mismatch` | 日线与分钟日期不一致 |
| `bloat_junk` | 可释放硬盘空间 |
| `corrupt_or_wal` | 文件未正常关闭/异常 |
| `root_stray` | 目录残留与失效索引 |

`scan` 和 `audit` 不改行情 `.db`，只往数据目录里的 `khdata_meta.sqlite3` 写索引和体检结果。

### optimize：无损空间整理

- `--level l0`：压缩 `metadata.db`、清缓存；`l1`：单股库无损重建（REPACK）；默认 `l0+l1`。保留全部复权列、自定义列和 Tick。
- 默认保留原文件留底备份，放在 `<数据目录>/_compact_backups`（`--backup-dir` 可改，必须和数据目录同盘）。`--delete-backup` 才会在回读校验通过后立刻删。
- 默认避开 A 股交易时段 09:10–15:05，到点自动停；离线维护可加 `--allow-trading-hours`。`--until HH:MM` 到点保存进度停止。
- 先 `--dry-run` 或 `--pilot 10` 试跑。中途崩溃可用 `--recover-only` 自检并恢复未完成的替换。
- `backups clean` 只清已完成的留底备份，不会删未完成事务的备份；先 `--dry-run` 看要删多少。

## 前/后复权统一现算（动态复权）

v3.5.0 起，回测和 `khHistory`、`khDuckDB` 等从 DuckDB 读前/后复权（含等比）时，不再直接用库里预存的复权列，而是用不复权价加除权记录当场算：

- 不同数据源下载的数据，算出来的复权价一致。前复权基准日固定为库里该证券最新一根 K 线；后复权从上市日起算。
- 除权记录存在数据目录的 `khdata_meta.sqlite3`。某只证券没有除权记录时，照旧用库里预存的复权列。
- 指数、可转债、债券/回购一律不复权（返回原始价），即使配置了前/后复权。
- 想回到预存列：在设置文件 `settings.json`（Windows/Linux 为 `~/.khquant/settings.json`，macOS 为 `~/Library/Application Support/khQuant/settings.json`）里加 `"dynamic_adjustment_mode": "stored"`；或临时设环境变量 `KH_DYNAMIC_ADJUSTMENT=stored`（环境变量优先）。默认 `auto`。这个键目前不能用 `kh config set` 设置，要手动编辑文件。
- 用户问“升级后复权回测结果变了”，先说明这是统一现算带来的口径变化；要对比可临时设 `KH_DYNAMIC_ADJUSTMENT=stored` 跑一次。用 `kh data hub reconcile` 抽样看现算和预存列差多少。

## 下载后自动同步除权记录

`kh data download`、`kh data sync`、`kh data hub download`、GUI 统一数据下载和主界面数据补充完成后，会顺带把除权记录补到 `khdata_meta.sqlite3`：

- 从没同步过的证券整只拉取；已同步过的，只有近期日线 `preClose` 和前一日收盘对不上（疑似新除权）时才重拉。
- 自动同步只用免费来源：通达信桌面端客户端或 MiniQMT，不会动用通达信后台 Key，也不用 BaoStock（它不提供除权记录）。两个都没运行时跳过并提示，回测继续用库里预存的复权价。
- 只下载 Tick 时不同步。同步失败只提示，不影响下载结果。
- 关闭：命令加 `--no-sync-actions`；或设置文件里写 `"auto_sync_corporate_actions": false`；或环境变量 `KH_AUTO_SYNC_ACTIONS=0`。
- 手动同步：`kh data hub actions sync`。默认 `--source auto`（按 `tdx_client` → `qmt` → `baostock` 选可用的免费来源）；`--source tdx_cloud` 会扣积分，必须用户明确同意后才用。
