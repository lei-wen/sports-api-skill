---
name: sports-api-match-trade-rank
description: 查询指定日期的竞彩足球或北京单场比赛的投注趋势概况与交易排名。
---

# 比赛交易排名

使用红火赛事数据的 `POST /api/v1/matchDataTrendRank`。表单字段用 `multipart/form-data` 发送。

## 请求参数

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `jc_type` | string | 必填 | 竞猜类型：`jczq`（竞彩足球）或 `dc`（北京单场） |
| `date` | string | 可选 | 日期，例如 `2026-12-17`；省略时取当天 |

## 调用示例

从总 Skill 根目录执行。命令由脚本从环境变量读取凭据。

```bash
scripts/request.sh /api/v1/matchDataTrendRank jc_type=jczq date=2026-12-17
```

## 响应处理

先检查 HTTP 状态，再确认业务 `errcode` 为 `0`。错误时返回业务码和 `msg`。

`data.list` 按比赛列出交易趋势。`data_exists` 为 `true` 时从 `data_tools` 读取当前交易指数排名（`current_trade_rank`）、亏损排名（`loss_rank`）、总交易指数（`total_trade_index`）、官方亏损选项（`official_loss_options`）及各选项交易指数占比（`trade_options`）。`data.current_time` 是服务器当前时间。进球数为 `-1` 表示未开赛或延期。

### 响应字段映射

对应《赛事数据接口说明文档》2.11.1「比赛交易排名」。类型沿用字段表；有明确差异时同时标注示例类型。路径中的 `[]` 表示数组元素，`[{…}]` 表示动态键。

源文档 2.11 各接口的字段表把选项 `1`/`3` 标为胜/平，与附录 3.2 及 2.11.3 示例提示文案不一致；本指南按附录 3.2 标注（`0` 负、`1` 平、`3` 胜）。2.11 字段表在部分位置把 `SportteryNWDL`/`SportteryWDL` 的玩法名称写反；本指南按附录 3.2 标注（`SportteryNWDL` 胜平负、`SportteryWDL` 让球胜平负）。

| 响应字段路径 | 文档类型 | 字段说明 |
|---|---|---|
| `data` | 示例 object | 接口业务数据 |
| `data.list` | `array` | 比赛数据趋势列表 |
| `data.list[].serial_no` | `string` | 场次编号 |
| `data.list[].match_id` | `string` | 比赛ID |
| `data.list[].match_id2` | `string` | 比赛ID2（赛事分析中台比赛ID） |
| `data.list[].match_time` | `string` | 比赛时间 |
| `data.list[].bet_time` | `string` | 开售/投注截止时间 |
| `data.list[].bet_date` | `string` | 投注日期 |
| `data.list[].league_name` | `string` | 联赛名称 |
| `data.list[].host_name_s` | `string` | 主队简称 |
| `data.list[].guest_name_s` | `string` | 客队简称 |
| `data.list[].lottery_type` | `string` | 玩法类型 |
| `data.list[].bet_id` | `string` | 玩法ID |
| `data.list[].host_goals` | `string` | 主队进球数，-1 表示未开赛或延期 |
| `data.list[].guest_goals` | `string` | 客队进球数，-1 表示未开赛或延期 |
| `data.list[].half_host_goals` | `string` | 半场主队进球数，-1 表示未开赛或延期 |
| `data.list[].half_guest_goals` | `string` | 半场客队进球数，-1 表示未开赛或延期 |
| `data.list[].sale_status` | `string` | 销售状态，1 可售、0 不可售 |
| `data.list[].is_disable` | `string` | 是否禁用，0 否 |
| `data.list[].lottery_types` | `array` | 支持的玩法类型列表 |
| `data.list[].lottery_types[]` | `string` | 玩法类型标识（SportteryNWDL 胜平负 / SportteryWDL 让球胜平负） |
| `data.list[].league_color` | `array` | 联赛颜色列表 |
| `data.list[].league_color[]` | `string` | 十六进制颜色值 |
| `data.list[].data_exists` | `bool` | 是否存在数据工具数据 |
| `data.list[].data_tools` | `object` | 数据工具信息 |
| `data.list[].data_tools.match_id` | `integer` | 比赛ID（数值型） |
| `data.list[].data_tools.current_trade_rank` | `integer` | 当前交易指数排名 |
| `data.list[].data_tools.loss_rank` | `integer` | 亏损排名 |
| `data.list[].data_tools.total_trade_index` | `integer` | 总交易指数 |
| `data.list[].data_tools.official_loss_options` | `array` | 官方亏损选项列表 |
| `data.list[].data_tools.official_loss_options[]` | `integer` | 亏损选项编号（0 负 / 1 平 / 3 胜） |
| `data.list[].data_tools.trade_options` | `object` | 各选项交易指数占比，以选项编号为键 |
| `data.list[].data_tools.trade_options.1` | `object` | 选项 1（平）的交易指数占比对象 |
| `data.list[].data_tools.trade_options.1.trade_index_ratio` | `float` | 选项 1（平）的交易指数占比 |
| `data.list[].data_tools.trade_options.3` | `object` | 选项 3（胜）的交易指数占比对象 |
| `data.list[].data_tools.trade_options.3.trade_index_ratio` | `float` | 选项 3（胜）的交易指数占比 |
| `data.list[].data_tools.trade_options.0` | `object` | 选项 0（负）的交易指数占比对象 |
| `data.list[].data_tools.trade_options.0.trade_index_ratio` | `float` | 选项 0（负）的交易指数占比 |
| `data.list[].boundary` | `integer` / `string` | 让球边界值，示例中既有数字（0）也有字符串（"-2"、"-3"） |
| `data.list[].is_unlock` | `bool` | 是否解锁 |
| `data.current_time` | `string` | 当前服务器时间 |

来源：[赛事数据接口说明文档 2.11.1 比赛交易排名](https://jnjr8fzspd.feishu.cn/wiki/KugUwOiMziGWqQkNPngcttsTnoe)
