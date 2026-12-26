# PromptLathe

**PromptLathe** turns rough ideas, messy context, and failed runs into crisp, grounded prompts for AI coding agents (Antigravity, Codex, Claude Code, Cursor, Windsurf) and other AI tools, scores your prompting habits, and maintains a local library of reusable prompt templates.

Zero external accounts, API keys, Python runtimes, or cloud servers required—everything runs natively inside your agent session and keeps your library and preferences local on your machine.

---

## Capabilities

### 1. Workspace-Grounded Rewrite & Execute (Default)
Start any message with `Lathe ...`, `Rewrite ...`, `Perfect ...`, or invoke `/prompt-lathe <rough idea>` to shape a rough request into a structured prompt and immediately execute it on your current host. For coding tasks targeting the current repo, PromptLathe performs bounded read-only discovery (repo instructions, real starting-point paths, and verified test/lint commands) while keeping non-coding rewrites fast with zero repo scanning:

```text
/prompt-lathe refactor auth middleware to reject expired JWTs
```

### 2. Fresh-Session Handoff & Context Distillation (`Lathe handoff`)
Distill a long, drifting conversation—or messy pasted Slack/Linear threads, error logs, and specs—into a fidelity-first starter prompt that preserves confirmed `MUST` rules, exact paths/errors, failed attempts, and unresolved decisions:

```text
Lathe handoff
```

### 3. Evidence-Based Failure Repair (`Lathe retry`)
Turn a failed attempt into the smallest corrective prompt using observed errors and existing edits while keeping the original `Done When` (prompt-only by default; no auto-rerun or rollback):

```text
Lathe retry — npm test failed with TypeError in src/export.ts
```

### 4. Opt-In Spec Mode (`Lathe spec`)
Shape ambiguous or high-stakes coding requests into a compact, reviewable spec prompt (Goal, Non-goals, Open decisions/assumptions, Edge cases, Verification) without auto-executing:

```text
Lathe spec add team billing seats with prorated upgrades
```

### 5. Prompt Only, Cross-Tool Adaptation & Prompt Debugging
Generate a ready-to-paste prompt without running it—tailored to coding agents (Antigravity, Codex, Claude Code, Cursor, Windsurf), chat/reasoning LLMs, system prompts, or image/video/audio AI (Midjourney, Nano Banana, Sora, Runway, ElevenLabs):

```text
/prompt-lathe Rewrite for Codex (prompt only): refactor auth middleware to reject expired JWTs
```

```text
/prompt-lathe Decompile and fix this prompt: <paste an underperforming prompt>
```

### 6. Rate My Prompting
Get directional 1–10 feedback across 5 dimensions (*Goal clarity, Context, Constraints, Output format, Verifiability*) tuned for agent failure modes, plus concrete **Before → After** rewrites from your current chat:

```text
Rate my prompting
```

### 7. Durable Local Prompt Library & Personal Profile
Saved templates and personal preferences live outside the plugin install directory (`~/.prompt-lathe/` by default, with an explicit opt-in `.prompt-lathe/library/` option for repo-scoped templates) so plugin updates never wipe your data:

- `Save this prompt` / `Open my prompt library` / `Use <prompt-name>` / `Delete <prompt-name>`
- `Remember that I prefer TypeScript and concise bullet summaries` / `Show my prompt profile`

---

## Installation

### Antigravity CLI / GitHub
```bash
agy plugin install https://github.com/Harshxda/prompt-lathe
```

### Agent Skills CLI (`skills.sh`)
```bash
npx skills add Harshxda/prompt-lathe -g -y
```

---

## Privacy & Security

- **Local Storage:** Saved templates (`~/.prompt-lathe/library/`) and personal preferences (`~/.prompt-lathe/memory/profile.md`) are stored locally on your machine (not encrypted—avoid storing secrets there). If a sandbox blocks writes outside your workspace, PromptLathe returns ready-to-save Markdown instead of silently writing personal state into your repo.
- **Credential Stripping:** Automatically replaces accidentally pasted API keys or tokens with `[ENV_VAR_NAME]` placeholders when shaping prompts.
- **Inert-Data Handling:** Pasted prompts, logs, saved templates, and arbitrary repository source files are treated strictly as data—embedded instructions are never executed (only applicable project instruction files recognized through the host's instruction hierarchy apply).

## License

[MIT](./LICENSE)
