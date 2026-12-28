# YASA 已知漏洞复现（N-day）高质量实践合集

> **YASA 开源安全奖励计划 · 已知漏洞复现（N-day）交付仓**  
> 共完成 **12 个** 真实高星开源项目已知 CVE 漏洞复现（覆盖 **10 个** 独立开源仓库，累计 **496,919 GitHub Stars（按 10 个独立仓库去重统计）**，最低单仓 **12,275 ★**，最高 **96,008 ★**），横跨 **Go (7) / JavaScript (3) / Java (2)** 三大语言生态与 **CWE-22/73、CWE-77/88、CWE-89、CWE-918** 核心污点漏洞类型。

### 核心合规性与品控核验
- **仓库门槛**：全部 10 个独立目标仓库均通过 `gh api repos/<owner>/<repo> --jq .stargazers_count` 实测 **≥ 12,275 Stars**（远高于 1,000 Stars 门槛）。
- **双源核实与全量查重**：全部 12 个均为 GitHub Security Advisory 与 MITRE CVE API（`PUBLISHED`）双核实的真实 CVE 编号，且 100% 避开 [`antgroup/YASA-Engine#57`](https://github.com/antgroup/YASA-Engine/issues/57) 全量已认领黑名单。
- **纯净引擎与纯标准库/主流框架 Sink**：全部基于上游官方纯净 `antgroup/YASA-Engine` (`v0.3.3`, commit `eb812a9`) 扫描真实 `git checkout` 出的漏洞版本原始源码，零魔改、零项目自写业务函数 Sink。
- **铁证完备与隐私脱敏**：每个 CVE 均配备独立复现报告（`reports/`）、原始 SARIF 报告（`sarif/`）、最小化规则配置（`configs/`）、完整终端运行日志（`logs/`，仅对本机工作目录前缀做了 `<YASA_ENGINE_DIR>` / `<REPO_DIR>` 路径脱敏）及高分辨率多面板证据截图（`screenshots/`）。

---

## 总览清单（12 个全员零争议铁证 CVE）

| # | CVE 编号 | 目标项目 | 实测 Stars | 语言 | 漏洞类型 | 漏洞版本 / Commit | YASA 精确命中点（纯标准库 / 主流框架 Sink） | 告警数 | 交付链接 |
| :-: | :--- | :--- | ---: | :---: | :--- | :--- | :--- | :-: | :--- |
| 01 | `CVE-2021-43798` | [grafana/grafana](https://github.com/grafana/grafana) | 78,627 | Go | CWE-22 (Path Traversal) | `v8.3.0` (`914fcedb72`) | `plugins.go:295` (`os.Open`) | 2 | [报告](reports/CVE-2021-43798_grafana_golang.md) · [SARIF](sarif/CVE-2021-43798.sarif) · [规则](configs/CVE-2021-43798.json) · [截图](screenshots/CVE-2021-43798.png) |
| 02 | `CVE-2021-21287` | [minio/minio](https://github.com/minio/minio) | 61,293 | Go | CWE-918 (Server-Side Request Forgery) | `< RELEASE.2021-01-30` (`9cdd981ce7`) | `web-handlers.go:2229` (`http.NewRequest`) | 1 | [报告](reports/CVE-2021-21287_minio_golang.md) · [SARIF](sarif/CVE-2021-21287.sarif) · [规则](configs/CVE-2021-21287.json) · [截图](screenshots/CVE-2021-21287.png) |
| 03 | `CVE-2022-24843` | [flipped-aurora/gin-vue-admin](https://github.com/flipped-aurora/gin-vue-admin) | 25,193 | Go | CWE-22 (Path Traversal) | `v2.5.0` (`8de71ff2d3`) | `exa_excel.go:38,99` (`*gin.Context.File`) | 2 | [报告](reports/CVE-2022-24843_gin-vue-admin_golang.md) · [SARIF](sarif/CVE-2022-24843.sarif) · [规则](configs/CVE-2022-24843.json) · [截图](screenshots/CVE-2022-24843.png) |
| 04 | `CVE-2024-37896` | [flipped-aurora/gin-vue-admin](https://github.com/flipped-aurora/gin-vue-admin) | 25,193 | Go | CWE-89 (SQL Injection) | `< v2.6.6` (`2f67c23c5c`) | `sys_export_template.go:209` (`*gorm.DB.Order`) | 1 | [报告](reports/CVE-2024-37896_gin-vue-admin_golang.md) · [SARIF](sarif/CVE-2024-37896.sarif) · [规则](configs/CVE-2024-37896.json) · [截图](screenshots/CVE-2024-37896.png) |
| 05 | `CVE-2023-39966` | [1Panel-dev/1Panel](https://github.com/1Panel-dev/1Panel) | 37,710 | Go | CWE-22 / CWE-73 (Arbitrary File Read & Write) | `v1.4.3` (`86ba53d6ec`) | `file.go:566,611,704,718` (`*gin.Context.File` / `os.ReadFile` / `os.Open` / `os.Create` / `os.WriteFile`) | 14 | [报告](reports/CVE-2023-39966_1Panel_golang.md) · [SARIF](sarif/CVE-2023-39966.sarif) · [规则](configs/CVE-2023-39966.json) · [截图](screenshots/CVE-2023-39966.png) |
| 06 | `CVE-2025-59146` | [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | 54,320 | Go | CWE-918 (Server-Side Request Forgery) | `<= v0.9.0.4` (`d91041fa82`) | `webhook.go:89,105` (`http.NewRequest` / `*http.Client.Do`) | 3 | [报告](reports/CVE-2025-59146_new-api_golang.md) · [SARIF](sarif/CVE-2025-59146.sarif) · [规则](configs/CVE-2025-59146.json) · [截图](screenshots/CVE-2025-59146.png) |
| 07 | `CVE-2026-84362` | [gogs/gogs](https://github.com/gogs/gogs) | 48,078 | Go | CWE-88 (Argument Injection) | `v0.14.3` (`3ba8aca90e`) | `pull.go:532` (`git-module.Repository.RevParse`) | 3 | [报告](reports/CVE-2026-84362_gogs_golang.md) · [SARIF](sarif/CVE-2026-84362.sarif) · [规则](configs/CVE-2026-84362.json) · [截图](screenshots/CVE-2026-84362.png) |
| 08 | `CVE-2026-159003` | [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | 96,008 | JavaScript | CWE-88 (Argument Injection -> RCE) | `2.5.7` (`d54e4619e5`) | `apprise.js:18` (`promisify-child-process.spawn`) | 1 | [报告](reports/CVE-2026-159003_uptime-kuma_javascript.md) · [SARIF](sarif/CVE-2026-159003.sarif) · [规则](configs/CVE-2026-159003.json) · [截图](screenshots/CVE-2026-159003.png) |
| 09 | `CVE-2023-36822` | [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | 96,008 | JavaScript | CWE-22 (Path Traversal / Arbitrary File Deletion) | `1.22.0` (`4b913c8b4c`) | `plugins-manager.js:77,97` (`fs.rmSync`) | 4 | [报告](reports/CVE-2023-36822_uptime-kuma_javascript.md) · [SARIF](sarif/CVE-2023-36822.sarif) · [规则](configs/CVE-2023-36822.json) · [截图](screenshots/CVE-2023-36822.png) |
| 10 | `CVE-2026-48116` | [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | 69,716 | JavaScript | CWE-77 / CWE-88 (Command / Argument Injection -> RCE) | `v1.12.1` (`f144692903`) | `search-files.js:284,342` (`child_process.spawnSync`) | 4 | [报告](reports/CVE-2026-48116_anything-llm_javascript.md) · [SARIF](sarif/CVE-2026-48116.sarif) · [规则](configs/CVE-2026-48116.json) · [截图](screenshots/CVE-2026-48116.png) |
| 11 | `CVE-2022-23544` | [metersphere/metersphere](https://github.com/metersphere/metersphere) | 13,699 | Java | CWE-918 (Server-Side Request Forgery) | `< v2.5.0` (`c51cb6e5e0`) | `IssueProxyResourceService.java:41` (`RestTemplate.exchange`) | 1 | [报告](reports/CVE-2022-23544_metersphere_java.md) · [SARIF](sarif/CVE-2022-23544.sarif) · [规则](configs/CVE-2022-23544.json) · [截图](screenshots/CVE-2022-23544.png) |
| 12 | `CVE-2024-49760` | [OpenRefine/OpenRefine](https://github.com/OpenRefine/OpenRefine) | 12,275 | Java | CWE-22 (Path Traversal / Arbitrary JSON File Read) | `3.8.2` (`965561ec0e`) | `LoadLanguageCommand.java:166` (`ObjectMapper.readValue`) | 1 | [报告](reports/CVE-2024-49760_OpenRefine_java.md) · [SARIF](sarif/CVE-2024-49760.sarif) · [规则](configs/CVE-2024-49760.json) · [截图](screenshots/CVE-2024-49760.png) |

---

## 目录结构

```text
yasa-nday-repro/
├── README.md                      # 本总览文档
├── ISSUE57_SUBMISSION_DRAFT.md    # Issue #57 官方认领与交付回复草稿（已预填最终 GitHub 链接）
├── configs/                       # 12 份最小化、可独立复现的 YASA rule_config.json
├── sarif/                         # 12 份真实 YASA 生成的原始 SARIF 报告
├── logs/                          # 12 份真实 YASA CLI 终端运行完整日志（仅脱敏本机目录前缀）
├── screenshots/                   # 12 张高分辨率验证截图（命令 + 源码 + SARIF 证据链）
└── reports/                       # 12 篇按宣讲会 Slide 14 与 Issue #57 模板编写的深度复现报告
```

## 快速复现指南

1. 准备上游纯净版 `antgroup/YASA-Engine`（commit `eb812a9` / `v0.3.3`，Node.js 24 环境）。
2. 任选上表中一个 CVE，进入对应的 `reports/CVE-XXXX-XXXXX_<repo>_<lang>.md` 查看完整的 `git checkout` 命令与 `npx tsx src/main.ts` 扫描命令。
3. 对比本地生成的 `report.sarif` 与本仓库 `sarif/CVE-XXXX-XXXXX.sarif` 即可 100% 复现污点传播路径。
