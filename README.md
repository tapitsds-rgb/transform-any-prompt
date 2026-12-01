# TAP — Transform Any Prompt

**Turn a rough idea into a great prompt for any AI tool — and learn why it works.**

TAP is a free Claude skills plugin. Tell Claude what you want and which AI you're using; TAP gives you a copy-ready prompt tuned for that tool, plus a short explanation so you get better at prompting every time.

Works for everyone — developers, designers, marketers, admin staff, students — in **English, Filipino, or Taglish**.

## What it covers

| Family | Tools |
|---|---|
| 💬 Chat & writing | Claude, ChatGPT, Gemini, Microsoft Copilot, Meta AI, DeepSeek, Grok |
| 🎨 Images | Midjourney, ChatGPT images, Gemini/Imagen, Ideogram, Flux, Canva AI, Adobe Firefly, Stable Diffusion |
| 🎬 Video | Veo, Sora, Kling, Runway, Hailuo, Pika, Luma |
| 💻 Coding | Claude Code, Cursor, GitHub Copilot, Windsurf, app builders |

## Three modes

- **Quick fix** — *"just give me the prompt"* → copy-ready prompt only.
- **Coach** (default) — prompt + what was missing + 3 reasons it works + a variation + next step. Under 120 words of explanation, phone-friendly.
- **Review** — scores your prompt on Goal, Context, Specifics, Format and Fit (out of 25), then fixes it.

## Example

> **You:** pakigawa ng prompt for midjourney, poster ng crewing agency namin

> **TAP:** Kulang ang prompt sa subject, setting, at hugis ng poster.
> ```
> Recruitment poster photo for a Philippine maritime crewing agency, confident Filipino seafarers in crisp navy and white uniforms on the deck of a modern container ship, golden-hour light, calm sea horizon, professional editorial photography, [brand colors] palette, empty clear space at the top for a headline, no text --ar 2:3 --style raw
> ```
> - **Subject at setting** — malinaw kung sino at nasaan, kaya hindi na manghuhula ang AI.
> - **Empty space, no text** — mahina ang Midjourney sa text; idagdag ang headline sa Canva.
> - **--ar 2:3** — portrait na hugis na bagay sa poster.
> …

## Install

### Claude Code
```
/plugin marketplace add tapitsds-rgb/transform-any-prompt
/plugin install tap@tap-marketplace
```

### Claude app (claude.ai, desktop, mobile)
1. Download from the [latest release](https://github.com/tapitsds-rgb/transform-any-prompt/releases/latest):
   - **[tap-plugin.zip](https://github.com/tapitsds-rgb/transform-any-prompt/releases/download/v1.0.0/tap-plugin.zip)** — full plugin. Upload under **Plugins → Upload a plugin**.
   - **[transform-any-prompt-skill.zip](https://github.com/tapitsds-rgb/transform-any-prompt/releases/download/v1.0.0/transform-any-prompt-skill.zip)** — skill only. Upload under **Settings → Capabilities → Skills → Upload skill**.
2. Ask: *"Improve my Midjourney prompt: …"*

## How to use

Just ask naturally:
- "Make my ChatGPT prompt better: write email to client about late delivery"
- "Review my prompt for Veo: a ship at sea"
- "Quick — prompt for a Facebook ad image for our bakery, Ideogram"
- "Ayusin mo ang prompt ko para sa Claude Code: add export button"

## Keeping it current

AI tools change fast. Each guide in `skills/transform-any-prompt/references/` has a **Last reviewed** date. TAP reviews them quarterly — pull requests with updated tips are welcome.

## Contributing

1. Fork the repo and edit the relevant guide in `skills/transform-any-prompt/references/`.
2. Include a before → after example for any new tip.
3. Open a pull request describing what changed and why.

## License

MIT © TAP — [tapsds.com](https://tapsds.com)
