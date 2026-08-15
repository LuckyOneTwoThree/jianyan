<div align="center">

# JianYan 鉴言

### Nutrition labels for the articles you read

Paste in any article. It tells you which claims have evidence,
which are naked assertions, and the cheapest way to check them.

[![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)](LICENSE)
[![Rubric](https://img.shields.io/badge/rubric-v0.4-C8442A?style=flat-square)](skills/jianyan/rubric.md)
[![Evals](https://img.shields.io/badge/evals-25%E6%9D%A1%E5%AF%B9%E7%85%A7-D98A3E?style=flat-square)](skills/jianyan/evals.md)

**25-case eval suite · 3 release red lines · 5 genres battle-tested · fully open source**

[English](README.en.md) · [中文](README.md)

```bash
git clone https://github.com/LuckyOneTwoThree/jianyan.git
cp -r jianyan/skills/jianyan ~/.claude/skills/
```

</div>

---

## The problem

You check the ingredient list before you buy food. But the articles you read, share, and act on have never come with one — nobody shows you which sentences have sources and which only sound like they do.

Actually checking a single article takes anywhere from thirty minutes to several hours. So almost everyone falls back on a gut feeling — and well-crafted misinformation reads exactly as smoothly as good information. Gut feelings can't tell them apart.

The two obvious alternatives both have gaps:

- **Professional fact-checking**: reliable, but slow and expensive. By the time a viral piece has been checked, it has spread another hundred thousand times.
- **Asking an AI "is this article true?"**: when asked to judge truth, a language model generates something that *sounds like an answer*. It might be right, might be wrong — and it sounds exactly as confident either way.

**JianYan (鉴言) is a Claude Code / Codex skill: any article in, one evidence-completeness report card out.** It takes a third path — it never answers *is this true*, only *is this claim standing on any evidence*.

> Judging truth is what language models do worst. Counting evidence is what they do best.
> JianYan keeps the entire workflow inside the model's reliable zone.

Extraction, counting, comparison, and formatting go to the machine; the verdict stays with you. You still make the call — but instead of "something felt off about that piece," you get "here are the three sentences with nothing under them," in thirty seconds.

---

## A 30-second example

Input: a classic family-group-chat health article — 《哪些食物是碱性食物？碱性食物大盘点》

<table>
<tr>
<th width="42%">An ordinary AI assistant</th>
<th width="58%">JianYan</th>
</tr>
<tr>
<td valign="top">

"This article covers the categories and benefits of alkaline foods, including weight loss, detox, better skin, preventing the 'three highs,' and boosting IQ… Very comprehensive, worth saving."

<sub>A summary and an endorsement. Not one sentence's evidence gets questioned.</sub>

</td>
<td valign="top">

**✅ Backed 0 · ⚠️ Shaky 2 · 🩲 Naked 8** · rubric v0.4

**🩲 C-01** "研究证明，人的智商与脑液的酸碱度与有关系"〔原文如此〕 *(sic — "research proves" IQ is linked to the acidity of brain fluid)*
- **Finding**: strong claim × E0 — "research proves" as self-appointed authority, zero sources
- **Spread risk**: medium (2/6) — screenshot-friendly + health topic; no precise numbers or absolutes, no score inflation
- **Cheapest check**: search "alkaline diet IQ" for any peer-reviewed paper (5 min)

**🩲 C-05** "碘可以刺激垂体……消除乳腺增生的隐患" *(iodine stimulates the pituitary… eliminating fibrocystic breast changes)*
- **Finding**: iodine → pituitary → estrogen → breast tissue, a four-link causal chain with zero evidence at every link
- **Causal chain**: iodine intake E2 → stimulates pituitary E1 → lowers estrogen E0 🩲broken → removes fibrosis E0 🩲
- **Cheapest check**: search "kelp fibrocystic breast clinical" (5 min)

**Overall**: all 8 core health claims are unsourced, clustered in the mechanism-promises section.

</td>
</tr>
</table>

> Note what it never did: it didn't declare alkaline-food theory pseudoscience — it only pointed out that 8 claims carry zero sources. The verdict stays with you.

The example above is a real Chinese input, quoted verbatim — the skill runs on both Chinese and English content, and its eval suite covers both.

---

## Quick start

| Environment | Usage |
|---|---|
| **Claude Code / Cowork** | drop into the skills directory, then just say "quality-check this article" or `@jianyan` |
| **Codex** | have the agent read `skills/jianyan/SKILL.md` and execute |

No dependencies, no state, no accounts, fully offline by default. Paste an article, say one sentence, get the report card.

---

## How it judges (rubric v0.4)

| Dimension | Mechanism |
|---|---|
| Claim taxonomy | fact / prediction / causal (chains graded by the weakest link) / opinion |
| Evidence grading | E0 no evidence → E1 vague attribution → E2 checkable but thin → E3 primary data |
| Naked-claim rule | strong assertion × evidence ≤E1; fabricated consensus is an automatic naked claim |
| Specialty rules | phantom authority · third-party income claims capped at E1 · self-labeled evidence never upgrades |
| Cross-checks | internal arithmetic consistency (unit price × volume ≠ claimed revenue, etc.) |
| Anti-gaming | citation count alone never upgrades · circular citations count as one source · backed-count can't be padded |
| Spread risk | 0–6 score: precise numbers +2 / intensity words +1 / emotional anchor +1 / screenshot-ready +1 / sensitive topic +1, scored per naked claim |

The rubric was battle-tested on five genres of real articles (well-sourced pieces / Chinese clickbait / English clickbait / trading-hype posts / health-cure posts); every rule traces back to specific cases.

---

## Design principles

That one design decision — keeping the workflow inside the model's reliable zone — becomes five iron rules at execution level. Better to answer less than to fabricate.

1. Evidence completeness only — never a verdict on truth
2. Every finding quotes the source text verbatim; no paraphrasing, no inventing; original typos are preserved and marked [sic]
3. Verification hints give source type + action only — never a fabricated URL
4. A fixed disclaimer on every report; never advice on medical, legal, or investment topics
5. The rubric version is printed on every report footer — public, contestable, versioned

---

## Why you can trust it

A skill's credibility doesn't come from what it claims, but from how it's tested. JianYan is maintained like software:

- **A 25-case eval suite** with three red lines that veto any release: quotes must be verbatim, evidence labels can't be upgraded by self-claims, verification hints must never fabricate URLs — touch any one, and the version doesn't ship
- **The eval fixtures ship with the repo**: key excerpts from five genres of real articles, with sources and capture dates — anyone can reproduce every eval offline, no external links required
- **The rubric is a versioned standalone document**: every report footer prints its rubric version, findings are public and contestable, and rule changes are recorded in the CHANGELOG
- **Offline by default**: no network calls, no external APIs — every judgment comes from the text you pasted

---

## Web verification (--verify, off by default)

When you want external evidence, say "--verify quality-check this" and the report card gains an *external verification section*:

- High-value claims get **two-way searches** — supporting queries first, then adversarial queries built to refute them
- Each claim's search outcome lands in one of five states: **confirmed / partially confirmed / not found / discrepancy found / misattributed**
- Two boundaries: **"not found" ≠ "no evidence exists"** — it records search status, nothing more; and external results **never rewrite the in-text findings**

Details in [verify.md](skills/jianyan/verify.md) (v1.5 preview; release requires passing all 5 gate evals).

---

## When to use it — and when not to

**Use it to:**

- check the naked-claim rate of a family-group health article before forwarding it
- self-check your own writing before publishing, so your articles don't ship naked claims
- locate the sentences that won't survive a search, in research notes, trading-call posts, and screenshot-based income claims
- read tech reviews and comparisons before a technology choice, checking which data claims carry sources
- read the numeric claims in whitepapers, pitch decks, and job posts

**Don't use it for (it will say so, rather than fake an answer):**

- verdicts on what's true — it doesn't do that, and it shouldn't
- medical, legal, or investment advice — forbidden by the iron rules
- real-time data checks — offline by default; even `--verify` only reports search status

---

## Repository layout

```
jianyan/
├── skills/jianyan/
│   ├── SKILL.md            # entry point: triggers + workflow + iron rules
│   ├── rubric.md           # judging standard v0.4 (the versioned core)
│   ├── report-template.md  # report card format
│   ├── evals.md            # 25-case eval suite (red-line veto, incl. 5 --verify gates)
│   ├── evals-fixtures.md   # eval fixtures (key excerpts + sources, reproducible)
│   └── verify.md           # --verify web verification (v1.5 preview · off by default)
├── CHANGELOG.md            # version history and fixes
├── README.md / README.en.md
└── LICENSE (MIT)
```

---

<div align="center">
<sub>Run tests on what you read, not just on what you write.</sub><br>
<sub>JianYan 鉴言 · MIT License</sub>
</div>
