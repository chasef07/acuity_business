---
name: reflect
description: "Turn what happened in a task into lasting fixes: a check, a skill edit, a repo note, or a memory, and check whether past fixes held. Use when a big piece of work closes, after the user corrects the agent, or when asked to reflect. Finding nothing is a valid result."
---

# Reflect

Make the next run better than this one. Prefer a check over a note: a note can
be ignored, a failing test cannot.

## Use when

- `build` or `orchestrator` work closes, or any piece of work big enough to get
  its own report.
- The user corrected the agent, or a session went badly.

## Steps

1. **Gather signals, then find the causes.** Read the scoreboard, the
   `learning-loop` file in this project's auto memory, if there is one. Mark
   each open lesson `held`, `repeated`, or `did not come up` in this task.
   List the user's corrections from their own messages in the transcript, not
   from a summary. Add the reviewer's findings, failed checks or tests,
   retries, `BLOCKED` or `FAILED` workers, and workarounds. Ask workers that
   still hold context what they got wrong and what they lacked, and check their
   answers against the logs. Then group them by
   cause: what did the agent lack or assume that led to each one? Many
   corrections usually share a few causes, and the cause is the lesson.
   Done when: every signal sits under a cause, or there are none.

2. **Keep lessons that will repeat.** Drop one-offs, weak evidence, and
   anything an existing check, skill, or note already covers. Most runs end here
   with "nothing to learn."
   Done when: each remaining lesson names the signal that proves it.

3. **Route each lesson** to the first destination that fits:
   1. **Check:** a test, lint rule, or hook in the product repository. Anything
      mechanical belongs here.
   2. **Skill:** an edit to a skill in `~/acuity_business/skills/`, such as a
      new rule in the `build` reviewer brief. Follow
      `~/acuity_business/docs/writing-skills.md`. Removing a stale rule counts.
   3. **Note:** one line in the product repository's `AGENTS.md`, for judgement
      calls a check cannot catch.
   4. **Memory:** how this user likes to work, or a project fact the repository
      does not hold. Edit the file that already covers it before adding one.

   A `repeated` lesson moves up this list. Do not reword it where it already
   failed.
   Done when: every lesson has one destination.

4. **Deliver.** Edit memory directly. Everything else is a PR written with the
   `pr` skill. Do not wait for approval; merging the PR is the approval.
   - Checks and notes: commit on the task's branch so they appear in its PR.
     With no task branch, open a PR in the product repository.
   - Skill edits: a new branch and PR in `acuity_business`, after
     `scripts/validate-skills` passes.

   Done when: every change is in a PR or in memory.

5. **Update the scoreboard.** One row per lesson: the lesson, where it lives,
   the date, `worked if` (something the next run can see), and the marks so
   far. After three `held` marks, drop the row and keep the rule. Delete a rule
   only when a check replaces it, it proved wrong, or what it covers is gone.
   Never delete a limit the user set without asking.
   Done when: every open lesson has a row, and no row is stale.

6. **Name one harder ask.** After a big piece only: one thing the user would
   not have thought to hand over yet, what the agent would own, and the result
   that would show it worked. If the last harder ask failed, say what it
   lacked, and try it again when that changes.
   Done when: there is one ask with a measurable result.

## Output

```text
Past lessons: <held> held, <repeated> repeated, <removed> removed
Lessons:
- <cause> (signals: <what proved it>) -> check | skill | note | memory: <link>
Harder ask: <what> (worked if: <result>)

or

Nothing to learn: <one-line reason>
```

## Guardrails

- One lesson, one small change. Never commit to `main`.
- Leave unknown changes in a worktree alone.
- Keep credentials, tokens, and patient data out of lessons.
