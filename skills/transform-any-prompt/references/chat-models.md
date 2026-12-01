# Chat and writing assistants

Covers: Claude, ChatGPT, Gemini, Microsoft Copilot, Meta AI, DeepSeek, Grok, and similar chat assistants.
Last reviewed: 2026-12. Version-specific behavior changes often — treat model names as examples.

## The universal recipe (works on every chat model)

Build the prompt from these blocks, in this order. Skip a block only if it truly doesn't apply.

1. **Role / situation** — who the AI should act as, or who the person is. "You are helping a crewing manager at a Philippine maritime agency."
2. **Task** — one clear verb. "Write", "summarize", "compare", "draft 3 options for".
3. **Context** — facts the AI cannot guess: names, dates, numbers, history, the reader. Use `[brackets]` for facts the person must fill in.
4. **Audience and tone** — who reads it, and how it should feel. "For a long-time client; apologetic but confident."
5. **Format** — length, structure, language. "Under 150 words, short paragraphs, include a subject line."
6. **Constraints** — what to avoid. "No blaming the supplier. Don't promise a date we haven't confirmed."
7. **Example** (optional, very powerful) — paste a sample of the style wanted: "Match the tone of this email: …"

## Family-specific tips

| Tool | What it responds to |
|---|---|
| **Claude** | Clear context and the *reason* behind instructions. XML-style tags help separate pasted material: `<document>…</document>`. Good at following long, structured instructions. Tell it to ask questions first if info is missing. |
| **ChatGPT** | Explicit format and length (tends to run long and use many headings otherwise). "No headings, plain paragraphs" if needed. Custom instructions / GPTs for repeated tasks. |
| **Gemini** | Works well with Google Workspace context ("from my Gmail/Docs" when connected). State the output format clearly; good with tables. |
| **Microsoft Copilot** | Best inside Word/Outlook/Excel with a file open — reference the file ("using the attached quotation"). Keep prompts specific to the open document. |
| **Meta AI** | Short, casual requests; good for quick captions and replies in Messenger/WhatsApp. Specify tone and length. |
| **Reasoning modes** (any "thinking"/"deep research" mode) | State the goal and success criteria; don't micromanage steps. Ask for sources when facts matter. |

## Patterns worth teaching

- **Give it the reader:** "The reader is a busy ship owner who skims on mobile" changes the output more than any adjective.
- **Ask for options:** "Give 3 versions: formal, friendly, short" — then pick.
- **Iterate, don't restart:** "Shorter", "warmer", "remove the second paragraph" works better than a new prompt.
- **Ask it to interview you:** "Before writing, ask me up to 3 questions you need answered."
- **Paste the source:** For summaries, paste the actual text rather than describing it.

## Before → after

Before: `write email to client about late delivery`

After:
```
Write a professional email to [client name, role, company] telling them that [what is delayed] will arrive on [new date] instead of [original date].

Reason: [short, honest reason].
What we are doing about it: [recovery plan or goodwill gesture].
Relationship: [new client / long-time client].

Tone: apologetic but confident; take responsibility; no excuses or blaming.
Format: subject line + under 150 words, short paragraphs.
End by offering a short call this week.
Sign as: [your name, position, company].
```
