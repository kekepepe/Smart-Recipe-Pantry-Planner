# Smart Recipe and Pantry Planner（Pantry & Plate / 今天吃什么）

**第二轮项目总结完整版（v1.0.4）**

承接[第一轮项目总结完整版](iteration-1-report.zh-CN.md)与[第一轮成果评审、复盘与流程度量基线](iteration-1-evidence-and-retrospective.md)，系统记录第二轮全部 V2 核心增量、反馈闭环、100/100 USDA 热量估算覆盖、本地离线登录、Electron 离线安装包与 Lite 原生安装包及应用内增量热更新的完整交付与可复核证据。用于小组终期汇报、四人贡献追溯及两轮迭代对比。

第二轮及后续发布的全部代码与文档已合入 `main`，并公开上线 [**v1.0.4**](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/tag/v1.0.4)（同时提供 macOS `arm64` / Windows `x64` 的独立 Electron 安装包、原生 Lite 安装包以及 Lite 应用内增量热更新包）。截至证据截点，全部自动化测试与跨平台打包 CI 均为通过状态；独立成员跨平台复测跟踪单 `#25`（macOS）、`#41`（Windows）及总单 `#37` 仍保持开放以便记录最终人工签核。

证据截点 `2026-12-01` 北京时间 · 应用版本 `v1.0.4`（[`a0cc811`](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/commit/a0cc8112d94e670df2a064c0cf8ec003314c9ac2)） · 文档基线 [`b1691ac`](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/commit/b1691ac0ab75cea18d3b7f0a0b9b79b45850a2e5)

[GitHub 项目](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner) · [第二轮总单 #37](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/37) · [正式发布 v1.0.4](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/tag/v1.0.4) · [第一轮总结](iteration-1-report.zh-CN.md)

<a name="toc"></a>

### 目录

| [01 第二轮目标与版本演进](#evolution) | [06 四人贡献与协作评审轨迹](#team) |
| --- | --- |
| [02 需求 Backlog 与验收对照](#backlog) | [07 两轮迭代全面对比](#comparison) |
| [03 核心增量交付与产品效果](#features) | [08 验证结果、发布产物与待闭环项](#verification) |
| [04 离线分发：Full Electron 与 Lite 体系](#distribution) | [附录 A 第二轮全部已合并 PR（#19–#70）](#pr) |
| [05 系统架构与数据库演进（004–005）](#architecture) | [附录 B 第二轮全部 Issue（#20–#68）](#issue) |
|  | [附录 C 公开 Release 与 v1.0.4 产物清单](#releases) |
|  | [附录 D 主要资料与复核入口](#sources) |

---

<a name="evolution"></a>

## 01 第二轮目标与版本演进

[返回目录](#toc)

第一轮基线（`14e64b3`）已完成 V1 核心闭环（库存管理、菜谱浏览、库存匹配、多菜合并购物清单）及 100 道菜谱多维检索，但 Task 3 规划中的 **Should 项**（主食材推荐、每日灵感、已购状态持久化、核验热量估算、基于反馈的界面改进）与跨平台离线安装包尚未交付。第二轮围绕 **#37** 按“先契约与后端规则 → 再页面集成与持久化验证 → 再离线打包与真实试用打磨 → 最终 100/100 热量全覆盖与 v1.0.4 发布”的节奏推进：

| 阶段 | 时间（2026） | 关键里程碑与交付 | 代表 PR / Release |
| --- | --- | --- | --- |
| 第一轮收尾与第二轮排期 | 11-24 – 11-25 | 冻结第一轮性能基线与复盘证据；新增 PR 证据检查模板；明确离线桌面分发计划（P06/M06/H06）。 | [#17](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/17)、[#18](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/18)、[#19](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/19)、[#22](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/22)、[#38](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/38) |
| V2 核心规则与接口契约 | 11-25 | 落地主食材推荐（C01）、已购持久化与迁移 004（C02）、热量计算引擎与接口契约（C03）。 | [#26](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/26)、[#27](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/27)、[#28](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/28) |
| V2 页面与 E4 反馈闭环 | 11-25 – 11-26 | 交付每日灵感、主食材推荐、已购清单、营养展示界面；关闭全部第一轮/第二轮 E4 界面缺陷（默认折叠筛选、缺料排版、全站纯中/纯英切换与细节打磨）。 | [#30](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/30)、[#33](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/33)、[#34](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/34)、[#39](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/39)、[#42](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/42)、[#45](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/45)、[#48](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/48)、[#49](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/49) |
| 持久化验证与 v1.0.0–v1.0.1 | 11-26 | 完成 H02–H06 持久化与 Windows 试装验证；上线 Electron 离线安装包；升级双语开源 README、自定义绿叶品牌图标、中文品牌更名「今天吃什么」。 | [#24](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/24)、[#36](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/36)、[#51](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/51)–[#54](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/54)、[#58](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/58)、`v1.0.0` / `v1.0.1` |
| 离线登录、Lite 体系与体验升级 | 11-26 | 新增本地离线登录与迁移 005（#55）、库存模糊搜索（#60）、桌面端冷重启语言持久化修复（#50）、食谱详情页小字精简；推出 Lite 轻量版、应用内增量热更新（含 SHA-256 校验与自动回滚）及原生 `.dmg`/`.exe` 安装包。 | [#59](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/59)、[#61](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/61)–[#65](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/65)、[#67](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/67)、`v1.0.1-lite` / `v1.0.2` / `v1.0.3` |
| 100/100 热量全覆盖与 v1.0.4 | 11-27 | 将 USDA SR Legacy 核验映射由 69 条扩充至 **306 条**，实现 **100 / 100 道菜谱**热量全覆盖（含可食部与油炸吸油率透明假设及中文假设本地化），发布全平台 **v1.0.4**（Full Electron + Lite 原生安装包 + Lite 热更新包）。 | [#68](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/68)、[#69](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/69)、[#70](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/70)、[`v1.0.4`](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/tag/v1.0.4) |

---

<a name="backlog"></a>

## 02 需求 Backlog 与验收对照

[返回目录](#toc)

对照 `Smart_Recipe_and_Pantry_Planner_Task3_Project_Plan_Final.docx` 优先级清单，全部 **Must（1–4）** 与 **Should（5–8）** 均已完成实现与自动化验收；原计划明确为 **Could** 的食材过期提醒按范围约束保持延后，支付/外卖/AI 模型训练/医疗营养建议继续位于范围之外。

| 优先级与项目 | 计划目标 | v1.0.4 实际状态 | 关键证据 |
| --- | --- | --- | --- |
| **1 · Must** 库存管理 | 增删改查规范原料与数量，持久化保存 | **已完成并增强**：286 种规范原料（174 主食材 + 112 调料），新增中英文即时模糊搜索（#60）与严格单位校验（`g`/`ml`/`piece`）。 | PR [#7](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/7)、[#61](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/61) |
| **2 · Must** 菜谱浏览 | 浏览菜谱、用料与步骤 | **已完成并增强**：100 道带插图世界菜谱，支持国家/地区/口味/餐次/分类/关键词组合筛选、稳定分页及详情页精简排版（#65）。 | PR [#8](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/8)、[#65](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/65) |
| **3 · Must** 库存匹配 | 区分可立即制作与需采购，单位不兼容提示 | **已完成并扩展**：保留全量用料可做性判断，同时新增按主食材匹配排序的「用现有食材」视图（C01/P02）。 | PR [#27](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/27)、[#34](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/34) |
| **4 · Must** 单菜清单 | 幂等生成缺料清单且不扣减库存 | **已完成**（V1 起持续回归通过）。 | PR [#7](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/7) |
| **5 · Should** 合并清单与已购状态 | 多菜先汇总需求再扣一次库存，并支持已购标记持久化 | **已完成**：迁移 `004_purchased_marks.sql` 持久化已购勾选，支持撤销、数量变更/单位冲突自动协调与 409 乐观锁冲突保护。 | PR [#26](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/26)、[#30](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/30)、[#36](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/36) |
| **6 · Should** 每日灵感 | 独立于库存的每日菜谱推荐 | **已完成**：基于 `Asia/Shanghai` 确定性日期种子，每日固定给出最多 3 道推荐，支持叠加筛选条件且不受库存变化影响。 | PR [#33](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/33) |
| **7 · Should** 热量估算 | 显示整道与每份千卡及来源假设；未知数据或份数显示不可用而非 0 | **100/100 完成**：69 条（21 道，PR #48）→ **306 条 USDA SR Legacy 映射覆盖全部 100 道菜谱**（PR #69），引入透明的 `edibleYield` 与 `recipeRetentions` 假设；空/部分数据集下仍严格执行失败关闭（`unavailable`，绝不输出 `0 kcal`）。 | PR [#28](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/28)、[#45](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/45)、[#48](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/48)、[#69](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/69) |
| **8 · Should** 反馈驱动改进 | 基于评估闭环修复真实体验缺陷 | **已完成多轮闭环**：关闭 `#20`、`#21`、`#40`、`#43`、`#47`、`#50`、`#56`、`#60` 全部体验与跨平台缺陷。 | PR [#39](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/39)、[#42](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/42)、[#49](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/49)、[#58](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/58)、[#61](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/61)、[#63](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/63) |
| **Could** 过期提醒 | 视容量决定是否纳入 | **按计划延后**：未纳入本轮，聚焦完成全部 Must/Should、离线分发与 100/100 热量闭环。 | — |
| **延伸工程交付** | 本地离线账号、原生轻量版与热更新 | **已完成**：本地离线登录 MVP（`005_local_auth.sql`，#55）、Lite 原生 `.dmg`/`.exe`（#66）及 Lite 应用内 SHA-256 增量热更新（#64）。 | PR [#59](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/59)、[#62](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/62)、[#64](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/64)、[#67](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/67) |

---

<a name="features"></a>

## 03 核心增量交付与产品效果

[返回目录](#toc)

### 3.1 菜谱发现、默认收起筛选与纯中/纯英双语切换（E4）
- 响应 `#20` / `#21` / `#40` / `#43` / `#47`：菜谱页默认收起高级筛选抽屉并将可做性状态标签前置，首屏直接展示菜谱卡片；修复多缺料逗号行首孤立换行；实现全站（含 286 种原料与 100 道菜谱）零混排纯中/纯英切换，并通过 `<html lang>` 预渲染脚本消除刷新闪烁；中文品牌统一为「今天吃什么」（PR `#52`），桌面端语言偏好经冷重启持久化（PR `#63` 修复 `#50`）。

![图 1  菜谱发现桌面端界面（英文）：库存栏、前置可做性筛选、每份热量标签与带图菜谱。](screenshots/v1-desktop-recipes.png)

![图 2  中文全站界面效果（「今天吃什么」）：零英文混排的菜谱目录与筛选。](screenshots/v1-desktop-zh-recipes.png)

### 3.2 主食材推荐（C01 / P02）与每日灵感（P01）
- **用现有食材（Staple-based recommendations）**：`src/recommend-by-staples.js` + `GET /api/recommendations/staples`，仅按主食材（`food`）匹配度排序，依次呈现主食材齐全、部分匹配与单位待核对，并展示明确解释标签；调料不干扰排序但完整保留在全量用料可做性提示中。
- **每日灵感（Daily inspiration）**：`src/daily-inspiration.js` + `GET /api/inspiration`，以 `Asia/Shanghai` 自然日与 `catalogVersion` 为确定性种子，每日稳定给出 3 道独立于当前库存的菜谱推荐，可自由叠加国家/口味/餐次筛选。

![图 3  主食材推荐视图：按库存主食材匹配分组与可解释性标签。](screenshots/v1-desktop-staples.png)

![图 4  每日灵感视图：独立于库存的确定性每日 3 道推荐。](screenshots/v1-desktop-inspiration.png)

### 3.3 多菜合并购物清单与已购持久化（C02 / P03 / H02）
- 迁移 `004_purchased_marks.sql` 新增 `shopping_purchased_marks` 表，支持勾选「已购」与撤销，刷新、重启和数据库备份/恢复后均完整保留；当库存变化导致需求量变化或出现单位冲突时，协调逻辑自动清理失效标记并提示复核，绝不静默误判或扣减现有库存。

![图 5  合并购物清单与已购状态管理。](screenshots/v1-desktop-shopping.png)

### 3.4 100 / 100 USDA 热量估算与可食部 / 吸油率建模（C03 / M02 / P04 / #68）
- **第一阶段（PR `#28` / `#45` / `#48`）**：冻结 `docs/NUTRITION-CONTRACT.md` 契约与纯函数引擎 `src/nutrition.js`，完成首批 **69 条** USDA SR Legacy 核验映射（覆盖 **21 / 100** 道菜谱）与列表/详情页 UI。
- **第二阶段全覆盖（Issue `#68` / PR `#69`）**：基于官方 **USDA FoodData Central — SR Legacy（pub 2019-04-01）** 补齐剩余全部 **237 个** `(ingredientId, basisUnit)` 映射对（合计 **306 条**），实现 **100 / 100 道菜谱**全部可估算（每份热量实测区间 `44–1674 kcal`，0 异常值）：
  - 在 `src/nutrition.js` 新增经严格 Schema 校验的可选 `edibleYield`（带骨肉类、带壳贝类与熬汤骨头的可食部/出汤比例）与 `recipeRetentions`（10 道 400–1500 ml 油炸/油浸油浴菜谱的 8%–15% 吸油率），全部自动呈现在 `assumptions[]` 中，**完全不改动库存匹配与购物清单单位规则**。
  - 修复中文模式下营养假设说明混入英文原始 `notes` 的问题（`formatAssumptionNote()`，提交 `8e18be9`），保障全站 100 道菜在中文模式下均通过零英文字符 E2E 校验。
  - 新增自动化巡检脚本 `scripts/audit-nutrition.mjs` 与全量审计表 [`docs/NUTRITION-SOURCES.md`](NUTRITION-SOURCES.md)。

![图 6  食谱详情页与 USDA 热量估算面板。](screenshots/v1-desktop-detail-nutrition.png)

### 3.5 本地离线登录（#55 / PR #59）与库存模糊搜索（#60 / PR #61）
- **本地离线登录 MVP**：新增迁移 `005_local_auth.sql`、`server/services/auth.js` 与会话/记住登录机制，全程本地 SQLite 鉴权、零云端依赖，支持多用户工作区隔离与失败锁定保护。
- **库存食材模糊搜索**：在「我的库存」添加食材表单增加中英文即时过滤输入框，方便快速定位 286 种规范原料，且不破坏草稿状态。

---

<a name="distribution"></a>

## 04 离线分发：Full Electron 与 Lite 体系

[返回目录](#toc)

第二轮将项目从“源码命令行运行”推进至 **双线离线桌面分发体系**，并全部通过 GitHub Actions 在真实 `macos-15` 与 `windows-2025` 机器上自动打包与安装冒烟测试：

| 分发形态 | 目标用户 | v1.0.4 安装包体积 | 核心机制与特性 |
| --- | --- | --- | --- |
| **Full Electron 离线桌面版** | 未安装 Node.js 的普通用户（开箱即用） | macOS `.dmg` **149 MB**<br>Windows `.exe` **146 MB** | 内置 Electron 45 + Express 回环服务 + `better-sqlite3`；随机端口 + `X-Pantry-Desktop` 请求头隔离；已替换为自定义绿叶品牌图标（PR `#58`）；升级前自动备份 `pantry-before-upgrade-*.sqlite`。 |
| **Lite 原生轻量安装包** | 本机已装 Node.js `22.14+`（`22.x`）的用户 | macOS `.dmg` **30 MB**<br>Windows `.exe` **24 MB** | 复用本机 Node.js 与默认浏览器；macOS 使用编译的 Swift 菜单栏启动器（无终端黑框），Windows 使用 NSIS 安装器 + 无黑框系统托盘启动器；独立数据目录与 `--import` 备份导入校验。 |
| **Lite 应用内增量热更新** | 已安装 Lite 用户的日常版本升级 | 跨平台 `.tar.gz` **21 MB**<br>清单 `435 B` | 默认完全离线；用户点击顶部「检查更新」时从 `releases/latest/download/lite-update-manifest.json` 拉取清单，执行域名白名单 + SHA-256 + `tar` 路径穿越 + `depsHash`/`minLiteRuntimeVersion` 校验；解压至用户可写数据目录并自重启生效；若新包异常则自动回滚内置版本。 |

---

<a name="architecture"></a>

## 05 系统架构与数据库演进（004–005）

[返回目录](#toc)

- **分层解耦保持稳定**：`src/` 保持纯业务规则模块（`evaluate-recipe.js`、`evaluate-shopping.js`、`discover-recipes.js`、`recommend-by-staples.js`、`purchased-marks.js`、`daily-inspiration.js`、`nutrition.js`），零 IO 依赖；`server/` 提供统一回环 Express API 与 SQLite 事务层；`web/` 负责 React 19 双语界面。
- **数据库迁移链路完整（`001` → `005`）**：
  - `001_core.sql`：核心原料、菜谱与库存表；
  - `002_multiple_recipes.sql`：多菜选菜持久化；
  - `003_recipe_discovery.sql`：主食材/调料分类、配方角色与多维标签；
  - `004_purchased_marks.sql`：购物清单已购标记表与外键/约束保护；
  - `005_local_auth.sql`：本地离线账号、会话、工作区隔离与安全锁定表。
- **安全与数据耐久性**：启动/升级检测 schema 或 `catalogVersion` 变化时自动执行在线热备份；`server/app.js` 校验同源 `Origin` 与 `Sec-Fetch-Site`；Electron 端附加每次启动随机生成的 `X-Pantry-Desktop` 令牌。

---

<a name="team"></a>

## 06 四人贡献与协作评审轨迹

[返回目录](#toc)

贡献统计严格依据 GitHub 实际 PR 作者、评审记录、合并者及 Issue 日志（第二轮共合并 PR **31 个**：`#19`–`#70`，不含 `#1`–`#18`）。为保持审计诚实性，将第二轮明确拆分为两个协作阶段统计：

1. **核心功能与评审阶段（PR `#19`–`#49`，共 15 个 PR）**：严格执行「非作者评审批准 + 作者本人合并」纪律，**15 / 15（100%）** 均带有至少 1 位非作者成员的正式 GitHub Review 审批记录。
2. **发布冲刺与延伸工程阶段（PR `#51`–`#70`，共 16 个 PR）**：在完成 `v1.0.0` 核心验收后，为快速响应体验打磨、Logo、Lite 轻量版、本地登录、100/100 热量补齐及 `v1.0.1`–`v1.0.4` 连续发版，经任务安排由 `@kekepepe` 直接推进并在三平台 CI 全绿后自合（无额外人工 Review 阻断），本报告对此如实披露而不将其混入人工审批率。

| 成员 | 第二轮可核对的主导产出 | 第二轮评审与验证贡献 |
| --- | --- | --- |
| **Peng Ke** (`@kekepepe`) | 主导全部前端页面与 E4 闭环（`#30`、`#33`、`#34`、`#39`、`#42`、`#45`、`#49`、`#61`、`#65`）、Electron 离线打包与品牌图标（`#24`、`#58`）、冷重启语言持久化修复（`#63`）、本地离线登录（`#59`）、Lite 轻量版/热更新/原生安装包（`#62`、`#64`、`#67`）、100/100 热量全覆盖（`#69`）以及 `v1.0.0`–`v1.0.4` 全量 Release 发布。 | 评审并批准 `#22`、`#26`、`#27`、`#38`；跨平台 CI 与离线安装包集成收尾。 |
| **ChangPeng Shi** (`@Lsiav`) | 主导 V2 三大核心后端规则模块与接口契约：C01 主食材推荐（`#27`）、C02 已购状态协调（`#26`）、C03 热量计算引擎与 `docs/NUTRITION-CONTRACT.md`（`#28`）；提出库存模糊搜索需求 `#60`。 | 第二轮最活跃的核心评审者，共评审并批准 **11 个 PR**（`#22`、`#24`、`#30`、`#33`、`#34`、`#36`、`#38`、`#39`、`#42`、`#45`、`#48`、`#49`）。 |
| **HaoZhe Feng** (`@fhhhz-todd`) | 主导 H02–H06 数据库持久化恢复验证、`docs/V2-RUNBOOK.md` 与 Windows 离线候选安装包独立试装证据（`#36`、`docs/quality/windows-candidate-84ec45e.md`）；定位并提交 Windows 冷重启语言丢失缺陷 `#50` 与跟踪单 `#41`。 | 评审并批准 `#19`、`#22`、`#24`、`#26`、`#27`、`#28`、`#33`、`#38`、`#48`。 |
| **ZheKai Mao** (`@Justmao1`) | 主导第一轮复盘证据归档（`#22`）、第二轮 PR 证据检查模板（`#38`）、总跟踪单 `#37`；主导 M02 首批 USDA SR Legacy 69 条核验映射与 100 道菜谱审计（`#46`、`#48`）；主导 macOS 离线试装验收并提交 E4/Logo 缺陷（`#20`、`#21`、`#25`、`#40`、`#43`、`#56`）。 | 评审并批准 `#24`、`#28`、`#30`、`#34`、`#36`、`#45`。 |

---

<a name="comparison"></a>

## 07 两轮迭代全面对比

[返回目录](#toc)

| 对比维度 | 第一轮基线（`14e64b3`，2026-11-23） | 第二轮终版（`v1.0.4` / `a0cc811`–`b1691ac`，2026-12-01） | 变化与改进结论 |
| --- | --- | --- | --- |
| **需求覆盖** | 4 个 Must + 合并清单与 100 菜检索；热量/推荐/灵感/已购未交付 | **全部 4 个 Must + 全部 4 个 Should 100% 交付**，另增本地离线登录与 Lite 体系 | Task 3 核心计划全部闭环 |
| **热量估算覆盖** | `0 / 100`（未实现） | **100 / 100**（306 条 USDA SR Legacy 核验映射，含可食部与吸油率假设） | 完整满足 7 · Should 且保持失败关闭契约 |
| **语言与体验** | 仅英文界面；高级筛选默认展开；缺料摘要存在行首逗号 | 全站零混排纯中/纯英切换、语言冷重启持久化、默认收起筛选、库存模糊搜索、自定义品牌图标 | 全部 E4 反馈缺陷关闭 |
| **数据库迁移** | `001`–`003`（3 个迁移） | `001`–`005`（5 个迁移，新增已购表与本地离线登录表） | 全链路在线备份与无损升级验证 |
| **测试资产规模** | `67` 项自动化用例（无营养/推荐/灵感/已购/登录/图标/热更新测试） | **14 个单元测试文件 + 8 个 API 测试文件 + 5 个集成测试文件 + 10 个 E2E 套件（38 项 Playwright 用例）+ Electron & Lite 原生安装包冒烟测试** | 自动化防回归覆盖面成倍扩大 |
| **交付与分发形态** | 仅源码 `npm ci && npm start` | **GitHub Releases v1.0.4**：macOS/Windows 独立 Electron 安装包 + Lite 原生 `.dmg`/`.exe` + Lite 应用内增量热更新包 | 普通用户零命令行即可安装与更新 |
| **CI 覆盖** | 仅 `V1 checks`（3 OS） | `V1 checks`（3 OS）+ `Desktop installer candidates`（macOS/Windows）+ `Lite installer candidates`（macOS/Windows × Node 22.23.1 & 22.14.0） | 三条流水线自动守门，覆盖双平台真实安装与启动 |
| **协作与流程改进** | 缺少统一 PR 证据模板；复盘发现缺少跨平台试装 | 引入 `.github/pull_request_template.md`（`#38`）；核心 15 个 PR（`#19`–`#49`）100% 非作者评审后合并；落地 Windows & macOS 真实安装包试装并闭环 `#50`/`#56` | 第一轮复盘提出的流程改进项已落地见效 |

---

<a name="verification"></a>

## 08 验证结果、发布产物与待闭环项

[返回目录](#toc)

### 8.1 v1.0.4 自动化与线上验证记录
- **全量测试（`V1 checks` Run [#45921729236](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/actions/runs/45921729236)）**：Ubuntu、macOS、Windows 三平台全部通过（单测、demo、API、集成测试 19/19、Vite 构建、Playwright E2E **38/38**）。
- **Lite 原生安装包与热更新冒烟（`Lite installer candidates` Run [#45921729195](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/actions/runs/45921729195)）**：macOS `arm64`（`.dmg`）与 Windows `x64`（`.exe`）在 Node `22.23.1` 与最低支持版本 `22.14.0` 下均通过安装、启动、100/100 热量接口、数据导入、可写目录热更新、自动回滚与优雅退出冒烟测试。
- **营养数据巡检（`node scripts/audit-nutrition.mjs`）**：`306` 条映射、`100 / 100` 菜谱 `estimated`、`0` `unavailable`，每份热量范围 `44–1674 kcal`，0 异常值。
- **线上热更新清单实测**：`https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/latest/download/lite-update-manifest.json` 线上可达，返回 `version: "1.0.4"`，SHA-256 与 `Pantry-and-Plate-1.0.4-Lite-Bundle.tar.gz` 一致。

### 8.2 诚实披露的未完全闭环事项（边界说明）
1. **跨平台最终人工签核单仍开放**：`#25`（macOS M06 独立验收）、`#41`（Windows H06 独立验收）及总跟踪单 `#37` 在截点时仍处于 `OPEN` 状态；此前试装中发现的阻塞缺陷 `#50` 与 `#56` 均已修复并关闭，后续待 `@Justmao1` 与 `@fhhhz-todd` 在 `v1.0.4` 上补记最终签核后即可关闭。
2. **外部真实用户定量试用**：本地课程草稿中已准备试用反馈表模板，但仓库 `main` 尚未归档正式外部受试者定量统计样本，本报告不虚报外部试用人数。
3. **冲刺阶段直合说明**：PR `#51`–`#70` 为发布与体验冲刺阶段在全量 CI 通过后的作者直接合并，未经过第二人手动点击 Approve，已在第 06 节单独区分统计。

---

<a name="pr"></a>

## 附录 A 第二轮全部已合并 PR（#19–#70）

[返回目录](#toc)

| PR | 合并日期 | 作者 | 评审记录 | 说明 |
| --- | --- | --- | --- | --- |
| [#19](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/19) | 2026-11-24 | `@kekepepe` | `@fhhhz-todd` | 补充第二轮离线桌面打包与验收计划 |
| [#22](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/22) | 2026-11-25 | `@Justmao1` | `@Lsiav`, `@fhhhz-todd`, `@kekepepe` | 第一轮评审、复盘、流程度量基线与证据索引 |
| [#24](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/24) | 2026-11-26 | `@kekepepe` | `@Justmao1`, `@Lsiav`, `@fhhhz-todd` | P06：macOS 与 Windows Electron 离线安装包构建与冒烟 |
| [#26](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/26) | 2026-11-25 | `@Lsiav` | `@fhhhz-todd`, `@kekepepe` | C02/C04：已购标记持久化服务与迁移 004 |
| [#27](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/27) | 2026-11-25 | `@Lsiav` | `@fhhhz-todd`, `@kekepepe` | C01/C04：主食材推荐规则、API 与契约 |
| [#28](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/28) | 2026-11-25 | `@Lsiav` | `@Justmao1`, `@fhhhz-todd` | C03/C04：热量计算模块、API 与 `NUTRITION-CONTRACT.md` |
| [#30](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/30) | 2026-11-25 | `@kekepepe` | `@Justmao1`, `@Lsiav` | P03：购物清单已购交互页面 |
| [#33](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/33) | 2026-11-25 | `@kekepepe` | `@Lsiav`, `@fhhhz-todd` | P01：确定性每日灵感模块、API 与页面 |
| [#34](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/34) | 2026-11-25 | `@kekepepe` | `@Justmao1`, `@Lsiav` | P02：主食材推荐视图 |
| [#36](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/36) | 2026-11-26 | `@fhhhz-todd` | `@Justmao1`, `@Lsiav` | H02–H06：持久化恢复检查、V2 运行手册与 Windows 试装证据 |
| [#38](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/38) | 2026-11-25 | `@Justmao1` | `@Lsiav`, `@fhhhz-todd`, `@kekepepe` | 新增第二轮 PR 证据检查清单模板 |
| [#39](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/39) | 2026-11-25 | `@kekepepe` | `@Lsiav` | E4-UI：默认收起筛选、前置可做性标签、修复缺料逗号换行（`#20`/`#21`） |
| [#42](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/42) | 2026-11-25 | `@kekepepe` | `@Lsiav` | E4-UI：全站纯中/纯英切换与动态 `<html lang>`（`#40`） |
| [#45](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/45) | 2026-11-26 | `@kekepepe` | `@Justmao1`, `@Lsiav` | P04：菜谱列表与详情页热量与来源展示界面（`#44`） |
| [#48](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/48) | 2026-11-26 | `@Justmao1` | `@Lsiav`, `@fhhhz-todd` | M02：首批 69 条 USDA SR Legacy 映射（21 道菜）与审计（`#46`） |
| [#49](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/49) | 2026-11-26 | `@kekepepe` | `@Lsiav` | E4-UI 细节打磨与预渲染语言初始化（`#43`/`#47`） |
| [#51](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/51)–[#54](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/54) | 2026-11-26 | `@kekepepe` | CI 全绿直合 | 双语开源 README 升级、中文品牌更名「今天吃什么」、v1.0.1 版本号与文档同步 |
| [#58](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/58) | 2026-11-26 | `@kekepepe` | CI 全绿直合 | 自定义桌面端绿叶品牌 Logo（`.icns`/`.ico`/`.png`）替换默认 Electron 图标（`#56`） |
| [#59](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/59) | 2026-11-26 | `@kekepepe` | CI 全绿直合 | 本地离线登录 MVP 与迁移 005（`#55`） |
| [#61](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/61) | 2026-11-26 | `@kekepepe` | CI 全绿直合 | 库存添加食材双语模糊搜索（`#60`） |
| [#62](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/62) | 2026-11-26 | `@kekepepe` | CI 全绿直合 | 发布 Pantry & Plate v1.0.1 Lite 轻量离线版（`#57`） |
| [#63](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/63) | 2026-11-26 | `@kekepepe` | CI 全绿直合 | 修复桌面端冷重启丢失语言偏好（`#50`） |
| [#64](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/64) | 2026-11-26 | `@kekepepe` | CI 全绿直合 | Lite 专属应用内增量热更新（SHA-256 校验、自重启与自动回滚） |
| [#65](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/65) | 2026-11-26 | `@kekepepe` | CI 全绿直合 | 精简食谱详情页底部来源/调整小字与营养核验人小字 |
| [#67](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/67) | 2026-11-26 | `@kekepepe` | CI 全绿直合 | Lite 原生 macOS `.dmg` 与 Windows `.exe` 安装包（v1.0.3，`#66`） |
| [#69](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/69) | 2026-11-27 | `@kekepepe` | CI 全绿直合 | 306 条 USDA 映射实现 100/100 热量全覆盖 + 可食部/吸油率建模 + 中文假设本地化（`#68`） |
| [#70](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/pull/70) | 2026-11-27 | `@kekepepe` | CI 全绿直合 | 升级 `v1.0.4` 版本号与中英文 README 下载说明 |

---

<a name="issue"></a>

## 附录 B 第二轮全部 Issue（#20–#68）

[返回目录](#toc)

| Issue | 状态 | 发起人 | 标题摘要 |
| --- | --- | --- | --- |
| [#20](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/20) | CLOSED | `@Justmao1` | E4-UI：菜谱页默认收起高级筛选并前置可做性标签 |
| [#21](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/21) | CLOSED | `@Justmao1` | E4-UI：修复菜谱卡片缺料摘要行首孤立逗号与空格 |
| [#23](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/23) | CLOSED | `@kekepepe` | P06：macOS 与 Windows 离线安装包与 GitHub Release |
| [#25](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/25) | **OPEN** | `@Justmao1` | M06：macOS 独立离线安装包试装与验收（待 v1.0.4 终签） |
| [#29](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/29) | CLOSED | `@kekepepe` | P03：购物清单已购页面 |
| [#31](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/31) | CLOSED | `@kekepepe` | P01：每日灵感模块、API 与页面 |
| [#32](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/32) | CLOSED | `@kekepepe` | P02：主食材推荐页面 |
| [#35](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/35) | CLOSED | `@fhhhz-todd` | H02–H05：已购持久化证据、CI 产物与 V2 运行手册 |
| [#37](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/37) | **OPEN** | `@Justmao1` | 第二轮总跟踪单（范围、离线发布、E4 与流程改进） |
| [#40](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/40) | CLOSED | `@Justmao1` | E4-UI：中文环境下中英文混排不一致 |
| [#41](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/41) | **OPEN** | `@fhhhz-todd` | H06：Windows 离线安装包验收与终版确认（待 v1.0.4 终签） |
| [#43](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/43) | CLOSED | `@Justmao1` | E4-UI：区分重复的 All recipes 控件并优化中英标点 |
| [#44](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/44) | CLOSED | `@kekepepe` | P04：菜谱列表与详情页热量及来源展示 UI |
| [#46](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/46) | CLOSED | `@Justmao1` | M02：USDA 营养来源数据集与 100 道菜审计 |
| [#47](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/47) | CLOSED | `@kekepepe` | E4-UI Polish：文案、标点、空库存分组提示与预渲染 lang |
| [#50](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/50) | CLOSED | `@fhhhz-todd` | H06：桌面端冷重启丢失语言偏好 |
| [#55](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/55) | CLOSED | `@kekepepe` | 本地离线登录 MVP |
| [#56](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/56) | CLOSED | `@Justmao1` | 制作专属应用 Logo 图标替换默认 Electron 图标 |
| [#57](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/57) | CLOSED | `@kekepepe` | 基于 v1.0.1 的轻量离线版（Lite） |
| [#60](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/60) | CLOSED | `@Lsiav` | 我的库存添加食材支持模糊搜索 |
| [#66](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/66) | CLOSED | `@kekepepe` | 将 Lite 版打包为 macOS DMG 与 Windows EXE 原生安装包 |
| [#68](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/issues/68) | CLOSED | `@kekepepe` | 7 · Should（热量估算）：补齐全部 100 道菜谱核验映射（100/100） |

---

<a name="releases"></a>

## 附录 C 公开 Release 与 v1.0.4 产物清单

[返回目录](#toc)

### 公开 Release 演进
- [`v1.0.0`](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/tag/v1.0.0)：首个 macOS & Windows Electron 离线桌面版。
- [`v1.0.1`](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/tag/v1.0.1)：品牌升级（「今天吃什么」）、双语 README 与规范化安装包命名。
- [`v1.0.1-lite`](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/tag/v1.0.1-lite)：首个基于本机 Node 22 的 Lite ZIP 轻量离线版。
- [`v1.0.2`](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/tag/v1.0.2)：Lite 应用内增量热更新版本。
- [`v1.0.3`](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/tag/v1.0.3)：Lite 原生 `.dmg`（Swift 菜单栏启动器）与 `.exe`（NSIS + 托盘启动器）安装包。
- [**`v1.0.4`（Latest）**](https://github.com/kekepepe/Smart-Recipe-Pantry-Planner/releases/tag/v1.0.4)：100/100 USDA 热量全覆盖 + 双形态（Full Electron & Lite）全量离线安装包与 Lite 热更新包。

### v1.0.4 正式发布产物（8 个文件）

| 产物文件名 | 体积 | 用途 |
| --- | ---: | --- |
| `Pantry-and-Plate-1.0.4-mac-arm64.dmg` | 149 MB | macOS `arm64` 独立 Electron 离线安装包（免 Node.js） |
| `Pantry-and-Plate-1.0.4-win-x64.exe` | 146 MB | Windows `x64` 独立 Electron 离线安装包（免 Node.js） |
| `Pantry-and-Plate-1.0.4-Lite-mac-arm64.dmg` | 30 MB | macOS `arm64` Lite 原生离线安装包（需 Node.js `22.14+`） |
| `Pantry-and-Plate-1.0.4-Lite-win-x64.exe` | 24 MB | Windows `x64` Lite 原生 NSIS 安装包（需 Node.js `22.14+`） |
| `Pantry-and-Plate-1.0.4-Lite-Bundle.tar.gz` | 21 MB | Lite 应用内增量热更新业务包（macOS / Windows 通用） |
| `lite-update-manifest.json` | 435 B | Lite 应用内更新清单（含 `version`、`depsHash`、`bundleSha256`） |
| `SHA256SUMS.txt` | 618 B | 全量安装包与热更新包 SHA-256 校验表 |
| `SOURCE_COMMIT.txt` | 41 B | 精确构建源码提交哈希（`a0cc8112d94e670df2a064c0cf8ec003314c9ac2`） |

---

<a name="sources"></a>

## 附录 D 主要资料与复核入口

[返回目录](#toc)

| 资料 | 用途 |
| --- | --- |
| [第一轮项目总结完整版](iteration-1-report.zh-CN.md) | 立项背景、V0/V1 演进、第一轮基线（`14e64b3`）与两轮对照起点 |
| [第一轮复盘、流程度量基线与证据索引](iteration-1-evidence-and-retrospective.md) | 第一轮收尾审计、性能基线（`14.912 ms` 中位 / `17.549 ms` p95）与第二轮流程改进起点 |
| [营养计算接口契约（C03）](NUTRITION-CONTRACT.md) | 热量计算纯规则、单位边界与失败关闭契约 |
| [营养来源与 100 道菜全量审计表](NUTRITION-SOURCES.md) | 全部 100 道菜谱整道/每份估算总表与 306 条 USDA SR Legacy FDC 溯源明细 |
| [V2 运行手册](V2-RUNBOOK.md) | 数据库迁移（`001`–`005`）、备份/恢复与离线运行指南 |
| [Windows 离线候选安装包试装证据](quality/windows-candidate-84ec45e.md) | Windows 真实环境独立试装与验收过程记录 |
| [中文 README](../README.zh-CN.md) / [English README](../README.md) | 最新 `v1.0.4` 安装说明、功能总览与架构图 |

[返回目录](#toc)
