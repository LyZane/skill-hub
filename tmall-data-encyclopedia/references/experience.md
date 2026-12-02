# 店铺真实体验分获取（千牛直连首选 + AutoGLM 读页面兜底）

**一键直连（首选）**：`scripts/fetch_experience_direct.sh [N=1]`
- 2026-11-17 起 mtop 调 `mtop.alibaba.front.store.index`，componentId 用 **storeIndicators**。
  一次区间请求返回每天 4 个分数（真实体验分 nps/宝贝质量 newGoods/物流速度 newLogistics/
  服务保障 newServices，5 分制），字段为 `dataSource.list[].intervalValueList[]` 的
  `date/performance`。N 天趋势也只发 1 个请求，不再逐日请求或 hover。
- 落库复用 `import_scores`。实现 `app/connectors/experience_direct.py`，已接入
  `run_sync('experience_direct')`。前提：Chrome 开着且千牛已登录。
- **2026-11-18 本店实测**：56 天趋势报 `UNKNOWN_FAIL_CODE`，15 天区间也只回区间末日；单日接口能返回
  其他历史日期。历史回补必须用 `fetch_day` 逐日查询并逐日核对，不能把长区间缺日当成无分数（pitfalls #36）。
- **2026-11-17 实测**：旧 `mtop.alibaba.tmall.front.store.index` 虽返回 30 天日期，但分数全为 `-`；
  新接口与页面一致，2026-11-16 真实体验分 4.97、宝贝质量 4.79、物流速度 4.80、服务保障 4.97。

AutoGLM 读页面（仅接口故障兜底）：`scripts/fetch_experience_score.sh [--no-import]`
权威 SOP：`docs/09-订单明细自动导出SOP.md` 第七节

## 源特性（与其他导出截然不同）

- 页面：`https://qn.taobao.com/home.htm/voc/serverReport`（旧 `voc-tmall/serverReport` 会跳转至此），
  分数口径＝买家侧同源（宝贝质量 35% + 物流速度 20% + 服务保障 45%）。
- **无逐日报表文件**：唯一「导出」按钮产出的是当期 8 项底层考核指标明细
  （`天猫指标表现_YYYYMMDD.xlsx`），**不含逐日历史序列**（2026-11-02 实测确认）。
- **当天分数 T+1 才出**：页面「更新时间」始终是昨天。水位口径＝页面统计日，别指望拉到今天；
  当天跑完水位还是昨天属正常。
- 首屏网页源码和初始化 render 接口都**不含逐日序列**；新版 `storeIndicators` 直接返回当期及
  区间序列，无需打开趋势弹窗或逐点悬停。

## 页面兜底流程与解析口径

1. 防呆：8000 端口必须是 uvicorn；复用服务报告标签页；与其他浏览器脚本**串行**。
2. 只读取页面最新的日期和 4 项分数，**不打开趋势弹窗、不逐点悬停**；历史统一走直连趋势接口。
3. 任务在汇报末尾输出 `日期=YYYY-MM-DD 分数=X 商品=X 物流=X 服务=X`，随后解析成 JSON →
   `POST /settings/import/experience` → 回显导入回执 → `get_watermark("experience")` 复核。
   幂等：按 stat_date 唯一，同日重导覆盖。

## 物流到货时长诊断（2026-11-13 已上线）

- 一键：`scripts/fetch_logistics_direct.sh`；页面「巡检 → 物流时效诊断」也可手动更新。
- 报告 `mtop.sdx.nps.home.indexSummary`：取 `slr_sign` 到货时长与 `slr_got_48h` 揽收及时率；
  趋势 `mtop.sdx.nps.home.indexTrend`；明细 `mtop.alibaba.tmalllogistic.diagnosis`。
- 到货时长按近 30 天付款且已签收订单计算，周期 T-40～T-11，与报告页首屏日期不同；
  线路/商品是全部样本，订单明细仅为最慢 100 行且一单多商品会重复订单号。
- 字段映射与落库见 `app/connectors/logistics_direct.py`；顺丰切换对比按付款日等长窗口加权。

## 故障排查速查

| 现象 | 处置 |
|------|------|
| 直连成功返回但当天无分数 | 平台尚未出分；页面与接口同源，不再跑页面 hover 兜底 |
| 直连报登录、签名或网络错误 | 先检查 Chrome 千牛登录态；仍失败再用 `fetch_experience_score.sh` 只读最新分数 |
| 「未能从任务结果解析出日期+分数」 | `cat ~/.openclaw-autoclaw/sessions/<sid>/task_result.md` 看 agent 实际汇报格式；页面改版或月初未出分都可能；设置页手动粘贴「日期 分数」兜底 |
| 分数与页面肉眼不符 | 确认读的是「真实体验分」主线而非子维度线 |
| 当天跑完水位还是昨天 | 正常（T-1），明天再跑即推到今天 |
