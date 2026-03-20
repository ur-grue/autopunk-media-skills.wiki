Output not right? These are the most common problems and their fixes.

---

## Output Is Too Generic

**Cause:** Your input was too vague. Claude filled in the gaps with safe, middle-of-the-road assumptions.

**Fix:** Go back to the skill's "What You Need To Provide" section and add specifics you left out. The most common missing inputs are audience (who specifically), tone (what register), and context (what publication/show/channel).

---

## Output Is the Wrong Tone or Register

**Cause:** You didn't specify tone, or you specified it with an adjective ("professional") that Claude interpreted differently than you intended.

**Fix:** Give Claude a concrete example of the tone you want. Paste a paragraph from the publication or show you're writing for and say "Match this register." Adjectives are ambiguous; examples are not.

---

## Output Is Too Long or Too Short

**Cause:** You didn't specify length, or the skill has a default length that doesn't match your need.

**Fix:** State the target explicitly: "200 words," "3 paragraphs," "one page maximum." If you want a specific structure (e.g., "headline + standfirst + 4 paragraphs"), say so.

---

## Output Includes Invented Facts

**Cause:** Claude didn't have enough source material and filled gaps with plausible-sounding information.

**Fix:** Always provide the actual facts, data, quotes, and context. The more raw material you give Claude, the less it needs to invent. For fact-sensitive work (journalism, research, legal), always verify Claude's output against primary sources.

---

## Output Doesn't Match My Publication's Style

**Cause:** Every publication has its own house style, and Claude doesn't know yours unless you tell it.

**Fix:** Either paste your style guide (or key excerpts) alongside the skill, or provide 2–3 examples of published work from your outlet and ask Claude to match the style.

---

## Skill Produces an Error or Confused Output

**Cause:** Possible formatting issue when pasting, or the skill was pasted alongside conflicting instructions.

**Fix:**
1. Paste only the skill — don't combine it with other system prompts or instructions
2. Make sure you copied the full skill file, including the opening instruction lines
3. Start a fresh Claude conversation — prior conversation context can interfere

---

## Output Is Good But Needs a Specific Change

**Fix:** Don't re-run the entire skill. Instead, paste the output back to Claude and give a targeted instruction:

- "Rewrite the opening paragraph to lead with the statistic instead of the anecdote."
- "Shorten this from 400 words to 200 without losing the three key points."
- "Change the tone from conversational to formal broadcast English."

Targeted iteration is faster and more reliable than re-generating from scratch.

---

## A Skill Is Missing for My Use Case

**Fix:** Check the [[Skill Index](https://github.com/ur-grue/autopunk-media-skills/blob/main/docs/skill-index.md)](https://github.com/ur-grue/autopunk-media-skills/blob/main/docs/skill-index.md) — it organizes skills by task, so you might find what you need under a different category name. If it genuinely doesn't exist, see [[Contributing]] to request or submit a new skill.

---

## Still Stuck?

Open a [[GitHub Issue](https://github.com/ur-grue/autopunk-media-skills/issues)](https://github.com/ur-grue/autopunk-media-skills/issues) describing what you tried, what you expected, and what you got. Include the skill name and (if possible) a sanitized version of your input.