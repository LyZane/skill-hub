# 订单明细

## 主路径

目标 `pdd_orders`，实现 `app/connectors/pdd_orders_direct.py`：

1. 打开 `https://mms.pinduoduo.com/orders/list?tab=0`，复用页面 `__mms.fetch.post`，不点击菜单或弹窗。
2. `POST /mangkhut/mms/recentOrderList`，范围近 90 天，`pageSize=50` 顺序翻页。
3. 核对 `totalItemNum`、实际行数和订单号唯一性，调用公共 `upsert_trade()` 写入 `orders/order_items`。
4. 返回 `fetched/new/updated/rows/pages/total`，覆盖日期取订单 `order_time` 最大值。

2026-11-12 实测：644 个订单、13 页约 8 秒，首轮新增 10、更新 634，重跑新增 0、更新 644。与 12:05 对账报表
逐字段比较 634 笔重叠订单，订单和商品行金额差异均为 0；完整测试 225 项通过。财务三源串行约 11.5 秒。

**金额口径**：接口 `order_amount` 是买家实付；商家实收为 `order_amount + platform_discount`，不要再加
`duoduo_pay_discount`。买家实付仍为 `order_amount + shipping_amount`。曾发现 30 笔商家实收差异，全部由漏加平台
优惠造成，修正后 634 笔全部对平。

已有订单商品行按商品和规格匹配，保留原 `oid/sku_id`；接口缺商家编码时保留已有值。文件导入与直接同步都使用
公共订单写库入口，不另建订单表。

## 文件兜底与历史记录

补更早历史或页面接口失效时，使用「设置 → 报表导入」上传订单对账报表。手工导出两次至少间隔 5 分钟；
导出历史必须核对顶部任务时间和区间，不得下载末条旧任务。2026-11-08 至 11-11 的浮层、旧报表和点击失败记录
保留在 pitfalls #7/#9/#12/#14；自 2026-11-12 起，主流程不再经过这些 UI 步骤。

## 文件格式与字段

支持 CSV/XLSX/ZIP。导入器：`app/connectors/order_import.py`，当前核心别名包括：

- 标识：订单号/订单编号、商品 ID、样式 ID、商家编码（规格/商品维度）。
- 商品：商品标题、规格、数量。
- 金额：商品总价、邮费、店铺/平台/多多支付优惠、用户实付、商家实收。
- 状态与时间：订单状态、售后/退款状态、成交/付款时间、发货时间、确认收货时间。
- 履约：快递单号、快递公司、商家备注。

同一订单多行按 `tid` 合并；平台没有子订单号时，用订单与商品字段生成稳定 `oid`。金额以“商家实收”
写入整单及商品行收入口径，买家实付单独保留。订单号始终为字符串。

## 入库与验收

- 主表 `orders`，商品行 `order_items`；这是全系统唯一订单事实源。
- 直接同步返回 `fetched/rows/new/updated/pages/total`，覆盖日期取接口订单成交时间最大值。
- 重复同步按订单更新，不重复累计；成本快照、人工成本纠正与剔除统计标记不得被普通同步覆盖。
- 手工文件导入时，原文件保存到 `data/imports/orders/`，并写入 `sync_runs(source='import_orders')`。

手工补导：

```bash
curl -F "file=@<订单报表路径>" http://127.0.0.1:8001/settings/import/orders
```

应看到“订单导入完成：N 笔（新增 / 更新）”，再查订单覆盖和库内记录。

## 缺单排查顺序

1. 查本次 `sync_runs` 是否成功、文件日期范围是否覆盖目标订单。
2. 按字符串完整订单号查 `orders.tid`，不要转数值或只用模糊前缀。
3. 核对平台筛选时间类型、页面时区与导出区间；不要把售后申请时间当订单成交时间。
4. 售后未匹配先看 `refund_orders.raw` 的订单和商品字段，再判断订单是否确实缺失。
5. 仍未定位时记录订单号脱敏样本、报表日期和回执，回写踩坑记录；不要盲目全量重拉。

## 商家寄件运费与手动录入

目标 `pdd_shipping`（功能目标 `shipping`），实现 `app/connectors/pdd_shipping_direct.py`；
`run_sync('orders')` 会依次同步订单与运费，也可只同步运费。

- 页面：`https://mms.pinduoduo.com/express/expressOnlineNew?from=orignal&tab=1`。
- 接口：`POST /express_wbfrontend/online_delivery/receipt/list/delivery`，参数
  `page/size=100/newVersionFlag=1/simpleChannelType=0`，按 `totalCount` 翻页。
- 取 `deliveryReceiptSn/orderSn/trackingNumber/shipName/showStatusDesc/cancelFlag/status/
  predictPrice/realPrice/receiptTime`。实际运费只用 `realPrice`；待取件的预估价不写入实价，
  `cancelFlag=true` 或状态 99 的寄件单不汇总。
- `shipping_receipts` 按寄件单号幂等；多个有效寄件单的实际运费合计到订单。未匹配订单保留寄件记录，
  待订单日后导入即可关联。
- 订单详情可填写手动运费；`shipping_fee_manual_fen` 优先展示，清除后恢复平台值，平台同步不覆盖手动值。
- 运费只作独立记录。SKU 成本仍为含运费口径，订单快递费不再重复扣减利润。

2026-11-08 实测：69 个寄件单，68 个匹配订单、1 个手工单待匹配，63 个有实价、6 个取消；
重跑新增 0、更新 69。抽查订单实价 2.67 元，手动保存同值并恢复平台均通过。

## 待研究

订单列表/详情的页面内只读接口、分页大小、时间筛选参数与历史范围。抓到后端点登记 `catalog.md`，
小缺口可优先接口，大缺口仍比较批量导出成本。
