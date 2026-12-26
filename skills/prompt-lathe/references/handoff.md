# PromptLathe — Handoff & Context Distillation Reference

Load this file for `Lathe handoff` or when distilling messy pasted context (chat threads, tickets, error logs, long specs).

Both flows are **prompt-only by default** unless the user explicitly asks to execute an actionable resulting task. Do not auto-save files or launch new agents.

---

## 1. Fresh-Session Handoff (`Lathe handoff`)

Use to distill a long or drifting conversation into a self-contained starter prompt for a fresh session. **Fidelity beats brevity:** never drop a constraint, failed attempt, or unresolved contradiction just to look shorter.

```text
## Goal
[Exact remaining outcome]

## Hard Constraints (MUST)
- [Confirmed non-negotiable rules and scope bounds]

## Current State & Context
- Workspace: [branch / commit / dirty-tree note if available and relevant; tell next agent to recheck changing state]
- Decisions locked: [decision + brief reason]
- Affected paths / symbols: [verified paths/symbols]
- Already completed: [concrete edits or findings]

## Failed Attempts & Ruled-Out Paths
- [What was tried and why it failed — include exact command/error where significant]

## Observed Verification
- [Exact command + whether it was actually run + result; never present a stale pass as current]

## Unresolved / Open
- [Contradictions, open questions, or hypotheses clearly labeled as unresolved — do not pick a winner silently]

## Next Step & Done When
- Next concrete step: [immediate starting action]
- Done when: [binary acceptance criteria + verification command]
```

**Handoff rules:**
- Separate **confirmed facts**, **user decisions**, and **hypotheses**.
- Never imply recovery of conversation history or files you cannot actually see.
- Link accessible repo files instead of pasting whole logs, and flag any temporary paths or chat-only attachments that will not exist in another session or machine.

---

## 2. Messy Context Distillation

Use when the user pastes noisy input (Slack/Linear/Jira threads, raw build/error logs, long specs) to turn into a structured prompt. Do **not** imply that the current repository or conversation was inspected unless it actually was.

1. **Coarse-to-fine pruning:** Drop irrelevant sections, banter, and repeated log noise *whole* before tightening wording. Never invent summaries of unseen content.
2. **Zone-locked fidelity:** Preserve semantics and exact strings where significant:
   - Exact identifiers, file paths, commands, error messages, numeric limits, negations (`MUST NOT`), exceptions, and acceptance checks.
3. **Authority separation:** Never promote a casual suggestion in a pasted thread into a user-authorized `MUST`. Distinguish confirmed requirements, proposals, observed failures, and unresolved disagreements (chronology alone does not establish authority).
4. **Minimal causal log context:** Keep the command run, the key error line(s), and enough preceding/following lines to preserve the root cause.
5. **Short bookending (long inputs only):** When structured context is genuinely long, place a brief Goal + Hard Constraints at the top, labeled source material in the middle (`<context>` / `<evidence>`), and a short `Done When` reminder at the bottom. Do not repeat the whole prompt or add doubled constraints to short inputs.
