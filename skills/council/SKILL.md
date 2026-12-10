---
name: council
description: "Ask three models from three vendors (Gemini, Codex and a fresh Claude sub-agent) one neutral question in parallel, then give one synthesis checked against the files. User-invocable only: `/council <question> [--high]`; `--high` uses the strongest tiers for irreversible, architectural or security calls."
disable-model-invocation: true
---

# Council

Three vendors, one brief, answered blind and in parallel. You (the host) check every claim against the files, then reply with one synthesis. Council only advises; it edits nothing.

**Why three vendors:** in a test review of a ~290-line shell script, each seat found real bugs the other two missed. Different training, different blind spots.

**Not this skill:** one quick outside opinion → ask one model; review → fix → review again → a loop skill. Never start a council yourself: only the user types `/council`.

## Seats

| Mode | Claude seat | Codex | Gemini |
|---|---|---|---|
| `/council` | fresh sub-agent (Agent tool), `model: opus` | `codex exec`, default model | `gemini` CLI, default model |
| `/council --high` | fresh sub-agent on your strongest Claude model | strongest Codex model (`-m <model>`) | strongest Gemini model (`-m <model>`) |

Never two Claude seats. Never give a seat another seat's answer: each answers blind.

## Round 1

1. **Brief.** Write `<scratch>/council-<topic>/brief.md`: the question, the real constraints, what was tried and decided, every key file by full path. No leaning, no preferred option: a brief that hints at an answer gets that answer back three times.
2. **Gate, before anything is sent.** The brief and the root folder go to two outside vendors.
   - Pick the narrowest folder that holds the files. Every seat gets that same root.
   - Codex and the Claude seat can read every file under the root, not only the named ones. Look for what should not leave the machine: `git -C <root> status --ignored --short .` (env files, credentials, dumps, exports never show in `git ls-files`), private notes, client or employer material. Found any: narrow the root, or stop and tell the user.
   - No secrets in the brief itself.
3. **Start all three in one message, in the background, before reading any answer:**
   - Gemini: `cd <root> && gemini [-m <model>] -p "Answer the brief on stdin in full. Read-only: never edit, create or delete a file." < <brief> > <dir>/r1-gemini.md 2> <dir>/r1-gemini.err`
   - Codex: `codex exec --sandbox read-only -C <root> [-m <model>] - < <brief> > <dir>/r1-codex.md 2> <dir>/r1-codex.err`
   - Claude seat, background sub-agent: "Read the brief at `<brief>` and answer it in full. My leaning is withheld on purpose; two other models get the same brief. Read nothing outside `<root>` and the files it names. Read-only: write nothing; return your full answer. End with the files you read." Save its answer to `<dir>/r1-claude.md` yourself.
4. **A seat fails:** one line naming it and its error, go on with the others, label the result "2 of 3". Retry once at most. Never work around a refusal.

## Synthesis

5. **Check before you merge.** Open every cited file:line of every finding that would change the answer. A claim that depends on live state (config, a running service, a host setting) gets checked live; the seats cannot do that. Mark each finding real, false, or not live here.
6. **Write `<dir>/synthesis.md`, then reply**, short, in this order:
   - each seat's verdict, one line;
   - your recommendation, labelled opinion;
   - where all agree · where they split · what only one saw (who; real / false / not live) · files only some read;
   - a judgment split the files cannot settle, or a finding that reverses something the user decided: back to the user as a question with both positions.

   Never paste the full answers unless the user asks.

## Limits

- One round. A second "debate" round was tried and cut: it found no new bugs, and seats copied each other's unverifiable claims.
- Not for material that must not reach outside vendors: client, employer, health, finance, secrets.
