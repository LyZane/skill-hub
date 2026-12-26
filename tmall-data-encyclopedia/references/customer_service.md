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
- 买家进线订单卡片：买家从订单页进线时平台插一条 `contentType=101`，原始 `content` 形如
  `{"data":"","degradeText":"请升级新版客户端","summary":"当前用户来自 订单<tid>","title":"当前用户来自 订单<tid>","type":2}`；
  网页版只显示降级文案。采集时把订单号另存 `messages.order_nos`（正文、去重键、分析指纹都不变）。
  这是把买家和公共订单对上的办法之一（昵称是脱敏的，pitfalls #66）。
- 买家进线带出的订单信息文字（比上面的卡片常见得多，库里 439 条对 35 条）：买家发的一条文字
  「订单号: 3317… 共1件商品 , 合计￥338.85元 交易时间:2026-11-16 20:12:56」。交易时间就是订单创建时间
  （253 条逐条核对一致），不用请求平台就知道订单号和下单日期。客诉补全时和卡片一起读
  （`conversation_order_nos`，文字多带 `paid`）；`合计` 不等于实付金额，别拿它判断是不是补差价单
  （pitfalls #68）。
- 只看一个买家：`conversation.list` 传 `targetWwNick:"cntaobao<买家昵称>"`（必须带前缀，否则报
  「客户昵称不存在」），日期可以一次给很宽；`userID.appUid` 是本店账号的 id，原样传给
  `message.list` 的 `userId`，`userNick` 用 `"cntaobao<店主昵称>"`。列表每个买家只给最新一段
  （`createTime/modifyTime` 是这一段的起止，别当会话起点），会话 id 是整条聊天线的，读消息从
  三个月前起就能读全（pitfalls #67）。补历史用 `python -m app.complaints fetch-orders --from-chat`
  （加 `--case N` 只核对指定案例），不新增消息、不动水位。
- 停手条件：任何一路聊天接口读到风控或登录失效（会话过期、令牌为空、被挤爆啦、RGV587 等）整轮
  立即停，常规同步不推进增量起点，下次从原来的范围重读。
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

## 旺旺会话评价（2026-12-15 接入）

千牛和生意参谋的概览只给各客服的不满意评价量，看不出是哪次会话，没法照着改话术。逐条评价在生意参谋
「服务 → 绩效明细 → 质量明细」（里头还有「接待评价明细 / 慢响应 / 长接待 / 3 分钟未响应」几张明细）：
`https://sycm.taobao.com/qos/service/frame/performance/detail/new#/detail`。今天盘中可读，历史实测能查到 2025-12。
系统里是「客服巡检 → 旺旺评价」页，默认筛差评，点开就是聊天原文。

- **评价结果不在聊天记录接口里**：`message.list` 只有「请做好用户接待，及时解决问题，2分钟后系统会发送买家评价卡片」
  的系统提示，没有买家评了什么（12-15 对一位已知「很不满意」的买家验证：90 条消息里没有评价卡，#90）。
- **评价列表**（页面内 `fetch`，同源带登录态，GET 不需要额外凭证）：
  `GET //sycm.taobao.com/csp/api/evaluation/detail/list?pageNo=N&pageSize=100&orderBy=sendTime&order=desc&startDate=YYYYMMDD&endDate=YYYYMMDD&dateType=day&dateRange=<天数>d[&score=1~5]`
  → `data.{count, columns, dataSource[]}`。`score` 筛选用数字（1 很不满意、2 不满意、3 一般、4 满意、5 很满意），
  传文字报 400「请求参数不正确」。一行＝某天某位客服对某位买家的一次邀评，`(dateId, accountId, buyerId)` 不重复。
  每行：`dateId`（邀评日期 YYYYMMDD）、`servTime`（客服接待时间）、`sendTime`（邀评时间）、
  `receiveTime`/`score`/`labelCode`/`labelName`（初次评价时间、结果、标签）、
  `lstEvaTime`/`lstEvaScore`/`lstEvaLabelCode`/`lstEvaLabelName`（末次评价，买家能改评价）、
  `fstProblemSolvedCode`/`lstProblemSolvedCode`（问题解决评价：已解决／未解决，系统邀请的常没有）、
  `source`（系统邀请评价／消费者自主评价／客服邀评）、`psnNickName`/`accountId`/`accountNick`
  （客服完整旺旺、客服 ID、子账号名）、`sellerId`/`sellerNick`、`buyerNick`（**打码**，如 `t**`）、`buyerId`（买家加密 ID）。
  没评价时 `score` 是空串。评价一般在邀评后几秒内到（中位 4 秒），实测最晚隔 20.8 小时。
  本店 2026-09-14～12-15 共 1397 次邀评：很满意 112、满意 9、一般 1、不满意 3、很不满意 14，其余没评。
- **聊天原文**（行上「聊天明细」按钮调的）：
  `GET //sycm.taobao.com/csp/api/detail/list?dataId=<dateId>_<sellerId>_<accountId>_<buyerId>&dateType=1&endDate=1&dateRange=1&startDate=1&pageNo=1`
  → `data.{count, dataSource[]}`。是这一段接待前后的消息（不是一整天），一次给全，`pageNo`/`pageSize` 不起作用。
  每条：`gmtCreated`（`YYYY-MM-DD HH:MM:SS.毫秒`）、`msg`（图片是纯链接，卡片是「【卡片消息】」）、
  `userNickFrom`/`userNickTo`（**完整旺旺，没打码**——列表里的打码昵称靠它还原）、`msgId`、`slowResponseTip`（实测都是空）。
  **编号原样拼进地址，不要加引号**：加了平台回 200、0 条，不报错（#91）。两个月前的原文还在，更早的没测。
- 标签字典 `GET /csp/api/dim/evaluate-label`（`labelCode`/`labelName`/`score`，如 `not_understand_request_2_4` 不理解我的诉求、
  `processing_speed_very_slow_2_4` 处理速度很慢）。当前账号 `GET /csp/api/account/info.json` →
  `data.accountNick`（主账号名）、`data.customer.sellerName`，采集前用它核对店铺。页面另有
  `csp/api/token/generate.json`（`X-XSRF-TOKEN` / `_csrf`），GET 用不上。
- **别按 `buyerId` 关联订单**：它和公共订单的 `buyer_open_uid` 对不上（1,285 位买家零匹配，开头几个字符相同但不是一套）。
  订单号从原文（「订单号: …」「当前用户来自 订单…」）和对上的本地会话的进线痕迹里取。
- **怎么对上本地会话**（#92）：只按原文里的完整买家昵称找候选，再拿原文每条消息的时间去本地会话里对
  （允许差 1 秒），对得最多的是哪个就是哪个，至少对 2 条；一样多取消息更全的。不拿平台的「客服接待时间」当会话起点
  （买家常先说一会儿客服才接待，实测隔 6～18 分钟），也不按打码昵称猜。
- **标准命令**：`.venv/bin/python -m app.customer_service fetch-evaluations`（`--since YYYY-MM-DD` 补更早的历史），
  或 `run_sync('cs_evaluations')`，页面「旺旺评价」左上角的「更新评价」。成功判据：回执 `rows/new/updated/chats`
  和 `wm_cs_evaluations` 推进到当天。每轮从上次截止日往回退 3 天重读（补晚评、改评价）；只有很不满意、不满意、一般
  才读原文（一条一次请求，同一条读满 5 次不再读）。首次同步读近 92 天约 15 次列表请求，18 段原文共 51 秒。
  聊天同步漏掉的日子（#30）会让差评对不上会话：补读那段日期的聊天后再跑一次评价同步（聊天同步结束时也会自动重对）。
- 读到风控词、回的不是数据（登录页）、登录失效立即停，已读到的照常入库，但不推进截止日。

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
平台列表接口给的原因只到大类（如「发货问题」「物流轨迹异常」），具体成立原因、赔付金额、涉及
运单要在 `rights.taobao.com/complaint/sellerList.htm` 的详情里看：用 WebBridge 打开逐条读
（先核对店铺身份），读到的内容人工写进案例。

## 客诉巡检批次

每轮巡检按这个顺序做。**确认、排除由店主自己在页面上做，Agent 不代做**（店主 2026-12-11 明确要求，
见 pitfalls #72）：Agent 负责拉数据、扫描、补订单信息、导出，觉得哪例该计入或该排除，把原因写进备注，
不动状态。批次按反馈日期划分，批次之间互不混数据：

1. **先看水位**：聊天自动更新只在系统页面获得焦点时才跑，落后先手动补（pitfalls #64）。
2. **上一批结案**：`.venv/bin/python -m app.complaints close-batch`，把当前批次时间范围里的已确认案例改成
   已结案并记批次号；这一批里最晚的反馈日期成为批次的最后一天，下一批从次日开始。没有已确认案例时
   不封批、不占批次号。
3. **拉数据**：`POST /settings/sync`（`source=` `platform_complaints` / `review_records` /
   `chat_records`），订单用公共订单已有的，不重复拉。
4. **扫描**：`.venv/bin/python -m app.complaints scan`。模型或提示词变过会全量重扫，先估调用量，
   额度不够就人工补（pitfalls #63）。
5. **店主确认**：状态由店主在页面「客诉管理」里改。模型没判到的会话可以替店主录成候选：
   `POST /api/complaints` 带 `"status": "candidate"`（不带的话默认是已确认）。之前批次的案例不参与
   重复匹配，分界之后同一订单、同一买家再次反馈算当前批的新案例；同一批内已确认/已排除的不会被重建。
   录完跑一次 `dedup`（只在同一批次里并）。
6. **补订单信息**：`.venv/bin/python -m app.complaints fetch-orders`（本地没有的单走千牛直连读详情，见 pitfalls #65；还缺订单号的先跑一次 `--from-chat`，再跑 `fetch-orders --by-nick` 按买家昵称到平台搜，仍对不上的按 `complaint_orders.md` 人工核对）。
7. **导出**：`.venv/bin/python -m app.complaints export`，只含已确认（当前批次时间范围里的），文件名带批次；
   旧批次用 `--status closed --batch N` 单独导出。

页面分「当前批次」「历史批次」两个空间：案例按反馈日期归批，列表、计数、导出都只算所选批次；反馈日期落在
之前批次里的案例（包括那批还没结案的）在「历史批次」里看。反馈日期取的是会话第一条消息的日期，跨月的
会话会偏早，真实反馈在后面的由店主把反馈日期改成实际那天。

复核口径（亚都店沿用，**只是给店主参考的判断依据，不由 Agent 套着去改状态**）：购买超过 3 个月的、不是
本店订单的、按指导操作后解决的、没订单号也没后续的，店主一般不计入。页面和报告在购买时间后面括注
「10.9 个月之前」（按反馈日期算，不足一个月写天数），购买超过 3 个月的标成橙色，店主照着取舍。
客服只回了「提供订单号」就没下文的，在汇报里提一句，让店主回头看一下是不是漏跟了。

## 客诉订单补数

执行与验收统一按 [客诉订单关联与字段补全 SOP](complaint_orders.md)，不要另起流程。按买家昵称到平台搜单
（`fetch-orders --by-nick`，SOP 第三节 B2）是其中一步：页面内精确匹配、每位买家 2 次请求、间隔十秒左右。

客诉先读公共 `orders/order_items`；已匹配订单不访问浏览器。公共订单里没有这一单时才由公共订单
服务调用 `connectors/order_detail.py` 读详情（商家编码、成交时间、物流公司、运单号）：Chrome 开着
调试端口时用 CDP 逐单打开订单详情页；没开（平时都是这样，pitfalls #65）改走千牛直连
`orderDetailQianNiu.htm`，每单一次请求。两条通道都先核对店铺身份，读到的字段只回写客诉案例和
公共订单的运单号，不把这一单补进公共订单表。

## 待评价与邀评（2026-12-12 接入）

给已签收、还没评价的买家发邀评话术和图片，流程和人工一样；页面「经营 → 邀评」，命令
`.venv/bin/python -m scripts.review_invite run`（演练，不发送）/ `run --mode live --limit 1`（真发送）。

- **读列表**：待买家评价列表的接口见 catalog.md 第 9 节。每单带买家加密 ID，按它找旺旺图标。
- **打开聊天**：在登录的 Chrome 里打开列表页，用页面脚本点那一行的旺旺图标（和人工点的是同一个元素），
  千牛桌面端把「接待中心」切到这位买家。买家昵称是脱敏的，没法用昵称找聊天；网页版聊天按加密 ID
  新建会话被平台拒绝（pitfalls #73），所以只能走桌面千牛。
- **千牛窗口怎么读**（macOS，千牛 9.97.91 实测）：
  - 会话标题里的买家编号（tb 开头）、输入框、各按钮在系统辅助功能树里，`app/connectors/browser/macos_ax.py`
    直接读。话术：演练可以用辅助功能设值写进输入框；**真发送要粘贴进去、按回车发送**（`copy_text_to_clipboard` →
    `paste_clipboard` → `press_enter`，话术有几行就发几行）——设值写进去的话术，在千牛的输入框放过图片以后发送
    会变成发出两张图片（pitfalls #84）。千牛里回车就是发送，Shift+回车的合成按键不认，换行靠粘贴带进去。
  - 聊天记录区、右侧订单卡片是内嵌网页，**不开放辅助功能读取**（`AXEnhancedUserInterface`、
    `AXManualAccessibility` 都设不上），只能 `screencapture -l <窗口号>` 整窗截图后判断：聊天记录区空白＝
    和底色不同的像素数不超过 40；订单卡片用系统文字识别（Vision，`app/connectors/qianniu_ocr.swift`，
    首次用 swiftc 编译到 `data/bin/qianniu-ocr`）读「状态标签＋订单号」那一行。
  - 文字识别整块区域很慢（960×1702 要 40 多秒），按 240 像素高、步长 200 的窄带逐条识别，每条半秒。
    19 位订单号偶尔错一位，位数相同、最多错两位也算认到。
  - 聊天记录和订单卡片是异步加载的：隔 1.5 秒拍两次都空白才算没有聊天记录，卡片没认到等一下再认。
- **四项核对**（任何一项不过就不发）：千牛切到了另一位买家且买家编号以前没见过；聊天记录区为空；
  订单卡片上这笔订单的标签是「未评价」；本地 `refund_orders` 里没有这笔订单的任何售后记录（含已关闭的）。
  真发送前再直连读一次订单详情（`tradeStatus=TRADE_FINISHED`、`detailExtra.inRefund=false`）。
- **防重复**：`review_invite_tasks` 按订单号唯一；发过的（invited、text_only）永远不再处理；同一位买家
  （加密 ID 或千牛买家编号相同）有一单邀请过，其余订单跳过；演练通过的不重复演练；失败满 3 次不再自动重试。
- **真发送**：先记「话术可能已发」再按回车发出话术；图片走剪贴板粘贴后点「发送」。每一步都截图确认，
  确认不了的记 text_only 等人工处理，不自动重发。千牛日志按 `localid` 区分消息：同一编号重复出现是自动重试，
  只算一条；`update send result success,…,delta=1` 是重试后的最终成功。平台结果最多等 75 秒，仍没有明确结果
  不得记已邀请（pitfalls #95）。
  真发送已由店主对真人买家试过：2026-12-13 上午三次都出了问题（原因见 pitfalls #79、#82、#83、#84），修好以后用
  程序真正的流程在一个可以随便发消息的测试订单上走过（每次发送从千牛日志核对都正好一条；这个订单 9 月下单，
  消息都被平台的「陌生人消息拦截」拦下，买家收不到）；当晚店主真发了三轮（1、3、50 单，共 54 位买家），千牛日志里
  54 条话术、54 张图片平台全部放行，店主抽查聊天记录没有问题。
- **一轮发多少**：页面上的数量选项是 1、3、5、10、20、50、100 单和「全部」（写明现在有多少单要处理、大约要多久，
  每单按间隔加约 25 秒算）。另有「每天最多发」（默认 60 单），到了就停下；选 100 或全部以前先看它够不够。
- 跑的时候电脑不能休眠、千牛「接待中心」窗口不能最小化，也别同时动千牛和 Chrome。
