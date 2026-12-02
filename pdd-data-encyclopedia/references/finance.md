# 资金货款与多多招财推广

## 资金货款

目标 `pdd_bills`，实现 `app/connectors/pdd_bills_direct.py`：

- 页面：`https://cashier.pinduoduo.com/main/bills?tab=4001&__app_code=113`；已有页面直接复用，不等待按钮或刷新。
- 列表：`POST /templar/api/bill/pagingQueryMallBalanceBillListForMms`，当天范围，`pageSize=100`。
- 汇总：`POST /templar/api/bill/queryBillStatistics`，核对总笔数、收支笔数与收支金额后才写库。
- 调用对账页 `webpackJsonp` 中的请求模块，不在 URL 上重复添加 `__app_code`，不读取或保存请求令牌。
- 范围：当天；0 笔也返回成功并记录覆盖，不再创建空报表。

核心字段：`orderSn/createdAt/amount/classIdDesc/note/billOutBizCode/billOutBizDesc`。金额和时间分别转换为
现有报表格式后调用 `upsert_entries()`，因此与文件导入共用去重键；`amount_fen` 恒正，方向看 `direction`。
返回 `rows/new/updated/range/pages/total/income_fen/expense_fen`，当天 0 笔时各项均为 0。

2026-11-12 实测：11-11 的 33 行重复同步为新增 0、更新 33，收入 108.45 元、支出 191.00 元；11-12 当天 0 笔
也能在约 1 秒确认。财务三源串行约 11.5 秒。手工补导仍走 `POST /settings/import/bills`，原文件留在
`data/imports/bills/`。

## 多多招财推广

目标 `pdd_promo`，实现 `app/connectors/pdd_promo_direct.py`：

- 页面：`https://yingxiao.pinduoduo.com/goods/report/promotion/overView`。
- 接口：`POST /mms-gateway/poseidon/api/report/queryRangeReport`，通过页面 `rspackChunk_N_E` 的报表模块调用。
- 范围：今天盘中数据和最近 7 个完整自然日，共 8 天；更早历史用平台报表手工导入。
- 字段：`dailyReportList[].date/spend.value`、`sumReport.spend.value` 与 `reportLatestUpdateTime`；
  分天合计必须等于区间汇总。

入库为 `promo_daily`，一天一行，`charge_fen` 为当日合计，`raw.source_rows` 保存每日原始指标。
返回 `days/range/total_fen`，同日覆盖更新，不累加。2026-11-12 实测 11-05 至 11-11 共 7 天、709.86 元，
单源约 2.7 秒。2026-11-13 实测当天 55.93 元，报表更新时间为 23:08:07，与「多多招财 → 概况」
（`/mains/promotionOverview`）的今日花费一致；实时看板在今日记录入库后计算销售净利，未入库不按 0 元处理。
手工补导仍走 `POST /settings/import/promo`。2026-11-21 多多招财整站登录态失效曾导致连续 403、实时看板无今日推广费；
重新扫码登录后单源恢复，11-14 至 11-21 共 8 天、688.49 元，当日 74.95 元入库并显示在实时看板。

## 文件兜底与历史记录

订单、资金、推广的文件导入均保留。2026-11-08 至 11-11 的导出旧任务、空报表和入口超时记录保留在 pitfalls
#6/#7/#10/#12；自 2026-11-12 起，三源主流程不再自动点击导出或下载按钮。

## 财务使用边界

- 订单收入、资金流水、推广费是不同来源，不得用其中一个代替另一个。
- 订单侧退款与资金侧退款必须按订单和业务口径去重，不能双计；具体利润逻辑以项目服务和测试为准。
- 不套用天猫支付宝字段、T200P 备注规则或出数时点。拼多多资金备注需单独实测和记录。

## 待研究

推广更多场景字段，以及跨天、无投放和账户概览与分天报表出现差异时的处理；当日盘中能力已于 2026-11-13 实测。
