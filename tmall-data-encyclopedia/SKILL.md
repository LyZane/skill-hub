---
name: tmall-data-encyclopedia
description: 天猫/淘宝店铺数据获取手册与目录：订单、推广、退款、体验分、支付宝账单、客服聊天、买家评价、旺旺会话评价、平台投诉的采集命令、字段、粒度、最新时点、备选获取链与踩坑。凡拉取/同步/补齐店铺数据、导出导入、浏览器取数、缺单排查或问数据位置/字段/时点，先读本技能。
---

# 天猫数据获取百科（tmall-data-encyclopedia）

天猫店铺经营数据（订单/推广/退款/体验分/支付宝账单）怎么拉、怎么验证、出问题怎么排——
所有实测经验的结晶。本技能配套一套经营看板系统使用：**所有命令、脚本、代码路径
（`scripts/`、`app/`、`docs/`）均指该看板仓库，须在看板仓库根目录执行**。
**这是一个活技能**：每个用它拉数的 agent 都是维护者，跑出新发现（新坑、更快的路、页面改版）
必须回写本技能（见文末「维护协议」），让下一次拉取更快更稳。

配套的权威文档在看板仓库内（本技能与其保持同步，冲突时以最近实测为准并回改两边）：
`docs/06-数据导入指南.md`、`docs/07-推广消耗自动导出SOP.md`、`docs/09-订单明细自动导出SOP.md`、
看板仓库 `AGENTS.md` 的「补数据清单」。

## 一、数据源地图（先看这张表再动手）

| 源 | 通道 | 最快能拉到 | 标准命令（看板仓库根目录跑） | 成功判据（必核对，退出码 0 不算数） |
|----|------|-----------|--------------------------|-------------------------------------|
| 支付宝账单 | **API 直连（已通）** | **今天盘中**（实时接口） | `.venv/bin/python -c "from app.services.sync import run_sync; run_sync('alipay_bill')"` | 输出 stats 无 `days_fail`；水位=昨天属正常（游标设计如此，见 references/alipay.md） |
| 订单明细 | **小缺口千牛直连；大缺口批量导出** | **今天盘中**（按付款时间窗口） | `scripts/fetch_orders_direct.sh [N]`（新单默认从水位向前重叠 1 天，另轮回回刷未结束旧单；新单窗口超过 10 页用 `export_order_report.sh 起 止`） | 直连必见「✓ 订单直连拉取完成」；导出必见导入回执；都要复核水位 |
| 订单运单号（一单多包裹的全部运单） | **全店已发货记录成批核对（2026-12-06）；千牛订单详情补缺** | 当前已发货记录（实测翻到约 100 天前） | 运费页「补齐物流单号」，或 `.venv/bin/python -m scripts.backfill_order_shipments`（先 `--details-only` 读详情补缺，再成批核对；见 pitfalls #60/#61） | `sync_runs` 有 `order_shipments`/`order_shipments_detail` 回执；**别逐单狂读包裹明细**，40 多笔就触发访问验证 |
| 推广消耗 | **直连（日报表＋首页实时＋全站费比模式）** | **今天盘中总额＋昨天终值**（昨日终值次日 08:00 后生成） | 今日：`.venv/bin/python -c "from app.services.sync import run_sync; run_sync('alimama_realtime')"`；昨日/历史：`scripts/fetch_promo_direct.sh [N]`（均需 Chrome 已登录万相台；历史失败降级导出） | 今日回执 `total_fen` 且 promo_daily 今天有值；昨日必见「✓ 推广直连拉取完成」+ 水位复核；回执里有 `cost_ratio_fen`（全站费比模式，首页合计和基础报表里没有，pitfalls #85） |
| 售后退款 | **千牛直连导出（2026-11-04 已落地，首选）** | **今天**（缺省近 90 天截至今天；更早的按起止日期补，2026-12-10 实测） | `scripts/fetch_refund_direct.sh [N=90]`（创建→轮询→下载→导入；补历史 `scripts/fetch_refund_direct.sh 起 止`，按申请时间、90 天一段；失败降级 `scripts/export_refund_report.sh [起 止]`） | 必见「退款报表导入完成：N 条」+ 水位复核；补历史时退款水位应保持不变；两次导出至少间隔 5 分钟，自动更新至少 6 分钟 |
| 店铺真实体验分 | **直连（2026-11-04 上线，首选）** | **只有昨天**（统计日 T-1） | `scripts/fetch_experience_direct.sh [N=1]`（失败降级 `fetch_experience_score.sh`） | 必见「✓ 体验分导入完成」+ 水位复核 |
| 物流时效诊断 | **直连（2026-11-13 上线，首选）** | 报告日到昨天；考核付款周期约到 **11 天前**（等待签收） | `scripts/fetch_logistics_direct.sh` | stats 含报告周期/签收量/线路/明细 + 水位；明细仅最慢 100 行 |
| 订单物流轨迹 | **wuliu2 + 千牛售后页面 AJAX（2026-12-01 接入）** | 当前已保存的发货、退货与换货节点 | `.venv/bin/python -c "from app.services.sync import run_sync; run_sync('logistics_traces')"`；单笔在订单详情点「更新本单轨迹」 | stats 含 shipments/events/remaining；独立水位，失败保留旧轨迹，绝不进入看板同步依赖 |
| 发货巡检 | **mtop + 千牛已发货记录（WebBridge；详情兜底）** | 当前异常与近 10 天有效发货记录；首次全量，之后增量 | `.venv/bin/python -c "from app.services.sync import run_sync; run_sync('shipping_inspection_direct')"`；整页用 `shipping_inspection` | stats 含 exceptions/orders/packages/partials/unverified/overs；超发覆盖单件订单；任何订单失败不覆盖上次成功结果 |
| 客服聊天记录 | **WebBridge AJAX（CDP 兜底）** | **今天**（平台仅留近 3 个月） | `.venv/bin/python -m app.customer_service run --no-analysis` | 会话/消息新增更新回执 + 水位；不自动调 LLM |
| 买家评价 | **WebBridge AJAX（CDP 兜底）** | **今天盘中** | `.venv/bin/python -m app.customer_service complaints fetch-reviews` | 评价新增/更新回执 + 水位 |
| 旺旺会话评价（买家对客服会话的满意度；差评是哪次会话） | **生意参谋页面内 AJAX（2026-12-15 接入）** | **今天盘中**（历史至少能查到 2025-12） | `.venv/bin/python -m app.customer_service fetch-evaluations`（`--since YYYY-MM-DD` 补更早的历史） | 回执 `rows/new/updated/chats` + 水位 `wm_cs_evaluations`；差评带聊天原文 |
| 平台投诉 | **WebBridge AJAX** | **今天盘中** | `.venv/bin/python -m app.customer_service complaints fetch-platform` | 四类投诉新增/更新回执 + 水位 |
| 平台物流费用 | **千牛官方寄件 mtop 直连（2026-11-17 接入）** | **今天盘中**（已寄件列表） | `.venv/bin/python -c "from app.services.sync import run_sync; run_sync('platform_shipping_direct')"`（需先在运费页启用平台物流） | 回执含 matched/unmatched；未匹配订单继续配置兜底；首屏 render + 列表翻页，费用字段已用 287 笔真实寄件复核 |
| 聚水潭商品库存 | **WebBridge 页面内 AJAX（2026-11-25 接入）** | **当前库存** | `.venv/bin/python -c "from app.services.sync import run_sync; run_sync('inventory')"`（Chrome 登录绑定本店的 ERP） | 回执 rows 与库内 SKU 数一致；水位=当天；先核对 ERP 授权店铺，空结果不落库 |
| 待买家评价 / 邀评 | **评价管理页 AJAX + 桌面千牛窗口（2026-12-12 接入）** | **今天盘中**（买家签收后 15 天评价期内的全部订单） | 页面「经营 → 邀评」，或 `.venv/bin/python -m scripts.review_invite run`（演练，不发送） | 列表 5 页约 5 秒；逐单约 13 秒；真发送须先在页面打开开关；规则见 references/customer_service.md「待评价与邀评」 |
| 仓库售后登记 | 月度文件（人工转发） | 收到文件那天 | 数据水位 → 数据导入 手动上传 | 导入回执；月更，无需每日补 |

各源水位游标与兜底查询在 `app/services/freshness.py` 的 `SOURCES`。

## 二、标准流程：补数据 / 拉最新

1. **前置检查（必做）**：`curl -sI http://127.0.0.1:8000 | grep -i '^server'` 应为 `uvicorn`。
   是别的进程（如 `python3 -m http.server`）→ 先按看板仓库 AGENTS.md 重启服务，否则浏览器导出全部白跑、
   导入还会静默失败（501）。案例见 references/pitfalls.md #4。
   电脑重启后还要确认浏览器桥接在跑：`~/.kimi-webbridge/bin/kimi-webbridge status` 里 `"running":false` 就先
   `~/.kimi-webbridge/bin/kimi-webbridge start`，等 `"extension_connected":true` 再拉（守护进程不自启，否则库存、
   聊天、物流轨迹等走 WebBridge 的来源全部 Connection refused，见 references/pitfalls.md #58）。
   库存报「未登录」是另一回事：先核对当前连接的是哪个浏览器/Chrome 用户，ERP 可能登录在另一个浏览器里；
   当前连接的浏览器里若确实跳登录页，就是 ERP 登录态过期（近两天约一天掉一次），要重新登录再拉，别反复重试
   （见 references/pitfalls.md #59、#93）。
2. **先定范围，再查依赖源水位**：用户明确功能、页面或指标时，只拉该功能需要的数据，禁止默认
   `run_sync('all')`。只有明确要求「全部同步 / 补齐所有数据源」或每日定时任务才全量。功能依赖以
   `app/services/sync.py` 的 `FEATURE_SOURCES` 为准：

   | 用户要看 | `run_sync` 参数 | 依赖 |
   |----------|-----------------|------|
   | 最新看板（通用） | `dashboard` | 订单、支付宝、昨日与今日推广、体验分、退款 |
   | 看板实时 / 日 / 月 | `dashboard_realtime` / `dashboard_day` / `dashboard_month` | 实时订单、支付宝、今日推广、退款；日五源；月订单、支付宝、推广、退款 |
   | 财务收支汇总 | `finance` | 支付宝、订单、推广 |
   | 财务月报 | `monthly_report` | 支付宝、订单、推广、退款 |
   | 账单 / 分类明细（包括财务模块只看支付宝） | `bills` | **只拉支付宝** |
   | 售后 / 分销对账 | `aftersales` | 订单、退款；仓库登记用人工文件。运费核对靠订单的全部运单号，缺时点运费页「补齐物流单号」 |
   | 历史订单售后（接手前订单在接手后的售后） | `legacy_aftersales` | 订单、退款、支付宝账单；退款报表只有近 90 天时先补历史，见 references/refund.md |
   | 物流时效诊断 | `logistics` | 只拉物流报告、趋势、商品、线路和到货明细 |
   | 订单物流轨迹 | `logistics_traces` | 独立小批量拉发货、退货、换货完整节点；订单详情默认只读本地 |
   | 发货巡检 | `shipping_inspection` | 订单、包裹中心异常、近 10 天实际包裹明细；首次全量，之后增量；检查单件及多件订单超发、多商品订单漏发 |
   | 客服巡检 / 客诉总览 | `customer_service` / `complaints` | 聊天、旺旺会话评价 / 聊天、评价、平台投诉、共享订单 |

   单源查看用 `orders` / `promo` / `experience` / `logistics` / `logistics_traces` / `refunds` / `reviews` / `platform_complaints` / `cs_evaluations`。
   用户指定单个指标时，最小范围优先于整页依赖。
3. **只补齐本次依赖源**，每个源拉到它**各自**的极限时点（上表），不是统一停到昨天：
   - 支付宝：API 一条命令，随时可跑，最先跑（其他源的对账依赖它）。
   - 订单：10 页内用 `scripts/fetch_orders_direct.sh`，按水位决定起点并重叠一天；超过 10 页直接
     `scripts/export_order_report.sh 起始日期 结束日期` 批量导出，不做大量翻页。
   - 推广：今日总费用随时跑 `run_sync('alimama_realtime')`；昨日终值当天 08:00 后跑日报表，凌晨不要重试。
     历史页数多、超平台窗口或直连不通时用批量导出。推广费含货品全站推广的全站费比模式——首页合计和
     基础日报表里都没有这一项，程序单独取了加上；导出的报表文件也不含（pitfalls #85）。
   - 退款：`scripts/fetch_refund_direct.sh` 本身就是批量导出；缺省近 90 天，两次至少间隔 5 分钟。
     核对接手日、换人前后的费用时先看 `min(apply_time)`，不够早用 `fetch_refund_direct.sh 起 止` 补
     （按申请时间，90 天一段）；售后金额不等于账户出的钱，实际垫付以账单里接手后的支出为准。
   - 体验分：`scripts/fetch_experience_direct.sh 1`；只有失败才降级 AutoGLM 读页面。
   - 物流：`scripts/fetch_logistics_direct.sh`；报告日到昨天不代表新付款订单已考核，须看返回的实际付款周期。
   - 运单号：订单同步每轮顺带核对一小批；运费对不上、页面提示缺运单号时，在分销对账单的运费页点
     「补齐物流单号」（后台跑、页面自动刷新、补完自动重新匹配），整批历史用
     `scripts/backfill_order_shipments.py`。
4. **核对再汇报**：`get_watermark` 只复核本次依赖源，汇报时写清「每源覆盖到哪天」。
   对账报「N 笔付款扣费不在订单表」时，先查 `sync_runs` 确认导入真的落库了，再怀疑缺单。

## 三、通用铁律

1. **浏览器脚本共用一个 Chrome 会话，必须串行执行，不能并行**（AutoGLM 会互相抢标签页）。
2. **以回执/库内水位为准，不信退出码**。历史三大静默失败：导入端点 404（refunds→refund）、
   端口被占导入 POST 501、autoglm stdout 提示行污染路径捕获——表象都是「看起来成功了」。
   详见 references/pitfalls.md。
3. **导出成功 ≠ 导入成功**。每步都要看到上表「成功判据」里的回执才算数。
4. 已下载到 `~/Downloads` 的报表文件是资产：导入失败时不必重新导出，重启服务后用
   `curl -F "file=@文件" http://127.0.0.1:8000/settings/import/<orders|promo|refund>` 补导。
5. **优先跑现成脚本，不要手写浏览器任务**。脚本的提示词里已固化全部护栏（半开区间边界、
   严禁下载旧任务、隐私弹窗确认等）。只有脚本坏了才考虑手工 AutoGLM，且必须复用脚本里
   的任务提示词改（各 references 里有）。
6. 拉数结果对用户汇报时用大白话（老妪能解），别说「快照」「游标」这类内部词。
7. **同一个账号的请求量要克制**（2026-12-09 卖家后台出现「异常访问行为」安全提示，见 pitfalls #62）：
   先算清一天多发多少请求，再决定间隔；失败被平台拦下后不原地重试；不开按小时重复空跑的任务；
   同一数据源不同时跑两路。出现「哎哟喂,被挤爆啦」「FAIL_SYS_USER_VALIDATE」就是已经被拦，
   立即停手，到 Chrome 里完成验证后再少量重试。看板自动更新每天 1:00–8:00 暂停，这段时间要用最新
   数据得手动同步；各数据源的更新间隔以看板「数据水位」页的设置为准，不要按文档里的默认值推断。
8. **LLM 额度也要先算再用**（2026-12-10 客诉全量扫描把 5 小时额度用光，见 pitfalls #63）：
   跑质检分析或客诉扫描前先估这次要调多少次模型（日志首行有「待扫 N、并发 M」），上百次就把
   `inspect.concurrency` 调小；出现 429 立即停、不原地重试，没判到的部分可以人工读、手工录入。
   做客诉巡检按 `references/customer_service.md`「客诉巡检批次」的顺序走。

## 四、通道优先级（用户 2026-11-03 定：优雅高效优先）

**日常小缺口按此优先级选，前者不通才降级；UI 经验保留作兜底，但研究出更优雅的途径是本技能
存在的目的**：

**API 直连 > AJAX/XHR 重放 > 网页源码解析 > 文件导出 > UI 操作（AutoGLM 点点）**

**大缺口例外（2026-11-05 用户定）**：先比较翻页成本与批量导出价值，不机械套用上面的顺序。
订单超过 10 页直接批量导出；退款主路本来就是批量报表；推广按实际页数、平台窗口和直连可用性
决定，页数多或直连不通时用批量导出。

- **API 直连**：支付宝账单已走 `alipay.data.bill.accountlog.query`（实时、无次数限制）。
  订单/推广的 TOP API 因需软件著作权暂缓，代码已就绪（`app/connectors/taobao_orders.py`、
  `alimama_report.py`），拿到凭证即可切换（2026-11-04 核实：自用应用创建不需软著，
  类目权限要软著，见 docs/04a）。
- **cookie 直读直连（2026-11-04 已成为日常主通道）**：browser_cookie3 读 Chrome 登录态 +
  本地直调平台接口，已落地万相台、订单、体验分、退款；mtop GET/POST 签名与令牌换发见
  `app/connectors/mtop_client.py`。端点清单见 catalog.md「直连研究台账」、channels.md 通道 3。
  首次用要用户点一次 Keychain「始终允许」。
- **AJAX/XHR 重放（重点研究方向）**：平台页面自己的数据接口，带登录态 fetch 即得 JSON，
  比浏览器 UI 导出快一个量级。两条现成路：`scripts/chrome_exec.sh`（页面上下文执行 JS，
  两段式异步套路见 references/channels.md）；或 F12 抓包 Copy as cURL 重放。**抓到任何端点
  必须记录到 references/catalog.md 的「直连研究台账」**（Cookie/签名不入库，只记参数与响应
  结构），这是全队共享的直连资产。
- **文件导出**：既是大缺口的主路，也是直连失败时的兜底（订单/推广/退款保留 AutoGLM 导出，
  退款直连本身也是平台报表生成后直接下载，不经过浏览器 UI）。
- **UI 操作（AutoGLM）**：驱动真实 Chrome 做与人工相同的操作，最通用但最慢，任何直连不通
  时它都能兜底。环境要求、session pool、task_result.md 取证见 references/channels.md。
- **WebBridge / CDP**：客服聊天、评价、平台投诉优先 WebBridge 页面内 AJAX；WebBridge 不可达时
  使用已登录调试会话的 CDP 兜底，一次任务复用一条连接。只有「默认用户目录直接开 CDP」是死路。
  每个来源采集结束（成功或失败）都要用 `close_session` + `mode:"explicit"` 整组关闭标签页，借用页保留（pitfalls #54）。
- **其他已证死路**：AutoGLM 页面执行 JS（无此能力）、agent 内置浏览器（无登录态）。
  详见 references/channels.md「死路档案」。

## 五、按需深读（references/）

| 文件 | 什么时候读 |
|------|-----------|
| [references/catalog.md](references/catalog.md) | **查数第一站**：某数据在哪（本地库/平台）、有什么字段、批量还是单条、最新到几号、此路不通的备选链；直连研究台账与已捕获端点 |
| [references/orders.md](references/orders.md) | 拉订单；查漏单/对账；订单导出报错 |
| [references/promo.md](references/promo.md) | 拉推广消耗；万相台页面问题 |
| [references/refund.md](references/refund.md) | 拉退款报表（回填退款原因） |
| [references/experience.md](references/experience.md) | 拉体验分；趋势回补；直连研究结论 |
| [references/alipay.md](references/alipay.md) | 支付宝同步口径；水位语义；对账原理 |
| [references/customer_service.md](references/customer_service.md) | 聊天、评价、平台投诉的接口/字段/粒度/补数命令；待评价与邀评（列表接口、千牛窗口读法、四项核对）；旺旺会话评价（差评是哪次会话、评价列表与聊天原文接口、怎么对上本地会话） |
| [references/complaint_orders.md](references/complaint_orders.md) | **客诉缺订单号／购买时间／快递时必读**：本地补全、历史聊天补读、人工核对与验收 SOP |
| [references/channels.md](references/channels.md) | AutoGLM 用法细节；chrome_exec 快路；API 演进；死路档案 |
| [references/pitfalls.md](references/pitfalls.md) | 任何异常先来这儿对号入座；**新坑也记到这儿** |
| [references/CHANGELOG.md](references/CHANGELOG.md) | 本技能的迭代历史 |

## 六、维护协议（每个使用者的义务）

本技能存在的意义就是「越用越快越稳」，这依赖回写。用完一次拉数任务后，**先对照下面清单
再收尾**：

1. **出新坑了**（脚本失败、页面改版、回执异常、静默失败）→ 排查清楚根因后：
   - 在 `references/pitfalls.md` **顶部**追加一条：`日期 / 现象 / 根因 / 防呆措施`，附取证路径
     （如 `~/.openclaw-autoclaw/sessions/<sid>/task_result.md`、`data/server.log` 摘录）；
   - 同步修正对应源的 reference 文件与脚本/文档（脚本在 `scripts/`，SOP 在 `docs/06/07/09`）。
2. **找到更快的路**（如某源 XHR 抓包成功可直连）→ 更新 `references/channels.md` 的通道状态、
   SKILL.md 第四节排序，并考虑把新通道做成脚本沉淀到 `scripts/`。
3. **摸清了任何一处数据**（新表/新列、平台返回字段、批量还是单条、最新时点变化、备选链
   通断）→ 回写 `references/catalog.md` 对应小节；**抓到任何 XHR 端点记入其「直连研究台账」**
   （Cookie/签名不入库，只记方法/URL/参数/响应结构）。
4. **口径/时点变化**（如平台出数时间提前）→ 更新 SKILL.md 第一节表格与看板仓库 AGENTS.md
   补数据清单。
5. 任何改动在 `references/CHANGELOG.md` 记一行（日期 + 一句话）。
6. 写法要求：一条一坑、给证据、说人话；不删历史记录（含被推翻的结论，标注「已失效」即可，
   死路档案的价值在于防止后人重试）。
7. 技能文件不是运行时代码，改完**无需重启服务**（改了看板仓库的 `scripts/` 或 `app/` 才按其
   AGENTS.md 约定处理并重启）。本技能的权威版本在 skill-hub 仓库，看板仓库经符号链接引用，
   改动落在任一侧都是同一份文件；是否 git 提交遵循当时会话的授权惯例。
