---
name: sports-api-match-trade-distribution
description: 查询指定比赛各玩法的平台交易分布与交易盈亏情况。
---

# 平台交易分布 + 交易盈亏

使用红火赛事数据的 `POST /api/v1/matchTradeDistribution`。表单字段用 `multipart/form-data` 发送。

## 请求参数

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `jc_type` | string | 必填 | 竞猜类型：`jczq`（竞彩足球）或 `dc`（北京单场） |
| `match_id2` | integer | 必填 | 比赛ID（使用竞猜赛程返回的 `match_id2`） |

## 调用示例

从总 Skill 根目录执行。命令由脚本从环境变量读取凭据。

```bash
scripts/request.sh /api/v1/matchTradeDistribution jc_type=jczq match_id2=2830782
```

## 响应处理

先检查 HTTP 状态，再确认业务 `errcode` 为 `0`。错误时返回业务码和 `msg`。

`data.data_tools` 以玩法标识为键，常见键为 `SportteryNWDL`（胜平负）和 `SportteryWDL`（让球胜平负），以 `support_lottery_types` 为准。每个玩法下读取当前交易指数排名、亏损排名、总交易指数、官方亏损/盈利选项及各选项的交易数据（赔率、交易指数占比、盈亏指数、冷热指数、交易指数）。`data_exists` 为 `false` 时没有数据工具数据。

### 响应字段映射

对应《赛事数据接口说明文档》2.11.2「平台交易分布 + 交易盈亏」。类型沿用字段表；有明确差异时同时标注示例类型。路径中的 `[]` 表示数组元素，`[{…}]` 表示动态键。

源文档 2.11 各接口的字段表把选项 `1`/`3` 标为胜/平，与附录 3.2 及 2.11.3 示例提示文案不一致；本指南按附录 3.2 标注（`0` 负、`1` 平、`3` 胜）。本接口字段表把 `SportteryNWDL` 标为让球胜平负、`SportteryWDL` 标为胜平负，与附录 3.2 及本接口示例的 `handicap` 取值（`SportteryNWDL` 为 `"0"`、`SportteryWDL` 为 `"-1"`）相反；本指南按附录 3.2 标注（`SportteryNWDL` 胜平负、`SportteryWDL` 让球胜平负）。

| 响应字段路径 | 文档类型 | 字段说明 |
|---|---|---|
| `data` | 示例 object | 接口业务数据 |
| `data.match_time` | `string` | 比赛时间 |
| `data.data_tools` | `object` | 各玩法的交易工具数据，以玩法标识为键 |
| `data.data_tools.SportteryNWDL` | `object` | 胜平负玩法数据 |
| `data.data_tools.SportteryNWDL.match_id` | `integer` | 比赛ID（数值型） |
| `data.data_tools.SportteryNWDL.match_id2` | `string` | 比赛ID2（赛事分析中台比赛ID） |
| `data.data_tools.SportteryNWDL.handicap` | `string` | 让球数 |
| `data.data_tools.SportteryNWDL.current_trade_rank` | `integer` | 当前交易指数排名 |
| `data.data_tools.SportteryNWDL.loss_rank` | `integer` | 亏损排名 |
| `data.data_tools.SportteryNWDL.total_trade_index` | `integer` | 总交易指数 |
| `data.data_tools.SportteryNWDL.official_loss_options` | `array` | 官方亏损选项列表 |
| `data.data_tools.SportteryNWDL.official_loss_options[]` | `integer` | 亏损选项编号（0 负 / 1 平 / 3 胜） |
| `data.data_tools.SportteryNWDL.official_win_options` | `array` | 官方盈利选项列表 |
| `data.data_tools.SportteryNWDL.official_win_options[]` | `integer` | 盈利选项编号（0 负 / 1 平 / 3 胜） |
| `data.data_tools.SportteryNWDL.trade_options` | `object` | 各选项交易数据，以选项编号为键 |
| `data.data_tools.SportteryNWDL.trade_options.1` | `object` | 选项 1（平）的交易数据 |
| `data.data_tools.SportteryNWDL.trade_options.1.odds` | `string` | 赔率 |
| `data.data_tools.SportteryNWDL.trade_options.1.trade_index_ratio` | `float` | 交易指数占比 |
| `data.data_tools.SportteryNWDL.trade_options.1.profit_loss_index` | `integer` | 盈亏指数 |
| `data.data_tools.SportteryNWDL.trade_options.1.hot_cold_index` | `float` | 冷热指数 |
| `data.data_tools.SportteryNWDL.trade_options.1.trade_index` | `integer` | 交易指数 |
| `data.data_tools.SportteryNWDL.trade_options.3` | `object` | 选项 3（胜）的交易数据 |
| `data.data_tools.SportteryNWDL.trade_options.3.odds` | `string` | 赔率 |
| `data.data_tools.SportteryNWDL.trade_options.3.trade_index_ratio` | `float` | 交易指数占比 |
| `data.data_tools.SportteryNWDL.trade_options.3.profit_loss_index` | `integer` | 盈亏指数 |
| `data.data_tools.SportteryNWDL.trade_options.3.hot_cold_index` | `float` | 冷热指数 |
| `data.data_tools.SportteryNWDL.trade_options.3.trade_index` | `integer` | 交易指数 |
| `data.data_tools.SportteryNWDL.trade_options.0` | `object` | 选项 0（负）的交易数据 |
| `data.data_tools.SportteryNWDL.trade_options.0.odds` | `string` | 赔率 |
| `data.data_tools.SportteryNWDL.trade_options.0.trade_index_ratio` | `float` | 交易指数占比 |
| `data.data_tools.SportteryNWDL.trade_options.0.profit_loss_index` | `integer` | 盈亏指数 |
| `data.data_tools.SportteryNWDL.trade_options.0.hot_cold_index` | `float` | 冷热指数 |
| `data.data_tools.SportteryNWDL.trade_options.0.trade_index` | `integer` | 交易指数 |
| `data.data_tools.SportteryWDL` | `object` | 让球胜平负玩法数据 |
| `data.data_tools.SportteryWDL.match_id` | `integer` | 比赛ID（数值型） |
| `data.data_tools.SportteryWDL.match_id2` | `string` | 比赛ID2（赛事分析中台比赛ID） |
| `data.data_tools.SportteryWDL.handicap` | `string` | 让球数 |
| `data.data_tools.SportteryWDL.current_trade_rank` | `integer` | 当前交易指数排名 |
| `data.data_tools.SportteryWDL.loss_rank` | `integer` | 亏损排名 |
| `data.data_tools.SportteryWDL.total_trade_index` | `integer` | 总交易指数 |
| `data.data_tools.SportteryWDL.official_loss_options` | `array` | 官方亏损选项列表 |
| `data.data_tools.SportteryWDL.official_loss_options[]` | `integer` | 亏损选项编号（0 负 / 1 平 / 3 胜） |
| `data.data_tools.SportteryWDL.official_win_options` | `array` | 官方盈利选项列表 |
| `data.data_tools.SportteryWDL.official_win_options[]` | `integer` | 盈利选项编号（0 负 / 1 平 / 3 胜） |
| `data.data_tools.SportteryWDL.trade_options` | `object` | 各选项交易数据，以选项编号为键 |
| `data.data_tools.SportteryWDL.trade_options.1` | `object` | 选项 1（平）的交易数据 |
| `data.data_tools.SportteryWDL.trade_options.1.odds` | `string` | 赔率 |
| `data.data_tools.SportteryWDL.trade_options.1.trade_index_ratio` | `float` | 交易指数占比 |
| `data.data_tools.SportteryWDL.trade_options.1.profit_loss_index` | `integer` | 盈亏指数 |
| `data.data_tools.SportteryWDL.trade_options.1.hot_cold_index` | `float` | 冷热指数 |
| `data.data_tools.SportteryWDL.trade_options.1.trade_index` | `integer` | 交易指数 |
| `data.data_tools.SportteryWDL.trade_options.3` | `object` | 选项 3（胜）的交易数据 |
| `data.data_tools.SportteryWDL.trade_options.3.odds` | `string` | 赔率 |
| `data.data_tools.SportteryWDL.trade_options.3.trade_index_ratio` | `float` | 交易指数占比 |
| `data.data_tools.SportteryWDL.trade_options.3.profit_loss_index` | `integer` | 盈亏指数 |
| `data.data_tools.SportteryWDL.trade_options.3.hot_cold_index` | `float` | 冷热指数 |
| `data.data_tools.SportteryWDL.trade_options.3.trade_index` | `integer` | 交易指数 |
| `data.data_tools.SportteryWDL.trade_options.0` | `object` | 选项 0（负）的交易数据 |
| `data.data_tools.SportteryWDL.trade_options.0.odds` | `string` | 赔率 |
| `data.data_tools.SportteryWDL.trade_options.0.trade_index_ratio` | `float` | 交易指数占比 |
| `data.data_tools.SportteryWDL.trade_options.0.profit_loss_index` | `integer` | 盈亏指数 |
| `data.data_tools.SportteryWDL.trade_options.0.hot_cold_index` | `float` | 冷热指数 |
| `data.data_tools.SportteryWDL.trade_options.0.trade_index` | `integer` | 交易指数 |
| `data.support_lottery_types` | `array` | 支持的玩法类型列表 |
| `data.support_lottery_types[]` | `string` | 玩法类型标识（SportteryNWDL 胜平负 / SportteryWDL 让球胜平负） |
| `data.sporttery_wdl_boundary` | `string` | 胜平负玩法让球边界值 |
| `data.is_unlock` | `bool` | 是否解锁 |
| `data.data_exists` | `bool` | 是否存在数据工具数据 |

来源：[赛事数据接口说明文档 2.11.2 平台交易分布 + 交易盈亏](https://jnjr8fzspd.feishu.cn/wiki/KugUwOiMziGWqQkNPngcttsTnoe)
