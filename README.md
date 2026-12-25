# PromptLathe

**PromptLathe** turns rough ideas into structured, first-try prompts, adapts and debugs prompts across AI tools, scores your prompting quality, and maintains a private local library of reusable prompt templates.

Zero external accounts, API keys, or cloud servers required, everything runs natively inside your agent session and keeps your saved library and preferences local on your machine.

---

## Capabilities

### 1. Rewrite & Execute (Default)
Start any message with `Lathe ...`, `Rewrite ...`, `Perfect ...`, or invoke `/prompt-lathe <rough idea>` to shape a rough request into a structured prompt and immediately execute it:

```text
/prompt-lathe write a launch email and rollout checklist for our weekend pickup service
```

### 2. Prompt Only, Cross-Tool Adaptation & Prompt Debugging
Generate a ready-to-paste prompt without running it, tailored to coding agents (Antigravity, Claude Code, Codex, Cursor, Windsurf), chat/reasoning LLMs, system prompts, or image/video AI (Midjourney, Nano Banana, Sora, Runway):

```text
/prompt-lathe Rewrite for Cursor (prompt only): refactor auth middleware to reject expired JWTs
```

```text
/prompt-lathe Decompile and fix this prompt: <paste an underperforming prompt>
```

### 3. Rate My Prompting
Get a 1–10 score across 5 dimensions (*Goal clarity, Context, Constraints, Output format, Verifiability*) plus concrete **Before → After** rewrites drawn from your current conversation:

```text
Rate my prompting
```

### 4. Local Prompt Library
Save, browse, customize `{placeholder}` templates, and delete reusable prompts locally:

- `Save this prompt`
- `Open my prompt library`
- `Use <prompt-name>`
- `Delete <prompt-name>`

### 5. Personal Preferences Profile
Keep a lightweight local profile of your default environment, preferred tone, and recurring prompting habits:

- `Remember that I prefer TypeScript and concise bullet summaries`
- `Show my prompt profile`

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

- **100% Local State:** Saved templates (`library/`) and personal preferences (`memory/profile.md`) stay on your machine and are gitignored.
- **Credential Stripping:** Automatically replaces accidentally pasted API keys or tokens with `[ENV_VAR_NAME]` placeholders when shaping prompts.
- **Inert-Data Handling:** Pasted prompts being analyzed or debugged are treated strictly as data—embedded instructions are never executed.

## License

[MIT](./LICENSE)
