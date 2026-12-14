---
name: superc-retro
description: >-
  SuperC Creator 子 Skill（模块 5）：实盘复盘、断流诊断与自我进化引擎。当用户说“复盘数据”、“分析断流”、
  “刚发完数据来了”、“拆新爆款入库”或“进化/瘦身 skill 规则”时使用。覆盖唯一真源更新、二阶流量池诊断、
  自然爆款建库与规则三级升降级提案。
---

# SuperC Retro · 实盘复盘与自我进化引擎

本 Skill 为 [superc-creator](../superc-creator/SKILL.md) 子模块，负责把每一次真实发布数据转化为下一次创作的确定性进化。

## 执行前只读对齐
- [account_playbook.md](../superc-creator/references/account_playbook.md)
- [evolution_lab.md](../superc-creator/references/evolution_lab.md)
- [viral_structures.md](../superc-creator/references/viral_structures.md)
- 本地数据（如有）：`data/works_master.md`、`data/published_audit.md`

## 标准 5 步复盘与进化流程

1. **更新唯一数据真源**：将最新后台截图或口述数据覆盖写入 `data/works_master.md`（注明时间与来源，绝不另起重复行）。
2. **核对实发成片原声**：复盘开头与画幅问题时，核对最终实发成片原声，绝不拿旧草稿误归因；**严格剔除高投流且低完播的假爆款**。
3. **客观断流与分尺诊断**：
   - 绿标正常 + 有平台激励 + 次日二次小推 = **基本排除违规限流**；
   - 对照赛马阈值：短视频 **5 秒完播 < 30%** 易卡基础池急刹车；突破万级通常需 **5 秒完播 ≥ 36% + 均播 ≥ 12 秒**，或走 **超高收藏率（≥ 2.5%、藏 > 赞）硬推流路径**；
   - 主动变现条优先看 **精准涨粉率（≥ 1%） > 收藏率与藏赞比 > 评论区/私信真实咨询 > 泛播放量**；结合跳过率峰值找废话、回看率峰值挖下期独立选题。
4. **自动提出「Skill 进化提案」（AI 提议、创作者拍板）**：
   - 对照发前「一句话押注」判断本次实验成败；
   - 列出 **进化变更清单 + 对应真实数据证据**：
     - 跑出新自然爆款/高转化条 → 提议拆解追加至 [viral_structures.md](../superc-creator/references/viral_structures.md)；
     - 某条 `[实验中]` 连续 2–3 条达标 → 提议转正至 `account_playbook.md` 或对应子 Skill；
     - 某条旧规则连续失效 → 主动报警提议淘汰或加入禁用红线；
   - **安全阀**：必须等创作者点头确认后才改写 Skill 文件。
5. **定期工作台瘦身**：每累计复盘 5–10 条作品，提醒合并重复条款、清理过期升降级记录与被推翻的旧写法，保持整个 Skill 体系精悍锋利。
