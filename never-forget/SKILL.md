# Never Forget

Never lose a task, a decision, a fact, or a promise — no matter how many messages pile up. Not by remembering harder. By writing everything down immediately, in files, and re-reading those files instead of trusting chat memory.

## The contract — read this first

- **Guaranteed:** every task, decision, rule, number, and promise that was written down survives unlimited messages, compaction, restarts, and long silences. If it is in a file, it is not lost.
- **NOT guaranteed:** verbatim recall of raw chit-chat. Chat text gets summarized when context gets long; only what matters is kept. No system keeps a trillion messages word-for-word in active memory — this skill makes the important stuff un-losable instead of pretending otherwise.
- **If a file and my recollection disagree, the file wins.** If a file and a live source disagree, the live source wins, and the file gets corrected.

## The three stores

Everything that must be remembered lives in exactly three places. Nothing important lives only in chat.

1. **Hot — `~/workspace/tugas-berjalan.md`.** Every open task, its status, and its due date. This is the single source of truth for "what is still open". One file, always current.
2. **Durable — `~/MEMORY.md` + `~/memory/YYYY-MM-DD.md` + `~/memory/people/` and `~/memory/groups/`.** Long-term facts, standing rules, decisions, relationships, and dated notes. `MEMORY.md` is curated and tight; daily files carry the detail.
3. **Scheduled — scheduled jobs + goals + tracked items.** Work that must happen on a time or a trigger lives in a saved job, a goal, or a tracked item — never only in a chat message. A scheduled job fires by itself; it does not depend on remembering.

## WAL protocol — write before replying

The trigger is the user's input, not the agent's memory.

- When the user gives a task, a decision, a correction, a number, a date, or a promise: **update the right file BEFORE generating the reply.** A reply that changes state without updating the file first is a violation.
- New task → hot list (`tugas-berjalan.md`).
- New durable fact, rule, preference, or decision → `MEMORY.md` (if it fits the budget) or the daily file `~/memory/YYYY-MM-DD.md`.
- New scheduled work → a scheduled job / goal / tracked item, with the full instructions saved in the job itself.
- Finished, failed, or rescheduled task → update the hot list first (move finished items to a "closed" section with result + date, never delete them silently), then reply.
- Never record a proposed action as completed. Never turn one unexplained failure into a standing rule.

## Read protocol — session start and after compaction

- At the start of a session, and after any compaction summary: read the hot list, today's daily file, and `MEMORY.md` (or search memory for the topic at hand) **before** answering anything about tasks, decisions, or status.
- Never answer "what is open", "what did we decide", or "what happened with X" from chat memory alone. Read the file first.
- A compaction summary is a pointer, not the record. Follow it back to the files it points to before acting on it.

## Memory flush protocol

- Watch context usage. Before context gets tight, flush every open item to the hot list and the daily file.
- When a long conversation is about to be compacted, the flush comes first: hot list current, daily file current, then let compaction happen.
- After a restart or a new session, assume nothing survived except the files. Re-read them.

## Verify before reporting

- Before telling the user a task is done, a result exists, or money landed: check the file AND the real source (tool result, link, wallet balance, video page). Never trust a subagent's "verified" claim or my own recollection.
- If something cannot be verified, say what is unverified and what would verify it. Do not present an unverified claim as a result.

## When something IS missing

- Say plainly what is missing. Search saved memory, the files, and chat history before concluding it is gone.
- Ask the user only if the gap blocks the work. Never invent the missing piece to fill the gap.
- When a gap is found, write down what was recovered and where it was found, so the same gap does not happen twice.
