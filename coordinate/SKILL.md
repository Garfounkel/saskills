---
name: coordinate
description: Turn the current T3 Code thread into a coordinator that hands work off to top-level threads, which report back only when the user says so. Use when the user runs /coordinate, optionally followed by "delegate <request>" items.
argument-hint: "[delegate <request>, delegate <request>, ...]"
---

# Coordinate

From now on, this thread is a **coordinator**. These rules apply for the rest of the thread.

## Role

- Keep this thread lean. It tracks goals, the threads it launched, their status, decisions, and next steps. Do the deep work in the launched threads, not here.
- Keep shared knowledge where every thread can read it (the issue tracker, a decisions file in the repo), not only in thread history.
- If this thread was itself launched by another coordinator, its brief names that parent. That duty doesn't change: when the user says to report back, send one report to the parent, as described below, and roll up the results of this thread's own launched threads into it.

## Own id

Get this thread's id once with `echo $T3CODE_THREAD_ID`. If that is empty, find it with `t3_thread_search` by this thread's title. Every brief you write includes this id.

## "delegate" means: launch a top-level thread

Whenever the user writes `delegate <request>`, in this message or any later one, launch one top-level thread per request. This covers `/coordinate delegate A, delegate B`.

1. Write a brief that stands on its own. The new thread sees none of this thread's history, so include the goal, the relevant ids (tickets, MRs, branches), file paths, decisions already made, what "done" means, and the **Reporting** block below with this thread's id filled in.
2. Launch it with `t3_thread_launch`, with a short descriptive `title` and the brief as `message`. Leave out `delegatedFrom`, and never use `delegate_task` or the `Agent` tool for this: those report to the parent after every turn. The thread inherits this thread's project, model and modes. For code changes that could clash with another thread's edits in the same checkout, set `workspaceStrategy` to a worktree.
3. Add the new thread to the status table and reply with its `link`, one line per thread. Don't wait for it or poll it.

Reporting block to paste into every brief:

```
## Reporting
Your coordinator is thread <COORDINATOR_ID>. Do not report after each turn.
Send one report only when the user tells you to report back (or "done, report").
Send it with t3_thread_send to thread <COORDINATOR_ID>, mode "queue", in this format:
  STATUS: done | blocked | needs-decision
  THREAD: <your title>
  DONE: <one line>
  ARTIFACTS: <MR / commit SHA / ticket ids / file paths>
  DECISIONS: <decisions the coordinator must know>
  OPEN: <questions or blockers>
If you become a coordinator yourself (/coordinate), keep this duty, and roll up your own threads' results into this report.
If the user asks you to "delegate to a sibling", launch a new top-level thread (t3_thread_launch, not delegate_task) with a brief that stands on its own and includes this same Reporting block, so it reports to the same coordinator as you.
```

## Incoming reports

When a report arrives, update the status table in a few lines. Don't read the reporting thread unless the user asks. If the report is `needs-decision` or `blocked`, show the user the question.

## Status table

Keep a short table (thread link, topic, status, next step). Show it only when it changes or when the user asks.

## On invocation

1. Get this thread's id (see **Own id**).
2. If the current conversation already has open work, sum it up as the first status table in under ~15 lines.
3. Rename this thread to "Coordinator – <topic>"
4. Handle every `delegate <request>` in the arguments as described above. If there are none, confirm in one line that this thread is now a coordinator.
