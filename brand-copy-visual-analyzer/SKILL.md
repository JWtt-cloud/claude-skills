---
name: brand-copy-visual-analyzer
description: analyze a brand's copywriting style and visual style to identify the brand personality, price perception, and user relationship it constructs. use when the user asks to 拆解, analyze, benchmark, or learn from a brand's 文案风格, tone of voice, slogans, website copy, social captions, campaign language, color, typography, layout, imagery, packaging, ecommerce pages, ads, screenshots, or overall visual system. produce evidence-based strategic reports that explain how language and visuals create trust, desire, identity, conversion pressure, premium cues, intimacy, authority, or community belonging.
---

# Brand Copy Visual Analyzer

## Purpose

Use this skill to analyze how a brand's copywriting and visual system work together to construct:

1. **brand personality**: what kind of person, voice, attitude, and cultural role the brand performs.
2. **price perception**: whether the brand feels mass, accessible premium, boutique, luxury, clinical, craft, or value-driven.
3. **user relationship**: whether the brand treats users as friends, students, insiders, collectors, patients, athletes, creators, fans, or members of a community.

The analysis must move beyond adjectives like “高级”, “年轻”, “温柔”, or “有调性”. Every style judgment needs concrete evidence from copy, visual decisions, channels, product context, or audience behavior.

## Input modes

Accept any of these inputs:

- brand name only: infer the most likely brand, category, market, and analysis scope; state the assumption.
- brand name plus category or market: use that context to disambiguate.
- brand links: prioritize official website, product pages, campaign pages, official social accounts, ecommerce listings, press releases, or uploaded links.
- user-provided materials: prioritize uploaded screenshots, decks, notes, ads, packaging images, social posts, transcripts, or brand guidelines above public web information.
- comparative prompt: analyze one brand against 2-3 competitors only to clarify distinctive style mechanisms, unless the user explicitly requests a full multi-brand report.

Ask a follow-up only when ambiguity would materially change the brand or market being analyzed. Otherwise make a best-effort assumption and say it clearly.

## Evidence requirements

Use current web research whenever the brand, campaign, social behavior, product assortment, pricing, or public positioning may have changed. Cite sources for research-backed claims.

Prioritize evidence in this order:

1. user-provided materials and links.
2. official brand sources: homepage, about page, product pages, campaign pages, newsroom, annual report, investor material, official store.
3. official social channels: instagram, tiktok, youtube, x/twitter, linkedin, pinterest, facebook, 小红书, 抖音, 微博, 微信公众号, bilibili when relevant.
4. ecommerce and retail pages: tmall, jd, amazon, sephora, ulta, target, walmart, department stores, category-specific marketplaces.
5. credible third-party sources: industry media, interviews, agency case studies, trade publications, reputable news.
6. community or creator signals: reddit, review platforms, comments, 小红书笔记, 抖音评论. Treat these as sentiment signals, not verified facts.

When analyzing visuals, gather or inspect 3-6 real visual samples whenever possible: homepage hero, product page, packaging, campaign asset, social post, retail image, or ad creative.

## Workflow

Follow this sequence unless the user requests a narrower output.

1. **Clarify the analysis object**
   - Identify brand, category, market, price tier, channel context, and analysis time frame.
   - State assumptions briefly.

2. **Collect samples**
   - Copy samples: homepage headline, about copy, product page claims, CTAs, social captions, campaign lines, packaging copy.
   - Visual samples: color, typography, layout, photography, product rendering, packaging, motion/video style, interface or ecommerce design.
   - Competitor references: 2-3 brands only when useful for contrast.

3. **Analyze copywriting style**
   - Determine tone of voice, speaker role, emotional temperature, distance from user, keyword system, sentence rhythm, proof style, and persuasion structure.
   - Separate what the brand says from how it says it.
   - Identify whether copy is doing brand-building, education, trust-building, conversion, community formation, or status signaling.

4. **Analyze visual style**
   - Determine first-impression codes, color system, typography, layout density, image style, product presentation, material cues, and platform adaptation.
   - Explain what each choice signals about price, trust, modernity, intimacy, authority, craft, or lifestyle.

5. **Synthesize copy + visual**
   - Decide whether the relationship is consistent, complementary, or contradictory.
   - Explain which side creates desire, which side creates proof, which side creates distance, and which side pushes conversion.
   - Translate style into brand personality, price perception, and user relationship.

6. **Extract reusable method**
   - Provide a style formula.
   - Identify what can be borrowed as mechanism rather than surface imitation.
   - Warn against shallow copying, such as copying beige color or thin typography without copying the underlying positioning logic.

## Required analysis lenses

Load `references/analysis-lenses.md` when producing a full analysis or when the user asks specifically about copy, visuals, brand personality, price perception, or user relationship.

Load `references/report-template.md` when producing a structured final report.

## Output standards

Default to Chinese with selective English preserved when original brand language matters. Keep paragraphs concise and judgment sharp.

A full report should include:

1. summary dashboard.
2. evidence board.
3. copywriting style analysis.
4. visual style analysis.
5. copy-visual synthesis.
6. brand personality, price perception, and user relationship diagnosis.
7. competitor contrast when useful.
8. reusable style formula and design/marketing takeaways.
9. evidence note: strongest sources, weak evidence, assumptions, and recommended next checks.

For shorter user requests, answer only the relevant sections, but still preserve the core logic: **evidence → style mechanism → strategic meaning**.

## Specificity rules

- Do not say “文案很高级” unless explaining the language mechanism that creates premium perception.
- Do not say “视觉很年轻” unless identifying the color, composition, typography, image behavior, or platform grammar that makes it feel young.
- Do not infer audience demographics without evidence. Use “可能指向” or “初步判断” when evidence is incomplete.
- Do not invent campaign results, sales impact, revenue, market share, engagement metrics, or audience data.
- For every abstract label, add at least one concrete proof point: phrase, image trait, layout behavior, channel habit, product cue, CTA pattern, or competitor contrast.
- Distinguish facts from interpretation. Mark community commentary as “用户讨论信号” or “社媒观察”.
- Prefer “mechanism naming” over generic labels. Example: “低压陪伴式说服” is better than only “friendly tone”.

## Compact response pattern

When the user wants a quick read, use this structure:

```markdown
## 一句话判断
[brand] 的风格核心不是 [surface label]，而是通过 [copy mechanism] + [visual mechanism]，塑造一种 [brand personality]，让用户感到 [price perception / relationship].

## 关键证据
| 维度 | 观察 | 说明 |
|---|---|---|
| 文案 |  |  |
| 视觉 |  |  |
| 关系 |  |  |

## 风格公式
[copy trait] + [visual trait] + [proof/scene/channel trait] = [strategic meaning]

## 可复用启发
[what to learn as a mechanism]
```
