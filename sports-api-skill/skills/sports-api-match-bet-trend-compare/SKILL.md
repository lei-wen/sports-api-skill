---
name: sports-api-match-bet-trend-compare
description: 查询指定比赛胜平负或让球玩法受注倾向的数据对比，包括各平台机构、人气与交易量的占比情况。
---

# 平台受注倾向 - 数据对比

使用红火赛事数据的 `POST /api/v1/matchBetTrendCompare`。表单字段用 `multipart/form-data` 发送。

## 请求参数

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `lottery_type` | string | 必填 | 彩种类型：胜平负 `SportteryNWDL`，让球胜平负 `SportteryWDL` |
| `match_id2` | integer | 必填 | 比赛ID（使用竞猜赛程返回的 `match_id2`） |

## 调用示例

从总 Skill 根目录执行。命令由脚本从环境变量读取凭据。

```bash
scripts/request.sh /api/v1/matchBetTrendCompare lottery_type=SportteryNWDL match_id2=2830782
```

## 响应处理

先检查 HTTP 状态，再确认业务 `errcode` 为 `0`。错误时返回业务码和 `msg`。

`data.list` 按平台列出交易占比，按 `sort_val` 排序。源示例包含竞彩官方、百家平均、必发、平台交易、平台人气、官网人气和有料好单支持率。各平台 `trade_options` 中 `ratio` 的示例类型不统一，既有字符串（如 `"0.281"`）也有数字（如 `0.19`），展示前按数值读取。

### 响应字段映射

对应《赛事数据接口说明文档》2.11.5「平台受注倾向 - 数据对比」。类型沿用字段表；有明确差异时同时标注示例类型。路径中的 `[]` 表示数组元素，`[{…}]` 表示动态键。

源文档 2.11 各接口的字段表把选项 `1`/`3` 标为胜/平，与附录 3.2 不一致；本指南按附录 3.2 标注（`0` 负、`1` 平、`3` 胜）。

| 响应字段路径 | 文档类型 | 字段说明 |
|---|---|---|
| `data` | 示例 object | 接口业务数据 |
| `data.list` | `array` | 各平台交易数据对比列表 |
| `data.list[].platform_cn` | `string` | 平台名称（如"竞彩官方"、"百家平均"、"必发"） |
| `data.list[].sort_val` | `integer` | 排序值 |
| `data.list[].platform_id` | `integer` | 平台ID |
| `data.list[].trade_options` | `object` | 各选项的交易占比，以选项编号为键 |
| `data.list[].trade_options.1` | `object` | 选项 1（平）的交易占比 |
| `data.list[].trade_options.1.ratio` | `string` / `float` | 选项 1（平）的交易占比，示例中既有字符串也有数字 |
| `data.list[].trade_options.0` | `object` | 选项 0（负）的交易占比 |
| `data.list[].trade_options.0.ratio` | `string` / `float` | 选项 0（负）的交易占比，示例中既有字符串也有数字 |
| `data.list[].trade_options.3` | `object` | 选项 3（胜）的交易占比 |
| `data.list[].trade_options.3.ratio` | `string` / `float` | 选项 3（胜）的交易占比，示例中既有字符串也有数字 |
| `data.match_time` | `string` | 比赛时间 |
| `data.bet_time` | `string` | 开售/投注截止时间 |
| `data.host_name_s` | `string` | 主队简称 |
| `data.guest_name_s` | `string` | 客队简称 |
| `data.handicap` | `string` | 让球数 |

来源：[赛事数据接口说明文档 2.11.5 平台受注倾向 - 数据对比](https://jnjr8fzspd.feishu.cn/wiki/KugUwOiMziGWqQkNPngcttsTnoe)
