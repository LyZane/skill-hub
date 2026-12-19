# 数据目录（共建：摸清一处数据就回写一处）

> 目的：需要任何数据时先查这里——它在哪、有什么字段、批量还是单条、最新能拉到几号、
> 此路不通时备选链是什么。**所有 agent 共同维护**：新表/新列/新端点/时点变化都要回写。
> 日常小缺口优先级（用户 2026-11-03 定）：**API > AJAX/XHR > 网页源码解析 > 文件导出 > UI 操作**；
> 大缺口先比较翻页与批量导出成本（订单首页总页数超过 10 页直接导出），UI 经验保留在 references 作兜底。

## 查数顺序（先近后远）

1. **本地库**（`data/*.sqlite3`，秒回，先查这里——多数分析根本不用去平台拉）
2. **API/AJAX 直连**（带登录态 fetch 或开放平台接口）
3. **文件导出**（平台生成报表 → 导入）
4. **UI 页面操作**（AutoGLM，最慢，兜底）

---

## 一、本地已落库数据（SQLite）

查询方式：`.venv/bin/python` + `from app.db import SessionLocal`，或走系统各页面接口。
表定义权威来源：`app/models.py`；水位语义：`app/services/freshness.py`。

### orders（订单主表，一行一单）
`tid`(主订单号,唯一) `status`(平台标准状态) `payment_fen`(买家实付,含运费扣优惠) `post_fee_fen` `total_fee_fen` `discount_fen` `buyer_nick` `buyer_open_uid` `receiver_state/city/district` `ship_logistics_co`(发货物流公司) `ship_tracking_no`(运单号) `seller_memo` `buyer_message` `created` `pay_time` `modified` `end_time` `is_replacement`(补单) `stat_excluded`(剔除统计) `raw`(原始行) `fetched_at`
**顺丰运费识别**：公司含「顺丰」或运单号为「SF＋数字」（不区分大小写）即按顺丰运费；直连依据本次平台状态补取已发货订单详情，避免待发货转已发货后物流长期为空。
**粒度**：批量（按日窗/按 tid）。覆盖：直连按付款时间圈单，2026-11-07 已验证可直查超过
近 3 个月的 2026-07 全月（23 单、3.5 秒）；UI 文件导出近 3 个月按付款时间、更早按创建时间。

### order_items（子订单，一行一个商品）
`tid` `oid`(子订单号) `num_iid`(商品ID) `sku_id` `outer_sku_id`(商家编码,成本匹配键) `outer_item_id` `title` `sku_properties`(规格) `num` `price_fen`(标价) `payment_fen`(子单实际分摊实付,合计=整单实付) `cost_snapshot_fen`(默认成本,导入时取好即固定) `cost_snapshot_at` `cost_override_fen`(纠正后成本,优先) `refund_status` `refund_fen` `refund_reason`(退款报表回填) `refund_note`(退款单商家备注)
**粒度**：批量；单条按 tid/oid/outer_sku_id。
**金额口径（2026-11-05 修正）**：千牛 `priceInfo.realTotal` 与 TOP `orders.payment` 是
划线价/优惠前金额（如 449），真实整单实付是 `payInfo.actualFee` / 主单 `payment`（如 352）。
入库统一由 `services/order_amounts.py` 分摊：单子订单直接取整单实付，多行按原金额占比分摊
并补齐尾差；文件提供的真实子单实付合计一致时保留。历史数据已校正，原始报文保留划线价。

### alipay_entries（支付宝账务流水，一行一笔）
`entry_dt` `account_log_id`(支付宝流水号,对账中心查详情用) `alipay_order_no` `biz_order_no`(常为天猫订单号) `biz_type` `category_name`(费用科目) `memo`（付款扣费带订单号，对账锚点） `counterpart` `direction`(收入/支出/不计收支) `amount_fen`(恒正) `balance_fen` `category_id`(自动归类) `manual_category`(人工归类优先) `dedupe_key`(唯一) `bill_date` `raw`
**粒度**：批量逐日。最新到**今天盘中**（游标只记到昨天，见 references/alipay.md）。

### refund_orders（退款单全量，一行一单，导出列一列不丢）
`refund_id`(幂等键) `tid` `outer_sku_id` `item_title` `refund_status` `goods_status`(货物状态,判发货后退款) `after_sale_type`(退货退款/仅退款/换货) `biz_scope`(售中/售后) `return_tracking_no`(退货物流单号,到仓比对键) `return_logistics_co` `buyer_return_time` `apply_time` `finish_time`(归期依据) `refund_amount_fen` `partial_full` `reason`(买家原因) `seller_note`(真实原因常在此) `raw` `updated_at`
**粒度**：批量导出文件。覆盖：申请时间 2026-05-08 起（2026-12-10 补了 05-07～08-04 这一段，此前只有近 90 天）。
**注意**：① 很快关闭的整单退款可能没有主退款单，只剩「退运费」这类小额单，整单退款金额看
`order_items.refund_fen` 合计；② `raw.pay_time`（订单付款时间）是不在订单表里的老订单**唯一**的付款时间来源；
③ 订单不在 `orders`、又没有退款单、只在账单里出现的（小额打款、保证金代扣），用
`.venv/bin/python -m scripts.check_legacy_orders <订单号>…` 向平台逐单读付款时间，结果记在
`kv.legacy_order_pay_dates`（JSON，订单号→付款日期；`sync_runs` 留 `legacy_order_check` 回执），不改订单表和水位。

### logistics_traces（订单与售后物流轨迹，一行一个运单）
`trace_key`(幂等键) `tid` `refund_id` `direction`(outbound/return/exchange) `tracking_no`
`logistics_co` `events`(全部节点，含时间/描述/回传时间) `latest_at` `raw` `fetched_at`。
独立于订单、售后和发货巡检水位；订单详情默认只读本表，仅在手动或独立自动任务中联网更新。
每次整单或整售后成功才替换对应记录，空节点和请求失败保留旧数据。

### promo_daily（万相台日消耗，一行一天）
`stat_date`(唯一) `charge_fen` `raw`(日报表为场景级明细；今日实时为 source=home_realtime)
**粒度**：日报表批量；今日首页账户合计单条覆盖。最新到**今天盘中**；昨日终值次日上午生成并覆盖盘中值。

### experience_score_daily（体验分，一行一天）
`stat_date`(唯一) `score`(主分0~100) `item_score`(商品质量) `logistics_score` `service_score` `raw` `updated_at`
**粒度**：日常单日/区间；2026-11-18 实测本店长区间会漏日，历史回补须逐日请求。最新到**昨天**（统计日 T-1）。

### 物流时效诊断数据域
`logistics_reports`（报告日、实际考核付款起止、平均小时、分数、签收量、揽收率、分档）、
`logistics_daily`（报告日+付款日、签收量、本店/行业小时）、`logistics_routes`（线路+快递、单量、
平均/标准小时、异常量、推荐快递）、`logistics_items`（商品销量/销售额/签收量/平均小时/超长量）、
`logistics_orders`（最慢 100 行的订单商品、线路、快递、实际/标准小时）。订单号关联公共 orders，
不复制公共订单表；报告重复同步按报告日全量替换明细，一单多商品可重复 tid。

### warehouse_returns（仓库售后登记，只留本店单）
幂等键＝`tracking_no`(小写)+`registered_at`；另有 `express_co` `after_sale_no` `online_order_no` `shop_name` `qty` `sku_code`(退货说明解析出的商家编码) `wh_received` `received_at` 等 ~25 列，全列见 `app/models.py`。
**粒度**：批量月度文件。

### 客服数据域
`conversations`/`messages`（会话与消息，FTS5 中文检索）、`analyses`/`findings`（质检）、
`review_state`（人工检视）、`reviews`/`review_scan`（评价与差评扫描）、
`platform_complaints`（平台投诉）、`complaint_cases`/`complaint_scan`（客诉与聊天扫描）。
客服元数据在 `kv` 的 `customer_service.*`；订单始终复用公共 orders/order_items。
接口与字段详见 `references/customer_service.md`。

### 成本与维护域
`skus`（一行一商家编码：`outer_sku_id` 唯一、`cost_fen` 含运费、`kind`＝NULL标准/bundle组合/accessory配件）、`sku_aliases`（错码→标准码映射）、`sku_fallbacks`（无编码兜底：商品+规格）、`sku_cost_history`（调价历史）、`fee_categories`（费用归类规则）、`expenses`（手动杂项费用）、`replacement_orders`（补单登记）。

### 工厂分销运费
`distribution_shipping_records`（月度工厂运费原始行：付款月、物流单号、运费、商家编码、数量、
来源 sheet 与行号）；在「分销对账单」页上传整本产品对账工作簿，自动读取对应「N月运费…」sheet，
兼容「运费/应付」列；9 月只保留「名称」含罗总的行，8 月只保留「备注」含罗总的行，
其他店铺行不入库且不计差集。同月重复导入整批替换；按物流单号匹配公共 orders，同单号多行及同订单
多包裹费用合计后写 `order_shipping_costs.actual_fen`，人工纠正仍优先。页面列出双向差集与
一单号多订单冲突；冲突不回写，待发货与未发货关闭订单不计系统侧漏记。

### 运维域
`sync_runs`（每次同步/导入的 source/status/stats——**判断导入是否真落库就看它**）、`kv`（水位：`wm_orders`/`alipay_bill_last_date`/`promo_last_date`/`experience_last_date`/`wm_refunds`/`wm_warehouse`）、`tokens`（平台授权）。

---

## 二、平台侧数据源与获取链（需要最新数据时）

### 1 · 支付宝账务流水
- **① API 直连（已通，首选）**：`alipay.data.bill.accountlog.query`，批量逐日+分页 200/页，
  最新**今天盘中**。返回字段：`account_log_id`/`alipay_order_no`/`biz_orig_no`(订单号)/`type`/
  `biz_desc`(科目)/`trans_memo`/`other_account`/`direction`/`trans_amount`/`balance`/`trans_dt`。
  注意「交易还款-极速回款-售中退款(订单号)」与「售后退款-…-T200P订单号」的 `biz_orig_no`
  可能为空，订单号只在 `trans_memo`；利润引擎须从两种备注提取订单号后与退款报表去重。
  **2026-12-03 补充**：返回里还有 `merchant_order_no`（落库只在 `raw`），退款类流水里有 `T200P<订单号>`（307 笔中 175 笔，另有时间戳样编号和 `CAE_POINT_…`），所以必须带 `T200P` 前缀匹配——
  「先行垫付帐户退款」的 `biz_orig_no` 和备注里都没有订单号，**订单号就在这个字段**；另有
  「天猫极速回款-售中退垫资还款(订单号)」的订单号只在备注括号里。实测 10 月以来 17 笔全部能对上
  订单及其名下的等额成功退款单；利润引擎两种都还没识别（pitfalls #55）。
- ② 离线下载接口（downloadurl.query）：**死路**，未签约无权限。
- ③ 支付宝对账中心页面人工查单：兜底（拿 `account_log_id` 去查详情）。

### 2 · 淘宝订单
- **① 千牛直连（2026-11-04 已上线，小缺口首选）**：`scripts/fetch_orders_direct.sh [N]`（实现
  `app/connectors/qn_orders_direct.py`）——新单默认从订单水位向前重叠 1 天拉到今天，无水位近 7 天，
  N 手动回补；新单窗口首页总页数 ≤10 页继续直连，>10 页停止并改用批量导出；成功拉空也推进覆盖日期。
  每次另回刷 50 笔未结束旧单（待发货优先、最久未检查优先），详情 `mainOrder.tradeStatus` 校正状态；
  列表全刷，新单/缺付款时间/已发货缺物流旧单补详情，其余复用库内资料，最新**今天盘中**。
  **订单关闭/成功时间（2026-12-03 实测）**：详情 `mainOrder.orderInfo.lines` 有「成交时间／付款时间／
  **完结时间**」三行，完结时间＝交易关闭（关闭订单）或交易成功（确认收货）的时刻；7–12 月各月抽 1 笔
  关闭订单都返回，含跨月才关闭的（10-31 付款、11-09 完结）。列表接口只有 `orderInfo.createTime`，所以
  历史 `orders.end_time` 只能逐单调详情回填：`.venv/bin/python -m scripts.backfill_order_end_time [--limit N]`
  （可续跑，先核对店铺身份，约 1.3–1.6 秒一笔；2026-12-03 已全量回填 621 笔）。连接器自 2026-12-03 起读
  「完结时间」写 `end_time`：新单与补详情的旧单即时落库，列表刷新不补详情的旧单靠回填脚本（pitfalls #56）。
- **② TOP API（待软件著作权，用户 2026-11-04 决定暂放弃）**：`taobao.trades.sold.increment.get`，按**修改时间**增量、
  批量分页 100/页、窗口≤90 天，最新**实时**。字段（子单级最全）：tid/status/payment/
  total_fee/post_fee/discount_fee/buyer_nick/created/pay_time/modified/end_time/receiver_*/
  seller_memo/buyer_message + orders.oid/num_iid/sku_id/outer_sku_id/outer_item_id/title/
  sku_properties_name/num/price/payment/refund_status。代码就绪 `app/connectors/taobao_orders.py`。
- **③ 千牛文件导出（大缺口首选 / 直连兜底）**：批量，最新**今天盘中**。可识别列名（ALIASES）：订单编号/
  子订单编号/付款时间/创建时间/订单状态/宝贝标题/商家编码/宝贝属性/购买数量/单价/
  买家实付金额(子单级)/优惠/邮费/买家会员名/收货地址/订单备注/买家留言/退款状态/退款金额/
  退款原因/商品ID（列名变体全表见 `app/connectors/order_import.py`）。
- ③ 千牛「已卖出宝贝」页面按单号搜索：单条兜底。

### 3 · 万相台推广消耗
- **① cookie 直连（首选）**：今日首页账户总额用 run_sync('alimama_realtime')，默认每 5 分钟自动更新；
  昨日/历史用 `scripts/fetch_promo_direct.sh [N]`（实现 `app/connectors/alimama_direct.py`，接入
  run_sync('alimama_direct')）——`/report/query.json` 的 `fromRealTime=true` 取今日 totalData.charge；
  日报表用 `queryDomains=["date","scene"]` 拿场景×日矩阵，幂等覆盖、场景明细写 raw.by_scenario。
- **② TOP API（待软著）**：`taobao.universalbp.new.report.query.account`（账户报表按天含
  charge）+ `...get.can.use.bizcode`；返回结构随版本变化，解析已做容错（`alimama_report.py`）。
- **③ 报表文件导出（当前主力，直连落地后降为兜底）**：批量，最新**昨天**。zip 内 GBK CSV 71 列，导入取
  日期/花费/场景名 三类列（别名：日期·统计日期·投放日期｜花费·消耗·日消耗｜场景名字·场景名称）。
- ④ 报表页肉眼读数：单点兜底。

### 4 · 售后退款单
- **① 千牛直连导出（2026-11-04 已落地，首选）**：`scripts/fetch_refund_direct.sh [N=90]`（实现
  `app/connectors/refund_direct.py`）——创建全字段报表→轮询本次任务→下载→导入，348 条实测
  **1.94 秒**，最新**今天**。全状态=`json.dumps(["-9999"])`；两次导出至少间隔 5 分钟。
  **补历史区间**（2026-12-10 支持）：`scripts/fetch_refund_direct.sh <起始日期> <结束日期>`，闭区间、
  按申请时间；2026-05-07～2026-08-04 一次约 3 秒、14 条，只新增更新这段的退款单，退款水位不动。
  按 90 天一段往前补，两次之间仍隔 5 分钟。
- **② 千牛退款报表 UI 导出（兜底）**：`scripts/export_refund_report.sh [起 止]`，批量，最新今天。
- 报表全字段：退款编号/订单编号/支付宝交易号/订单付款时间/商品sku信息/商品id/宝贝标题/
  退款完结时间/退款申请时间/买家实际支付金额/退款总额/退款状态/货物状态/售后类型/
  退货物流单号/退货物流公司/买家退款原因/退款原因标签/买家退货时间/售中或售后/
  商家备注/部分退款全额退款/审核操作人/客服介入状态/责任方 等 30+ 列（全表见
  `app/connectors/refund_import.py` ALIASES）。
- ③ 退款管理页按退款号查：单条兜底；售后详情直链为
  `https://qn.taobao.com/home.htm/trade-platform/refund-list/detail?disputeId=<退款编号>`，
  2026-12-01 实测不带 `type` 参数也能打开；旧 `trade.taobao.com/trade/refund/refundDetail.htm`
  已失效并跳淘宝错误页。

### 5 · 店铺真实体验分
- **① mtop 趋势直连（首选）**：`scripts/fetch_experience_direct.sh [N=1]`——
  `mtop.alibaba.front.store.index` 的 `storeIndicators` 一次区间请求拿每日 4 项分数（5 分制），
  结构为 `dataSource.list[].intervalValueList[]`，不再逐日请求。
- **② AutoGLM 读页面（仅接口故障兜底）**：只读当日 4 项分数，不做趋势悬停采样。
- ③ 「指标表现」导出文件：当期 8 项底层考核指标明细（商品负反馈率/48h揽收及时率/旺旺满意度/
  平台求助率等，含分数档标准），**非逐日序列**，暂未入库，日后指标级分析可接。

### 5b · 物流到货时长诊断
- **① mtop 直连（2026-11-13 已上线，首选）**：`scripts/fetch_logistics_direct.sh`，实现
  `app/connectors/logistics_direct.py`，一次同步报告、30 天趋势、商品、线路和订单明细。
- **口径**：近 30 天付款且已签收订单，考核周期 T-40～T-11；平台报告日通常昨天，但付款周期只到
  约 11 天前，后续报告会回补同一付款日。顺丰切换效果必须等切换后订单签收再比较。
- **粒度**：线路与商品汇总覆盖全部签收订单；订单明细每期只展示到货时长最长的 100 行，
  同一订单多商品会占多行，不能当全量订单或把行数当订单数。实测 178 笔签收、72 条线路、
  15 个商品、100 行明细（97 笔订单），约 18 秒入库。

### 5c · 平台官方寄件实际费用
- **① mtop 直连（2026-11-18 增量提速）**：`app/connectors/platform_shipping_direct.py`，对应千牛
  「物流 → 寄快递 → 免充打单对账（完整数据）」。POST `mtop.alibaba.fulfillment.delivery.page`，
  携带完整 `formDisplayDtoStr/quickFilterListStr/filterItemListStr`，`pageSize=100`。
  响应 `totalPage` 名称虽叫页数，实际是**总记录数**，全量时按累计原始行数收口。
  每日首次全量校准；随后按已见 `consignOrderId` 增量翻页，整页均已见即停止，并重叠更新近 7 天
  `acceptTime/payTime` 记录。同订单多包裹按寄件单号合并，不能只汇总增量行而覆盖旧包裹费用。
  日期筛选参数实测会被忽略，列表相邻页时间有少量交叉，不能假装服务端增量或只凭单页时间停止。
  订单号取 `orderInfo.bizOrderId[0]`，实际运费优先取 `feeDetail.actualTotalPrice`、其次
  `expressInfo.fee`（**单位：分**），运单和快递公司取 `expressInfo.mailNo/cpName`，原始行全部保留。
  2026-11-18 实测全量 322 笔、4 页约 8 秒；随后增量只扫最新 100 行、1 页约 1.3 秒，
  增量前后 716 笔订单运费金额全部一致。
- **② 文件导入兜底**：「运费」页上传含订单编号+寄件费用的 xlsx/csv/zip，同订单多行合计。
- 只在店铺启用平台物流后同步；平台实际费用优先于配置兜底，未拉取/未匹配不清空旧估算。

### 5d · 聚水潭 ERP 商品库存
- **WebBridge 页面内 AJAX（2026-11-25 已上线）**：`app/connectors/jushuitan_inventory.py`，
  命令 `run_sync('inventory')`，默认每 30 分钟更新。先读 ERP 用户与公司，再读授权店铺列表，
  去掉店铺名开头的「天猫-/淘宝-」后与系统店铺规范化精确匹配，同时保存公司+店铺绑定防串号。
- 商品资料与分仓库存分两次请求。数量只取「商品库存（分仓）→ 查看分仓/三方仓库存」同口径的
  `wms_warhouse_co_id=2147483647` 请求，每行是 `sku_id+wms_co_id`，含仓库名 `wms_co_name`、实际库存
  `qty`、订单占有 `order_lock`、可用数 `orderable`、采购在途 `purchase_qty`、虚拟库存 `virtual_qty`、
  安全库存 `min_qty/max_qty`；原始行进 `inventory_warehouse_stocks.raw`，`inventory_skus` 只存商品资料与分仓合计。
  **商品资料请求里的 `qty/orderable/publicOrderableQtyDesc` 是另一套汇总口径，不得当分仓库存。**
- 两个请求均 `pageSize=200` 顺序翻页，整批成功后一次写入，空结果/失败不清空。2026-11-25 修正后实测
  本店 48 个 SKU、43 条分仓记录、2 个仓库；180 商品在佛山仓和广西仓均为 0。展示入口为
  「总览 → 库存看板」独立页面 `/inventory`，数量按仓库逐行展示，不挂在经营看板内。
- **每日留存（2026-11-26 已上线）**：每次整批成功另写 `inventory_stock_daily`（日期+SKU+仓库唯一），当天重拉只更新当天，
  历史不改；`/inventory/trends` 按公司汇总各仓实际/可用库存，并只在相邻日期都有记录时计算日净变化。
  当前账号订单查询为空，`stockInventoryManagement` 普通商品库存页明确无权限；分仓页字段清单虽含
  `sent_qty_yesterday/as_qty_yesterday` 等实发实退字段，但加入 `queryFlds` 后响应仍省略，列设置也无这些字段。
  因而当前日趋势只能叫「库存净减少/净增加」，采购、退货、调拨、盘点均会影响，不得冒充销售出库或全店销量。

### 5e · 包裹中心异常与多包裹发货明细
- **① mtop + 千牛已发货记录（2026-11-29 定稿，首选）**：`app/connectors/shipping_inspection_direct.py`，
  命令 `run_sync('shipping_inspection_direct')`；发货巡检整页用 `run_sync('shipping_inspection')`，先更新公共订单。
  平台异常按当前预警/超时全量分页，写 `shipping_exceptions`；有效发货记录写 `shipping_packages`。
  `queryOrderList` 通过 WebBridge 在千牛页面内调用；cookie 直连会报 `UNKNOWN_ERROR/系统开小差`，不是可用主路。
  包裹数不足时再读发货详情，采用两边中较完整的运单记录；空商品明细的运单也计包裹数，
  但不重复累计商品数量，不得仅凭 `active=false` 判无效。
- **范围**：部分发货只检查近 10 天付款、平台已发货且需发实物总件数大于 1 的订单；运费/补差等非包裹行
  与退款成功行不计，单件实物订单不逐笔请求。每个有效发货记录可有独立运单和商品，按子订单与数量核对；
  有商品未进入包裹或包裹数少于需发件数均提示，多件货即使全部装箱但只有 1 个有效包裹也列入。
  **重复发货/超发已接入日常巡检**：`queryOrderList` 不传 `tradeId` 拉全店已发货记录，`pageSize=100`，
  按发货时间倒序翻页，覆盖单件订单；同一订单同一子订单按全部包裹合计，实发大于购买即在页面
  「发货数量超过订单」展示商品、应发/实发/多发数量和运单。2026-11-29 正式同步实测 444 个包裹、
  1 笔买 2 发 3。平台列表无仓库字段，不能据此归因到具体仓。
- **增量巡检（2026-12-19 接入）**：首次成功同步建立近 10 天底账，之后从
  `kv.shipping_inspection_checked_at` 回退 2 小时读取全店新发货，已有 `shipping_packages` 保留并按
  `(tid, package_id)` 合并；多商品订单只在有新包裹、首次核对、之前未核完或有平台异常时逐单复查，
  已结案且没有新包裹的不再重复请求。任一步失败保留上次结果且不推进成功时间；成功时间早于近 10 天
  窗口时自动重新全量建账。平台当前异常与超时未发仍每轮全量检查。
- **关键匹配**：已发货记录 `baseInfo.fields` 含 `orderId/tradeId/orderCode`，`logisticsInfos` 含快递和运单，
  `children[].orderGoodsId` 对应公共 `order_items.oid`，数量取 `orderGoodsAmount`。不得用 `packageInfos`
  汇总直接判定：它可能合并同子订单数量并漏掉其他批次。详情中 `orderGoodsListVo.orderGoodsId` 又是另一套编号，
  须取 `orderInfo.goodsList[].goodsDetail[].link` 的 `tradeId`。无法对应时只转人工核对，失败保留上次成功结果。
- **风控**：详情直连仅为补充，默认间隔 1.8～3.5 秒；遇 `FAIL_SYS_USER_VALIDATE/RGV587` 或 HTML 验证页立即停止，
  浏览器也验证时不得换通道硬闯，详见 pitfalls #47/#48。

### 6 · 仓库售后登记
- 月度 xlsx 文件（仓库财务人工转发，唯一来源，无自动化通道）。列见 `warehouse_return_import.py`。

### 7 · 客服聊天 / 买家评价 / 平台投诉
- 三者均支持今天盘中；聊天平台只保留近 3 个月。主路径为 WebBridge 页面内 AJAX，
  聊天与评价可降级 CDP；订单信息复用公共订单表。
- 接口名、请求参数、响应结构、字段映射和标准命令详见 `references/customer_service.md`。

### 8 · 生意参谋（sycm.taobao.com）
- 系统内暂无自动取数通道，本次（2026-12-03）为人工/AutoGLM 只读。店名在页面左上角（「生意参谋」标识右侧、
  带「店铺」标签），读数前先在这里核对店铺。
- 已走通：交易 → 销售分析 → 交易概况 →「交易总览」。日期下拉（按钮写着「日期」）只有 最近1天/最近7天/
  最近30天/日/周/月，没有自定义区间；选「月」后弹出年份翻页 + 1–12 月面板，当月显示为灰色，2026 年
  9/10/11 月都能选，往年未实测。该页只有 访客数、下单买家数、下单金额、支付买家数、支付金额、客单价，
  没有退款金额、支付商品件数、支付订单数；支付金额、支付买家数的问号提示本次未取到。
- 口径原文只取到一条（交易 → 退款分析 → 退款概览 → 数据概览，点「申请退款金额」旁的问号）：
  「"申请退款金额" 指标解释」「退款申请时间在所选时间范围内的退款金额加总。」——按退款申请时间归属。
- 退款金额月度值本次未取到。见过两个入口，但月度/自定义区间都未验证：首页「数据概览」有「退款金额
  （完结时间）」卡片，带 实时/日/周/月/自定义 切换；退款分析页默认是今日/昨日实时卡，顶部是
  「统计时间 近 7 天、按7天为周期」。

---

## 三、直连研究台账（优雅途径优先，抓到就记）

**抓包方法**：Chrome F12 → Network → 过滤 Fetch/XHR → 在页面做一次目标操作 → 找到返回数据的
请求 → Copy as cURL。**Cookie/签名不入库**，只记：`方法 URL?关键参数 → 响应结构（字段列表）`。

| 目标 | 通道 | 状态 | 下一步 |
|------|------|------|--------|
| 万相台消耗 | **cookie 直读 + 页面接口直连（2026-11-04 已上线）** | **已落地**：`app/connectors/alimama_direct.py` + `scripts/fetch_promo_direct.sh`，接入 run_sync('alimama_direct')；对数验证与导出逐日一致 | 日常直连拉数；Chrome 关闭/登录态失效时降级 `scripts/export_promo_report.sh` |
| 体验分逐月趋势 | **cookie 直读 + mtop 趋势接口（2026-11-17 更新）** | `storeIndicators` 一次返回当期与区间每日 4 项分数，结构为 `dataSource.list[]` | 日常只用 `fetch_experience_direct.sh`；接口故障时页面只读最新分，不再 hover |
| 千牛订单/退款列表 | **订单/退款直连均已上线（2026-11-04）** | 订单仅新单补详情；退款 `refund_direct.py` 创建→轮询→下载→导入全链实测通过 | 日常直连；登录失效/人机校验时停止并降级各自 AutoGLM 脚本 |
| 淘宝订单 API | TOP 开放平台 | 待软件著作权（docs/04a；2026-11-04 核实：自用应用创建**不需要**软著，但「订单信息查询」类目资质要软著） | 尽早启动软著申请（周期 1-2 月，建议现在就办，与 XHR 方案并行不冲突） |
| 万相台消耗 API | TOP universalbp | 同上（代码就绪） | 同上 |
| 千牛已卖出列表 | 页面 XHR | 并入上方「千牛订单/退款列表」项 | 同上 |

已捕获端点（格式：`方法 URL?参数 → 响应结构`，抓到一个追加一行）：

- 聚水潭身份 `POST https://api.erp321.com/erp/webapi/UserApi/Passport/GetUserInfo`，body `{data:{}}` → `data.{coId,uid,companyName,userName}`；授权店铺 `POST /ItemApi/CompanyInfo/GetShops`，body `{data:{isFilterBindUser:false,isIncludeVirtual:false}}` → `data[]` 含 `shop_id/shop_name/shop_site/is_authorized`。
- 聚水潭商品资料 `POST https://apiweb.erp321.com/webapi/ItemApi/ItemSku/GetPageListV2?__from=web_component&owner_co_id=<公司ID>&authorize_co_id=<公司ID>`，body `{ip:"",uid,coid,page:{currentPage,pageSize:200,pageAction:1},data:{sku_type:1,queryFlds:[sku_id,i_id,name,properties_value,enabled,pic],orderBy:""}}` → `data[]` 每行一个 SKU，`page.pages` 可为 0、`count` 可为 -1，因此按返回不足一页收口。此接口的汇总数量字段不用于看板。
- 聚水潭分仓库存 `POST https://apiweb.erp321.com/webapi/ItemApi/ItemSku/GetPageListV2?wms_warhouse_co_id=2147483647&__from=web_component`，body 同上，`queryFlds=[wms_co_name,qty,order_lock,min_qty,max_qty,min_day,max_day,pick_lock,in_qty,return_qty,defective_qty,purchase_qty,fix_purchase_qty,allocate_qty,sale_refund_qty,orderable,qty_modified,purchase_waitconfirm_qty,sku_id,wms_co_id,virtual_qty]` → `data[]` 每行一个 `sku_id+wms_co_id`，含 `wms_co_name` 与各分仓数量；单商品查询可加 `data.sku_id="@@<商品编码>"`。2026-11-25 实测与「查看分仓/三方仓库存」弹窗两仓 0 完全一致。
- 万相台 `POST https://one.alimama.com/member/checkAccess.json?bizCode=universalBP`（body 同参）→ `data.accessInfo.csrfId`（后续接口的 csrf 凭证）；headers 须带 `X-XSRF-TOKEN`（取 cookie XSRF-TOKEN）、`Origin/Sec-Fetch-Site: same-origin`
- 万相台 `POST https://one.alimama.com/report/chargeSum.json?bizCode=universalBP&csrfId=<csrf>`，body `{fromRealTime:false, source:"baseReport", startTime/endTime:"YYYY-MM-DD", queryDomains:["scene"], queryFieldIn:["adPv","click","charge","ctr","ecpc","alipayInshopAmt","alipayInshopNum","cvr"], rptType:"account", splitType:"day", effectEqual:15, unifyType:"zhai"}` → 分场景×分日的消耗/点击/成交序列（promo_daily 一请求全覆盖，场景级明细比现导出更细）
- 万相台 `POST https://one.alimama.com/report/query.json?bizCode=<scene>`，body 类似，`queryDomains` 支持 `campaign/adgroup/keyword` → 计划/单元/关键词级报表；`?bizCode=` 在 URL 上才生效（body 里的不生效）
- 万相台 `POST /campaign/horizontal/findPage.json`、`/adgroup/horizontal/findPage.json?bizCode=` → 在投计划/单元分页
- 万相台 `POST /report/query.json?bizCode=<场景码>`，body `{bizCode:"universalBP", source:"baseReport", from:"pcBaseReport", rptType:"account", queryDomains:["date"], queryFieldIn:["charge","click","adPv"...], startTime/endTime:"YYYY-MM-DD", splitType:"day", effectEqual:15, pageSize:100, pageNo:1, unifyType:"zhai"}` → `data.list[]` 每行一天：`thedate/charge/adPv/click`，`data.totalData[0]` 合计；场景码 onebpSite=全站推广/onebpSearch=关键词/onebpDisplay=人群推广。**已实测（2026-11-04）：数值与库内导出数据逐日一致**。⚠️ URL ?bizCode 与 params bizCode=universalBP 同发时场景过滤不生效（返回全量）——做主数（日总）无碍；要场景×日矩阵改用「单日窗口 chargeSum」逐日拉（其响应键 totalCharge/onebpSiteCharge/displayCharge/… 即场景分列）
- 万相台首页今日账户合计（2026-11-13 实测上线）：同上 `/report/query.json`，但 `fromRealTime:true`、起止日均今天、URL `bizCode=universalBP` → `data.totalData[0].charge` 为页面「账户整体」花费，`data.list[]` 为分时行；必须取 totalData，不对分时浮点数求和。首页注明不含超级直播全站推广、超级直播券、短直联动。
- mtop 网关（千牛/淘宝系 H5 通用，**2026-11-04 本地直调验证通过**）：`GET https://h5api.m.taobao.com/h5/<api>/<v>/?jsv=2.6.1&appKey=12574478&t=<毫秒>&sign=<md5(token&t&appKey&dataJSON)>&api=<api>&v=<v>&type=originaljson&dataType=json&data=<urlencoded JSON>`；token=cookie `_m_h5_tk` 下划线前段（h5api.m.taobao.com 域优先、.taobao.com 域兜底）；请求须带 Referer（对应页面 URL）；签名失败网关会 Set-Cookie 新 token，换发重签重发一次即过
- 千牛订单列表 `POST https://trade.taobao.com/trade/itemlist/asyncSold.htm`（**2026-11-04 已上线** `app/connectors/qn_orders_direct.py`，非 mtop、传统 form POST 返 JSON），body：`event_submit_do_query=1&_input_charset=utf8&isQnNew=true&isHideNick=true&action=itemlist/SoldQueryAction&pageNum=<N>&orderStatus=&rateStatus=&queryMore=false` + 时间筛选 `payDateBegin/payDateEnd`（付款时间，毫秒时间戳）或 `dateBegin/dateEnd`（创建时间）→ `mainOrders[]`：`id`(tid)/`orderInfo.createTime`/`payInfo.actualFee`(主单实付)/`buyer.nick/encodeNick/phoneNum/encodeId`(open_uid)/`statusInfo.text`(状态文案)/`subOrders[]`：`idStr`(oid)/`quantity`/`priceInfo.realTotal`(子单实付)/`itemInfo.title`/`itemInfo.skuText`(规格)/`itemInfo.extra`(含**商家编码**)/子单`operations[].text`(退款状态文案)；`page.totalNumber/totalPage`；**pageSize 固定 15 不可调**，全量需翻页。**列表不含付款时间/邮费/优惠/地址/备注**，由详情补——
- 千牛订单详情 `GET https://trade.taobao.com/detail/orderDetailQianNiu.htm?bizOrderId=<tid>&isQnNew=true`：`mainOrder.orderInfo.lines[].content[].value`(namevalue：订单编号/支付宝交易号/**付款时间**/成交时间/支付方式)、`tabs[0].content.address`(收货地址文本，正则取省市区)、`tabs[*].content.logisticsName/logisticsNum`(**发货物流公司/运单号**，2026-11-06 实测；公司为空时运单号 `SF` 前缀可辅助识别顺丰；待收货订单也可能两项均空，须列待核实，不能默认顺丰)、`soldDetailPriceModule[].onClick.main.params.priceBlockList`(结构化金额：postFee 运费/负数项=优惠)、`detailExtra.sellerMemoInfo`(卖家备注)；多批次另有 `packageInfos.list[]`（`outLogisticsId/invoiceNo/companyName/consignTime/details[].snapUrl`，2026-11-29 实测一次返回全部批次）；单包裹用 `mainOrder.subOrders[].tradeStatus` 判断各子订单是否待确认收货；实测与导出文件字段对齐。**2026-11-17 实测部分待发货单只返回 `needJumpOld:true`**：单日付款窗口且当天创建时用列表成交时间兜底，其余缺付款时间必须报错，不得静默跳过。**2026-11-29 补充**：已发货旧单也可能只有 `needJumpOld` 而无 `mainOrder.tradeStatus`，发货巡检逐单确认时以付款日列表 `statusInfo.text` 兜底。
- 千牛退款列表/创建导出 `POST mtop.alibaba.refundface2.disputeservice.qianniu.pc.disputelistv2`（**2026-11-04 全链路已落地** `refund_direct.py`）：data=`{"params":<JSON字符串>}`；params 含申请时间毫秒 `applyDatetimePickerStartTime/EndTime`、`refundStatusSelect=json.dumps(["-9999"])`（全部；`-1`=进行中）、`exportType:"1"`、`exportRemember:"true"`、`btnId:"SELLER_EXPORT_DISPUTE_LIST_NEW"`。数组类型或缺导出参数会退化成普通列表查询；遇 FAIL_SYS_USER_VALIDATE 停止并用 UI 兜底。2026-11-05 核对五组字段全选共 53 列，UI 与 AJAX 文件列名/列序一致；「判决角色」导入映射为 `judgment_role`。
- 千牛退款导出任务 `mtop.alibaba.refundface2.qianniu.export.list`（data=`{type:"online",operate:"getList",pageNum:1,pageSize:10}`）→ `pageShowDataList[]`：`exportId/exportCount/startCreatedTime/endCreatedTime/status/filePath/gmtCreate`。**exportId 不保证递增**，按 `gmtCreate`+起止日期认本次任务；两次导出至少间隔 5 分钟。348 条创建→轮询→下载→导入实测 1.94 秒；2026-11-05 普通网络错误后重试 352 条约 25 秒。
- 体验分报告页 `mtop.com.taobao.voc.tmall.report.render`（componentId=TB_REPORT_QIANNIU_PAGE_INIT 页面初始化；2026-11-04 直调 SUCCESS，返回 dataSource 元信息；首屏 render 未含逐日序列）
- 体验分趋势 `mtop.alibaba.front.store.index`（**2026-11-17 更新** `app/connectors/experience_direct.py` + `scripts/fetch_experience_direct.sh`）：componentId=storeIndicators，gray=true，data.params={"startDate":"YYYYMMDD","endDate":"YYYYMMDD","version":"v3"} → `dataSource.list[]` 按 code 分 nps/newGoods/newLogistics/newServices，各系列 `intervalValueList[]` 含每日 `date/performance`；一次请求返回当期及整段区间。旧 `mtop.alibaba.tmall.front.store.index` 本店仅返回 `-` 占位符，不再使用。
- 官方寄件首屏 `GET mtop.alibaba.fulfillment.printorder.pc.homepage.render`（data={source:"CONSIGN_DONE",channel:""}）→ 首屏 20 行及 `pcFormDisplayDto/quickFilterList`；后续 `POST mtop.alibaba.fulfillment.consign.order.list` 携带完整筛选与显示配置翻页。订单号=`orderIdInfo.mainBizOrderId`，费用=`deliveryInfo.deliveryFee`（分），运单=`deliveryInfo.mailNo`；2026-11-17 实测 15 页 287 笔，raw 全保留。**2026-11-18 起本店完整数据改用下方 `delivery.page`，此旧链仅留历史参考。**
- 官方寄件完整数据 `POST mtop.alibaba.fulfillment.delivery.page`（2026-11-18 实测）：携带完整显示配置，`pageSize=100` 可用；响应 `list[]` 的订单号=`orderInfo.bizOrderId[0]`、费用=`feeDetail.actualTotalPrice`（次选 `expressInfo.fee`，均为分）、运单/公司=`expressInfo.mailNo/cpName`；`totalPage` 实为总记录数，按累计行数收口。322 笔 4 页约 8 秒。
- 物流报告 `mtop.sdx.nps.home.indexSummary`（2026-11-13 已上线）：data=`{updateDate:"YYYYMMDD",version:"v3"}` → `data.mainIndexInfoList[].subIndexInfoList[]`；`slr_sign` 含到货时长、分数、签收单量、考核周期和分档，`slr_got_48h` 含揽收及时率。
- 物流付款日趋势 `mtop.sdx.nps.home.indexTrend`：data=`{startDate,endDate,kpiName:"物流到货时长",kpiType:"slr_sign",dateType:"1d",version:"v3"}` → `data.data.x/y1/y2/y3/y4` 分别为付款日、签收单量、本店小时、行业均值、行业优秀；`"-"` 表示当日无有效均值。
- 物流诊断明细 `mtop.alibaba.tmalllogistic.diagnosis`：data=`{componentId:"tmallDiagnosisDetail",params:<JSON字符串>}`；params 含报告日起止、`data_type:"2"`、`date_type:"30d"`、`kpi_type`、`pageNo/pageSize`（服务端每页最多 20）和 `version:"v3"`。kpi=`ord_sign_new` 返回最慢 100 行（x0 单号/x1 商品/x2 SKU/x3 线路/x4 快递/x5 实际/x6 标准）；`item_sign` 返回商品（x1 销量/x2 销售额/x3 签收量/x4 平均时长/x5 超长量）；`lgt_line_new` 返回线路（x1 快递/x2 标准/x3 单量/x4 占比/x5 平均/x6 异常量/x7 推荐快递）。
- 包裹中心异常 `POST mtop.taobao.logistics.console.seller.exception.data.list`（2026-11-29）：外层 data 含 `listReqStr/reqSource/channelCode`；`listReqStr` 是 JSON 字符串，结构 `{condition:{eventStatusList:["1","2"]},pageSize:20,pageIdx:N,featureMap:{flag:""}}`。注意 `pageSize/pageIdx/featureMap` 与 `condition` 同级，放进 condition 会被忽略并反复返回第一页。响应 `data.data.itemList[]` 含 `id/tradeId/exceptionTypeCode/eventStatusName/payTime/mailNo/subTradeOrderList`，`paging.totalNum` 用于翻页收口。
- 千牛已发货记录 `GET https://wuliu2.taobao.com/user/queryOrderList?pageSize=20&pageIndex=<N>&listType=sendedConfirm&orderType=-1&tradeId=<主订单号>`（2026-11-29 实测）：返回 `success/data/pageIndex/pageSize/total`；每条 `baseInfo.fields` 含批次/订单/履约号，`baseInfo.right` 含发货时间，`logisticsInfos` 含快递和运单，`children[]` 含 `orderGoodsId/orderGoodsAmount/orderGoodsName`。页面内 WebBridge 请求可用，cookie 直连返回 `UNKNOWN_ERROR/系统开小差`。全店查重复发货时省略 `tradeId`，`pageSize=100` 可用，按发货时间倒序翻页，无需逐单请求。
- 订单发货详情 `GET https://wuliu2.taobao.com/user/queryLogisticsDetailByOrderId?tradeId=<主订单号>&seller_id=<卖家ID>&params=v2&raw=1` → `logisticsOrderTabBock.tabViewList[]` 为发货批次，`pkgDetailBlock.packageDetailBlockList[]` 为当前批次；其余批次用 `GET /user/queryLogisticsOrderByOrderId?orderId=<批次key>&raw=1`，响应包在 `data`。包裹商品子订单号取 `orderInfo.goodsList[].goodsDetail[].link` 的 `tradeId`，数量取 `number`；`orderGoodsListVo.orderGoodsId` 是另一套编号，不能匹配公共子订单。**2026-12-01 实测完整轨迹**：每个包裹 `logisticsTraceListVo[]` 含 `time/desc/syncTime`，`logisticsStatus[]` 为备选；偶见 `str` 模板占位，须回退真实 `logisticsStatus`，不得把占位文案入库。
- 千牛售后完整详情 `POST mtop.alibaba.refundface2.disputeservice.qianniu.pc.disputedetail`（2026-12-01 抓包实测）：data=`{"params":<JSON字符串>}`，params=`{disputeId,isQnNew:true,isHideNick:true,subPageGray:"2"}`；`resultData.logisticsInfoVO.buyerReturnGoodsLogisticsDetailInfo` 含 `trackingNum/companyName/options[]`，每个 option 的 `time/process.value` 是完整退货节点。换货等其他物流块同样按 `trackingNum+options` 提取，不能只读 `logisticsInfoContainerVO` 的最新一条摘要。**方向不能只按售后类型判断**：售后详情也含原始发货，`trackingNum` 与退款报表 `ship_tracking_no` 相同必须标为发货，主订单缺运单时也据此补查（见 pitfalls #53）。系统用 WebBridge 打开 `refund-list/detail?disputeId=<退款编号>` 并读取页面自己发出的原始 POST；只接收 `disputedetail/1.0/` 的非 `_____tmd_____` 请求，后续 punish/report/captcha 监测响应不是业务数据。直连和浏览器都可能触发 RGV587，见 pitfalls #52。

## 直连侦察方法论（2026-11-04 跑通的套路）

1. `scripts/chrome_exec.sh <url关键字> <js>` 在带登录态页面执行 JS；**先 `location.reload()` 再枚举**——performance 资源缓冲 250 条上限，旧页面的业务接口早被挤出，reload 后全新 buffer 里全是真接口
2. 枚举 `performance.getEntriesByType('resource')` 过滤 `h5api.m.taobao.com`（mtop）与非静态 XHR；千牛交易列表藏在 `trade.taobao.com/.../async*.htm`（老式接口，非 mtop）
3. **gm.mmstat.com 的 aes 监控日志 URL 里埋着完整 POST body**（页面把请求参数报给埋点），从 performance 里捞 `asyncSold` 能看到全部 form 字段——比猜参数快得多
4. 接口拿到后**本地直调验证**（browser_cookie3 + curl_cffi，mtop 用上述签名配方，千牛订单用 .taobao.com 域 cookie POST trade.taobao.com）——完全不需要浏览器参与

## 直连资产（2026-11-04 研究）

- **开源参考实现**（作者 Rakel，店铺自家数据只读工具，风控实践成熟：请求间随机 1.8~3.5 秒、风控词熔断、写操作白名单拦截）：
  - `github.com/rakei076/alimama-cli`（万相台全端点+cookie 直读+curl_cffi TLS 指纹伪装，MIT）
  - `github.com/rakei076/sycm-cli`（生意参谋同套架构）
  - 其「千牛/达摩盘/竞品评价」模块未开源（私人版），但 core/mtop.py 就是给千牛平台预备的签名基础设施
- **cookie 直读**：macOS 上 `browser-cookie3` 直接解 Chrome cookie（不导出、不改浏览器设置），首次弹一次 Keychain 授权（点「始终允许」后永久免弹）；登录判定=cookie2+unb（.taobao.com 域）
- **本机实测坑**：Chrome「允许 Apple 事件 JavaScript」开关会被 Chrome 更新重置为关（2026-11-04 实测，报错 12）；`defaults write com.google.Chrome AppleScriptEnabled -bool true` 需重启 Chrome 才生效
