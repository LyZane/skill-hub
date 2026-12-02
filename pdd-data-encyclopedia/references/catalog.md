# 拼多多数据目录与接口台账

> 查数顺序：本地 `data/ops.db` → 已落地页面接口/结构读取 → 平台文件导出 → UI 兜底。
> 表结构权威来源是 `app/models.py`、`app/customer_service/db.py`、`app/complaints/db.py`；
> 覆盖语义权威来源是 `app/services/freshness.py`。本目录用于快速定位，不替代代码。

## 一、本地已落库数据

### orders（订单主表，一行一单）

`tid`（字符串订单号，唯一）、`status`、`payment_fen`（商家实收口径）、`buyer_payment_fen`、
`post_fee_fen`、`total_fee_fen`、`discount_fen`、`shop_discount_fen`、`platform_discount_fen`、
`payment_discount_fen`、物流公司与单号、商家备注、`created/pay_time/modified/end_time`、
`is_replacement/stat_excluded/raw/fetched_at`。

粒度：订单列表 XHR 近 90 天分页或平台报表批量；按 `tid` 单查。直接同步保留已有商品行标识。
手动运费字段为 `shipping_fee_manual_fen/shipping_fee_manual_at`，优先于平台运费展示，不被同步覆盖。

### shipping_receipts（商家寄件单，一行一寄件单）

`delivery_receipt_sn`（稳定唯一键）、`tid`、`tracking_no`、`logistics_co`、`status/cancelled`、
`predict_price_fen/real_price_fen`、`receipt_time/raw/updated_at`。只汇总未取消且 `real_price_fen`
非空的记录；多个有效包裹合计到订单，预估价不冒充实价。运费独立记录，不重复扣减利润。
2026-11-08 实测：69 个寄件单、63 个有实价、6 个取消，62 笔订单获得平台运费；重跑新增 0、更新 69。

### order_items（订单商品行）

`tid/oid/num_iid/sku_id/outer_sku_id/outer_item_id/title/sku_properties/num/price_fen/payment_fen`；
成本快照与人工纠正 `cost_snapshot_fen/cost_override_fen`；售后 `refund_status/refund_fen/refund_reason/refund_note`。
`outer_sku_id` 是成本匹配关键字段。没有平台子订单号时，`oid` 由订单和商品字段稳定生成。

### bill_entries（资金货款，一行一笔）

`entry_dt/entry_no/payment_order_no/order_sn/biz_type/category_name/memo/counterpart/direction/
amount_fen/balance_fen/category_id/manual_category/dedupe_key/bill_date/raw`。
金额恒正，方向看 `direction`；文件通道当前主要填 `order_sn/entry_dt/biz_type/memo/category_name/
direction/amount_fen/balance_fen/raw`，其他列是否存在以实际报表和映射为准。

### promo_daily（推广，一行一天）

`stat_date`（唯一）、`charge_fen`、`raw`（`source_rows` 与 `by_scenario`）。
报表接口或文件行按日汇总，最新范围以同步/导入返回的 `range` 为准；分天合计与区间汇总一致才入库。

### refund_orders（售后单，一行一售后编号）

`refund_id/tid/outer_sku_id/num_iid/sku_properties/item_title/refund_status/goods_status/
after_sale_type/biz_scope/return_tracking_no/return_logistics_co/buyer_return_time/apply_time/
finish_time/refund_amount_fen/partial_full/reason/seller_note/raw/updated_at`。
按 `refund_id` 幂等；可回填订单商品行退款原因、备注和成功退款额。

### experience_score_daily（服务体验，一行一天）

`stat_date/score/item_score/logistics_score/service_score/raw/updated_at`。
自动通道当前只写主分；子分可经手工文本或 JSON 补入。

### 客服与客诉域

- `conversations`：`conv_id/nick/idx/msg_count/first_ts/last_ts/created_at/updated_at`。
- `messages`：`conversation_id/date/time/sender/staff/text/imgs/videos/links`；有 FTS5 中文检索。
- `reviews`：`rate_id/rate_date/content/append_id/append_content/append_reply/sentiment/product/
  item_id/order_no/buyer_nick/seller_reply/has_pics/scraped_at/pics`。
- `platform_complaints`：`case_key/tab/order_no/buyer_nick/reason/status/compensate/case_date/
  product/sku/item_id/detail_url/express/raw/scraped_at`；拼多多当前 `tab=workorder`。
- `complaint_cases`：客诉人工复核与来源关联；同步不得覆盖人工已处置结论。
- `analyses/findings/review_state/review_scan/complaint_scan` 属于分析或复核，不是原始平台数据。

### 成本与运维域

`skus/sku_aliases/sku_fallbacks/sku_cost_history` 管理成本；`fee_categories/expenses/
replacement_orders` 管理费用和补单。`sync_runs` 记录每次同步/导入的 `source/status/message/stats/
started_at/finished_at`；`kv` 保存覆盖日期等元数据。

覆盖键：`wm_orders/wm_shipping/pdd_bills_last_date/promo_last_date/experience_last_date/wm_refunds/
wm_customer_chats/wm_customer_reviews/wm_platform_complaints`。`get_watermark()` 也会结合表内最大日期，
所以“最大日期很新”仍不证明中间没有缺口。运费水位表示最近一次成功读取已寄件列表的日期。

## 二、平台入口与已落地通道

| 数据 | 平台入口 | 当前通道 | 代码 |
|------|----------|----------|------|
| 订单 | 订单查询 | 页面内 XHR 近 90 天分页直读 | `pdd_orders_direct.py` |
| 商家寄件运费 | 商家寄件 → 已寄件 | 页面内 AJAX 分页 | `pdd_shipping_direct.py` |
| 资金 | 对账中心 → 货款明细 | 页面内 XHR 当天分页 + 汇总校验 | `pdd_bills_direct.py` |
| 推广 | 多多招财 → 商品推广总览 / 概况 | 页面报表模块读取今天盘中数据和最近 7 个完整自然日 | `pdd_promo_direct.py` |
| 售后 | 售后工作台 → 报表导出 | 页面内 AJAX 创建/查询/下载 + 导入 | `pdd_refunds_direct.py` |
| 体验分 | 售后工作台消费者服务体验分 | 页面文本结构读取 | `pdd_experience_direct.py` |
| 聊天 | 多多客服 → 聊天记录 | DOM 逐会话、逐页读取 | `pdd_chats_direct.py` |
| 评价 | 评价管理 | 页面翻页 + 网络响应捕获 | `pdd_reviews_direct.py` |
| 工单 | 工单管理 | 页面内 AJAX 分页 | `pdd_platform_direct.py` |

## 三、已捕获接口（仅脱敏结构）

### 订单列表（当前主路）

- `POST /mangkhut/mms/recentOrderList`
  - 参数：`orderType=0/afterSaleType=0/groupStartTime/groupEndTime`（秒，近 90 天）、
    `pageNumber/pageSize=50/hideRegionBlackDelayShipping=false`。
  - 响应：`totalItemNum/pageItems[]`；行含 `order_sn/order_time/order_status_str/order_amount/
    goods_amount/goods_price/goods_number/goods_id/goods_name/spec/out_sku_sn/out_goods_sn/
    merchant_discount/platform_discount/duoduo_pay_discount/shipping_amount/tracking_number`。
  - `order_amount` 为买家实付；商家实收加回 `platform_discount`，不额外加 `duoduo_pay_discount`。
  - 2026-11-12 实测 644 单 13 页，重跑新增 0；与 634 笔旧报表金额对账零差异。

### 资金货款（当前主路）

- `POST /templar/api/bill/pagingQueryMallBalanceBillListForMms`
  - 参数：`inclusiveBeginTime/exclusiveEndTime`（秒，当天）、`pageNum/pageSize=100`、
    `classList/signTypeList/orderSn`；`__app_code` 由页面请求模块自动添加。
  - 响应：`result.total/billList[]`；行含 `orderSn/createdAt/amount/classIdDesc/note/
    billOutBizCode/billOutBizDesc`，金额为整数分，时间为秒。
- `POST /templar/api/bill/queryBillStatistics`
  - 响应：`result.totalNumber/incomeNumber/outcomeNumber/incomeAmount/outcomeAmount`。
  - 写库前必须核对列表与汇总；2026-11-12 实测 33 行幂等及次日 0 行空结果。

### 多多招财分天报表（当前主路）

- `POST /mms-gateway/poseidon/api/report/queryRangeReport`
  - 通过页面 `rspackChunk_N_E` 的报表模块调用，不手工读取或保存 `crawlerInfo`。
  - 参数：`startDate/endDate/reportPromotionType=9/blockTypes=[5]/queryDimensionType=0`；
    当前范围为今天和最近 7 个完整自然日，店铺 ID 由页面模块补充。
  - 响应：`dailyReportList[].date/spend.value`、`sumReport.spend.value` 与 `reportLatestUpdateTime`；
    分天与汇总必须对平。
  - 2026-11-12 实测 11-05 至 11-11 共 7 天，合计 709.86 元；2026-11-13 实测当天 55.93 元，
    更新时间为 23:08:07，与推广概况页一致。

### 多多招财账户概况（已观测，交叉核对用）

- `POST /mms-gateway/reinhardt/invoice/getAdvertiserDailyCosts`
  - 概况页 `/mains/promotionOverview` 自身请求；参数为 `beginDate/endDate`，签名信息由页面模块处理。
  - 响应：`result[].date/dailyCostForHttp.value`，`date` 含该天数据更新时间，金额单位为元。
  - 2026-11-13 实测返回昨天和今天两条，今日花费与 `queryRangeReport` 一致；生产主路仍使用分天报表，
    不直接重放缺少页面请求上下文的普通 `fetch`。

### 订单导出任务（已研究，不再作为日常主路）

- `POST /mars/shop/recentOrders/export/task/add`：创建近 90 天对账报表；实测出现频控和长时间不返回。
- `POST /mars/shop/orders/export/task/list`：`pageNumber/pageSize/exportType=0`，返回任务状态。
- `POST /mars/shop/orders/export/task/getUrl`：`jobId`，返回临时文件地址；敏感地址不入文档。
- 2026-11-12 起由订单列表直读取代；手工导出仅作补历史或异常兜底。

### 商家寄件已寄件列表

- `POST /express_wbfrontend/online_delivery/receipt/list/delivery`
  - 参数：`page/size=100/newVersionFlag=1/simpleChannelType=0`。
  - 响应：`success/errorMsg/result.pageNo/pageSize/totalCount/resultList[]`。
  - 行字段：`deliveryReceiptSn/orderSn/trackingNumber/shipName/showStatusDesc/status/cancelFlag/
    predictPrice/realPrice/receiptTime`；实价和预估价均为整数分，寄件时间为毫秒时间戳。
  - 2026-11-08 已落地并真实验证；取消单不汇总实价，手动运费独立优先，不重复扣利润。

### 售后报表

- `POST /mercury/mms/afterSales/applyExcelReport`
  - 参数：`pageSize/pageNumber/mallRemarkStatus/mallRemarkTag/startCreatedTime/endCreatedTime`；
    当前时间戳为秒，范围近 90 天。
  - 响应：读取 `success/errorMsg`；频控文案含“5分钟以上”。
- `POST /mercury/mms/afterSales/queryExcelExportList`
  - 响应：`result[]`，当前读取 `id/status/applyTime`；`status=2` 完成。
- `POST /mercury/mms/afterSales/queryExcelReportUrl`
  - 参数：`id`；响应 `result` 为下载地址。地址不写入公开文档。

### 买家评价

- `/saturn/reviews/list`（页面自身请求，当前仅捕获响应）
  - 响应：`success/errorMsg/result.data[]/result.totalRows|totalNum`。
  - 行字段：`reviewId/createTime/descScore/comment/appendReview/pictures/video/goodsName/goodsId/
    orderSn/name/reply`。请求分页参数尚未在连接器中直接重放，需抓包后再记录。

### 平台工单

- `POST /strickland/sop/mms/todoList`
  - 参数：`serviceStatus=[]`、`problemType=[None]`、`createStartTime/createEndTime`（秒）、
    `pageNum/pageSize=100`。
  - 响应：`success/errorMsg/result.dataList[]/result.total`；行含 `instanceId/orderSn/problemTitle/
    status/createdAt/goodsName`。

## 四、直连研究台账

| 目标 | 状态（2026-11-13 更新） | 下一步 |
|------|--------------------------|--------|
| 订单列表/详情 | **列表 XHR 已落地并实测** | 关注多商品订单与字段变化；历史大缺口仍比较文件导出 |
| 商家寄件运费 | **页面内 AJAX 已落地并实测** | 日常只读同步；关注实价后补、取消与多包裹边界 |
| 资金货款 | **分页与汇总 XHR 已落地并实测** | 关注跨天补录与分页期间新增流水的校验策略 |
| 推广分天 | **今天盘中 + 最近 7 个完整自然日已落地并实测** | 关注跨天、零投放与更多场景字段 |
| 售后报表 | **页面内 AJAX 已落地** | 实测更长窗口、频控与任务识别边界 |
| 体验分趋势/子分 | 未落地；当前只读主分 | 抓趋势接口；核对统计日与分制 |
| 聊天列表/消息 | 未落地；当前 DOM | 抓会话与消息接口、历史保留范围、媒体字段 |
| 评价列表 | **响应捕获已落地，直接重放未落地** | 记录请求分页参数后再做小窗重放 |
| 平台工单 | **页面内 AJAX 已落地** | 补状态详情与更长时间范围（如平台支持） |
| 违规/赔付 | 未接入 | 先确认平台入口和独立接口，不用工单数据冒充 |

## 五、记录规范

抓到新端点追加到第三节和台账：实测日期、方法、相对 URL、必要参数、响应结构、分页/时间单位、
证据位置与 fallback。Cookie、令牌、签名、完整下载地址、客户资料一律不得写入；只保留 `<占位符>`。
