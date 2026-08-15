<div align="center">

# 鉴言 JianYan

### 给任何文章贴上「配料表」

拆主张 · 分级 · 点名裸奔 · 附最便宜核实路径<br>
只评证据完备度，永不判真假。

[![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)](LICENSE)
[![Rubric](https://img.shields.io/badge/rubric-v0.4-C8442A?style=flat-square)](skills/jianyan/rubric.md)
[![Evals](https://img.shields.io/badge/evals-25%E6%9D%A1%20%E4%B8%AD%E8%8B%B1%E5%AF%B9%E7%85%A7-D98A3E?style=flat-square)](skills/jianyan/evals.md)

```
git clone → 拷入 ~/.claude/skills/ → 「帮我质检这篇」→ 拿到报告卡
```

</div>

---

## 它是什么

你在超市买食品，会翻过来看配料表。但你每天读的文章、研报、喊单文，从来没有这样一张配料表。

鉴言是一个 Claude Code / Codex 技能：粘贴任何文章，它把文中的核心主张逐条拆出、按文内证据分级（E0–E3）、点名**🩲 裸奔断言**（强断言 × 零证据），并给每条可疑主张附一条 **10 分钟内可完成的手动核实路径**。

> **边界**：它只回答"这句话有没有证据垫着"，永不回答"这句话对不对"。判断权永远在你手里。

---

## ⚡ 30 秒感受一下

**你贴**：一篇《哪些食物是碱性食物？碱性食物大盘点》（家族群爆款）

<table>
<tr>
<th width="42%">普通 AI 助手</th>
<th width="58%">鉴言</th>
</tr>
<tr>
<td valign="top">

「本文介绍了碱性食物的分类和好处，包括瘦身排毒、美容养颜、预防三高、提升智商……内容很全面，建议收藏。」

<sub>全文复述。没人在意"提升智商"四个字需要多少证据。</sub>

</td>
<td valign="top">

**✅ 完备 0 · ⚠️ 存疑 2 · 🩲 裸奔 8** · rubric v0.4

**🩲 C-01** "研究证明，人的智商与脑液的酸碱度与有关系"〔原文如此〕
- **判定**：强度高 × E0 ——「研究证明」式自称权威，零出处
- **传播风险**：中（2/6）——可整句截图 + 健康主题；无精确数字与绝对化词，不灌水
- **最便宜核实**：检索"碱性食物 智商"有无正经期刊论文（5 分钟）

**🩲 C-05** "碘可以刺激垂体……消除乳腺增生的隐患"
- **判定**：碘→垂体→雌激素→乳腺增生，四环因果链，环环零证据
- **因果链**：碘摄入 E2 → 刺激垂体 E1 → 雌激素降低 E0 🩲断 → 消除增生隐患 E0 🩲
- **最便宜核实**：查"海带 乳腺增生"有无临床证据（5 分钟）

**总评**：8 条核心健康断言全部无来源，集中于机制承诺区。

</td>
</tr>
</table>

---

## 🚀 快速开始

```bash
git clone https://github.com/LuckyOneTwoThree/jianyan.git
cp -r jianyan/skills/jianyan ~/.claude/skills/
```

| 环境 | 用法 |
|---|---|
| **Claude Code / Cowork** | 拷入 skills 目录后自动发现，直接说「帮我质检这篇」或 `@jianyan` |
| **Codex** | 让 agent 读 `skills/jianyan/SKILL.md` 执行 |

无依赖、无状态、无账号——粘贴即用。

---

## 🧠 判定体系（rubric v0.4）

| 维度 | 机制 |
|---|---|
| 主张四分 | 事实 / 预测 / 因果（链式因果按最弱环定级）/ 评价 |
| 证据分级 | E0 零证据 → E1 模糊归因 → E2 可查但不足 → E3 一手数据 |
| 裸奔判定 | 断言强度高 × 证据 ≤E1；编造共识直接裸奔 |
| 专项规则 | 幻影权威专条 · 第三方收入断言 ≤E1 · 自称证据不升级 |
| 交叉验证 | 同文数字口径互斥检查（单价 × 单量 ≠ 总收入类） |
| 抗刷分 | 引用数量不升级 · 循环引用按单一来源计 · 完备计数防灌水 |
| 传播风险 | 0–6 定量评分：精确数字 +2 / 强度词 +1 / 情绪锚点 +1 / 可整句截图 +1 / 敏感主题 +1，裸奔条逐条打分 |

判定标准经五种文体实弹压测迭代（规矩文 / 中文水文 / 英文水文 / 喊单文 / 养生文），每条规则可溯源到具体演练。

---

## 🛡 铁律

1. 只评估文内证据完备度，永不输出真假判定
2. 每条判定附逐字原文引文——禁止改写、禁止编造
3. cheapestCheck 只给"信息源类型 + 动作"——禁止编造具体 URL
4. 报告末尾固定免责行；医疗 / 法律 / 投资类永不输出建议
5. rubric 版本号印在每份报告页脚——公开、可反驳、可迭代

---

## 📁 结构

```
jianyan/
├── skills/jianyan/
│   ├── SKILL.md            # 入口：触发条件 + 流程 + 铁律
│   ├── rubric.md           # 判定标准 v0.4（IP 本体，版本化）
│   ├── report-template.md  # 报告卡格式
│   ├── evals.md            # 25 条对照评测（红线一票否决，含 --verify 闸门 5 条）
│   ├── evals-fixtures.md   # 评测素材库（关键片段 + 出处，可复现）
│   └── verify.md           # --verify 联网核实（v1.5 预览 · 默认关闭）
├── CHANGELOG.md          # 版本演进与修复记录（跨包审查先核对本文件）
├── README.md
└── LICENSE (MIT)
```

## 血统

方法论来自 reckoner（证据工程 / 裸奔 / cheapest test）、grill-me（对抗立场）、superpowers（技能形态）。rubric 的每一条规则都在真实水文上打过仗。

<div align="center">
<sub>你的阅读需要被质检，就像你的代码需要单测。</sub><br>
<sub>鉴言 JianYan · MIT License</sub>
</div>
