## General

### What is this?

A free, open-source collection of 229 Claude skills built specifically for media professionals. Each skill is a ready-to-use prompt that turns Claude into a specialist for one specific media production task.

### Do I need to code?

No. You copy a skill, paste it into Claude with your material, and get professional-grade output. No coding, no installation, no API keys.

### Is this free?

Yes. MIT license. Free to use, fork, and adapt.

### Does this work with other AI models?

The skills are written for Claude (by Anthropic). Some may work with other models, but they're optimized for Claude's behavior and instruction-following. Results with other models may vary.

### Which version of Claude should I use?

The skills work with any Claude model available through claude.ai. For the best output quality, use the most capable model available to you.

---

## Using Skills

### How do I use a skill?

1. Find the skill file in the `skills/` folder
2. Read the "What You Need To Provide" section
3. Paste the skill into Claude along with your material
4. Get output

See [[Getting Started]] for role-specific recommendations.

### Can I combine multiple skills?

Yes. Most real projects use multiple skills in sequence. See [[Workflows]] for step-by-step guides, or chain skills yourself by passing the output of one as input to the next.

### What does "stable" mean?

A skill marked `✅ stable` has scored ≥ 4.0 out of 5.0 on a six-dimension quality evaluation (coherence, consistency, fluency, relevance, professionalism, actionability). It's safe to use without supervision. See [[How Skills Work]] for the full explanation.

### The output isn't great. What do I do?

See [[Troubleshooting]]. The most common cause is vague inputs — Claude needs specific information about your audience, tone, and context to produce usable output.

### Can I modify a skill for my needs?

Absolutely. Skills are starting points. You can add constraints, change the tone instructions, adjust the output format, or combine parts of different skills. Whatever produces the best result for your workflow.

---

## The Library

### How many skills are there?

229 skills across 15 categories, covering TV documentary, magazine journalism, YouTube, podcast, image prompting, media business, social media, radio/audio, newsletter, PR/communications, screenwriting, data journalism, research, translation, and production support.

### How are skills organized?

By media format first, then by production stage. For example: `skills/youtube/pre-production/hook-generator.md`. This mirrors how media professionals actually think about their work.

### Is there a way to search by task instead of category?

Yes. The [[Skill Index](https://github.com/ur-grue/autopunk-media-skills/blob/main/docs/skill-index.md)](https://github.com/ur-grue/autopunk-media-skills/blob/main/docs/skill-index.md) organizes all skills by what you need to do, not by which category they live in.

### How often are new skills added?

The library is actively maintained. Check the [[CHANGELOG](https://github.com/ur-grue/autopunk-media-skills/blob/main/CHANGELOG.md)](https://github.com/ur-grue/autopunk-media-skills/blob/main/CHANGELOG.md) for recent updates and the [[ROADMAP](https://github.com/ur-grue/autopunk-media-skills/blob/main/ROADMAP.md)](https://github.com/ur-grue/autopunk-media-skills/blob/main/ROADMAP.md) for planned additions.

---

## Contributing

### I have an idea for a skill. How do I submit it?

Open a [[GitHub Issue](https://github.com/ur-grue/autopunk-media-skills/issues)](https://github.com/ur-grue/autopunk-media-skills/issues) using the "Skill Request" template. See [[Contributing]] for the full process.

### I found a skill that gives bad output. What do I do?

Open a GitHub Issue describing the problem. Include the skill name, your input (sanitized if needed), and the output you received. This helps maintainers diagnose and fix the issue.

### Do I need to know Git to contribute?

No. You can submit skill ideas and report problems through GitHub Issues without touching Git. If you want to write a skill yourself, see the technical instructions in [[Contributing]].

---

## Technical

### What's in the `.evals.json` files?

Each skill has a matching evaluation file that stores test cases and quality scores from the G-Eval framework. These are used to track and validate skill quality over time.

### What is `CLAUDE.md`?

This is the repository's internal configuration file that defines the category taxonomy, naming conventions, and rules that guide skill creation and organization. Contributors should reference it when creating new skills.

### What is `SKILL_TEMPLATE.md`?

The standard template all skills must follow. It ensures consistency across the entire library — same frontmatter structure, same sections, same quality expectations.# FAQ

---

## General

### What is this?

A free, open-source collection of 229 Claude skills built specifically for media professionals. Each skill is a ready-to-use prompt that turns Claude into a specialist for one specific media production task.

### Do I need to code?

No. You copy a skill, paste it into Claude with your material, and get professional-grade output. No coding, no installation, no API keys.

### Is this free?

Yes. MIT license. Free to use, fork, and adapt.

### Does this work with other AI models?

The skills are written for Claude (by Anthropic). Some may work with other models, but they're optimized for Claude's behavior and instruction-following. Results with other models may vary.

### Which version of Claude should I use?

The skills work with any Claude model available through claude.ai. For the best output quality, use the most capable model available to you.

---

## Using Skills

### How do I use a skill?

1. Find the skill file in the `skills/` folder
2. Read the "What You Need To Provide" section
3. Paste the skill into Claude along with your material
4. Get output

See [[Getting Started]] for role-specific recommendations.

### Can I combine multiple skills?

Yes. Most real projects use multiple skills in sequence. See [[Workflows]] for step-by-step guides, or chain skills yourself by passing the output of one as input to the next.

### What does "stable" mean?

A skill marked `✅ stable` has scored ≥ 4.0 out of 5.0 on a six-dimension quality evaluation (coherence, consistency, fluency, relevance, professionalism, actionability). It's safe to use without supervision. See [[How Skills Work]] for the full explanation.

### The output isn't great. What do I do?

See [[Troubleshooting]]. The most common cause is vague inputs — Claude needs specific information about your audience, tone, and context to produce usable output.

### Can I modify a skill for my needs?

Absolutely. Skills are starting points. You can add constraints, change the tone instructions, adjust the output format, or combine parts of different skills. Whatever produces the best result for your workflow.

---

## The Library

### How many skills are there?

229 skills across 15 categories, covering TV documentary, magazine journalism, YouTube, podcast, image prompting, media business, social media, radio/audio, newsletter, PR/communications, screenwriting, data journalism, research, translation, and production support.

### How are skills organized?

By media format first, then by production stage. For example: `skills/youtube/pre-production/hook-generator.md`. This mirrors how media professionals actually think about their work.

### Is there a way to search by task instead of category?

Yes. The [[Skill Index](https://github.com/ur-grue/autopunk-media-skills/blob/main/docs/skill-index.md)](https://github.com/ur-grue/autopunk-media-skills/blob/main/docs/skill-index.md) organizes all skills by what you need to do, not by which category they live in.

### How often are new skills added?

The library is actively maintained. Check the [[CHANGELOG](https://github.com/ur-grue/autopunk-media-skills/blob/main/CHANGELOG.md)](https://github.com/ur-grue/autopunk-media-skills/blob/main/CHANGELOG.md) for recent updates and the [[ROADMAP](https://github.com/ur-grue/autopunk-media-skills/blob/main/ROADMAP.md)](https://github.com/ur-grue/autopunk-media-skills/blob/main/ROADMAP.md) for planned additions.

---

## Contributing

### I have an idea for a skill. How do I submit it?

Open a [[GitHub Issue](https://github.com/ur-grue/autopunk-media-skills/issues)](https://github.com/ur-grue/autopunk-media-skills/issues) using the "Skill Request" template. See [[Contributing]] for the full process.

### I found a skill that gives bad output. What do I do?

Open a GitHub Issue describing the problem. Include the skill name, your input (sanitized if needed), and the output you received. This helps maintainers diagnose and fix the issue.

### Do I need to know Git to contribute?

No. You can submit skill ideas and report problems through GitHub Issues without touching Git. If you want to write a skill yourself, see the technical instructions in [[Contributing]].

---

## Technical

### What's in the `.evals.json` files?

Each skill has a matching evaluation file that stores test cases and quality scores from the G-Eval framework. These are used to track and validate skill quality over time.

### What is `CLAUDE.md`?

This is the repository's internal configuration file that defines the category taxonomy, naming conventions, and rules that guide skill creation and organization. Contributors should reference it when creating new skills.

### What is `SKILL_TEMPLATE.md`?

The standard template all skills must follow. It ensures consistency across the entire library — same frontmatter structure, same sections, same quality expectations.