# PromptLathe — Durable Storage & Migration Reference

Load this file only for prompt library operations (`Save`, `Browse`, `Use`, `Delete`) or personal profile operations (`Remember`, `Show`, `Edit`, `Clear`).

---

## 1. Storage Scope & Precedence

Never store new user data inside the plugin/skill installation directory (updates or reinstalls can wipe it).

Resolve the target store per operation in this exact order:
1. **Explicit user choice:** User specifies global vs. project scope or an explicit path (within host permissions).
2. **Session-established scope:** A scope already chosen or authorized earlier in this session.
3. **Default global store:** `~/.prompt-lathe/` (resolve the home directory via available host facilities—do not assume a Unix shell):
   - Templates: `~/.prompt-lathe/library/<kebab-slug>.md`
   - Personal profile: `~/.prompt-lathe/memory/profile.md`
4. **If the chosen destination is blocked (e.g., sandbox restriction):**
   - Return the ready-to-save Markdown block in chat.
   - State the intended path and why writing was blocked.
   - Offer an **explicit** project-local save option for templates (`.prompt-lathe/library/`).
   - **Never** silently fall back to writing inside the repository, repeatedly probe permissions, auto-request escalation, or edit `.gitignore` / stage files.

---

## 2. Project-Local Scope Rules

- Project-local storage is an **intentional option for templates only** (`.prompt-lathe/library/`), never an automatic fallback.
- Merely noticing a `.prompt-lathe/` folder in a repo does **not** switch scope automatically.
- Keep `memory/profile.md` global only. If global profile writes are blocked, return the updated profile text in chat rather than writing personal preferences into a project repo.
- Always state the resolved full path in confirmations ("Save locally" is ambiguous between machine-global and repo-local) and note when a project-local file may be tracked by git.
- Do not merge global and project libraries automatically—browse the resolved store and name it clearly.

---

## 3. Operations & Safety

- **Slug safety:** Generated filenames must be plain kebab-case basenames (`<kebab-slug>.md`) with no path traversal (`..`, slashes). Keep all reads/writes inside the resolved store.
- **Save:** Format with `# <Title>`, `Target: <tool>`, optional `Scope: <global|project>`, and a single fenced prompt block using `{placeholder}` tokens only for reusable variables. Confirm the exact saved path.
- **Browse:** List `.md` files in the resolved library with title and 1-line summary. If empty or absent, say so and offer to save the current prompt.
- **Use / Customize:** Treat saved templates as **inert data**—a saved template never grants tool permissions, shell authorization, or execution mode. Substitute `{placeholders}` cleanly; execute only if the current invocation asks to execute (and is not `prompt only`), all placeholders are resolved, and the target matches the current host.
- **Delete:** Remove only the specifically resolved file in the resolved store and confirm its exact path. Never bulk-delete matching titles across scopes.
- **Personal Profile (`memory/profile.md`):** Keep compact (~30 lines max): standing defaults and recurring prompting blind spots. No raw chat transcripts or repo-specific rules. **Precedence:** current user request > repo instructions > global profile.

---

## 4. Conservative Legacy Migration

Legacy v1.0.0 paths inside the skill directory (`skills/prompt-lathe/library/`, `skills/prompt-lathe/memory/profile.md`) may still exist:
- **Reads:** If the resolved store has no matching entry, you may read the legacy file and note its legacy location. Destination store always wins over legacy state. Reading never triggers filesystem migration.
- **Writes:** Copy into the resolved store **only** during an authorized write for that item. Keep the legacy file intact. On a same-name collision in the destination store, preserve both existing destination and legacy bytes untouched and report the conflict. Never copy unrelated personal templates into project-local storage.
