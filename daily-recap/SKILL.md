---
name: daily-recap
description: Trigger on “daily recap”, “daily-recap last Friday”, or requests to summarize work across active T3 Code threads for a team daily or standup.
---

# Daily recap

Give the user a short update they can read aloud to the team. Use T3 Code
threads as the source. Skip Atuin and shell history.

## Pick the workday

Resolve the requested day in the user's timezone (default Europe/Paris).
Use today only when the workday is unspecified. “Last Friday” means the
most recent Friday strictly before today. “Friday's work for this morning's
daily” covers Friday. “Today for tomorrow's meeting” covers today.
Keep that date through revisions and put the weekday and date in the heading.

Use the interval from local midnight up to the next local midnight. Report
the last confirmed state as of that day. If asked what's live **now**, check
current evidence separately and label any later developments.

## Find the work with short reads

- Use `t3_thread_list` with `allProjects: true` unless the user narrows the
  scope. Include settled work. Page until updates predate the workday.
  Keep threads created before the next midnight and updated at or after
  the day's start, even if updated again later. Skip recap threads and
  unrelated personal activity.
- Use `t3_thread_read` in messages view with short excerpts. Check run times
  and dated messages for actual work that day. Ignore metadata-only updates
  such as renames. For older days, use `recentRuns` to narrow the search
  and `beforePosition=earlierPosition` to get past newer messages when needed.
  The run list can be truncated. Avoid reading every thread end to end.
- Group coordinator, implementation and review threads by outcome. Count
  each MR once by repository and number. Check for separate deliverables
  under the same topic, such as a benchmark and a reporting fix. Follow a
  linked MR or child thread selectively when the parent leaves a gap.

## Make each bullet useful

Aim for three to five short bullets grouped by topic. Say **what changed,
why it matters and where it stands**. Lead with the result, including a
decision that no change was needed. Omit generic “worked on” updates,
review tallies without impact and a repeated closing summary.

- Verify the purpose against the actual change. A thread about context
  limits may have produced a fix for how usage is reported. For example,
  “Two MRs to show short- and long-context traffic separately in Backoffice
  merged and were released. Two deployment MRs are still open.”
- Distinguish reviewed, green CI, merged, released, deployed and enabled.
  Check dated MR or rollout evidence where it matters. A successful deploy
  job can merely open a deployment MR. Say “production unconfirmed” if
  evidence is missing. Name the remaining gate when known.
- For performance or cost, give the most useful number with its baseline
  and scenario. Label measurements and estimates. Qualify peaks and mention
  material trade-offs, e.g. “FP8 in RAM measured 11–14% faster generation
  than BF16 on disk, reaching 31% on mixed concurrent prompts at higher RAM
  cost.” Avoid presenting an experiment as a production gain.
- Surface concrete blockers, manual steps or decisions for the team in a
  short **Next** or **To discuss** line when useful. Preserve any person
  or action the user names. Don't invent an owner or carry old asks forward
  without evidence.

Resolve factual gaps with focused checks before asking the user. If a
detail remains uncertain, qualify it or leave it out. Answer specific
follow-ups directly. When asked to add something or revise, return the
whole updated recap with earlier corrections and discussion points intact.
