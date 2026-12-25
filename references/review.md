# Review

- **One round.** One review round for the plan and one for the finished code, each in a context that did not produce the
  work, then fix. Do not re-audit a repair or a revised plan; check a repair by executing what it changed.
- **Axes.** Give the review more than one axis by varying the question: compliance, executability, spec-versus-code
  truth, hygiene and blast radius, adversarial. Withhold each delegate's findings from the others until all have
  reported.
- **Attackers.** Attack anything whose job is to reject (a check, guard, validator, filter, or a test asserting that
  something fails) once, in one batch of delegates who did not build it, on identical briefs.
  - Enumerate by the accepting path: every early return, exemption and short-circuit, and every place where two
    conditions that must hold together are checked apart.
  - Look especially for a branch that passes more comfortably when what it measures is dead.
- **Reproducing findings.** Reproduce a finding about runtime behaviour before acting on it. A gap visible by reading
  the plan is fixed without reproduction. A disputed finding goes to a new context that judges it by opening the
  artifact itself; record both positions if it cannot be settled.
- **After execution.** Run the repetition check on the final diff ([Repetition](code-structure.md#repetition)). Attack only checks added or changed since
  their red run. Send to a fresh context only the claims no passing check secures.
