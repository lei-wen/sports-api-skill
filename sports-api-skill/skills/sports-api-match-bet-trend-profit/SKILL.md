---
name: sports-api-match-bet-trend-profit
description: 查询指定比赛胜平负或让球玩法的平台受注倾向，包括交易盈亏、实时盈亏走势图与历史相似统计。
---

# 平台受注倾向 - 交易盈亏

使用红火赛事数据的 `POST /api/v1/matchBetTrendProfit`。表单字段用 `multipart/form-data` 发送。

## 请求参数

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `lottery_type` | string | 必填 | 彩种类型：胜平负 `SportteryNWDL`，让球胜平负 `SportteryWDL` |
| `match_id2` | integer | 必填 | 比赛ID（使用竞猜赛程返回的 `match_id2`） |

## 调用示例

从总 Skill 根目录执行。命令由脚本从环境变量读取凭据。

```bash
scripts/request.sh /api/v1/matchBetTrendProfit lottery_type=SportteryNWDL match_id2=2830782
```

## 响应处理

先检查 HTTP 状态，再确认业务 `errcode` 为 `0`。错误时返回业务码和 `msg`。

从 `data.trade_options` 读取各选项的赔率、交易指数占比、盈亏指数、冷热指数和交易指数，从 `data.official_loss_options` / `data.official_win_options` 判断官方亏损与盈利方向。`data.similar_matches` 以选项编号为键，给出各选项相似历史比赛的数量（`count`）和比赛 ID 列表（`match_ids`）。

`data.profit_loss_trend_chart` 是序列化 JSON 字符串，先解析再读取：外层键为时间区间 `15`/`30`/`60`/`120`/`240`，内层键为序号，值为各选项（`0` 负 / `1` 平 / `3` 胜）的盈亏指数。`data.tips` 提示文案含 `<red>` 高亮标记，展示时去除或转换标记，不要当作 HTML 渲染。

### 响应字段映射

对应《赛事数据接口说明文档》2.11.3「平台受注倾向 - 交易盈亏」。类型沿用字段表；有明确差异时同时标注示例类型。路径中的 `[]` 表示数组元素，`[{…}]` 表示动态键。

源文档 2.11 各接口的字段表把选项 `1`/`3` 标为胜/平，与附录 3.2 及本接口示例提示文案（交易指数占比最高的选项 `3` 为主胜）不一致；本指南按附录 3.2 标注（`0` 负、`1` 平、`3` 胜）。

| 响应字段路径 | 文档类型 | 字段说明 |
|---|---|---|
| `data` | 示例 object | 接口业务数据 |
| `data.match_id` | `integer` | 比赛ID（数值型） |
| `data.match_id2` | `string` | 比赛ID2（赛事分析中台比赛ID） |
| `data.match_time` | `string` | 比赛时间 |
| `data.bet_time` | `string` | 开售/投注截止时间 |
| `data.host_name_s` | `string` | 主队简称 |
| `data.guest_name_s` | `string` | 客队简称 |
| `data.handicap` | `string` | 让球数 |
| `data.current_trade_rank` | `integer` | 当前交易指数排名 |
| `data.similar_matches` | `object` | 各选项的相似历史比赛数据，以选项编号为键 |
| `data.similar_matches.3` | `object` | 选项 3（胜）的相似历史比赛数据 |
| `data.similar_matches.3.count` | `integer` | 选项 3（胜）的相似比赛数量 |
| `data.similar_matches.3.match_ids` | `array` | 选项 3（胜）的相似比赛ID列表 |
| `data.similar_matches.3.match_ids[]` | `integer` | 选项 3（胜）的相似比赛ID |
| `data.similar_matches.1` | `object` | 选项 1（平）的相似历史比赛数据 |
| `data.similar_matches.1.count` | `integer` | 选项 1（平）的相似比赛数量 |
| `data.similar_matches.1.match_ids` | `array` | 选项 1（平）的相似比赛ID列表 |
| `data.similar_matches.1.match_ids[]` | `integer` | 选项 1（平）的相似比赛ID |
| `data.similar_matches.0` | `object` | 选项 0（负）的相似历史比赛数据 |
| `data.similar_matches.0.count` | `integer` | 选项 0（负）的相似比赛数量 |
| `data.similar_matches.0.match_ids` | `array` | 选项 0（负）的相似比赛ID列表 |
| `data.similar_matches.0.match_ids[]` | `integer` | 选项 0（负）的相似比赛ID |
| `data.loss_rank` | `integer` | 亏损排名 |
| `data.total_trade_index` | `integer` | 总交易指数 |
| `data.historical_highest_trade_index` | `integer` | 历史最高交易指数 |
| `data.official_loss_options` | `array` | 官方亏损选项列表 |
| `data.official_loss_options[]` | `integer` | 亏损选项编号（0 负 / 1 平 / 3 胜） |
| `data.official_win_options` | `array` | 官方盈利选项列表 |
| `data.official_win_options[]` | `integer` | 盈利选项编号（0 负 / 1 平 / 3 胜） |
| `data.trade_options` | `object` | 各选项交易数据，以选项编号为键 |
| `data.trade_options.1` | `object` | 选项 1（平）的交易数据 |
| `data.trade_options.1.odds` | `string` | 选项 1（平）的赔率 |
| `data.trade_options.1.trade_index_ratio` | `float` | 选项 1（平）的交易指数占比 |
| `data.trade_options.1.profit_loss_index` | `integer` | 选项 1（平）的盈亏指数 |
| `data.trade_options.1.hot_cold_index` | `float` | 选项 1（平）的冷热指数 |
| `data.trade_options.1.trade_index` | `integer` | 选项 1（平）的交易指数 |
| `data.trade_options.3` | `object` | 选项 3（胜）的交易数据 |
| `data.trade_options.3.odds` | `string` | 选项 3（胜）的赔率 |
| `data.trade_options.3.trade_index_ratio` | `float` | 选项 3（胜）的交易指数占比 |
| `data.trade_options.3.profit_loss_index` | `integer` | 选项 3（胜）的盈亏指数 |
| `data.trade_options.3.hot_cold_index` | `float` | 选项 3（胜）的冷热指数 |
| `data.trade_options.3.trade_index` | `integer` | 选项 3（胜）的交易指数 |
| `data.trade_options.0` | `object` | 选项 0（负）的交易数据 |
| `data.trade_options.0.odds` | `string` | 选项 0（负）的赔率 |
| `data.trade_options.0.trade_index_ratio` | `float` | 选项 0（负）的交易指数占比 |
| `data.trade_options.0.profit_loss_index` | `integer` | 选项 0（负）的盈亏指数 |
| `data.trade_options.0.hot_cold_index` | `float` | 选项 0（负）的冷热指数 |
| `data.trade_options.0.trade_index` | `integer` | 选项 0（负）的交易指数 |
| `data.profit_loss_trend_chart` | `string` | 盈亏走势图数据，为序列化 JSON 字符串，外层键为时间区间（15/30/60/120/240），内层键为序号，值为各选项（0 负 / 1 平 / 3 胜）的盈亏指数 |
| `data.tips` | `array` | 提示文案列表 |
| `data.tips[]` | `string` | 提示文案（含 `<red>` 高亮标记） |

来源：[赛事数据接口说明文档 2.11.3 平台受注倾向 - 交易盈亏](https://jnjr8fzspd.feishu.cn/wiki/KugUwOiMziGWqQkNPngcttsTnoe)
