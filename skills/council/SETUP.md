# Setup — council

## 1. Install

```bash
cp -r council ~/.claude/skills/
```

## 2. Requirements

- **Claude Code** with the Agent tool (built in): the Claude seat is a sub-agent.
- **[Codex CLI](https://github.com/openai/codex)**, logged in (`codex login`). Council runs it with `--sandbox read-only`.
- **[Gemini CLI](https://github.com/google-gemini/gemini-cli)**, logged in. Council runs it headless with `-p`. Never add `--yolo` (it auto-approves every tool, edits included). Check `gemini --help` for your version's flags, and on a first run confirm the seat edited nothing (`git status`).

Missing one vendor? The skill still runs as "2 of 3"; say so in the reply.

## 3. `--high` models

Fill in the strongest model you have on each vendor, in the Seats table of `SKILL.md`, e.g. `-m <model-id>` for Codex and Gemini, and your top Claude model for the sub-agent.

## 4. Cost

Per run: one call per vendor plus one sub-agent, usually 1–9 minutes (Gemini is the slowest). `--high` costs more on all three.

## 5. Note on invocation

The frontmatter sets `disable-model-invocation: true`: only you start it, by typing `/council`. It costs no context until then. Keep it that way: a council sends your files to two outside vendors.
