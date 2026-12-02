# 售后退款与服务体验分

## 售后退款

目标 `pdd_refunds`，实现 `app/connectors/pdd_refunds_direct.py`。主路已是页面内接口批量报表，
不是逐条 UI 翻页：

1. 打开售后工作台 `https://mms.pinduoduo.com/aftersales/aftersale_list`。
2. `POST /mercury/mms/afterSales/applyExcelReport` 创建近 90 天报表，参数含创建时间秒级时间戳。
3. `POST /mercury/mms/afterSales/queryExcelExportList` 轮询任务；`status=2` 为完成。
4. `POST /mercury/mms/afterSales/queryExcelReportUrl` 取下载地址，下载 XLSX 并导入。

两次导出至少间隔 5 分钟。接口返回“5分钟以上”时，代码会检查最近已完成任务，但仍需核对任务时间、
范围和数据覆盖，不能把旧报表当成本次新数据。任务 ID 会写入返回统计。

### 文件与入库

导入器 `app/connectors/refund_import.py`，核心字段包括：售后编号、订单编号、交易金额、售后状态、
退款类型、退款金额、订单/货物状态、商品 ID、SKU 信息、商家编码、申请/同意退款时间、退款原因、
商家备注、退货物流、平台介入等。

- `refund_orders` 按 `refund_id` 幂等更新，`raw` 保留原始报表列。
- 匹配订单行优先商家编码，再商品 ID + SKU；只有单行订单才可宽松匹配。
- 可回填 `order_items.refund_reason/refund_note/refund_fen`，成功售后会重算相关订单行退款额。
- 返回 `rows/saved/filled/notes/no_reason/unmatched/unmatched_tids/task_id`。
- 覆盖日期取申请时间与完结时间的最大值；未匹配不等于报表导入失败，要逐单判断。

补导：`curl -F "file=@<售后报表路径>" http://127.0.0.1:8001/settings/import/refund`。
端点是单数 `refund`；原文件留在 `data/imports/refunds/`。

## 服务体验分

目标 `pdd_experience`，实现 `app/connectors/pdd_experience_direct.py`：

- 从售后工作台文本读取“统计时间：YYYY-MM-DD”和“消费者服务体验分 X / 5.0”。
- 当前只自动保存页面统计日的主分；不自动抓历史趋势和商品/物流/服务子分。
- 入库 `experience_score_daily`，同日覆盖；返回 `days/latest_date/latest_score/source`。

手工兜底支持一行一天：

```text
2026-11-01 4.86
2026-11-02 4.87 4.90 4.80 4.85
```

也可导入 JSON `{"days":[{"date","score","item","logistics","service"}]}`。子分“有才覆盖”，
只补主分不会抹掉已有子分。设置页端点为 `POST /settings/import/experience`，字段名 `payload`。

## 验收与边界

- 页面统计日必须和入库日期一致；不要自行假定固定 T-1 或 0~100 分制。
- 售后分析需要订单 + 售后两源，使用 `run_sync('aftersales')`，不要只拉退款后断言商品维度完整。
- 待研究：售后更长时间窗、体验分趋势与子分接口、违规/赔付独立来源。实测后更新 `catalog.md`。
