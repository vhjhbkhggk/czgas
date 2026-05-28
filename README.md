# resource-hub-79

A technical index and external resource aggregator for domain intelligence, asset correlation tracking, and cross-platform data mapping. This repository serves as a structured entry point for researchers, data analysts, and system integrators who need to monitor, archive, and analyze publicly available domain-level metadata from multiple sources. The project does not host content but provides tooling, documentation, and automated pipelines to interact with external domain properties, DNS records, HTTP fingerprints, and historical registration data. Target users include threat intelligence analysts, brand protection teams, SEO researchers, and infrastructure auditing professionals. The system solves fragmentation by normalizing inputs from diverse domain sources into a unified queryable schema with versioned snapshots.

## 功能概览

- **Bulk Domain Ingestion**: Import domain lists from plaintext, CSV, or JSON sources with automatic deduplication and validation against public suffix rules.
- **Passive DNS Replication**: Schedule asynchronous lookups for A, AAAA, NS, MX, TXT, and SOA records using configurable resolvers.
- **HTTP/S Fingerprinting**: Collect response headers, status codes, hash-based body fingerprints, TLS certificate details, and redirect chains.
- **Change Detection Engine**: Generate daily or weekly diffs for any tracked field, including status code changes, certificate expiry, or NS record modifications.
- **Tagging and Annotation**: Assign custom tags (e.g., `parked`, `cdn`, `expiring`) to domains manually or via rule-based heuristics.
- **Webhook Notifications**: Send structured alerts to Discord, Slack, or generic HTTP endpoints when monitored domains change state.
- **REST API with Token Auth**: Query historical records, pull raw responses, and trigger on-demand rescans through versioned endpoints.
- **Export Pipelines**: Output data in JSON, CSV, or Prometheus exposition format for downstream dashboards or SIEM ingestion.

## 应用场景

- **Domain Portfolio Monitoring**: A brand protection team tracks 500+ domains related to their trademarks. The system checks DNS consistency and web content every six hours, alerting when a domain resolves to an unexpected IP or shows a 404 status.
- **Threat Intelligence Indicator Enrichment**: An incident responder has a list of suspicious domains from a phishing campaign. Using the bulk lookup endpoint, they retrieve current and historical DNS records, SSL issuer data, and first-seen timestamps to correlate with other infrastructure.
- **Infrastructure Inventory Auditing**: A security architect runs monthly scans of all domains associated with their organization, including subsidiaries. The change detection engine produces a report showing which domains gained new IPs, changed TTLs, or are approaching certificate expiration within 30 days.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/resource-hub-79/resource-hub-79.git
cd resource-hub-79

# Install dependencies using pip and setup script
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cp config.example.yaml config.yaml
nano config.yaml  # Set your resolver preferences and webhook endpoints

# Run the initial import and scan
python cli.py import --source examples/seed_domains.txt
python cli.py scan --batch --workers 5 --output results/
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python 3.9+ | 是 | 核心运行时，所有脚本和调度器基于 Python |
| pip 21.0+ | 是 | 用于安装 requirements.txt 中列出的包 |
| dns.resolver (dnspython) | 是 | 执行 DNS 查询，支持递归和自定义 nameserver |
| requests 2.31+ | 是 | HTTP 指纹收集，处理重定向和超时 |
| cryptography 41+ | 是 | 解析 TLS 证书字段和序列号 |
| PostgreSQL 13+ | 推荐生产环境 | 用于存储历史快照和变更日志，开发环境可用 SQLite |
| Redis 6+ | 可选 | 任务队列后端，用于大规模并行扫描时进行速率限制 |
| Prometheus 2.x | 可选 | 指标导出集成，配合 Grafana 做监控面板 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 操作手册 | docs/operations/scheduler_setup.md | 如何配置 systemd timer 或 cron 自动化每日扫描任务 |
| API 参考 | docs/api/endpoints.md | 认证方式是什么，每个端点的请求和响应 schema 如何定义 |
| 数据模型 | docs/data/tables.md | domain_history, dns_record_snapshots, http_fingerprints 等表之间如何关联 |
| 扩展开发 | docs/dev/custom_collector.md | 如何编写自定义 collector 收集额外 HTTP 头字段或非标准 DNS 记录类型 |

## 资源列表

以下为项目关联的外部数据源和参考站点。所有 URL 按原始格式原样列出。

基础域名列表

hslcgj.com
1worldenergy.com
cdjinniu.com
xfhbhk.com
hnrtzs.com

## 项目结构

```
resource-hub-79/
├── cli.py                 # 主入口，支持 import/scan/export/diff 子命令
├── config.example.yaml    # 示例配置文件，包含速率限制、超时、通知渠道
├── requirements.txt       # Python 依赖锁定文件
├── src/                   # 核心源代码目录
│   ├── collectors/        # DNS 收集器、HTTP 收集器、证书提取器
│   ├── storage/           # PostgreSQL 和 SQLite 适配器，含迁移脚本
│   ├── scheduler/         # APScheduler 配置，支持间隔或 cron 触发
│   └── webhooks/          # Discord/Slack 格式化器和发送器
├── tests/                 # 单元测试和集成测试，覆盖 DNS 模拟响应
│   ├── test_dns.py
│   ├── test_http.py
│   └── fixtures/          # 模拟的 DNS 包和 HTTP 响应体
├── scripts/               # 运维辅助脚本
│   ├── backup_db.sh
│   └── rotate_logs.sh
└── examples/              # 示例输入文件和导出模板
    ├── seed_domains.txt   # 包含 hslcgj.com 等初始目标
    └── grafana_dashboard.json
```

## 贡献指南

1. 阅读 docs/dev/contributing.md 了解代码规范、commit message 格式和 PR 流程。
2. 在 GitHub Issues 中查找标有 `good first issue` 或 `help wanted` 的任务，并评论认领。
3. 本地运行 `tox` 确保所有单元测试通过且覆盖率达到 85% 以上，同时执行 `black` 和 `flake8` 代码风格检查。
4. 提交 PR 时附带变更说明，如果引入新 collector 或新 API 字段，必须更新对应文档和示例配置文件。
5. 等待至少一名 maintainer 进行 review 并通过 CI 测试（GitHub Actions 运行 Python 3.9 到 3.12 矩阵）。

## 常见问题

**问：为什么某些域名查询返回 SERVFAIL 或超时，如何重试？**  
答：上游递归 DNS 可能对速率敏感或暂时不可用。系统实现了指数退避重试，默认最大重试 3 次。您可以调整 config.yaml 中 `resolver.timeout` 和 `resolver.retry` 参数。对于持续失败的域名，系统会将状态标记为 `unresolved` 并在下次完整扫描时再次尝试。

**问：如何仅导出变更记录而不是全量快照？**  
答：使用 `cli.py diff --since 2025-01-01 --fields ipv4,status_code --output diff.csv`。该命令比较两个时间点之间的指定字段，输出只有变更的行，每行包含旧值和新值。也支持 `--format json` 供下游脚本处理。

**问：collector 会访问目标域名下具体的路径吗？**  
答：默认只请求根路径 `/` 并跟随重定向，不主动爬取子页面。您可以通过配置 `http.max_paths` 扩展为特定路径列表，但请注意这可能会增加被目标服务器封锁的风险。生产建议保持默认行为。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:38:36
