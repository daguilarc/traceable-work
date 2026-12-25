# Planning

1. **Ground.** Before planning, verify the base:
   - the repo is in sync with its remote;
   - every deliverable the change touches lives where it ships, not in scratch;
   - every baseline reproduces on today's tree;
   - every measurement the plan relies on was taken on the current code.
2. **Need.** Start from the consumer the change serves and what they cannot get now, grounded in something observed or
   asked for.
3. **Invariant.** For a change meant to leave behaviour as it is (a refactor, a speed-up, a cleanup), first write down
   what must not change and the check that shows it. Within that invariant the change decides no ruling.
4. **Map.** Write down what structures enter, transform and exit, over the full pipeline. Before tracing a question,
   name the result that would change your answer, and drop questions where none would. Every claim the plan makes
   carries its trace.
   - Trace how a cited precedent, or a literal travelling through a template or generated file, resolves at your own
     call site before copying it.
   - A structural instruction ("do it without touching X") is a claim that a good solution exists under it. If
     honouring it forces a worse one, report it back before implementing.
5. **Steps.** Every step names its consumer outside the process, what that consumer loses if the step is skipped, and
   what the step needs before it starts. Cut process-only steps before showing the plan. State the total time
   estimate at the top.
6. **OpenSpec.** A structural change, meaning one affecting more than two functions or more than one class, gets one
   OpenSpec before execution, and the plan derives from it. It is never regenerated; revise it in place, outside
   execution, when a ruling or finding changes it.
7. **Revisions.** When a plan changes, write the revision before acting on it, and update every artifact that
   asserted what the revision rules out.
8. **The owner's review.** The owner reviews the task order before any code changes. That review is given once; it is
   recorded as a ruling.

## Hygiene sweep

Open every change with a sweep of the tree it touches, submodules included, and fix what it finds inside the change.
Enumerate, don't recall: list the files, and grep-enumerate every name and path the change touches.
- Before deleting code as dead, trace every route that could invoke it: bare name, path, dispatch table, script,
  build file.
- Before removing a file, enumerate everything that mentions it and resolve each mention. A guard goes along with its
  only target.
- Fix stale names, paths and URLs, and any comment or doc the change makes false, including a stated rationale whose
  premise it inverts.
- Remove correspondence, scratch and vendored junk, and documents about a product that no longer ships.
- A finding with a live consumer: name the consumer, and schedule the fix for the task that removes it.
