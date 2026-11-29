# earnings-reader · 财报季筛选引擎

财报披露期的**确定性筛选流水线**（v3 单段式）：对指定日期（默认昨日，支持区间）新披露的财报，跑纯代码流程——

1. **40% 三线闸门**：营收 / 归母 / 扣非单季同比 >40% 才入围（预告取中枢值倒推单季）
2. **近 4 季三线明细表**：金额 / 同比 / 环比全序列
3. **落库**：监测日报发布飞书「财报记录」文件夹 + 标的写入「重点跟踪标的」多维表格

不做判定（深判转 tenscreener judge），不读财报正文（精读转 jingshui）。数据源：东方财富（免费无额度）。

详见 `SKILL.md`。


---

## invest 技能家族

本技能是个人投资研究技能族 **invest** 的成员（本地 monorepo 开发、按单品仓发布，全族数据流：发现→跟踪→决策）。

| 仓库 | 角色 | 说明 |
|---|---|---|
| [本仓](https://github.com/Ming-H/earnings-reader) | 季频任务·财报筛选 | 财报披露期对指定日期跑确定性流程：40%三线闸门→近4季三线明细→飞书监测日报+台账，无模型判定 |
| [a-share-review](https://github.com/Ming-H/a-share-review) | 日频哨兵·盯盘复盘 | 大盘三板块复盘/关注标的全息卡/公告雷达解读+昨日观察回检，产飞书复盘文档 |
| [tenscreener](https://github.com/Ming-H/tenscreener) | 判定引擎·十倍股分级 | 单标的五问漏斗判定（时代β/行业β/个股α/发现度/风险）+ watch/track 跟踪，Stage1 三线40%硬闸 |
| [jingshui](https://github.com/Ming-H/jingshui) | 方法论·总典 | 静水2008 投资体系：选股方法论/六段式财报分析/选股执行SOP |
| [can-slim](https://github.com/Ming-H/can-slim) | 方法论·体检典 | 欧奈尔《笑傲股市》CAN SLIM 七要素清单 |
| [lynch](https://github.com/Ming-H/lynch) | 方法论·透镜典 | 彼得·林奇六分类/估值尺/避雷清单 |
| [cninfo-disclosure](https://github.com/Ming-H/cninfo-disclosure) | 数据底座 | 巨潮财报/招股书 + 港交所 + 东财券商研报 PDF 供给 |

**安装**（Claude Code 只认平铺一层 `skills/<名>/SKILL.md`）：

```bash
# 用户级
git clone https://github.com/Ming-H/earnings-reader.git ~/.claude/skills/earnings-reader/
# 或项目级
git clone https://github.com/Ming-H/earnings-reader.git <你的项目>/.claude/skills/earnings-reader/
```

> 仅供学习研究，不构成投资建议。
