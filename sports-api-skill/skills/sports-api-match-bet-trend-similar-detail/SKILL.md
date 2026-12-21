---
name: sports-api-match-bet-trend-similar-detail
description: 查询指定比赛胜平负或让球玩法受注倾向的历史相似统计明细，返回胜、平、负各方向的相似历史比赛列表。
---

# 平台受注倾向 - 历史相似统计明细

使用红火赛事数据的 `POST /api/v1/matchBetTrendSimilarDetail`。表单字段用 `multipart/form-data` 发送。

## 请求参数

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `match_id2` | integer | 必填 | 比赛ID（使用竞猜赛程返回的 `match_id2`） |
| `lottery_type` | string | 必填 | 彩种类型：胜平负 `SportteryNWDL`，让球胜平负 `SportteryWDL` |
| `search_type` | string | 必填 | 查询类型：`profit_loss` 盈亏相似；`popularity0` 人气相似-口袋；`popularity2` 人气相似-有料推单 |
| `search_opt` | integer | 可选 | 查询投注配置项：空串 `''` 不过滤，合并胜+平+负三组相似赛事；`0` 负；`1` 平；`3` 胜 |

## 调用示例

从总 Skill 根目录执行。命令由脚本从环境变量读取凭据。

```bash
scripts/request.sh /api/v1/matchBetTrendSimilarDetail match_id2=2830782 lottery_type=SportteryNWDL search_type=profit_loss search_opt=3
```

不按选项过滤时省略 `search_opt` 或传空串：

```bash
scripts/request.sh /api/v1/matchBetTrendSimilarDetail match_id2=2830782 lottery_type=SportteryNWDL search_type=profit_loss search_opt=
```

## 响应处理

先检查 HTTP 状态，再确认业务 `errcode` 为 `0`。错误时返回业务码和 `msg`。

`data.list` 是历史相似比赛列表，按 `serial_no`、主客队简称和 `match_time` 整理。`support_lottery_types` 是该场比赛支持的玩法；`bet_id_list` 以玩法标识为键给出对应玩法 ID。`boundary` 为让球边界值。

### 响应字段映射

对应《赛事数据接口说明文档》2.11.6「平台受注倾向 - 历史相似统计明细」。类型沿用字段表；有明确差异时同时标注示例类型。路径中的 `[]` 表示数组元素，`[{…}]` 表示动态键。

源文档 2.11 字段表在本接口把 `SportteryNWDL` 标为让球胜平负，与附录 3.2 及 `search_opt` 说明不一致；本指南按附录 3.2 标注（`SportteryNWDL` 胜平负、`SportteryWDL` 让球胜平负）。`search_opt` 的说明与附录 3.2 一致（`0` 负、`1` 平、`3` 胜）。

| 响应字段路径 | 文档类型 | 字段说明 |
|---|---|---|
| `data` | 示例 object | 接口业务数据 |
| `data.list` | `array` | 历史相似比赛列表 |
| `data.list[].serial_no` | `string` | 场次编号 |
| `data.list[].match_id` | `string` | 比赛ID |
| `data.list[].match_id2` | `string` | 比赛ID2（赛事分析中台比赛ID） |
| `data.list[].match_time` | `string` | 比赛时间 |
| `data.list[].bet_time` | `string` | 开售/投注截止时间 |
| `data.list[].bet_date` | `string` | 投注日期 |
| `data.list[].league_name` | `string` | 联赛名称 |
| `data.list[].host_name_s` | `string` | 主队简称 |
| `data.list[].guest_name_s` | `string` | 客队简称 |
| `data.list[].boundary` | `string` | 让球边界值 |
| `data.list[].lottery_type` | `string` | 玩法类型 |
| `data.list[].bet_id` | `string` | 玩法ID |
| `data.list[].host_goals` | `string` | 主队进球数 |
| `data.list[].guest_goals` | `string` | 客队进球数 |
| `data.list[].half_host_goals` | `string` | 半场主队进球数 |
| `data.list[].half_guest_goals` | `string` | 半场客队进球数 |
| `data.list[].sale_status` | `string` | 销售状态，1 可售、0 不可售 |
| `data.list[].is_disable` | `string` | 是否禁用，0 否 |
| `data.list[].support_lottery_types` | `array` | 支持的玩法类型列表 |
| `data.list[].support_lottery_types[]` | `string` | 玩法类型标识（SportteryNWDL 胜平负 / SportteryWDL 让球胜平负） |
| `data.list[].bet_id_list` | `object` | 各玩法对应的玩法ID，以玩法标识为键 |
| `data.list[].bet_id_list.SportteryNWDL` | `string` | 胜平负玩法的玩法ID |
| `data.list[].league_color` | `array` | 联赛颜色列表 |
| `data.list[].league_color[]` | `string` | 十六进制颜色值 |

来源：[赛事数据接口说明文档 2.11.6 平台受注倾向 - 历史相似统计明细](https://jnjr8fzspd.feishu.cn/wiki/KugUwOiMziGWqQkNPngcttsTnoe)
