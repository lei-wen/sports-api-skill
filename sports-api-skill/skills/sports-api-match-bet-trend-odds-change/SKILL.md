---
name: sports-api-match-bet-trend-odds-change
description: 查询指定比赛胜平负或让球玩法受注倾向的指数变化，包括交易规模走势、官方 SP 赔率统计与赔率变化历史。
---

# 平台受注倾向 - 指数变化

使用红火赛事数据的 `POST /api/v1/matchBetTrendOddsChange`。表单字段用 `multipart/form-data` 发送。

## 请求参数

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `lottery_type` | string | 必填 | 彩种类型：胜平负 `SportteryNWDL`，让球胜平负 `SportteryWDL` |
| `match_id2` | integer | 必填 | 比赛ID（使用竞猜赛程返回的 `match_id2`） |

## 调用示例

从总 Skill 根目录执行。命令由脚本从环境变量读取凭据。

```bash
scripts/request.sh /api/v1/matchBetTrendOddsChange lottery_type=SportteryNWDL match_id2=2830782
```

## 响应处理

先检查 HTTP 状态，再确认业务 `errcode` 为 `0`。错误时返回业务码和 `msg`。

`data.trade_scale_trend_chart` 是序列化 JSON 字符串，先解析再读取：外层键为时间区间 `15`/`30`/`60`/`120`/`240`，内层键为序号，值为各选项（`0` 负 / `1` 平 / `3` 胜）的交易量。`data.sp_options` 给出各选项的当前、最高、最低和初始赔率，`data.sp_history` 按时间列出官方（`bookmaker_name`）赔率变化记录，`odds_time` 为赔率时间，`update_status` 为 `1` 表示已更新。

### 响应字段映射

对应《赛事数据接口说明文档》2.11.4「平台受注倾向 - 指数变化」。类型沿用字段表；有明确差异时同时标注示例类型。路径中的 `[]` 表示数组元素，`[{…}]` 表示动态键。

源文档 2.11 各接口的字段表把选项 `1`/`3` 标为胜/平（本表将 `data.lottery_type` 的 `SportteryNWDL` 标为让球胜平负），与附录 3.2 及本接口示例（`SportteryNWDL` 的 `handicap` 为 `"0"`）不一致；本指南按附录 3.2 标注（`0` 负、`1` 平、`3` 胜；`SportteryNWDL` 胜平负、`SportteryWDL` 让球胜平负）。

| 响应字段路径 | 文档类型 | 字段说明 |
|---|---|---|
| `data` | 示例 object | 接口业务数据 |
| `data.match_id` | `integer` | 比赛ID（数值型） |
| `data.match_id2` | `string` | 比赛ID2（赛事分析中台比赛ID） |
| `data.match_time` | `string` | 比赛时间 |
| `data.bet_time` | `string` | 开售/投注截止时间 |
| `data.lottery_type` | `string` | 玩法类型（SportteryNWDL 胜平负 / SportteryWDL 让球胜平负） |
| `data.host_name_s` | `string` | 主队简称 |
| `data.guest_name_s` | `string` | 客队简称 |
| `data.handicap` | `string` | 让球数 |
| `data.trade_scale_trend_chart` | `string` | 交易量走势图数据，为序列化 JSON 字符串，外层键为时间区间（15/30/60/120/240），内层键为序号，值为各选项（0 负 / 1 平 / 3 胜）的交易量 |
| `data.bookmaker_name` | `string` | 机构名称（如"竞彩官方"） |
| `data.sp_options` | `object` | 各 SP 选项的赔率统计，以选项编号为键 |
| `data.sp_options.0` | `object` | 选项 0（负）的赔率统计 |
| `data.sp_options.0.current` | `string` | 选项 0（负）的当前赔率 |
| `data.sp_options.0.highest` | `string` | 选项 0（负）的最高赔率 |
| `data.sp_options.0.lowest` | `string` | 选项 0（负）的最低赔率 |
| `data.sp_options.0.start` | `string` | 选项 0（负）的初始赔率 |
| `data.sp_options.1` | `object` | 选项 1（平）的赔率统计 |
| `data.sp_options.1.current` | `string` | 选项 1（平）的当前赔率 |
| `data.sp_options.1.highest` | `string` | 选项 1（平）的最高赔率 |
| `data.sp_options.1.lowest` | `string` | 选项 1（平）的最低赔率 |
| `data.sp_options.1.start` | `string` | 选项 1（平）的初始赔率 |
| `data.sp_options.3` | `object` | 选项 3（胜）的赔率统计 |
| `data.sp_options.3.current` | `string` | 选项 3（胜）的当前赔率 |
| `data.sp_options.3.highest` | `string` | 选项 3（胜）的最高赔率 |
| `data.sp_options.3.lowest` | `string` | 选项 3（胜）的最低赔率 |
| `data.sp_options.3.start` | `string` | 选项 3（胜）的初始赔率 |
| `data.sp_history` | `array` | 赔率变化历史记录列表 |
| `data.sp_history[].id` | `string` | 赔率记录ID |
| `data.sp_history[].bet_id` | `string` | 玩法ID |
| `data.sp_history[].odds` | `object` | 该时点各选项的赔率，以选项编号为键 |
| `data.sp_history[].odds.0` | `string` | 该时点选项 0（负）的赔率 |
| `data.sp_history[].odds.1` | `string` | 该时点选项 1（平）的赔率 |
| `data.sp_history[].odds.3` | `string` | 该时点选项 3（胜）的赔率 |
| `data.sp_history[].odds_time` | `string` | 赔率时间 |
| `data.sp_history[].create_time` | `string` | 记录创建时间 |
| `data.sp_history[].update_status` | `string` | 更新状态（1 是 / 0 否） |

来源：[赛事数据接口说明文档 2.11.4 平台受注倾向 - 指数变化](https://jnjr8fzspd.feishu.cn/wiki/KugUwOiMziGWqQkNPngcttsTnoe)
