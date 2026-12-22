# PromptLathe

Agent skill that rewrites rough ideas into structured, first-try prompts, adapts and debugs prompts across AI tools, scores your prompting quality, and manages a local reusable prompt library.

Works natively in **Google Antigravity**, **Claude Code**, **Codex**, **Cursor**, and any client supported by the [Agent Skills CLI](https://skills.sh/).

## Install via `npx`

```bash
npx skills add Harshxda/prompt-lathe -g -y
```

Update anytime with:

```bash
npx skills update
```

## What It Does

1. **Rewrite & Execute (default):** Start with `Lathe ...`, `Rewrite ...`, `Perfect ...`, or `/prompt-lathe ...` to turn a rough request into a structured prompt and immediately run it.
2. **Rewrite Only / External Tool / Decompile & Debug:** Add `prompt only`, target another tool (Cursor, Claude Code, Codex, ChatGPT, Midjourney, Sora, system prompt, etc.), or paste an existing prompt to simplify, fix, or port it.
3. **Rate My Prompting:** Ask `Rate my prompting` or `How am I doing?` for a 5-dimension rubric score and concrete before/after rewrites from your conversation.
4. **Local Prompt Library:** Ask `Save this prompt`, `Open my prompt library`, `Use <prompt name>`, or `Delete <prompt name>`. Saved prompts live in `library/` (gitignored).
5. **Personal Memory (optional):** Say `Remember that I prefer ...` or `Show my prompt profile` to keep a compact `memory/profile.md` (gitignored) of your default tools, style, and recurring prompting blind spots.

## Structure

```text
prompt-lathe/
├── SKILL.md                  # Core workflows, intent scan, and rewriting rules
├── references/
│   └── templates.md          # On-demand tool templates, decompiler, and debug matrix
├── .gitignore                # Keeps personal library/ and memory/ out of Git
└── README.md
```
