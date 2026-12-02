# 客服聊天、买家评价与平台工单

三类数据与订单共享 `data/ops.db`，订单始终复用 `orders/order_items`。原始采集不调用 LLM；
聊天、评价和报告含客户信息，不进入公开仓库或测试夹具。

## 客服聊天

目标 `pdd_chats`，实现 `app/connectors/pdd_chats_direct.py`；也可运行：

```bash
.venv/bin/python -m app.customer_service run --no-analysis
```

- 页面：`https://mms.pinduoduo.com/mms-chat/search`。
- 当前范围：点击查询后读取近 7 天；代码记录的 `query_range` 是本次查询范围。
- 方法：遍历 `.user-item` 会话及分页，读取消息发送者、时间、文本、正文和图片；客服身份取消息 React 当前渲染树中的 `direction`，买家为 `false`、商家侧为 `true`。不能直接使用宿主节点的 `return.memoizedProps`：React 双缓存下它可能指向旧树，必须把父组件及 `alternate` 沿 `return` 找到根节点，只采用 `root.stateNode.current === root` 的当前树。昵称匹配不能代替方向判断；方向缺失或会话买家昵称被标成商家方向时，该会话停止入库，避免静默误标。系统消息始终按非客服处理。
- 入库：`conversations` 按 `conv_id` 合并；`messages` 按会话 + 日期时间 + 发送者 + 文本 + 图片去重，重复消息会用本次 `direction` 回修 `staff`，不新增重复行。
- 返回：`conversations/messages/added/updated/merged/errors/pages/range`。
- 全部会话都读取失败才报错；近 7 天无会话可返回 0，但需结合页面状态判断。

不要使用旧通用采集模块里的天猫页面、CDP 地址或“平台保留近 3 个月”结论来操作拼多多。
当前拼多多主路是上述 DOM 连接器；历史保留时长与聊天 AJAX 尚待单独实测。

### 客服提成按接待计费

提成由 `app/services/customer_service_commission.py` 直接从聊天会话计算，不依赖订单昵称或成交：买家消息后
有真人客服回复即计一次接待，同一会话只计一次，归接待回复最多的人工客服，按首次人工回复日归期；机器人不算。
默认每次 0.30 元，可在「成本 → 客服提成」按客服调整，填 0 表示暂不计。`dashboard*` 与 `monthly_report`
同步依赖均包含 `pdd_chats`，看板和月报通过利润服务实时计算，无需另写提成表。

验收时核对接待会话数、金额和日期分布；不要再检查订单昵称覆盖数，也不要把退款、补单或未成交会话剔除。

## 买家评价

目标 `pdd_reviews`，实现 `app/connectors/pdd_reviews_direct.py`：

- 页面：`https://mms.pinduoduo.com/goods/evaluation/index`。
- 页面自身接口：`/saturn/reviews/list`。当前是启动网络捕获后翻页读取响应，不是脱离页面直接重放。
- 分页依据 `result.totalRows/totalNum` 与 `result.data`；接口 `success=false` 时失败。
- 字段映射：`reviewId/createTime/descScore/comment/appendReview/pictures/video/goodsName/goodsId/orderSn/name/reply`。
- 评分 1~2 为负面、3 为中性，其余按正面；`has_pics` 包含图片数与是否有视频。
- `reviews` 按主评 `rate_id` 幂等更新，主评和追评合并保存。
- 返回 `rows/new/updated/pages/total`，核对实际页数与总数。

## 平台工单

目标 `pdd_platform`，实现 `app/connectors/pdd_platform_direct.py`：

- 页面：`https://mms.pinduoduo.com/aftersales/work_order/list`。
- 接口：`POST /strickland/sop/mms/todoList`，近 60 天，`pageSize=100` 逐页读取。
- 请求参数：`serviceStatus=[]`、`problemType=[None]`、`createStartTime/createEndTime`（秒）、
  `pageNum/pageSize`；响应取 `result.dataList/total`。
- 字段：`instanceId/orderSn/problemTitle/status/createdAt/goodsName`，原始响应完整存入 `raw`。
- `platform_complaints.case_key` 为 `workorder:<instanceId>`；状态 0~4 映射待处理/处理中/已完成/已关闭/已完结。
- 同步后生成客诉候选；人工已确认或排除的案例不被重建覆盖。
- 返回 `workorders/new/updated/total/case_new/case_updated/case_kept`。

**当前仅落地工单，不包含独立违规、赔付或其他平台投诉类型。** 不得把页面名称中的“工单与违规”
当成所有违规数据已经同步。新增类型前先确认平台入口、接口与唯一键，再扩表映射和技能目录。
