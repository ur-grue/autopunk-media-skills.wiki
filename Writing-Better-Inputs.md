<html>
<body>
<!--StartFragment--><html><head></head><body>
<p>The quality of what Claude gives you depends almost entirely on what you give Claude. This page covers the most common ways to improve your inputs so output is usable on the first try.</p>
<hr>
<h2>The Golden Rule</h2>
<p><strong>Be specific about what you want, not vague about what you need.</strong></p>
<p>"Write me something about climate change" will produce generic output. "Write a 200-word newsletter teaser for a 3,000-word investigative piece about methane leaks in abandoned coal mines in Appalachia, aimed at an audience of environmental policy professionals" gives Claude everything it needs.</p>
<hr>
<h2>What Every Skill Needs</h2>
<p>Every skill file has a <strong>"What You Need To Provide"</strong> section. Read it. It lists exactly what Claude needs from you. The more of those fields you fill in with real, specific information, the better the output.</p>
<p>Common inputs across skills:</p>
<ul>
<li><strong>Topic / subject</strong> — what the piece is about, as specifically as possible</li>
<li><strong>Audience</strong> — who will read/watch/listen to this, their level of knowledge, their expectations</li>
<li><strong>Tone</strong> — the register and voice (formal, conversational, provocative, measured, etc.)</li>
<li><strong>Format constraints</strong> — word count, structure requirements, platform limitations</li>
<li><strong>Context</strong> — what publication, show, or channel this is for; what came before; what comes next</li>
</ul>
<hr>
<h2>Five Ways To Immediately Improve Output</h2>
<h3>1. Give Claude a role context</h3>
<p>Instead of jumping straight to the task, tell Claude who it's working for and what the environment is.</p>
<p><strong>Weak:</strong> "Write a headline for this story."</p>
<p><strong>Strong:</strong> "You're writing headlines for a broadsheet newspaper's front page. The audience expects authority and precision, not clickbait. Write a headline for this story."</p>
<h3>2. Provide a real example of what "good" looks like</h3>
<p>If you have an example of the quality level or style you want, paste it in. Claude calibrates to examples better than to adjectives.</p>
<p><strong>Weak:</strong> "Make it sound prestigious."</p>
<p><strong>Strong:</strong> "Match the tone and register of this example: [paste a real paragraph from the publication you're writing for]."</p>
<h3>3. Specify what you DON'T want</h3>
<p>Negative constraints are powerful. If there's a common failure mode you want to avoid, say so.</p>
<p>"Do not use clichés. Do not start with a question. Do not use the phrase 'in today's world.'"</p>
<h3>4. Include the material, not just the task</h3>
<p>If you're asking Claude to write a press release, give it the actual facts, quotes, and context — not just "write a press release about our new documentary." The more raw material Claude has, the less it invents.</p>
<h3>5. State the stakes</h3>
<p>Tell Claude why this matters and how the output will be used. "This pitch treatment will be read by the Head of Commissioning at Channel 4" produces different output than "write a pitch treatment."</p>
<hr>
<h2>Common Mistakes</h2>

Mistake | Why It Hurts | Fix
-- | -- | --
Vague audience ("general audience") | Claude has no one to write for | Name a specific reader type with context
No tone guidance | Claude defaults to generic helpful | State the register explicitly
Placeholder inputs ("Insert topic here") | Claude can't demonstrate real quality | Always use a real topic, even if fictional
Asking for too many things at once | Output becomes shallow across everything | Use one skill at a time, chain them via [[Workflows]]
Not reading the skill's "What You Need To Provide" | Missing critical inputs | Always read this section first


<hr>
<h2>Advanced: Iterating on Output</h2>
<p>If the first output is close but not right:</p>
<ol>
<li><strong>Tell Claude what's wrong specifically</strong> — "The tone is too casual for this publication" is useful. "Make it better" is not.</li>
<li><strong>Paste the output back and ask for a targeted edit</strong> — "Rewrite paragraphs 2 and 3 with more specific data points."</li>
<li><strong>Adjust one variable at a time</strong> — Change the tone, or the length, or the angle. Not all three simultaneously.</li>
</ol>
<hr>
<h2>Further Reading</h2>
<ul>
<li>[[Troubleshooting]] — when output is off, these are the most common causes</li>
<li>[[How Skills Work]] — understanding what's inside a skill file</li>
<li><a href="https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview">Anthropic's prompting documentation</a> — general prompting best practices for Claude</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Writing Better Inputs

The quality of what Claude gives you depends almost entirely on what you give Claude. This page covers the most common ways to improve your inputs so output is usable on the first try.

---

## The Golden Rule

**Be specific about what you want, not vague about what you need.**

"Write me something about climate change" will produce generic output. "Write a 200-word newsletter teaser for a 3,000-word investigative piece about methane leaks in abandoned coal mines in Appalachia, aimed at an audience of environmental policy professionals" gives Claude everything it needs.

---

## What Every Skill Needs

Every skill file has a **"What You Need To Provide"** section. Read it. It lists exactly what Claude needs from you. The more of those fields you fill in with real, specific information, the better the output.

Common inputs across skills:

- **Topic / subject** — what the piece is about, as specifically as possible
- **Audience** — who will read/watch/listen to this, their level of knowledge, their expectations
- **Tone** — the register and voice (formal, conversational, provocative, measured, etc.)
- **Format constraints** — word count, structure requirements, platform limitations
- **Context** — what publication, show, or channel this is for; what came before; what comes next

---

## Five Ways To Immediately Improve Output

### 1. Give Claude a role context

Instead of jumping straight to the task, tell Claude who it's working for and what the environment is.

**Weak:** "Write a headline for this story."

**Strong:** "You're writing headlines for a broadsheet newspaper's front page. The audience expects authority and precision, not clickbait. Write a headline for this story."

### 2. Provide a real example of what "good" looks like

If you have an example of the quality level or style you want, paste it in. Claude calibrates to examples better than to adjectives.

**Weak:** "Make it sound prestigious."

**Strong:** "Match the tone and register of this example: [paste a real paragraph from the publication you're writing for]."

### 3. Specify what you DON'T want

Negative constraints are powerful. If there's a common failure mode you want to avoid, say so.

"Do not use clichés. Do not start with a question. Do not use the phrase 'in today's world.'"

### 4. Include the material, not just the task

If you're asking Claude to write a press release, give it the actual facts, quotes, and context — not just "write a press release about our new documentary." The more raw material Claude has, the less it invents.

### 5. State the stakes

Tell Claude why this matters and how the output will be used. "This pitch treatment will be read by the Head of Commissioning at Channel 4" produces different output than "write a pitch treatment."

---

## Common Mistakes

| Mistake | Why It Hurts | Fix |
|---------|-------------|-----|
| Vague audience ("general audience") | Claude has no one to write for | Name a specific reader type with context |
| No tone guidance | Claude defaults to generic helpful | State the register explicitly |
| Placeholder inputs ("Insert topic here") | Claude can't demonstrate real quality | Always use a real topic, even if fictional |
| Asking for too many things at once | Output becomes shallow across everything | Use one skill at a time, chain them via [[Workflows]] |
| Not reading the skill's "What You Need To Provide" | Missing critical inputs | Always read this section first |

---

## Advanced: Iterating on Output

If the first output is close but not right:

1. **Tell Claude what's wrong specifically** — "The tone is too casual for this publication" is useful. "Make it better" is not.
2. **Paste the output back and ask for a targeted edit** — "Rewrite paragraphs 2 and 3 with more specific data points."
3. **Adjust one variable at a time** — Change the tone, or the length, or the angle. Not all three simultaneously.

---

## Further Reading

- [[Troubleshooting]] — when output is off, these are the most common causes
- [[How Skills Work]] — understanding what's inside a skill file
- [[Anthropic's prompting documentation](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) — general prompting best practices for Claude