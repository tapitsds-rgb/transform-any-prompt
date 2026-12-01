# Coding agents and code assistants

Covers: Claude Code, Cursor, GitHub Copilot (chat and agent mode), Windsurf, Codex, Gemini CLI, Lovable/Bolt-style app builders.
Last reviewed: 2026-12.

## The universal recipe

1. **Goal** — the outcome, in user terms: "Admins can export the crew list to Excel."
2. **Where** — files, folders, routes, or the feature area: "in `app/Http/Controllers/CrewController.php` and the crew index Blade view."
3. **Stack and conventions** — framework, versions, patterns to follow: "Laravel 11, Tailwind, Alpine.js, MySQL; follow the existing export in `ReportController`."
4. **Acceptance criteria** — how we know it's done: "Exports name, rank, vessel, and contract end date; respects the current filters; only for admin role."
5. **Constraints** — what not to touch: "No new packages without asking. Don't change the database schema."
6. **Verification** — "Write/update tests and run them. Show me the diff before committing."
7. **Process** (for bigger work) — "First explore and propose a plan; wait for my OK before coding."

## Family-specific tips

| Tool | What it responds to |
|---|---|
| **Claude Code** | Plan first ("explore, then plan, then wait"), a `CLAUDE.md` with project conventions, and explicit test/verify steps. Point at files with `@path`. |
| **Cursor** | `@file` / `@folder` references, project rules files, small focused requests in agent mode. |
| **GitHub Copilot** | Open the relevant files first (it uses open tabs as context); comments describing intent above the code for inline suggestions; agent mode for multi-file tasks. |
| **App builders (Lovable, Bolt, v0)** | Describe screens and user flows step by step; build one feature per prompt; state the design style. |

## Bug-fix prompt pattern

```
Bug: [what happens] when [steps to reproduce].
Expected: [what should happen].
Error / log: [paste exact error message].
Where I think it is: [file or feature, if known].
Please find the root cause before changing code, explain it in 2–3 sentences, then fix it and add a test that fails without the fix.
```

## Before → after

Before: `add export button`

After (Claude Code):
```
Add an "Export to Excel" button on the crew list page so admins can download the currently filtered crew list.

Where: CrewController@index and resources/views/crew/index.blade.php.
Stack: Laravel, Tailwind, Alpine.js, MySQL. Follow the pattern of the existing export in [ReportController].
Columns: name, rank, vessel, contract end date.
Rules: admin role only; respect current filters; no schema changes; ask before adding a package.
Process: explore the code, propose a short plan, wait for my OK, then implement with a feature test and run the test suite.
```
