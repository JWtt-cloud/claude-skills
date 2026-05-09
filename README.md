# Claude Skills

A collection of custom skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), focused on brand strategy, marketing analysis, and creative direction.

## Skills

### Brand Copy & Visual Analyzer

> Analyze a brand's copywriting style and visual system to identify the brand personality, price perception, and user relationship it constructs.

**Use when:** You want to deconstruct, analyze, or benchmark a brand's tone of voice, slogans, website copy, social captions, campaign language, color, typography, layout, imagery, packaging, or overall visual system.

**What it produces:** Evidence-based strategic reports explaining how language and visuals create trust, desire, identity, conversion pressure, premium cues, intimacy, authority, or community belonging.

**Workflow:**
1. Clarify the analysis object (brand, category, market, price tier)
2. Collect copy + visual samples from official channels
3. Analyze copywriting style (tone, speaker role, persuasion structure)
4. Analyze visual style (color, typography, layout, image style)
5. Synthesize copy + visual into brand personality / price perception / user relationship
6. Extract reusable style formula

```
brand-copy-visual-analyzer/
├── SKILL.md                        # Core skill definition
├── agents/openai.yaml              # OpenAI agent config
├── assets/icon.svg                 # Skill icon
└── references/
    ├── analysis-lenses.md          # Copy & visual analysis frameworks
    └── report-template.md          # Structured report template
```

---

### Brand Marketing Analyzer

> Deep-dive a single brand's marketing strategy — positioning, audience, product logic, channels, content, campaigns, growth model, and reusable lessons.

**Use when:** You want to deconstruct, analyze, benchmark, or research a brand across any industry. Supports both international and Chinese brands, covering websites, social platforms (Instagram, TikTok, YouTube, X, Xiaohongshu, Douyin, Weibo, etc.), ecommerce, and user-provided materials.

**What it produces:** A 13-section strategic report with visual evidence, competitor references, and actionable takeaways for design, branding, and marketing teams.

**Report structure:**
1. One-Line Verdict
2. Brand Overview
3. Brand Positioning
4. Target Audience
5. Product & Pricing Strategy
6. Visual & Content Expression
7. Channels & Touchpoints
8. Campaign Breakdown
9. Growth Model
10. Competitor Reference
11. Strengths & Risks
12. Takeaways for Design / Branding / Marketing
13. Reusable Methodology

```
brand-marketing-analyzer/
├── SKILL.md                        # Core skill definition
├── agents/openai.yaml              # OpenAI agent config
├── assets/icon.svg                 # Skill icon
└── references/
    ├── report-template.md          # 13-section report template
    ├── research-source-map.md      # Source priority & platform guide
    ├── specificity-rules.md        # Anti-vagueness rules
    ├── tone-guide.md               # Writing voice guidelines
    └── visual-expression-playbook.md  # Visual output standards
```

## Installation

Copy the skill folder into your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/JWtt-cloud/claude-skills.git

# Copy a skill to your local Claude skills directory
cp -r claude-skills/brand-copy-visual-analyzer ~/.claude/skills/
cp -r claude-skills/brand-marketing-analyzer ~/.claude/skills/
```

Skills are automatically detected by Claude Code on next session start.

## License

Personal use. All rights reserved.
