---
name: pdd-data-encyclopedia
description: 拼多多店铺数据获取手册与目录：订单、商家寄件运费、资金货款、推广、售后退款、服务体验分、客服聊天、买家评价、平台工单的同步命令、字段、时间范围、导入兜底、验收与踩坑。凡拉取/同步/补齐拼多多店铺数据、导出导入、浏览器取数、缺单排查、订单运费补录、研究页面接口或问数据位置/字段/覆盖日期，先读本技能。
---

# 拼多多数据获取百科（pdd-data-encyclopedia）

本技能配套“极风散热配件工厂店”的拼多多单店本地系统使用。所有 `app/`、`scripts/`、
`docs/` 路径均指看板仓库，命令必须在看板仓库根目录执行；统一服务为 **8001**，数据库为
`data/ops.db`。不要混用天猫系统的 8000 服务、千牛接口或支付宝口径。

**这是一个活技能**：每次真实拉数、排障或接口研究后，都要把新发现回写到参考资料和迭代日志。
当前内容以 2026-11-08 的项目代码与 SOP 为基线；平台能力是否仍然有效，以最近一次真实回执为准。

配套权威文档：`AGENTS.md`、`app/connectors/AGENTS.md`、`docs/06-数据导入指南.md`、
`docs/09-订单明细自动导出SOP.md`。冲突时先核实真实行为，再同步修正两边，不静默改口径。

## 一、数据源地图（先看这张表再动手）

通用命令形式（把 `<目标>` 换成下表目标）：

```bash
.venv/bin/python -c "from app.services.sync import run_sync; print([(r.source, r.status, r.stats, r.message) for r in run_sync('<目标>')])"
```

| 源 | 当前主通道 | 当前时间范围 | 目标 | 成功判据（退出码 0 不算数） |
|----|-----------|--------------|------|-----------------------------|
| 订单明细 | 订单列表 XHR 分页直读并写入公共订单表 | 近 90 天，每页 50 笔 | `pdd_orders` | `fetched/new/updated/rows/pages/total` 合理；总数与订单号唯一性通过；重复同步不增行 |
| 商家寄件运费 | 页面内 AJAX 批量读取已寄件列表 | 当前已寄件全部页；仅部分订单有实际运费 | `pdd_shipping` | `rows/new/updated/actual/cancelled`；重复同步不增行；抽查订单金额 |
| 资金货款 | 对账中心 XHR 分页并与汇总核对 | 当天全部流水；0 笔也算成功读取 | `pdd_bills` | `rows/new/updated/range/pages/total` 合理；收支笔数与金额对平 |
| 多多招财推广 | 页面报表模块读取分天数据 | 今天盘中数据 + 最近 7 个完整自然日 | `pdd_promo` | `days/range/total_fen` 合理；分天与区间汇总一致 |
| 服务体验分 | 读取售后工作台页面主分 | 页面展示的统计日；当前只自动取主分 | `pdd_experience` | `days/latest_date/latest_score`；日期与页面一致 |
| 售后退款 | 页面内接口创建、下载、导入报表 | 近 90 天 | `pdd_refunds` | `rows/saved/filled/unmatched` 与任务 ID；覆盖日期达标 |
| 客服聊天 | 读取聊天页 DOM，逐会话、逐页合并 | 近 7 天 | `pdd_chats` | `conversations/messages/errors/range`；无会话可是正常结果 |
| 买家评价 | 翻页并读取页面自身接口响应 | 评价管理当前筛选的全部页 | `pdd_reviews` | `rows/new/updated/pages/total`；评价覆盖日期达标 |
| 平台工单 | 页面内 AJAX 分页读取近 60 天工单 | 近 60 天；**违规信息尚无独立自动连接器** | `pdd_platform` | `workorders/new/updated/total` 与客诉候选统计 |

聊天也可用 `.venv/bin/python -m app.customer_service run --no-analysis`，只采集、不调用付费 LLM。
原始数据同步与 AI 分析必须分开。

## 二、标准流程：补数据 / 拉最新

1. **前置检查**：
   - Chrome 已登录拼多多商家后台，浏览器桥接可用；同步期间不要关闭 Chrome。
   - `curl -sI http://127.0.0.1:8001 | grep -i '^server'` 应为 `uvicorn`。若端口被其他程序占用，
     先按看板仓库 `AGENTS.md` 修复，不能向错误进程导入文件。
2. **先定范围**：用户明确页面、功能或指标时，只拉最小依赖源，禁止默认 `run_sync('all')`。
   只有用户明确要求“全部同步 / 补齐所有数据源”，或每日定时任务，才可全量。
3. **核对已有覆盖**：先看系统「数据覆盖」和 `sync_runs`，避免为了看页面重新采集。
4. **串行执行本次依赖源**：浏览器任务共用会话，不能并行。大缺口优先平台批量导出，不机械翻页。
5. **逐源验收**：看命令返回、`sync_runs`、库内覆盖日期与页面/原报表数字。导出或下载成功不等于入库。
6. **汇报每源实际覆盖**：说明拉到哪天、哪些仍缺、失败原因和下一步；不要只说“同步成功”。

功能依赖以 `app/services/sync.py` 的 `FEATURE_SOURCES` 为准：

| 用户要看 | `run_sync` 目标 | 依赖 |
|----------|-----------------|------|
| 最新看板（通用） | `dashboard` | 订单、商家寄件运费、资金、推广、体验分、聊天 |
| 看板实时 / 日 / 月 | `dashboard_realtime` / `dashboard_day` / `dashboard_month` | 实时订单、运费、推广、聊天；日订单、运费、资金、推广、体验分、聊天；月订单、运费、资金、推广、聊天 |
| 订单列表与运费 | `orders` | 订单、商家寄件运费 |
| 只补运费 | `shipping` | **只拉商家寄件运费** |
| 财务收支 | `finance` | 资金、订单、推广 |
| 月报 | `monthly_report` | 订单、商家寄件运费、资金、推广、聊天 |
| 账单 / 分类明细 | `bills` | **只拉资金货款** |
| 售后分析 | `aftersales` | 订单、售后退款 |
| 客服巡检 | `customer_service` | 聊天 |
| 客诉总览 | `complaints` | 聊天、评价、工单、共享订单 |

单源目标：`orders`、`shipping`、`promo`、`experience`、`refunds`、`reviews`、`platform_complaints`，
以及表内的 `pdd_*` 名称。用户只问一个指标时，最小范围优先于整页依赖。

覆盖日期可在项目根目录用下面命令核对（替换源名）：

```bash
.venv/bin/python -c "from app.db import SessionLocal; from app.services.freshness import get_watermark; db=SessionLocal(); print(get_watermark(db, 'orders')); db.close()"
```

`freshness.SOURCES` 的源名为 `orders/shipping/bills/promo/experience/refunds/chats/reviews/platform_complaints`。

## 三、通用铁律

1. **订单号一律按字符串处理**，不得转整数；资金侧 `order_sn` 与订单侧 `tid` 关联前保持原值。
2. **以回执、`sync_runs` 和库内数据为准**。不得仅凭文件已下载、HTTP 200 或进程退出码 0 报成功。
   导出历史必须核对任务生成时间与数据区间，明确选择本次最新任务；2026-11-08 实测订单、资金旧流程
   会下载列表末条旧报表，不能看到 `status=ok` 就收尾。
3. **幂等重跑**：重复或重叠导入应更新去重，不重复累计；失败不能覆盖已有正确数据。
4. **频控**：订单、售后两次导出至少间隔 5 分钟；遇登录失效、人机校验或频控立即停止，不连续重试。
5. **保留文件资产**：原始文件在 `data/imports/<orders|bills|promo|refunds|experience>/`。导入失败时优先补导，
   不要重复触发平台导出。真实文件、聊天原文和客户信息不得进入测试目录或公开仓库。
6. **优先现成连接器**：`pdd_*_direct.py` 是当前拼多多实现。不要根据遗留通用模块里的天猫注释推断
   拼多多接口，也不要手写一套业务私有订单表。
7. **先看本地库**：分析已有数据时直接查询 `data/ops.db`；不得为了试页面重新拉数或调用真实 LLM。
8. **对用户说人话**：汇报“数据到哪天、导进多少条、哪里没成功”，少用内部术语。
9. **运费不双计**：商家寄件只认未取消寄件单的 `realPrice`，预估价不冒充实价；手动运费优先且不被同步
   覆盖。SKU 成本已含运费，订单快递费只独立记录，不重复扣减利润。

## 四、通道优先级与当前边界

日常小缺口：**官方 API（有授权时）> 页面内 AJAX/XHR > 网页结构化读取 > 文件导出 > UI 操作**。
订单、资金、推广已于 2026-11-12 全面改用页面 XHR；售后、商家寄件和工单也使用页面内 AJAX。
文件导出用于补历史或接口异常兜底，评价是“页面翻页 + 捕获页面响应”，大缺口仍先比较翻页成本和导出价值。

- 官方开放 API 尚未接入当前同步编排；`tokens` 表或配置项存在不代表某条 API 已通。
- 页面内请求由已登录浏览器执行；不得提取、记录或保存 Cookie、密码、验证码和签名密钥。
- 抓到新端点必须登记 `references/catalog.md` 的研究台账：方法、相对 URL、必要参数、响应结构、
  实测日期和证据；敏感值只写 `<占位符>`。
- 手工文件兜底统一走「设置 → 报表导入」。自动同步失败时先看 `references/pitfalls.md`，再决定是否重试。
- 不照搬天猫技能中的接口、数据延迟、保留时长、CDP 或 Cookie 结论；拼多多必须单独实测。

各源操作细节见 `references/orders.md`、`references/finance.md`、`references/aftersales.md`、
`references/customer_service.md`；通道与研究方法见 `references/channels.md`。

## 五、按需深读（references/）

| 文件 | 什么时候读 |
|------|-----------|
| [references/catalog.md](references/catalog.md) | 查本地表、字段、粒度、平台入口、已捕获接口与待研究通道 |
| [references/orders.md](references/orders.md) | 拉订单、补历史、导入订单、排查缺单 |
| [references/finance.md](references/finance.md) | 拉资金货款与推广消耗 |
| [references/aftersales.md](references/aftersales.md) | 拉售后退款、服务体验分 |
| [references/customer_service.md](references/customer_service.md) | 拉聊天、评价、平台工单；理解去重与客诉候选 |
| [references/channels.md](references/channels.md) | 选择采集通道、研究页面接口、确认前置条件 |
| [references/pitfalls.md](references/pitfalls.md) | 任何异常先对号入座；新坑追加在顶部 |
| [references/CHANGELOG.md](references/CHANGELOG.md) | 查看技能迭代历史 |

## 六、维护协议（每次使用后必须检查）

1. **新坑**：根因查清后，在 `references/pitfalls.md` 顶部追加“日期 / 现象 / 根因 / 防呆 / 证据”。
   同步修复对应 reference、连接器与项目 SOP；未查清的内容标“待核实”，不得写成定论。
2. **更快的路**：更新 `references/channels.md`、本文件数据源地图和 `catalog.md` 台账；若落地代码，
   接入 `app/services/sync.py` 与 `app/services/freshness.py`，并补幂等和覆盖日期测试。
3. **新字段 / 新端点 / 时点变化**：回写 `catalog.md` 与对应源文档。字段映射变化同步导入器 `ALIASES`
   和脱敏回归样本；不得只改技能不改实现。
4. **历史不删除**：失效结论标“已失效 + 取代它的结论 + 日期”，防止后人重试死路。
5. **每次改动**：在 `references/CHANGELOG.md` 顶部记一行（日期 + 变化 + 是否实测）。
6. **手册同步**：若改了 `SKILL.md`、`EXAMPLES.md` 或 `icon.svg`，按技能仓库约定重建在线手册；
   技能文档本身无需重启 8001，改了看板代码才按项目约定测试并重启。
7. **安全**：技能仓库只保留脱敏结构、相对路径和占位符，不写真实报表、Cookie、账号凭证、聊天原文。
