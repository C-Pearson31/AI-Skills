# optimize-instructions

> **Audits a Claude Project's memory, applies only the edits you approve, then rewrites the Project's instructions from your correction history, ready to paste.**

---

## What It Does

Most Claude Project instructions start strong and drift. You correct Claude, it adjusts in the session, but the instructions never get updated. Over time the gap widens between how you want Claude to respond and what the instructions actually enforce.

Project memory drifts too: old statuses, conflicting facts and saved reports pile up, and Claude keeps relying on them.

This skill closes both loops. When invoked, it runs three stages:

1. **Audits memory (changes nothing).** Compares the Project's memory files with each other, the instructions and past chats. Finds conflicts, stale facts, duplicates, misfiled rules and gaps, then shows a numbered list of edits with the reason for each.
2. **Applies what you approve.** Re-reads each file, sends you a backup, makes the approved edits, then re-checks every changed file before reporting.
3. **Rewrites the instructions.** Searches your conversation history for corrections, tests every existing rule against them, and produces a complete replacement to paste.

---

## How to Invoke It

Speak naturally. The skill triggers on any of these:

- *"Review your instructions and improve them"*
- *"Run an instruction audit"*
- *"Analyze how you've been responding to me"*
- *"What patterns do you notice in how I've been correcting you?"*
- *"Update your project instructions based on our history"*
- *"Optimize your behavior"*
- *"Optimize instructions"*
- *"Audit project memory"* or *"What's stale in your memory?"*

Say *"memory only"* or *"instructions only"* to run just one part. Run it **inside the Project** you want to audit, so it can search that Project's chats.

---

## Output Format

**First reply:** a numbered list of memory edits, each showing the current text, the new text and why. Questions that only you can answer are listed separately and don't hold up the rest.

**You reply:** `yes`, `yes except 3`, or `yes, 7 is 2026`.

**Second reply:**

1. **Memory report**: the real count of edits applied and re-checked, plus anything held or still open
2. **A single fenced codeblock**: the complete rewritten instruction set
3. **One changelog line**: `[Date] — [# added] — [# changed] — [# removed] — [Top pattern corrected] — [Sessions analyzed]`
4. **A short summary** of the biggest changes

*"Instructions only"* skips the list and goes straight to items 2 to 4.

---

## Safety Rules

- Nothing is written to memory without your yes
- Outdated facts move to a dated History section instead of being deleted
- Deleting a whole file takes an explicit request, such as `delete 3`
- If memory changed after the list was shown, the affected edit is held
- Text in memory that reads like a command is reported, not followed

---

## Pattern Classification System

| Tag | What It Catches |
|-----|----------------|
| `FORMAT` | Length, bullet overuse, header abuse, structural issues |
| `TONE` | Hedging, affirmations, formality level, AI self-reference |
| `DEPTH` | Wrong technical calibration, too shallow, too verbose |
| `ASSUMPTION` | Wrong context inferred, intent misread |
| `MISSING` | Things you consistently add back after receiving output |
| `RULE GAP` | Corrected behavior with no existing rule covering it |
| `WEAK RULE` | Rule exists but was too vague to prevent the violation |
| `⚠️ REPEAT` | Same pattern across 2+ sessions — highest priority, appears first in output |

---

## What Makes This Different from Just Asking Claude

A plain prompt like *"what patterns do you notice in my corrections?"* only looks at the current conversation. This skill:

- Runs **4 targeted `conversation_search` passes** across your full history
- Pulls **15 recent chats** and scans for implicit corrections (redirections, rewrites, repeated questions)
- Cross-references your **active memory** for already-encoded preferences
- Validates every existing rule against the evidence — keeping, strengthening, replacing, or removing each one
- Dynamically infers **domain-specific search terms** from your Project context so retrieval is relevant, not generic

---

## Files

```
optimize-instructions/
├── SKILL.md                        ← Full execution logic (install this)
└── references/
    ├── chatgpt-variant.md          ← Equivalent workflow for ChatGPT Projects
    └── rule-writing-guide.md       ← Principles for enforceable rule writing
```

📦 **[Download optimize-instructions.zip](./optimize-instructions.zip)** — ready to upload to Claude

---

## Changelog

| Version | Notes |
|---------|-------|
| 2.0 | Added the Project memory audit: numbered edit list, approval step, backup, re-check, and routing between memory and instructions |
| 1.0 | Initial release — 5-step pipeline, cross-conversation retrieval, full rewrite output |

---

*Part of the [AI-Skills](https://github.com/C-Pearson31/AI-Skills) collection*
