---
name: superc-creator
description: >-
  SuperC 100% 原创自研的一人 AI 自媒体全链路操作系统总入口（零第三方开源依赖，支持 macOS & Windows）。
  当用户说“用 SuperC skill”、“启动 SuperC 系统”、“拆对标”、“找选题”、“写口播稿”、“做封面”、
  “复盘断流”或“进化 skill 规则”时使用。负责全局红线校准，并精准路由至 5 个专职子 Skill。
---

# SuperC Creator · 一人 AI 自媒体全链路总控中心（开源通用版）

本 Skill 是一套 **100% 原创、零外部开源依赖** 的自媒体操作系统总协议与路由器，将全链路拆解为 **5 个专职子 Skill** 按需加载：

```
[1. superc-benchmark 对标拆骨] → [2. superc-topics 选题漏斗] → [3. superc-writer 五步写稿]
                                                                            ↓
[5. superc-retro 实盘复盘与进化]  ←———————————————  [4. superc-cover 双平台商用封面]
```

---

## 路由表（自然语言 → 专职子 Skill）

| 用户意图 / 触发词 | 路由目标子 Skill | 核心职责 |
|---|---|---|
| “拆对标” / “拆这条爆款” / “学这个账号结构” | [superc-benchmark](../superc-benchmark/SKILL.md) | 只拆骨架不抄皮 + 防抄袭安全阀 + 先入进化台实验 |
| “找选题” / “筛选选题” / “下一期拍什么” | [superc-topics](../superc-topics/SKILL.md) | 三路活水进题 + 四道漏斗筛题 + 连载排期 |
| “用 CC skill 写文案” / “写口播稿” / “改稿” | [superc-writer](../superc-writer/SKILL.md) | 严格五步写稿流 + AI 冷酷自审 + 博主原意保真 |
| “做封面” / “换封面字” / “检查封面商用” | [superc-cover](../superc-cover/SKILL.md) | 合规授权底图 + 商用字体 + macOS/Windows 合成 + 250px 质检 |
| “复盘数据” / “分析断流” / “进化 skill” | [superc-retro](../superc-retro/SKILL.md) | 唯一数据真源 + 断流赛马诊断 + 规则三级进化提案 |

---

## 共享内核与本地数据约定

### A. 共享原创内核（位于本目录 `references/`，5 个子 Skill 统一只读）
1. **实战避坑手册**：[references/account_playbook.md](./references/account_playbook.md)
2. **自然爆款抽象结构库**：[references/viral_structures.md](./references/viral_structures.md)
3. **实盘规则进化台**：[references/evolution_lab.md](./references/evolution_lab.md)

### B. 使用者本地账号数据（建议按以下约定在自己项目目录存放）
- `data/works_master.md`：双平台作品数据唯一真源主表
- `data/published_audit.md`：实发最终成片原声与画幅核对台账
- `data/audience.md`：受众画像与商业变现定位说明
- `data/candidates.md`：三栏轻量选题池（本周必拍 / 热点待命 / 粉丝真痛点库）

---

## 全局不可妥协红线

1. **先问“能给什么”**：绝不凭空替创作者编造经历、数字或实操步骤。
2. **默认禁用词清零**：文案与标题 0 处「今天/今天开始」、0 处「你看」、0 处极限词（最/绝对/100%/顶级）、0 处站外引流词、0 处 AI 模板式评论区互动结尾。
3. **法律与商用底线**：严禁洗稿抄袭；严禁承诺保证涨粉/一定赚钱/快速回本；严禁使用非官方外挂或读内存工具抓取个人聊天/平台数据；粉丝提问入库必做隐私脱敏；封面底图与字体必须具备可核验商用授权。
4. **进化安全阀**：复盘产生任何规则新增/转正/淘汰提案，必须由创作者确认后才改写 Skill。
