# TAP — Transform Any Prompt: design note

**Intent:** Help every TAP user (technical and non-technical) get better results from any AI tool, and get better at prompting over time. Shared publicly on GitHub.

**Goals**
- Copy-ready prompt tuned to the target tool family (chat, image, video, coding).
- Short coaching that teaches why, in the language the person wrote in (English, Filipino, Taglish).
- Three modes: Quick fix, Coach (default), Review (score /25).

**Non-goals:** running prompts against the tools; storing prompt history; replacing tool documentation.

**Anti-goals:** long essays of tips; invented facts in client-facing prompts; prompts that impersonate real people, brands, or documents.

**Approaches considered**
1. **Built-in guides, reviewed quarterly** (chosen): fast, consistent, works offline of web search.
2. Live web lookup each time: always current but slower and only where search is on.
3. One generic recipe for all tools: simplest, but misses tool-specific levers (Midjourney parameters, video camera language).

**Baseline finding (before the skill):** answers were helpful but long, replied in Filipino even when the user wrote in English, presented version numbers as fact, and had no consistent shape. The skill fixes these with an output contract, per-message language matching, a word budget, and version hedging.

**Structure**
```
.claude-plugin/plugin.json        plugin manifest (name: tap)
.claude-plugin/marketplace.json   lets users /plugin marketplace add the repo
skills/transform-any-prompt/SKILL.md      workflow + output contract
skills/transform-any-prompt/references/   chat, image, video, coding guides
```

**Maintenance:** update each guide's "Last reviewed" date every quarter.
