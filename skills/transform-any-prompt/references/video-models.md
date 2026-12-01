# Video generators

Covers: Google Veo, OpenAI Sora, Kling, Runway, Hailuo (MiniMax), Pika, Luma, and similar text-to-video and image-to-video tools.
Last reviewed: 2026-12. Clip lengths, audio support, and features change quickly — say "check your current version" for any limit.

## The universal recipe — write it like a cinematographer's shot

1. **Shot type** — wide, close-up, aerial drone, over-the-shoulder, tracking.
2. **Subject** — specific and visual: "red-hulled container ship stacked with colorful containers".
3. **Action** — what moves and how: "cutting through gentle waves, white wake trailing".
4. **Setting** — where and when.
5. **Camera movement** — slow dolly-in, pan left, orbit, static, handheld, rising crane shot. Without this, the camera moves randomly.
6. **Lighting and mood** — golden hour, overcast, night with harbor lights.
7. **Style** — realistic documentary, cinematic film, 3D animation, anime.
8. **Audio** (only for tools/versions that generate sound — recent Veo and Sora versions do; check yours) — ambient sounds, dialogue in quotes, "no music" if wanted.

## Golden rules

- **One shot, one action per prompt.** Clips are short (often 5–10 seconds). For a longer video, write several prompts reusing the *exact same* subject description so it stays consistent, then edit them together.
- **Describe motion explicitly.** A still description produces a still-looking clip.
- **Image-to-video is more controllable.** Generate the first frame in an image tool, then animate it and describe only the motion.
- **Dialogue:** put spoken lines in quotes and say who speaks: `The captain says: "Welcome aboard."`

## Family-specific tips

| Tool | What it responds to |
|---|---|
| **Veo** | Full cinematic paragraphs; strong with camera language and native audio. State audio explicitly or it may add music. |
| **Sora** | Scene descriptions with clear subject, style, and camera; supports audio and cameo/character features in newer versions — never use real people without consent. |
| **Kling** | Good motion realism; benefits from image-to-video with a clear first frame. Use the negative prompt box (e.g. "blurry, distorted faces"). |
| **Runway** | Short, motion-focused prompts, especially in image-to-video. Use camera controls in the app rather than words where available. |
| **Hailuo / Pika / Luma** | Short descriptive prompts; strong with stylized and effect shots. Keep one action per clip. |

## Never

- Real people (public figures, coworkers, clients) without consent, fake news footage, or copyrighted characters.

## Before → after

Before: `a ship at sea`

After (Veo):
```
Aerial drone shot of a large red-hulled container ship stacked with colorful containers, cutting steadily through a deep blue ocean, a white wake trailing behind. The camera glides alongside, then slowly rises to reveal the open horizon. Golden-hour sunlight glinting on the waves, light clouds. Realistic documentary style, smooth stabilized motion. Audio: low engine hum, waves against the hull, wind, no music.
```
