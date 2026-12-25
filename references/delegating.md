# Executing and delegating

- **Strict execution.** Execute only the approved plan, as a strict executor, with no inference, redesign or modified
  scope. The prompt is an executor's whole authority. Where it is incomplete or conflicts with a document, stop and
  report the conflict.
- **The frame.** Dispatch every executor as delivering a report, with code changes as a side effect. See
  [below](#an-executors-deliverable-is-a-report).
- **Briefs.** A brief is the delegate's blind spot. State what is to be determined, never what you concluded, and keep
  it short. A completeness brief names the goal and the artifact, never the method.
- **Parallel work.** Parallel dispatch is free for analysis. Parallel code changes need a dependency graph the owner
  has reviewed.
- **Missing controls.** If the controls a task needs are unavailable, stop, state the exact limitation, and continue
  inline only with the owner's approval.
- **Reading delegate work.** Read a delegate's concise return and its evidence file, and verify its work by opening
  the tree. A producer's own green run proves only that the tree builds and nothing covered broke; its comments, docs
  and figures go to a context that did not produce them.
- **Saved reports.** Save every delegate's report and evidence, and give the owner the path. Before a push, move any
  scratch that needs to be preserved, reports and evidence included, into the repo's gitignored `archive/`, in a folder
  named for the change. Before committing any of it to a public repo, check it for personal data and secrets, home folder
  paths in command output included, and redact what you find.
- **Liveness and shared trees.** Check a silent delegate's liveness through the dispatch mechanism before
  re-dispatching. If two delegates write one tree, keep one result, re-run the other's controls against it, and check
  the merged diff for anything doubled or half-applied.
- **Model and effort.** Subagents must run on the model that is lightest on compute and optimal for the bounded task.
  In Cursor, Composer is the only mechanism for this; in other harnesses, use their per-subagent model selection.
  Choose the cheapest level of reasoning effort sufficient for the problem. Describe the choice in terms of effort,
  complexity, and risk, not as using a "dumber" or less capable model.

## An executor's deliverable is a report

Code changes are a side effect of it. Dispatch every executor in those words.

This is about the FRAME, not about effort. A rule that merely permits stopping
loses to a frame that rewards finishing: an executor told to "deliver group 4"
is judged on delivering group 4, so a stop condition reads as failing the
assignment no matter how plainly it is written. Reframed, the arithmetic
changes. An executor that reports a conflict and writes no code has COMPLETED
its task. One that ships working code past a stop condition has failed,
whatever the gate says afterwards.

The wrinkle, which must not be lost: **the code is still an output and is
audited under this skill exactly as everything else is.** Primary is not
sole, and a report is not somewhere to put work that belongs in the diff. What
the reframing removes is the incentive to manufacture a deliverable — inventing
a threshold to fill a blank in a brief, weakening an assertion so a measurement
clears it, editing a requirement to match an implementation. None of those
becomes acceptable because the report matters more. The report is where the
executor's judgment goes, the diff is where its work goes, and both get read.

Corollary for whoever writes the brief: never hand an executor a check whose
assertion is not already written down. A blank is concrete and demands filling,
and it will be filled toward green. The blank is the defect, not the executor.
