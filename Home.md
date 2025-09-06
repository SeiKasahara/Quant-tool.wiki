# 项目 Wiki（中文）

> 本页面是本项目的**总览与使用指南**，覆盖：系统特性、架构、快速开始、数据源管理（自助导入）、采集运行可视化、接口文档、数据库概览、监控与合规、常见问题与排错。

---

## 项目简介

本系统通过**公开信息源**（新闻、SEC/EDGAR 公告、公司 IR、社交媒体、YouTube 访谈字幕等）采集文本，进行**NLP 抽取与语义新颖度分析**，融合为**可交易的信号**并为其提供**置信度**。系统包含**前端控制台**、**后端 API**、**采集调度与可视化**、**Slack 告警**、**基础回测**与**合规审计**。

**适用场景**

* 基本面/事件驱动的量化与半自动交易
* 研究团队的情报收集与快速验证
* 合规留痕与来源可追溯分析

---

## 系统特性

* 🔌 **自助信息源管理**：在前端新增/编辑/启停 RSS、EDGAR CIK、公司 IR、Reddit、YouTube、StockTwits（有令牌时）与手动导入。
* 📡 **实时采集可视化**：SSE 事件流展示“抓取→抽取→快照→NLP→事件→信号”的全过程，含速率、延迟、去重命中、失败与指标。
* 🧠 **NLP 管线**：实体识别与 Ticker 归因、FinBERT 情绪、sentence-transformers 向量、规则化事件抽取、新颖度计算。
* 🎯 **信号融合与置信度**：来源权重×新颖度×事件先验×舆情异常 + 一致性修正 + 时效衰减；支持后续校准。
* 🧾 **合规与审计**：robots.txt 检查、来源许可/密钥管理、对象快照存证、全链路审计日志。
* 📊 **监控与指标**：Prometheus 指标与面板摘要；/ingest 面板小卡实时查看运行状态。
* 🧰 **一键启动**：Docker Compose 首启即跑通端到端，看到信号列表与文档详情。

---

## 总体架构

```
[Sources] RSS / EDGAR / IR / Reddit / YouTube / StockTwits / Manual
      │
      ▼
[Ingestion] Prefect 任务编排 + httpx 抓取 + 速率限制 + 去重 + 快照存证
      │                                       │
      │                            S3/本地 snapshots/
      ▼
[NLP] 实体/情绪/向量/事件抽取/新颖度
      │
      ▼
[Signals] 信号融合 + 置信度校准 + Slack 告警
      │
      ├── [API] FastAPI REST & SSE (/signals /documents /sources /ingest/stream ...)
      └── [DB] Postgres(+pgvector) 结构化存储与检索

[Web 前端] Next.js 控制台：/sources /ingest /import /signals /documents /tickers
```

---

## 快速开始

1. **准备环境**

   * 安装 Docker & Docker Compose
   * 克隆仓库并复制环境配置

     ```bash
     cp .env.example .env
     ```
2. **启动服务**

   ```bash
   docker-compose up --build -d
   ```
3. **初始化数据库迁移**

   ```bash
   docker compose exec api alembic upgrade head
   ```
4. **运行一次采集（可选）**

   ```bash
   docker compose exec api python -m app.flows.ingest --once
   ```
5. **访问前端**

   * 浏览器打开：`http://localhost:3000/signals`
   * 进入 `/sources` 新建或启用示例源，观察 `/ingest` 面板进度

> 首次运行如网络受限，系统会使用内置 mock 以确保端到端可演示。

---

## 配置说明

### .env 环境变量

```ini
POSTGRES_URL=postgresql+psycopg://user:pass@db:5432/signals
REDIS_URL=redis://redis:6379/0
SLACK_WEBHOOK=https://hooks.slack.com/services/xxx/yyy/zzz
FINBERT_MODEL=ProsusAI/finbert
EMBED_MODEL=sentence-transformers/all-mpnet-base-v2
NEWS_FEEDS=https://feeds.a.dj.com/rss/RSSMarketsMain.xml,https://www.nasdaq.com/feed/rssoutbound
API_PORT=8000
WEB_PORT=3000
API_BASE_URL=http://api:8000
WEB_PUBLIC_API=http://localhost:8000
```

### sources.yaml 数据源清单

`api/app/configs/sources.yaml` 示例（前端也可通过 UI 维护）：

```yaml
- name: "NASDAQ RSS"
  type: news
  enabled: true
  schedule: "interval:300"
  rate_limit: { rps: 2, burst: 4 }
  retries: 3
  timeout_ms: 10000
  params:
    rss: "https://www.nasdaq.com/feed/rssoutbound"

- name: "Company IR (ACME)"
  type: ir
  enabled: false
  schedule: "cron:*/15 * * * *"
  params:
    sitemap: "https://ir.acme.com/sitemap.xml"
```

> 也支持 `edgar`（cik/formTypes）、`reddit`（subreddits\[]）、`youtube`（channelId/playlistId）、`stocktwits`（symbols\[]，需令牌）与 `manual`。

---

## 运行与调度

* **Prefect** 管理采集作业：按 `sources.yaml` 或前端配置生成 Deployment。
* **Backfill 回灌**：

  ```bash
  docker compose exec api python -m app.ingestion.backfill --source edgar --days 30
  docker compose exec api python -m app.ingestion.backfill --source company_ir --from 2025-08-01 --to 2025-09-01
  ```
* **SSE 事件流**：`GET /ingest/stream?source_id=&run_id=`，前端自动重连，失败时降级轮询。

---

## 前端功能

### /sources 来源管理

* 列表：名称、类型、启用、上次/下次运行、成功率、速率与错误徽章。
* 新建/编辑：根据类型动态表单（RSS/EDGAR/IR/Reddit/YouTube/StockTwits）。
* **试跑（Dry-run）**：不入库，返回 robots 检查、3 条预览、估计吞吐。
* **立即运行/回灌**：触发一次或时间窗回灌；所有变更写入审计日志。

### /ingest 采集运行面板

* 24h 统计：抓取量、去重命中、失败率、平均延迟、产出信号数。
* 每源卡片：阶段进度、速率、延迟、dedup、signals 计数，进入“Run 详情”查看时间线与错误聚合。

### /import 手动导入

* **URL 导入**：输入 URL → 试跑抽取预览 → 合规通过则“入库”。
* **文件导入**：HTML/PDF/TXT 拖拽上传 → 抽取预览 → 入库。

### /signals 信号列表

* 过滤：Ticker/公司、Min Confidence、日期范围。
* 列表：Ticker｜Time｜Confidence 进度条｜Label｜Sources；点击行打开 Evidence Drawer。
* Drawer：展示置信度构成（来源、新颖度、事件、舆情、一致性）、证据条目与跳转链接。

### /documents文档详情 与 /tickers票据页

* 文档详情：标题、发布时间、情绪、新颖度、实体、事件、文本摘录、快照链接与迷你行情图。
* 票据页：近期开出信号列表与迷你行情图，标注信号时间点。

---

## 后端 API

**健康检查**

```http
GET /health
```

**信号**

```http
GET /signals?q=&min_confidence=&date_from=&date_to=&limit=
GET /tickers/{symbol}/signals
```

**文档**

```http
GET /documents/{id}
```

**数据源管理**

```http
GET    /sources
POST   /sources
PATCH  /sources/{id}
DELETE /sources/{id}
POST   /sources/{id}/test
POST   /sources/{id}/run
POST   /sources/{id}/backfill
```

**采集运行与事件**

```http
GET /ingest/runs?source_id=&limit=
GET /ingest/runs/{id}
GET /ingest/runs/{id}/logs
GET /ingest/stream?source_id=&run_id=    # SSE
```

**导入**

```http
POST /import/url       # { url, dry_run? }
POST /import/file      # multipart
```

**回测**

```http
POST /backtest/event-study  # { event_types:[], window:[-1,5], min_confidence:0.6 }
```

---

## 数据库结构（概览）

* `companies`：公司主数据（含 CIK）
* `tickers`：证券表（symbol、exchange、company\_id）
* `documents`：标准化文档（source、url、title、published\_at、raw\_text、embedding、sentiment、snapshot\_path、content\_hash、meta）
* `entities` / `document_entities`：实体识别与关联
* `events`：事件抽取（类型、时间、受影响 ticker、payload）
* `signals`：融合信号（base\_score、confidence、label、direction、decay）
* `signal_evidence`：证据链（document/event/price 等）
* `prices`：行情（可选）
* `backtests`：回测记录
* `audit_log`：审计日志

> 启用了 `pgvector` 扩展（文档向量与相似检索），关键索引已在迁移中创建。

---

## 信号打分与置信度

公式（简化）：

```
buzz_score = sigmoid(a * buzz_z) ∈ [0,1]
base_score = w_src*src_weight + w_novel*novelty + w_evt*evt_prior + w_buzz*buzz_score
+ k_cons*insider_contra - k_unc*model_uncertainty

raw_score = clip(base_score * exp(-Δt/τ), 0, 1)
confidence = Calibrator.transform(raw_score)   # 先恒等/线性，支持后续 Isotonic/Platt
```

默认权重（可配置）：`w_src=0.35, w_novel=0.25, w_evt=0.25, w_buzz=0.15, k_cons=0.1, k_unc=0.15, τ=86400`

---

## 监控与指标

* **Prometheus**：`GET /metrics`

  * `ingest_fetch_total{source,domain,status}`
  * `ingest_latency_ms_bucket{source}`
  * `ingest_dedup_hits_total{source}`
  * `source_runs_total{source,status}`
  * `source_events_total{source,type}`
* **前端摘要**：/ingest 卡片从 `/metrics/summary` 获取聚合数据（后端提供）。

---

## 合规与治理

* 仅采集**公开**信息；记录 `url` 与 `html_snapshot_path`，保留请求元数据（etag/last\_modified/fetch\_ms）。
* robots.txt 检查：disallow 时仅允许 dry-run 预览，禁止入库。
* 来源许可/令牌管理：令牌以加密方式保存，前端仅显示掩码。
* 审计日志：任何来源变更、启停、运行、回灌、导入都写入 `audit_log`。
* 未证实的高新颖度社媒来源会标记 `suspect_unverified=true`，上游融合降权。

---

## 常见问题（FAQ）与排错

**Q1：首次启动没有数据？**
A：检查 `.env` 的 `NEWS_FEEDS` 是否可达；可先进入 `/sources` 启用“演示源”或运行 `--once`；网络受限时会启用 mock。

**Q2：/ingest 页面没动静？**
A：确认浏览器允许 SSE；若网络代理阻断，会自动降级为轮询。可查看 `/ingest/runs` 是否有最新运行记录。

**Q3：EDGAR 拉取报 429？**
A：降低该源 `rate_limit`，并在 `/sources/{id}/test` 里查看 `Retry-After` 与 robots 建议；系统将按需自动降速。

**Q4：信号置信度太低/太高？**
A：在配置中调整权重与阈值，或运行回测校准（后续引入 Isotonic/Platt）；注意舆情 `buzz_z` 初版为文档量 z-score。

**Q5：如何排查抽取失败？**
A：打开 “Run 详情”→“Top 错误”，可看到按域名聚类的错误与建议；亦可查看 `audit_log` 中的失败条目。

---

## Roadmap

* [ ] 新增 OpenSearch 全文检索与相似去重索引
* [ ] 细化事件抽取（并购条款/指引数值结构化）
* [ ] 回测可视化页面与参数搜索
* [ ] 模型校准管线（Isotonic/Platt）
* [ ] 行业/链路共振（上游/下游）特征
* [ ] S3 WORM 存证与快照签名
* [ ] SSE → Kafka/WS 网关以支持多订阅者

---

## 贡献指南

1. Fork & PR：请在 PR 中描述变更与测试方式。
2. 代码规范：Python 使用 `ruff`/`mypy`；前端使用 `eslint`。
3. 测试：新增/修改模块需附带单测或 e2e（Playwright）。
4. 安全与合规：新增数据源前附带 robots 与许可说明；不得提交明文令牌。

---

## 许可证

MIT

---

### 附录：常用命令速查

```bash
# 启动/停止
docker-compose up --build -d
docker-compose down -v

# 数据库迁移
docker compose exec api alembic upgrade head
docker compose exec api alembic revision --autogenerate -m "feat: add index"

# 手动触发一次采集
docker compose exec api python -m app.flows.ingest --once

# 回灌
docker compose exec api python -m app.ingestion.backfill --source edgar --days 30

# 查看日志
docker compose logs -f api
```
