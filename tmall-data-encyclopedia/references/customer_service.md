# 客服聊天、评价与平台投诉数据

这些数据已并入主系统 `data/ops.db`，采集代码在 `app/connectors/`，业务规则在
`app/customer_service/`。所有来源优先 WebBridge 页面内 AJAX；WebBridge 不可达才降级 CDP。

## 聊天记录

- 页面：`https://market.m.taobao.com/app/qn/im-history-search/index.html?#/`。
- 会话列表：页面内 `lib.mtop` 调 `mtop.taobao.wireless.amp2.paas.conversation.list`，
  data=`{selfWwNick:null,targetWwNick:null,beginDate:"YYYYMMDD",endDate:"YYYYMMDD"}`；
  按 5 天窗口分段，`result[]` 含昵称、`cid.appCid`、`userID.appUid`、创建/修改毫秒时间。
- 消息：`mtop.taobao.wireless.amp2.im.paas.message.list`，data 含 `userNick/cid/userId/cursor/
  forward:true/count:100/needRecalledContent:true`；响应 `data.userMessages/hasMore/nextCursor`。
- 映射：文本取 `content.text`；`contentType=101` 且有 `fileId` 且 URL 为图片才进 imgs；
  视频进 videos，语音/网页不支持内容使用统一降级文案。发送者取 `extMap.sender_nick` 去
  `cntaobao` 前缀，以店主昵称前缀判断 staff。
- 增量起点=上次截止日当天；会话按 `昵称|首条消息日期时间` 合并，消息按内容键去重。
  平台仅保留近 3 个月，全量起点最多 89 天前。空日查询也会推进增量起点，平台延迟补出的会话
  可能被跳过；必须同时核对实际消息末日，落后时从最后有消息的日期重叠补采（pitfalls #30）。
- 标准命令：`.venv/bin/python -m app.customer_service run --no-analysis`；LLM 不在采集内自动运行。
  成功判据是 `DONE` 回执 `error=0` 且实际消息末日符合预期；单会话失败仍可能退出 0 并推进查询范围，
  必须按日志定位后用相同范围单独补采（pitfalls #46）。

## 买家评价

- 页面：千牛「评价管理」。主路径页面内 `lib.mtop` 调
  `mtop.rm.sellercenter.list.data.pc`，`data.jsonBody={pageType,pagination:{current,pageSize}}` 翻页。
- 响应主评/追评合并，主评 feedId 为 `rate_id`；保留 `rate_date/content/append_content/
  sentiment/product/item_id/order_no/buyer_nick/seller_reply/append_reply`。
- `mediaList[].thumbnail` 是原图 URL；DOM 懒加载占位图不能作为图片源。媒体总数含视频，
  `pics` 只存图片。评价变化以内容+追评+情感+回复的指纹决定差评重扫。
- 标准命令：`.venv/bin/python -m app.customer_service complaints fetch-reviews`。

## 平台投诉

页面：千牛「投诉管理 → 我被投诉」。四类记录直接入库并生成待确认客诉，不经过 LLM：

- 物流：`mtop.alibaba.rdc.logistics.complain.queryMerchantComplainList`，
  `{currentPageNo,pageSize:50}`，响应 `data.pageData/rowCount`。
- 工商调解：`mtop.cco.rdc.bpass.general.mediate.seller.search`，
  `{currentPage,pageSize:50}`，响应 `data.resultData.data/totalNumber`。
- 权利人：`mtop.security.asipserviceplus.transfernotice.queryList`（GET），响应 `data.data`。
- 违约：`rights.taobao.com/complaint/sellerList.htm` 同域 fetch 翻页，提取内嵌 `disputeData`，
  分页数据在 `resultData.data.listPaginationBlock_1`。

标准命令：`.venv/bin/python -m app.customer_service complaints fetch-platform`。

## 客诉订单补数

执行与验收统一按 [客诉订单关联与字段补全 SOP](complaint_orders.md)，不要另用昵称搜单或另起流程。

客诉先读公共 `orders/order_items`；已匹配订单不访问浏览器。缺单/缺发货物流时才由公共订单
服务调用 `connectors/order_detail.py`，CDP 单连接逐单打开千牛订单详情，解析商家编码、成交时间、
物流公司、运单号。订单字段回写公共订单，客诉只保存业务历史/人工补充。
