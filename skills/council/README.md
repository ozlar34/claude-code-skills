# council

Ask Gemini, Codex and a fresh Claude sub-agent the same neutral question in parallel, then get one synthesis checked against the files: where they agree, where they split, and what only one of them saw.

```
/council review scripts/sync.sh for bugs that can lose data
/council --high should the queue move from SQLite to Postgres?
```

How it was built: a test of "fan-out + synthesis" against "fan-out + debate" on two real questions. Fan-out found the bugs; the debate round found none, so it was cut. Then a review by Gemini of the skill itself fixed four gaps (a seat asked to write without a write tool, a leaky root rule, missing size and warning checks).

See [SETUP.md](./SETUP.md) for requirements.
