# 自动化通道：AutoGLM、chrome_exec、API（含死路档案）

## 通道 1：AutoGLM 浏览器代理（直连失败时的兜底）

驱动**真实 Chrome**（扩展通道，带用户登录态）完成与人工完全相同的页面操作。原则：凡操作
商家后台，一律走这种带登录态的 Chrome 通道；agent 客户端自带的内置/无头浏览器没有登录态，
不要用。

**环境（一次性）**：
1. Chrome 装好 [AutoGLM 扩展](https://chromewebstore.google.com/detail/autoglm/jelniggicmclhfgnlapbkgfibmgelfnp)
2. Chrome 已登录千牛（`qn.taobao.com`）与万相台（`one.alimama.com`）
3. `~/.openclaw-autoclaw/config.json` 已确认浏览器偏好/信任模式
4. `autoglm` 命令在 `~/.local/bin`（脚本会自动加 PATH）

**调用套路**（各导出脚本已封装，手工兜底时照抄）：
- `autoglm run --task "<任务描述>" --tab-id <id>`（复用标签页）或 `--start-url <url>`（新开）
- 标签页复用：从 `~/.openclaw-autoclaw/session_pool.json` 按 URL 关键字找 tabId——省去重新
  加载与登录，且多脚本共用一个 Chrome **必须串行**。
- 任务提示词必备三件套（血泪换来的）：
  1. **严禁下载旧任务**（标签页停在记录页时会直接下旧报表，2026-10-31 实测 2 个动作就把
     空报表又下一遍）；
  2. **日期边界写法**（结束日期=结束日的下一天 00:00:00，半开区间）；
  3. **日历操作描述**（点日期框弹日历、点头部年月展开年月选择器、Escape 关划词悬浮层）。
- **stdout 污染坑**：autoglm ≥1.1.8 长任务（≥20 步）会往 stdout 打 `cat .../task_result.md`
  提示行——凡 `FILE=$(autoglm run ...)` 捕获输出的写法必须 `>&2` 重定向。
- 取证：每步截图在 `~/.openclaw-autoclaw/sessions/<session_id>/task_result.md`；stdout 里有
  session id 可精确定位，按 mtime 找最新是兜底。

## 通道 2：chrome_exec.sh（页面 JS 直连，快路）

`scripts/chrome_exec.sh <url关键字> <js文件> [兜底URL]`——osascript → Chrome
「execute javascript」（需 Chrome 菜单 视图→开发者→允许来自 Apple 事件的 JavaScript 已开，
首次 macOS 弹一次授权）。带登录态、同源 Cookie，可直接 fetch 页面自己的 XHR 接口拿 JSON，
**比 UI 导出快一个量级**。

AppleScript 已踩平的坑（改脚本时别回退）：
- 用 shell `cat` 读 JS 文件（`read as «class UTF8»` 在新 macOS 返回 data 报 -1700）；
- tab 对象没有 index 属性（-1728），定位用循环内保留的 tab 引用；
- `execute javascript` 只回**同步**结果——异步 fetch 用两段式：第一段发请求把结果挂
  `window.__x`，sleep 后第二段读 `window.__x`。

2026-11-05 已通过此通道从 performance 资源记录找到体验分 `tmallStoreIndicatorsTrend` 接口，
随后转为 cookie 直读直连；整段趋势一次请求返回，详见 references/experience.md。

## 通道 3：cookie 直读直连（2026-11-04 已成为日常主通道）

不开浏览器页面、不用 AutoGLM：**browser_cookie3 直接读 Chrome 的 cookie**（macOS 可行，不导出
cookie、不改浏览器设置）+ 本地构造请求直调平台接口。已落地：万相台消耗、千牛订单、体验分、
千牛退款报表、包裹中心异常与多包裹发货明细；发货记录以千牛「已发货」页面 `queryOrderList` 为主，
详情补充有效运单，不用可能漏批次的 `packageInfos` 汇总直接判定。
`app/connectors/mtop_client.py` 支持 mtop GET/POST 签名和令牌换发。
参考实现：`github.com/rakei076/alimama-cli`（万相台全端点、curl_cffi TLS 指纹伪装、令牌换发、
风控熔断，MIT）、同作者 sycm-cli。

- **首次使用弹一次 Keychain 授权**（「security 想取 Chrome Safe Storage」）——点「始终允许」
  后永久免弹；用户不点则命令无限挂起（挂起即此因，别误判死循环）。
- 登录判定：.taobao.com 域的 `cookie2`+`unb` 同时存在才算登录。
- 风控照抄 alimama-cli 实践：请求间随机 1.8~3.5 秒、返回含「滑块/验证码/操作过于频繁」等
  风控词立即熔断停跑、只读接口白名单、写操作一律拦截。
- 已捕获端点与 mtop 签名细节见 references/catalog.md「直连研究台账」。
- 局限：cookie2 是会话级，Chrome 重启后可能要用户在浏览器里刷一下登录才读得到；跑批前
  先 `doctor` 式探活（checkAccess）。

## 通道 4：平台 API（支付宝已通；订单/推广暂缓）

| 源 | 接口 | 状态 |
|----|------|------|
| 支付宝账单 | `alipay.data.bill.accountlog.query` | **已通**，实时无限制（references/alipay.md） |
| 淘宝订单 | `taobao.trades.sold.increment.get`（按修改时间增量，窗口上限约 90 天） | 代码就绪（`app/connectors/taobao_orders.py`），**需软件著作权**创建应用，暂缓；申请步骤 docs/04a |
| 万相台推广 | `taobao.universalbp.new.report.query.account` 等 | 代码就绪（`app/connectors/alimama_report.py`，返回结构做了容错解析），同样等 TOP 凭证 |

拿到 TOP 凭证后：填 `secrets/secrets.env` 重启即与导出通道并行，订单/推广可逐步从浏览器
导出切换到 API（更快更稳），浏览器导出降级为兜底。这是本技能「越来越快」的最大跳变点。

## 通道 5：桌面千牛（macOS 辅助功能 + 窗口截图 + 系统文字识别，2026-12-12 接入）

有些事只能在桌面千牛里做（给买家发消息）。`app/connectors/browser/macos_ax.py`（标准库 ctypes 读
ApplicationServices）读界面元素：原生部分（按钮、输入框、会话标题）可直接读写；内嵌网页部分读不到，
改用 `screencapture -x -o -l <窗口号>` 整窗截图（被别的窗口挡着也能拍）+ 像素判断 + Vision 文字识别
（`app/connectors/qianniu_ocr.swift`）。调用方要有「辅助功能」和「屏幕录制」权限。
往输入框里写：演练（之后不点「发送」）可以用辅助功能设值；**要发送的文字必须粘贴进去**（复制到剪贴板 → 输入框
右键菜单的「粘贴」，辅助功能直接按下菜单项；文字和图片都是这一条路），再按一下回车发送（千牛里回车就是「发送」）。
设值只能在演练里用：千牛的输入框里只要放过一张图片，之后用设值放进去的文字它就不认，发送时发出的是之前那张图
（两张）、文字不发（pitfalls #84）。粘贴和逐字打字都是真实输入，在哪种状态下都正常，粘贴还保留换行（多行话术
不用并成一行）。不打 Cmd+V、Shift+回车这类合成组合键（千牛不认，#78、#84）；按键只发 `press_enter` 里那一个回车。
贴进输入框又没发出去的图片撤不掉（用设值清空只是看不见）：不要做「粘贴图片再清空」的测试；贴图以后只能马上发送
（#83）。输入框里有图时点「发送」，发出的就是这张图（正好一张），发图本身没问题。
每点一次「发送」都从千牛自己的日志里核对实际发出了几条、是什么类型、平台放行了没有（`sends_since`：放行是
`rsp SendMessageToPeer`，被拦是 `HandleSendMsgFailure,…,reason=…`；日志有时晚四五秒才写进去，要轮询）；发完要到
整个聊天区识字核对话术，「输入框空了、聊天区有内容」不算核对。千牛本机日志
`…/Aliworkbench/System/log/app.log` 能查每次点击实际发出去了几条、是什么类型；平台聊天记录接口查不到当天的消息。
平台有「陌生人消息拦截」：买家 30 天内没有主动沟通、也没有下过单的，消息交上去就被拦下，千牛窗口里显示红色感叹号，
买家收不到（#84）。主动给买家发消息前先按下单时间筛一遍，并从日志里认出被拦。
接待中心窗口上弹着对话框（千牛重启后常弹「是否需要打开之前的消息？」）时点「发送」会落空、不报错，先查对话框；
千牛刚启动、没完全打开时不要读它的辅助功能（读过以后接口可能一直关着，重启才恢复）。
往输入框里放文字（设值或打字）都会让千牛向买家发「对方正在输入」的提示，演练也不例外。
点击图标唤起千牛的办法和人工一样：在列表页用页面脚本点旺旺图标，页面自己发 `aliim:sendmsg?…`。
逐单做上十几分钟后 WebBridge 可能瞬时断开一次（pitfalls #76）：`extension_error` 类的错等 2 秒、重开页面再试，
别当成本地失败记在订单上。参考实现 `app/connectors/wait_rate_list.py`、`app/services/review_invite.py`。

## 死路档案（已实测证伪，别再花时间试）

| 路 | 结论 |
|----|------|
| 默认 Chrome 用户目录直接开 CDP 9222 | Chrome 136+ 禁止默认用户数据目录开远程调试，端口上只有空壳 404。**但客服项目已使用带登录态的调试会话作为 WebBridge 失效后的兜底**；不要把“默认目录不能开”扩大为“所有 CDP 都不能用” |
| AutoGLM 页面内执行 JS | 动作集只有 navigate/click/type/extract_content 等，无 execute-js |
| agent 客户端内置浏览器 | 没有商家后台登录态，无法用于千牛/万相台。若所用客户端日后提供「连接本机 Chrome 扩展」的后端，在带登录态页面执行 JS（如 playwright.evaluate）是比抓包更顺的直连路径 |
| Chrome 磁盘缓存挖 mtop URL（2026-11-04 试） | h5api 响应全为 no-store，不落盘缓存；1.4G 缓存里 0 条 h5api 引用。别再试 |
| `defaults write` 开 AppleScript JS 开关（2026-11-04 试） | 运行中的 Chrome 不读该配置，需重启才生效；且开关会被 Chrome 更新重置（本次即被重置）。只能用户菜单点选：视图→开发者→允许来自 Apple 事件的 JavaScript |
| 万相台「昨日」数据凌晨拉 | 平台次日上午才生成；脚本已加护栏报「平台数据未生成」，重试无意义 |
| 支付宝离线下载接口 | 未签约无权限，用在线实时接口替代 |
| 网页版旺旺聊天按买家加密 ID 新建会话（2026-12-12 试） | `market.m.taobao.com/app/im/chat-core/index.html?encryptUid=<旺旺图标上的加密ID>` 会进到登录和授权成功那一步，但建会话返回 `APPKEY_001 appKey不在白名单中`；`uid=` 传加密 ID 或 `cntaobao` 昵称也不行（昵称是脱敏的）。发消息只能走桌面千牛 |
| 给千牛内嵌网页开辅助功能（2026-12-12 试） | 对应用元素设 `AXManualAccessibility` 返回 -25205（不支持），设 `AXEnhancedUserInterface` 返回 -25208（未实现）；聊天记录区、订单卡片的元素树永远是空的 |
