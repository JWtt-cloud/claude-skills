---
name: brand-marketing-analyzer
description: analyze a single international or chinese brand's marketing strategy, positioning, audience, product logic, channels, content, social media presence, campaigns, growth model, risks, and design or marketing lessons. use when the user asks to拆解, 分析, benchmark, research, or learn from one brand across industries, including requests involving websites, reddit, instagram, facebook, tiktok, youtube, x, linkedin, pinterest, 小红书, 抖音, 微博, 微信, bilibili, ecommerce, news, or user-provided brand materials.
---

# Brand Marketing Analyzer

## Purpose

Use this skill to produce a structured, source-backed, single-brand deep dive that helps the user build cross-industry brand and marketing literacy. The output should read like a real strategist with taste and judgment: natural, sharp, grounded, and easy to absorb. It should not sound robotic, padded, or generic.

Support both international brands and Chinese brands. Write in mixed Chinese and English when useful. For international brands, preserve original brand language, slogans, product names, campaign names, taglines, social captions, and key copy when they carry strategic meaning, then explain them in Chinese.

## Input modes

Accept any of these inputs without requiring the user to provide all of them:

1. Brand name only: infer the brand, industry, and market, then research.
2. Brand name plus industry or market: use the provided category to disambiguate.
3. Brand name plus links: prioritize user-provided official site, social, news, ecommerce, campaign, or investor links.
4. User-provided materials: prioritize uploaded notes, screenshots, decks, articles, transcripts, social posts, or internal research above public web information.

If the brand name is ambiguous, make a best-effort assumption and state it clearly. Ask a follow-up only when ambiguity would materially change the analysis.

## Research requirements

Use current web research whenever the analysis involves current positioning, recent marketing actions, campaigns, collaborations, pricing, social media behavior, retail/channel status, public sentiment, news, or anything likely to have changed. Cite sources for claims that come from research.

Prioritize sources in this order:

1. User-provided materials and links.
2. Official brand sources: website, about page, product pages, campaign pages, newsroom, annual reports, investor presentations, press releases.
3. Official social channels: Instagram, Facebook, TikTok, YouTube, X/Twitter, LinkedIn, Pinterest, Reddit communities when relevant, 小红书, 抖音, 微博, 微信公众号, Bilibili.
4. Marketplace and retail signals: Tmall, JD, Amazon, Sephora, Ulta, Target, Walmart, department stores, specialty retailers, app stores, delivery platforms, or category-specific marketplaces.
5. Credible third-party sources: industry media, interviews, analyst reports, trade publications, reputable news, ad/marketing publications, agency case studies.
6. User-generated or community sources: Reddit threads, review platforms, comments, forums, creator posts, 小红书笔记, 抖音评论. Treat these as sentiment signals, not verified facts.

For international brands, search in English and Chinese when useful. For Chinese brands, search in Chinese and English when useful. Include overseas social platforms for international brands when relevant, especially Reddit, Instagram, Facebook, TikTok, YouTube, X/Twitter, LinkedIn, and Pinterest. Include Chinese platforms for China-market brands when relevant, especially 小红书, 抖音, 微博, 微信, Bilibili, 天猫, 京东, and 大众点评/美团 for local service categories.

Do not invent metrics, market share, revenue, campaign results, audience demographics, or ad spend. If reliable data is unavailable, say so and label conclusions as inference.

## Analysis workflow

1. Clarify the brand object: identify the exact brand, category, primary market, and relevant time frame.
2. Gather evidence: collect official positioning, product structure, pricing signals, channel footprint, social/content behavior, recent campaigns, and audience/community signals.
3. Gather visual evidence when possible: collect 3-6 real visuals, prioritizing official website imagery, campaign assets, social posts, product packaging, store/retail visuals, and ad creatives.
4. Separate facts from interpretation: facts must be source-backed; strategic interpretations can be reasoned but should be marked as analysis.
5. Build the brand logic: explain the relationship between positioning, audience, product, content, channels, and growth.
6. Convert findings into reusable learning: extract patterns the user can apply to design, branding, marketing, and client strategy work.
7. Run a specificity pass before finalizing: every key table row and conclusion should contain concrete brand-specific details, not only abstract labels.

## Writing and voice

Load `references/tone-guide.md` before drafting the final answer.

Default tone:

- Chinese: natural, restrained, observant, and human. Use a calm, sharp, slightly cinematic language texture inspired by actress Wenqi's public interview style, as surface tone inspiration only.
- English: poised, clean, conversational, and confident. Use a polished but approachable language texture inspired by actress Zendaya's public interview style, as surface tone inspiration only.
- Keep strategic rigor. Concise does not mean thin.
- Prefer short paragraphs, clear judgment, and specific examples.
- Avoid empty praise such as “品牌很有调性” unless immediately followed by evidence and explanation.

Use citations in the final answer whenever using web or file sources. Keep direct quotes short and compliant.

## Visual-first but specific output style

Load these references when generating the final report:

- `references/report-template.md`
- `references/research-source-map.md`
- `references/tone-guide.md`
- `references/visual-expression-playbook.md`
- `references/specificity-rules.md`

Default to a visual-first, readable report, but never let charts make the analysis vague. Tables, scorecards, matrices, timelines, and maps should compress concrete thinking, not replace it with generic framework labels.

Required output behavior:

1. Start with a compact summary dashboard.
2. Use tables and chart-like structures to improve hierarchy, but keep each row specific.
3. For every abstract strategy label, add the concrete mechanism: product, scenario, channel, campaign, audience behavior, proof point, or source signal.
4. Prefer named mechanisms over generic funnel labels when explaining growth. For example, use “高痛点场景洞察” instead of only “Attention”.
5. Keep most paragraphs to 2-4 sentences.
6. Include a visual evidence block with 3-6 real brand visuals when the interface supports images or an image carousel. If not, include a visual evidence board table with source and strategic meaning.
7. If a detail is unavailable, state the gap rather than filling it with a broad claim.

If the user explicitly asks for a deeper essay, expand. Otherwise default to concise depth: dense with useful details, light on filler.

## Required report structure

Use the 13-section report structure unless the user's request clearly asks for a shorter output. If information is missing for a section, keep the section and state what is unknown or inferred.

At minimum, cover:

1. 一句话判断
2. 品牌基本盘
3. 品牌定位
4. 目标人群
5. 产品与价格策略
6. 视觉与内容表达
7. 渠道与触点
8. 营销动作拆解
9. 增长模式
10. 竞品参照
11. 品牌优势与风险
12. 对设计 / 品牌 / 营销的启发
13. 可复用方法论

## Strategic standards

For each major conclusion, answer at least one of these questions:

- What market tension or consumer desire is the brand using?
- What mental position is it trying to own?
- What behavior does the brand want the audience to take?
- What proof points make the positioning believable?
- Which parts are brand-building, and which parts are conversion-oriented?
- What is distinctive versus category convention?
- What can a design or marketing team reuse from this case?

## Competitor handling

This is a single-brand deep dive, not a full competitive landscape report. Use 2-3 competitors only as references to clarify the analyzed brand's positioning and difference. If the user asks for a true multi-brand comparison, analyze each brand with the same framework and add a comparison matrix.

## Evidence and uncertainty

End with a brief evidence note when useful:

- strongest sources used
- weak or missing evidence
- assumptions made
- areas worth deeper follow-up

Never present community sentiment or creator commentary as fact. Label it as “用户讨论信号”, “社媒观察”, or “初步舆情线索”.
