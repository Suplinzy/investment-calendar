# 投资日历订阅（Investment Calendar）

一份可订阅到 iPhone / Mac 日历的投资事件日历，覆盖 A股、美股、港股相关的宏观数据、政策会议、公司财报、市场休市与产业会议。

所有事件使用北京时间并标注来源。已确认与预计日期分开显示；预计事件以最终官方公告为准。

## 订阅地址

优先使用 **GitHub Pages**（国内访问较稳定）：

```
https://suplinzy.github.io/investment-calendar/investment-calendar.ics
```

备用 **jsDelivr CDN**（国内有节点）：

```
https://cdn.jsdelivr.net/gh/Suplinzy/investment-calendar@main/investment-calendar.ics
```

原始地址（`raw.githubusercontent.com`，国内可能无法直连）：

```
https://raw.githubusercontent.com/Suplinzy/investment-calendar/main/investment-calendar.ics
```

### iPhone 添加订阅日历

设置 → 日历 → 账户 → 添加账户 → 其他 → 添加已订阅的日历 → 粘贴上面任一链接 → 存储。

### Mac 添加订阅日历

日历 App → 文件 → 新建日历订阅 → 粘贴链接 → 订阅。

## 文件结构

```
investment-calendar/
├── data/
│   └── events.json            # 事件主数据（唯一真相源，只追加不删）
├── gen_ics.py                 # 生成器：JSON -> .ics
├── investment-calendar.ics    # 订阅输出（每次全量重写）
└── README.md
```

## 更新机制

自动化每日核查近期事件，并于每月 1 日、15 日滚动核实未来三个月：

1. 核实未来 7 天重要事件及时间变更；定期查未来三个月官方日程（BLS / 美联储 / 国家统计局 / 央行 / 海关总署 / 交易所 / 财报 / 会展）。
2. 新事件追加到 `data/events.json`；已确认的日期改动保持原 key，历史事件永不删除。
3. 运行 `python3 gen_ics.py`，校验重复 key、必要字段、有效日期及来源时区；成功后原子生成 `.ics`。
4. 核对历史 key 全部保留、VEVENT 与 UID 数目一致，只有确实发生变化时提交和发布。
5. iPhone 在下一次同步时自动拉取最新内容

## 关键设计：稳定 UID

每个事件在 `data/events.json` 中有唯一的语义化 `key`，例如：

- `CN_CPI_2026-10`（中国 2026 年 10 月 CPI）
- `US_NFP_2026-10`（美国 2026 年 10 月非农）
- `CN_LPR_2026-11`（2026 年 11 月 LPR 报价）

输出的 `UID` 固定为 `<key>@investment-calendar`。

这样即使官方临时调整某个事件的日期，重新生成后 UID 不变，iPhone 会**更新**该事件而非**新增**重复事件。这是订阅日历最关键的技术保障。

## 时间与确定性

- 新的境外定时事件记录 `source_datetime`（当地时间）、`source_timezone`（如 America/New_York），由 IANA 时区规则校验与北京时间的一致性，覆盖夏令时和跨日。
- `date_certainty` 可取 `confirmed` 或 `estimated`；已确认日期须有可打开的 HTTPS `source_url`，预计日期醒目显示。
- 日历属于信息提示，不占个人的忙碌时间（TRANSPARENT）。发布时间戳以 UTC 记录。
- 仅发布公开事件；不含个人日程、持仓或账户信息。

## 事件分类

标题前缀用于在日历视图中快速辨识类别：

| 前缀 | 类别 | 内容 |
|------|------|------|
| 【国内】 | 国内宏观 | 中国 PMI、CPI、PPI、进出口、社融、工增社零、房价、工业企业利润 |
| 【海外】 | 海外宏观 | 美国非农、CPI、PPI、零售销售、PCE、GDP |
| 【政策】 | 政策会议 | FOMC 决议与纪要、褐皮书、LPR、中期选举 |
| 【财报】 | 公司财报 | 英伟达、苹果、高通等影响持仓 ETF 的龙头 |
| 【休市】 | 市场休市 | 美股/美债/港股休市与提前收盘 |
| 【会议】 | 会议展览 | APEC、进博会、高交会、车展、乌镇峰会 |

## 数据来源

- 美国劳工统计局（BLS）发布日程
- 美国经济分析局（BEA）
- 美联储（Federal Reserve）日程
- 国家统计局 2026 年主要统计信息发布日程
- 中国人民银行（LPR、金融数据）
- 海关总署
- NYSE / Nasdaq / HKEX 休市安排
- 各公司投资者关系页面
- 会议主办方官方日程

## 免责声明

本日历仅为公开信息整理，用于个人日程提醒，不构成任何投资建议。部分数据发布日期（如央行金融数据）为窗口预计值，以官方实际公告为准。
