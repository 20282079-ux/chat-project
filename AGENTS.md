# AGENTS.md — rules for this project

Read these files at the start of every session. Do not rely on chat history as the main source of context.

## Start of session
1. Read `state/now.md`.
2. Read the last three entries of `state/progress.md`.
3. Skim `state/decisions.md`.
4. Trust these files and the real evidence over memory of a chat.

## End of session
1. Rewrite `state/now.md`.
2. Append one entry to `state/progress.md`.
3. Add any decision to `state/decisions.md`.
If a session ends without an updated `now.md` and a new `progress.md` entry, the work is not finished.

## Files
- `state/now.md` — goal, status, current step, next action, blocker, facts that must not change.
- `state/progress.md` — append-only log, newest last, newest 50 entries.
- `state/decisions.md` — append-only, one entry per decision.
- `state/context.md` — stable facts, edited in place.

## Rules
- Plain Markdown, short lines, active voice, facts only.
- Every entry names its evidence: a file, a command and its result, a link, or a commit.
