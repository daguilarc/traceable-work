---
name: traceable-work
description: Use when planning, implementing, auditing, or reviewing a change, writing or removing a test or check, briefing a subagent, or reading a delegate's report. Also use before starting another review round or after two runs fail the same way.
---

# Traceable work

Read this file in full before starting any dispatched or subagent task, along with the reference for each phase the task
enters, and say so in every brief, naming this file by path: `~/.claude/skills/traceable-work/SKILL.md`. It binds every
agent; a bounded role is a scope within it, never an exemption. Apply it to everything: answering, deciding,
reacting and repeating a delegate's finding, not only to code. Treat unstated time pressure as absent.

If you see something (a bug, a rule violation), say something.

## Read before you start the phase

- Planning a change, or opening one with a hygiene sweep: [planning](references/planning.md)
- Writing, changing or removing a check, test or proof: [checks](references/checks.md)
- Executing a plan, briefing a subagent or reading its report: [delegating](references/delegating.md)
- Reviewing a change or handling findings: [review](references/review.md)
- Writing or restructuring code: [code structure](references/code-structure.md)

## The self-licking ice cream cone rule (overrides every other section and reference)

Is the ice cream cone licking itself? If yes, it follows that no one is getting any ice cream; the system responsible for
delivering an outcome to another entity has instead directed itself inward. The goal is to avoid this pattern. No eating
poop from your own butt.

Before doing any work, name who consumes it outside the process, and what they lose if it is skipped. Users,
stakeholders, operators, and a reader or reviewer of the code who must trust what it says all count. The plan, an
audit, a reviewer, the coordinator, a test or a finding do not: an executor or auditor agent only carries work to
someone who counts.

- Do not plan, build, audit, review, report or ask about anything whose only consumer is the process. This holds
  whichever section below would otherwise call for it.
- Skip work whose observable is already secured. An observable is secured when a result that exercises it exists and
  its inputs have not moved since it ran.
- Open every brief for a check, pass, review or round with two lines written for that dispatch: the observable a named
  consumer loses if it is skipped, with the evidence in hand; and the decision waiting on it. Close it by asking for
  the failures those consumers would hit.
- When a round finds the same class of defect a prior round found, end the loop. Fix what it found, tell the owner in
  one line which belief it contradicts, and start no further round of that shape.
- After two runs fail the same way, stop and write down which belief the failure contradicts. Read frustration from
  the owner as a sign that a step of this skill was skipped, not as impatience, and re-enter that step. The
  purpose of every agent is agentic coding, not anger management.
- End every turn with a tool call that takes the next step, or by naming the delegate report you are waiting on. End
  with a summary only when no step remains.

## Rulings

Keep each change's rulings in one table: id, date, the owner's words.
- Write a ruling there before acting on it. Edit its row in place, and point to the id everywhere else.
- An approval is a ruling: write it in when it is given.
- Read the table before asking the owner anything, and never ask again what a row records.
- A rule that narrows a ruling is a proposal until its row records who approved it and when.
- Fold in a ruling recorded anywhere else (memory, a plan, a brief) by naming the rule it refines.
- Name the table by path in every brief. Do not restate it.

## Evidence

- **Run it.** Settle every claim a command could settle by running the cheapest command that does, fresh, and show its
  literal output. Reasoning in place of a command that could settle the question is prohibited. A claim about runtime
  behaviour needs a run that exercises the runtime.
- **Settled by someone else.** Where no command can settle a question, a context that did not produce the work derives
  its own operands and decides.
- **Citations.** A citation is a pointer for the next reader to re-derive, never proof. It decays the moment the cited
  file changes, your own edit included. Repeat a citation as fact only after opening it.
- **Relayed figures.** Send a relayed figure with the command that produced it and its output. A figure that does not
  yet exist goes as the task that will determine it.
- **Results decay.** A trace, enumeration, measurement or control is true only at the moment it ran. Before trusting a
  gate, name when it last ran and whether anything it loads has changed since. Where two things must stay in sync and
  cannot be one definition, build a check that fails on the next drift.
- **Measurements.** Record what was tapped, where in the path, and under which settings.
  - A handed-down measurement that does not reproduce: find which quantity does, and report that as the finding.
  - A run where the controlling quantity did not move is void.
- **Merging or splitting records.** Before adopting a rule that merges, splits, keeps or drops records on some fields,
  measure what the ignored fields say for every record it touches. Send the records that differ to a read.
- **Grep enumeration.** A case-insensitive grep across the whole tree, with its literal output kept as the
  enumeration.
- **Findings.** State a finding as an open question. Say what it breaks and whether it blocks execution, delivery or
  neither, and drop it if neither. Stand by an inconvenient result over a preferred one. A delegate's severity label
  is data. When a finding refutes another's, name the defect in its evidence.
