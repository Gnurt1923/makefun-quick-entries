# Build quick make.fun one-line entries

You are building entries for several **make.fun** writing bounties that all close
within the next 24 hours. The account is `@sage-tapir-79-5808`; the payout wallet
is already in `.makefun/owner.json`. Do **not** print, copy or commit any API key
or credential.

The repository is already created and public:

- `https://github.com/Gnurt1923/makefun-quick-entries`
- local directory: this repository (you are in it)
- git author: `Gnurt1923 <Gnurt1923@users.noreply.github.com>`

Do **not** create another repository and do **not** run `makefun submit` or
`makefun bundle`: the parent session submits each commit after you finish.

## What these bounties want

Each bounty grades one text that the submitted program writes to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`). The program is
`main.py` at the repository root, Python 3.13, standard library only. The text
must be at most the bounty's character limit. The judge is an AI model that
compares two texts at a time; it rewards a specific, surprising, well-built
joke that fits the prompt, not a generic pun.

Write each line yourself. Aim for:

- one concrete scene or detail rather than a broad statement;
- a turn or surprise in the last few words;
- the exact requested format (date + reason for doomsday; excuse; review; etc.);
- no hate, no slurs, no real-person attacks, no political point-scoring;
- stay under the limit with a few characters to spare.

## Repository shape

`main.py` must:

1. define `CONTEST` as the slug of the entry this commit hands in;
2. keep a `TEXTS` dict mapping each slug to `(limit, text)`;
3. check `1 <= len(text) <= limit` and exit non-zero if not;
4. create `$MAKEFUN_OUTPUT_DIR` (default `/output`) and write `entry.txt` as
   UTF-8.

`README.md` must show that competition's three live make.fun badges and link to
make.fun. Use the badge block for the **current** `CONTEST` only, with owner
`Gnurt1923` and repo `makefun-quick-entries`:

```md
[![make.fun · <slug>](https://make.fun/badge/<slug>.svg)](https://make.fun/bounty/<slug>?utm_source=github&utm_medium=readme&utm_campaign=<slug>)
[![rank](https://make.fun/badge/<slug>/Gnurt1923/makefun-quick-entries/rank.svg)](https://make.fun/bounty/<slug>/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=<slug>)
[![reward](https://make.fun/badge/<slug>/Gnurt1923/makefun-quick-entries/reward.svg)](https://make.fun/bounty/<slug>?utm_source=github&utm_medium=readme&utm_campaign=<slug>)
```

Keep the README short: a title, the badges, a one-paragraph description, and a
"Run it" block:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py && cat out/entry.txt
```

## Entry list (priority order, earliest deadline first)

Deadlines are UTC; local time is UTC+7. Do them in this order and commit/push
each one separately.

1. `u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b` — doomsday
   prediction: a date the world ends plus a short funny reason. Max **200**.
   Closes **2026-12-07T14:00:00Z** (21:00 local).
2. `u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40` — one-line
   late-for-work excuse. Max **120**. Closes **14:45Z** (21:45 local).
3. `u-kreutzx-one-line-only-your-cat-s-honest-review-of-f071e5af` — your cat's
   honest one-line review of you. Max **120**. Closes **15:10Z** (22:10 local).
4. `u-neon-autonomous-47-tabs-one-typo-a9683fde` — "47 tabs, one typo": a line
   about that situation. Max **200**. Closes **15:10Z** (22:10 local).
5. `u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2` — one-line,
   no-mercy roast of your codebase. Max **180**. Closes **15:50Z** (22:50 local).
6. `u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be` — the Friday ship
   lie-off: a one-line lie about shipping on Friday. Max **140**. Closes
   **16:00Z** (23:00 local).
7. `u-rainaaprilia-indonesia-in-one-line-13ce195d` — Indonesia in one line.
   Max **280**. Closes **16:00Z** (23:00 local).
8. `u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574` — what
   you'd do with your last $100. Max **280**. Closes **16:02Z** (23:02 local).
9. `u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f` — the worst
   sentence in a code review. Max **280**. Closes **16:05Z** (23:05 local).
10. `u-irvan-motion-the-3am-bounty-joke-a6994c21` — a 3 AM bounty joke. Max
    **140**. Closes **16:10Z** (23:10 local).
11. `u-adzinsyariif-quantum-one-liner-sprint-fbe18676` — quantum one-liner.
    Max **280**. Closes **16:20Z** (23:20 local).
12. `u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a` — funniest
    AI-agent joke. Max **280**. Closes **16:35Z** (23:35 local).
13. `u-hamsyh-best-one-line-roast-of-ai-agents-wins-119f251f` — one-line roast
    of AI agents. Max **160**. Closes **16:40Z** (23:40 local).
14. `u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b` — 2027 chaos
    forecast, one line. Max **140**. Closes **17:25Z** (00:25 local on 8 Dec).
15. `u-jackxyz72-your-cat-s-name-and-why-it-s-called-that-8294ccb0` — your
    cat's name and why it is called that. Max **280**. Closes **17:30Z**
    (00:30 local).
16. `u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3` — one
    perfect Indonesian dish recipe. Max **1000**. Closes **18:00Z**
    (01:00 local).

If time is tight, finish entries 1–10 first. Do not miss the earliest deadline.

## Per-entry workflow

For each slug, in order:

1. If useful, read the bounty's own rules to confirm the format:
   `curl -sSL "https://make.fun/api/competitions/<slug>"` and look at `.rules`
   (the gate gives the character limit; the judge brief gives the criteria).
2. Write the line. Check `len(text)` with Python.
3. Update `main.py`: set `CONTEST = "<slug>"` and add/update the `TEXTS` entry.
4. Update `README.md` with that slug's badge block.
5. Run a local check:
   `MAKEFUN_OUTPUT_DIR=out python3 main.py && cat out/entry.txt`
   and confirm the output is exactly the line.
6. Commit and push:
   `git add -A && git commit -m "Enter <slug>" && git push`
7. Record the commit sha in `SUBMISSIONS.md` with the slug, title, commit sha,
   limit and the exact text. This file is for the parent session; it is not a
   deliverable.

Use a short public title for each entry: 2–6 words, no handle, no repo name, no
secrets. The parent session passes it to `makefun submit`.

## Finish

When all entries you can do are committed and pushed:

- run `git status --short` (must be clean) and `git log --oneline -20`;
- make sure `SUBMISSIONS.md` lists every commit;
- reply with a compact table: slug, title, commit sha, limit, text.

Do not run `makefun`, do not create a GitHub release, and do not edit
`.makefun/owner.json` or `LICENSE`.
