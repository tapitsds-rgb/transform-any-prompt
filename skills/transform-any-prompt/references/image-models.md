# Image generators

Covers: Midjourney, ChatGPT image generation (GPT image / DALL·E), Google Gemini / Imagen ("Nano Banana"), Flux, Ideogram, Canva AI (Magic Media), Adobe Firefly, Stable Diffusion, Leonardo.
Last reviewed: 2026-12. Parameters and version numbers change — say "check your current version" when unsure.

## The universal recipe

Write it as one descriptive sentence or a comma-separated list, in this order:

1. **Type of image** — poster, product photo, logo concept, illustration, infographic background, social post.
2. **Subject** — who/what, specific: "Filipino seafarer in a navy officer's uniform", not "a sailor".
3. **Action / pose** — what they are doing.
4. **Setting** — where: "deck of a container ship at a Manila port".
5. **Lighting and time** — golden hour, soft studio light, overcast, neon night. Biggest single mood lever.
6. **Style / medium** — photorealistic, editorial photo, 3D render, flat vector, watercolor, corporate.
7. **Color palette** — brand colors by name or hex.
8. **Composition** — close-up, wide shot, centered, "empty space at top for headline".
9. **Shape** — aspect ratio for where it will be posted (see table).

## Aspect ratios by destination

| Destination | Ratio |
|---|---|
| Facebook / Instagram feed | 4:5 or 1:1 |
| Stories, Reels, TikTok | 9:16 |
| Printed poster | 2:3 or 3:4 |
| Website banner, YouTube thumbnail | 16:9 |

## Family-specific tips

| Tool | What it responds to |
|---|---|
| **Midjourney** | Short descriptive phrases, not instructions ("Create an image of…" is wasted words). Parameters at the end: `--ar 4:5` (shape), `--style raw` (more photographic, less "AI look"), `--stylize` / `--s` (0–1000, how artistic), `--no text` (exclude things), `--v` (version — check current). Weak at exact text: leave empty space and add text later. Use image references (`--sref`, `--cref`/omni-reference) for consistent style or character. |
| **ChatGPT images** | Full natural sentences and conversation ("now make the background darker"). Strong at text inside images — put exact text in quotes: `headline text: "WE ARE HIRING"`. Good for infographics and edits to an uploaded image. |
| **Gemini / Imagen** | Natural sentences; strong at editing uploaded photos ("keep the person, change the background to a port") and at consistent characters across edits. Decent text rendering. |
| **Ideogram** | Best choice when text in the image matters (posters, logos-in-context). Put exact text in quotes. Choose a style preset (Design, Realistic, etc.). |
| **Flux** | Long detailed descriptions in plain language; good realism and text. No Midjourney-style `--` parameters; set ratio in the app. |
| **Canva AI** | Short prompts plus a style choice in the app; generate the visual, then design text in Canva itself. |
| **Adobe Firefly** | Plain descriptions; commercially safer training data; use Generative Fill for edits. |
| **Stable Diffusion** | Comma-separated keywords, weighted terms `(keyword:1.3)`, and a separate **negative prompt** box (e.g. "blurry, extra fingers, watermark, text"). |

## Text in images — the rule of thumb

- Text matters (poster headline, menu)? → ChatGPT images, Ideogram, or Gemini, with the exact words in quotes.
- Using Midjourney / Stable Diffusion? → Ask for "empty clear space at top for headline, no text" and add text in Canva/Photoshop.

## Never

- Real company logos or trademarks, real public figures, or copyrighted characters. Offer an original design instead.

## Before → after

Before: `picture of our coffee for facebook`

After (Midjourney):
```
Product photo of an iced Spanish latte in a clear cup with condensation, on a wooden café counter, soft morning window light, shallow depth of field, warm cream and brown palette, minimal clean background, empty space on the left for text, professional food photography --ar 4:5 --style raw --no text, logos
```
