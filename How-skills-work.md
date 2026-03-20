<html>
<body>
<!--StartFragment--><html><head></head><body><h1>How Skills Work</h1>
<p>Every skill in this library follows the same structure, uses the same quality system, and works the same way. This page explains the internals.</p>
<hr>
<h2>Anatomy of a Skill File</h2>
<p>Each skill is a single Markdown file with a consistent structure:</p>
<h3>Frontmatter</h3>
<p>Every skill begins with YAML frontmatter containing metadata:</p>
<pre><code class="language-yaml">name: hook-generator
status: stable
category: youtube
subcategory: pre-production
version: "1.0"
eval_score: 4.78
tags:
  - hooks
  - video-scripts
  - youtube
  - retention
</code></pre>
<p>Key fields:</p>
<ul>
<li><strong>name</strong> — kebab-case, matches the filename</li>
<li><strong>status</strong> — one of <code>planned</code>, <code>draft</code>, <code>beta</code>, <code>stable</code> (see Quality Badges below)</li>
<li><strong>category / subcategory</strong> — matches the directory path in <code>skills/</code></li>
<li><strong>version</strong> — starts at <code>1.0</code> for new skills</li>
<li><strong>eval_score</strong> — G-Eval score out of 5.0, <code>null</code> until tested</li>
<li><strong>tags</strong> — 2–5 descriptive tags for discoverability</li>
</ul>
<h3>Sections</h3>
<p>After the frontmatter, every skill file contains these sections:</p>
<ol>
<li><strong>Title and description</strong> — what the skill does in one sentence</li>
<li><strong>What You Need To Provide</strong> — the specific inputs Claude needs from you (topic, audience, tone, format, etc.)</li>
<li><strong>The prompt itself</strong> — the full instruction set you paste into Claude</li>
<li><strong>Example</strong> — a realistic input/output pair showing the skill in action</li>
<li><strong>Limitations</strong> — honest notes on what the skill can't do or where it may need human judgment</li>
</ol>
<hr>
<h2>Quality Badges</h2>
<p>Every skill displays a status badge so you know exactly how production-ready it is.</p>

Badge | Status | Meaning
-- | -- | --
🔲 planned | Coming soon | On the roadmap but not written yet
🟡 draft | Written, not tested | Do not use in production
🔵 beta | Tested at least once | Usable — may have rough edges
✅ stable | Scored ≥ 4.0/5 on quality eval | Safe to use without supervision


<p>Only skills that pass a rigorous six-dimension quality evaluation earn <code>stable</code> status.</p>
<hr>
<h2>The Evaluation Framework (G-Eval)</h2>
<p>Skills are scored by Claude against a rubric aligned to real media industry standards. The evaluation tests six dimensions:</p>
<ol>
<li><strong>Coherence</strong> — Does the output hold together logically?</li>
<li><strong>Consistency</strong> — Does it stay on brief and within the defined constraints?</li>
<li><strong>Fluency</strong> — Is the language natural and professional?</li>
<li><strong>Relevance</strong> — Does it actually address what was asked?</li>
<li><strong>Professionalism</strong> — Would you hand this to a colleague without embarrassment?</li>
<li><strong>Actionability</strong> — Can the output be used immediately or does it need substantial rework?</li>
</ol>
<p>Each dimension is scored 1–5. A skill needs an average of ≥ 4.0 across all dimensions to earn <code>stable</code> status.</p>
<p>The full evaluation process is documented in <code>tests/EVAL_FRAMEWORK.md</code>.</p>
<hr>
<h2>File Locations</h2>
<p>Skills follow a strict directory structure:</p>
<pre><code>skills/
├── tv-documentary/
│   ├── development/
│   ├── pre-production/
│   ├── scripting/
│   ├── post-production/
│   ├── localization/
│   └── business/
├── magazine-journalism/
│   ├── ideation/
│   ├── writing/
│   ├── editing/
│   ├── investigation/
│   ├── fact-checking/
│   ├── legal/
│   └── distribution/
├── youtube/
│   ├── pre-production/
│   ├── scripting/
│   ├── post-production/
│   ├── channel-strategy/
│   ├── business/
│   └── analytics/
└── ... (same pattern for all categories)
</code></pre>
<p>The path tells you the category and production stage: <code>skills/youtube/pre-production/hook-generator.md</code> is a YouTube skill for the pre-production stage.</p>
<hr>
<h2>Evals Files</h2>
<p>Each skill has a matching <code>.evals.json</code> file alongside it in the same directory. This file stores test cases and evaluation results:</p>
<pre><code class="language-json">{
  "skill_name": "hook-generator",
  "status": "passed",
  "test_cases": [...]
}
</code></pre>
<hr>
<h2>The Skill Template</h2>
<p>All skills are written using <code>SKILL_TEMPLATE.md</code> as a starting point. Contributors must follow the template exactly — this ensures consistency across the entire library. The template is in the repository root.</p>
<hr>
<h2>How To Use Any Skill</h2>
<ol>
<li>Navigate to the skill file in <code>skills/</code></li>
<li>Read the <strong>"What You Need To Provide"</strong> section</li>
<li>Copy the prompt section</li>
<li>Paste it into Claude along with your specific material</li>
<li>Review and refine the output</li>
</ol>
<p>That's the complete process. No API keys, no setup, no installation.</p></body></html><!--EndFragment-->
</body>
</html>