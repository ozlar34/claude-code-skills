---
name: session-handoff
description: Write a handoff block so a fresh session resumes the same work. Invoke proactively at ~15% context left when task state would be lost; also on /session-handoff (`--minimal` flag).
---

# Session Handoff

Mid-session reset. Distinct from `/done` (end-of-day closeout). Use when context is hot, a `/clear` is needed, and conversation state isn't yet on disk.

**Autonomy note:** the description above triggers this skill automatically at ~15% remaining context, not just on explicit invocation. Prefer manual-only? Edit the `description:` frontmatter (line 3) to "Use only when the user explicitly invokes /session-handoff."

Persisted handoffs live at `~/.claude/handoffs/<YYYY-MM-DD>-<HHMM>.md`, with `latest.md` as a pinned copy. An optional SessionStart hook lists every dated handoff <2h old (with its situation line), so the next session finds the right one even when parallel sessions overwrote `latest.md`.

## Modes

- **default** — full structured handoff. Sections render only when they have content.
- **`--minimal`** — bare-bones block: situation + next action + not-on-disk prose. Use when the user passes the flag explicitly.

## Steps

### 0. Check there is something to hand off

If this conversation holds no work yet — a fresh session, or the first turn after `/clear` — say so in one line and stop. Write no file and don't touch `latest.md`: an empty handoff would replace the pinned copy of a real one.

### 1. Gather evidence

Two parts.

**Disk side — one Bash call:**

```bash
mkdir -p ~/.claude/handoffs
stamp=$(date "+%Y-%m-%d-%H%M")
echo "=== stamp ==="; echo "$stamp"
echo "=== same-minute files ==="; ls ~/.claude/handoffs | grep "^$stamp" || echo "none"
echo "=== cwd ==="; pwd
echo "=== git ==="; git status --short 2>/dev/null && git log -5 --oneline 2>/dev/null && git diff --stat HEAD 2>/dev/null || echo "no git info (not a repo, or no commits)"
echo "=== planning ==="; if [ -d .planning ]; then ls .planning | tail -10; else echo "no .planning"; fi
```

The `=== stamp ===` line (`YYYY-MM-DD-HHMM`) is the file name, and the source of the date and time in the block's title. Don't take the date from the session reminder — it is fixed at session start and is wrong after midnight. If `=== same-minute files ===` lists a file, another session wrote a handoff this minute: append `-2` (then `-3`, …) to the file name so neither overwrites the other.

**Conversation side — the cognitive step. This is the value of the handoff.**

Walk this checklist. Each bucket maps to a tag or section in the block:

- `[mcp]` **mcp-writes**: Notion/TickTick/NotebookLM/Actual Budget drafts not yet pushed → At-risk row
- `[vault]` **vault-writes**: Obsidian writes drafted in chat, not yet appended (CONTEXT.md, _decisions-log.md, hub, atomic note) → At-risk row
- `[memory]` **memory-pending**: durable rules/facts discussed but not yet written to their scoped home (root or subtree `CLAUDE.md`, or the relevant vault note) → At-risk row
- `[deferred]` **deferred**: Y from "do X then Y" still pending → At-risk row
- `[bg]` **background work** still running in this session (background Bash, sub-agent, Monitor, `/loop`, session cron) → At-risk row with what it is and how the next session re-attaches to it (or checks its result).
- **decisions**: concrete choices locked this session → "Decisions locked" section
- **open-Qs**: decisions waiting on the user's input → "Open questions" section

### 2. Pick mode

- `--minimal` flag, or context is nearly exhausted → **minimal** (Step 3b)
- Otherwise → **default** (Step 3a)

### 3a. Write the handoff — default mode

Save via the **Write** tool to `~/.claude/handoffs/<stamp>.md` — the stamp from Step 1, plus the `-2` suffix if Step 1 listed a same-minute file (e.g., `2026-04-26-2247.md`).

Format below. **Sections with count = 0 are omitted entirely.** Situation, the `**Checked:**` line, and "Pick up from here" always render.

```
# Session Handoff — <YYYY-MM-DD> <HH:MM>

**CWD:** <absolute path>
**Project:** <project-name | ~/projects/<name> | other>
**Git:** <branch>, <N> modified, <M> untracked, last commit <sha7> "<subject>"
**Checked:** decisions(<n>) at-risk(<n>) open-Qs(<n>)

## Situation (2–3 sentences)
<What user was trying to do; current state; why reset is needed>

## Decisions locked
<Concrete choices made>

## At-risk state
<Tagged rows. Each row: [tag] context: action needed.>
- [mcp] <what's drafted but not pushed>
- [vault] <write drafted in chat but not yet appended>
- [memory] <memory rule not yet saved>
- [deferred] <Y pending; what it needs>

## Open questions
<Decisions waiting on the user's input>

## Pick up from here
1. **Re-read first:** <absolute paths; include CONTEXT.md if vault state changed>
2. **Next action:** <one sentence — exact first task for the new session>
3. **Context not captured in files:** <anything in this conversation but nowhere on disk — prose>
```

### 3b. Write the handoff — minimal mode

Same path scheme as 3a. Optional `-min` suffix to distinguish.

Format — the three lines below, nothing more:

```
# Session Handoff (minimal) — <YYYY-MM-DD> <HH:MM>
**CWD:** <abs path> | **Git:** <branch>, +<N>

**Situation:** <1 sentence — what was happening, why reset>
**Next action:** <1 sentence — exact first task>
**Not on disk:** <1–3 sentences of prose — the state that ONLY this conversation knows>
```

No tables, no Checked line, no section headers beyond the three bold labels.

### 4. Push to clipboard and pin as latest

One Bash call (substitute `<filename>` with the file written in Step 3):

```bash
f=~/.claude/handoffs/<filename>.md
cp "$f" ~/.claude/handoffs/latest.md && pbcopy < "$f" && \
echo "Saved → $f (latest.md updated, clipboard ready)"
```

Confirm with one line. Do not re-emit the block in chat — it's in the Write tool result and on disk.

### 5. Stop

After the clipboard copy, end the turn without asking what comes next: the user will `/clear`, and anything done here afterward would be lost. The next session's `SessionStart` hook (if installed) will list the fresh dated handoffs automatically (if <2h old); otherwise paste from clipboard or read the file.

## Style rules

- **One section per question.** "What isn't landed?" → at-risk. "What was decided?" → decisions. "What's blocked on the user?" → open-Qs. Don't fragment.
- **"Context not captured" / "Not on disk" is the most important field in either mode.** What did the user say in this conversation that isn't in any file?
- **Don't editorialize.** Next-session-you doesn't need commentary, just pointers.
- **Don't re-list files.** The `**Git:**` header line + `git status` in the next session beats any table.
