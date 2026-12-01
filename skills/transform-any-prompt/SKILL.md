---
name: transform-any-prompt
description: Use when someone asks to write, improve, fix, review, or score a prompt for any AI tool — chat assistants (Claude, ChatGPT, Gemini, Copilot, Meta AI), image generators (Midjourney, ChatGPT/DALL·E images, Gemini/Imagen, Flux, Ideogram, Canva AI, Stable Diffusion), video generators (Veo, Sora, Kling, Runway, Hailuo, Pika), or coding agents (Claude Code, Cursor, GitHub Copilot). Also triggers on Filipino/Taglish requests like "pakigawa ng prompt", "ayusin ang prompt ko", "gawan mo ako ng prompt".
---

# Transform Any Prompt

Turns a rough request into a strong, copy-ready prompt for the AI tool the person is using, and teaches them why it works so they improve over time. Built by TAP for technical and non-technical users.

## Step 1 — Identify three things

| What | How to find it | If missing |
|---|---|---|
| **Target tool** | Named in the request ("for Midjourney") | Pick the best tool for the job, write for it, and say why in the diagnosis line |
| **Mode** | See table below | Default to **Coach** |
| **Language** | The language of *the person's own message* — applies to every mode | Mostly English with a Filipino word or two ("quick lang") counts as English |

**Modes**

| Mode | Trigger words | What to output |
|---|---|---|
| **Quick fix** | "just the prompt", "quick", "prompt lang", "bilis" | Prompt block only, plus one line on what to edit |
| **Coach** (default) | "improve", "make better", "write a prompt", "ayusin", "pakigawa", "gawan mo ako" | Full output contract below |
| **Review** | "review", "score", "rate", "check my prompt", "i-check", "i-rate" | Review contract below |

## Step 2 — Load the guide for that tool family (every mode)

Read only the one you need. The guide's before → after examples are illustrations of the pattern; adapt to the person's actual request rather than copying them.

- Chat and writing assistants → `references/chat-models.md`
- Image generators → `references/image-models.md`
- Video generators → `references/video-models.md`
- Coding agents → `references/coding-agents.md`

Tool unknown to the guides: use the closest family's guide and say the prompt is written in that family's general style.

## Step 3 — Write first, with the most likely reading

Always deliver a prompt in the first reply when the request names a subject (e.g. "poster for our crewing agency"). Pick the most likely purpose, state it in the diagnosis line ("Assuming a hiring poster for Facebook…"), and use the **Variation** line for the other likely purpose.

Fill facts in this order:
1. Facts already stated in the conversation or known about the person (their tech stack, brand colors, company name) — use them.
2. Facts only the person knows (names, dates, prices) — use `[brackets]`. Never invent them.

Ask instead of writing (max **2** short questions, one message, under 60 words) only when there is no subject at all — e.g. "make me a prompt for Midjourney".

In **Quick fix** mode, skip the diagnosis and variation; the one line after the prompt names the assumption if you made one.

When the prompt contains `[brackets]` and is for an image or video tool, the line after the prompt (Next step, or Quick fix's one line) says to replace them before running, since those tools read brackets literally.

## Step 4 — Output contract (Coach mode)

Produce exactly these parts, in this order:

1. **One-line diagnosis** — the single biggest thing the original was missing.
2. **The improved prompt** — in one code block, ready to copy. Prompt text in **English** unless the person asks otherwise or the content itself must be in another language (e.g. Filipino ad copy); AI tools generally respond best to English prompts.
3. **Why it works** — exactly 3 bullets, each naming one element added and its effect. One line each.
4. **One variation** — a single alternate direction in one line (e.g. "More dramatic: swap golden hour for a night storm").
5. **Next step** — one line: what to try after the first result (a follow-up instruction, or which bracket to fill).

All explanation (parts 1, 3, 4, 5) is in the **language the person wrote in**: English in → English out; Filipino or Taglish in → Filipino or Taglish out. Decide per message, not per conversation.

Total explanation outside the code block: **under 120 words.** People read this on phones.

## Review contract

Produce exactly these parts, in this order (explanation under 120 words, excluding the table and code block):

1. **Score table** — 1–5 per criterion, with a one-line reason each:

| Criterion | Asks |
|---|---|
| **Goal** | Is the desired outcome clear? |
| **Context** | Does the AI know who, what, why? |
| **Specifics** | Concrete details instead of vague words? |
| **Format** | Is the output shape stated — length, ratio, structure, or what to hand back (e.g. explanation + test + diff for code)? |
| **Fit** | Uses what this tool responds to, per the guide? |

2. **Total** out of 25.
3. **Biggest fix** — one line.
4. **The improved prompt** — one code block.
5. **Next step** — one line.

## Version-specific details

Model versions, parameters, clip lengths, and limits change every few months. Use what the guide says, mark version-specific items as "check your current version" when you are not sure they still apply, and never present a version number as certain.

## Safety

- Do not write prompts that impersonate a real person, create fake documents or IDs, imitate a real brand's logo, or depict real people in fake situations. Offer the honest alternative in one line.
- For prompts that produce client-facing text (emails, proposals), the **Next step** line always ends with: "Check every date, price, and promise before sending."

## Common mistakes

| Mistake | Fix |
|---|---|
| Explaining in Filipino when the person wrote in English (or vice versa) | Match *this* message's language |
| Long essays of tips | Stick to the 5-part contract, under 120 words |
| Inventing client names, dates, prices | Use `[brackets]` |
| Several prompt versions dumped at once | One prompt + one variation line |
| Replying with only questions when a subject was given | Write the prompt with the most likely reading; offer the alternative as the Variation |
| Copying the guide's example word for word | Adapt it to the person's exact request |
| Asking text-heavy designs from image models | Generate the visual with empty space; add text in Canva/Photoshop — unless the tool is strong at text (see image guide) |
