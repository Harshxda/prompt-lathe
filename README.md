# Prompt Perfect Skill

A native agent skill that turns rough ideas into crisp, first-try prompts, adapts and debugs prompts across AI tools, rates your prompting, and manages a local reusable prompt library.

Works with Antigravity, Claude Code, Codex, Cursor, and any client supported by the [Agent Skills CLI](https://skills.sh/).

## Install via `npx`

```bash
npx skills add Harshxda/prompt-perfect-skill -g -y
```

Update anytime with:

```bash
npx skills update
```

## Workflows

1. **Rewrite & Execute (default):** Start with `Perfect ...`, `Rewrite ...`, or `/prompt-perfect ...` to refine your prompt and immediately run it.
2. **Rewrite Only / External Tool / Decompile & Debug:** Add `prompt only`, name another target tool (Cursor, Claude Code, Codex, ChatGPT, Midjourney, Sora, system prompt, etc.), or paste an existing prompt to simplify, fix, or port it.
3. **Rate My Prompting:** Ask `Rate my prompting` or `How am I doing?` for a 5-dimension rubric score and concrete before/after rewrites.
4. **Local Prompt Library:** Ask `Save this prompt`, `Open my prompt library`, `Use <prompt name>`, or `Delete <prompt name>`. Saved prompts live in `library/` (gitignored).
5. **Personal Memory (optional):** Say `Remember that I prefer ...` or `Show my prompt profile` to keep a compact `memory/profile.md` (gitignored) of your default tools, style, and recurring prompting blind spots.

## Structure

```text
prompt-perfect/
├── SKILL.md                  # Core workflows, intent scan, and rewriting rules
├── references/
│   └── templates.md          # On-demand tool templates, decompiler, and debug matrix
├── .gitignore                # Keeps personal library/ and memory/ out of Git
└── README.md
```
