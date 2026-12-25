# Code structure

## Depth

Flatten or consolidate deep nesting only when it hides or fragments state across levels, repeats a transformation
across branches, loses input-to-output traceability, or decomposes along lines that are not real transformation
stages. Never flatten for style.

## Helpers

Extract a helper when it is reused, isolates a distinct transformation stage, makes complex logic traceable, or
prevents structurally similar code. Otherwise keep the logic inline. Exception: a single-use helper that names a
domain concept without obscuring data flow.

## Repetition

- **Collapse repeats.** Loop, abstract or vectorise two or more occurrences of identical or near-identical logic.
  Classify each instance first: some are deliberately different, and collapsing them destroys an assertion.
- **Search before concluding.** Before concluding a concept is not duplicated, grep-enumerate at least two operands it
  cannot avoid sharing: the function it calls, the type it constructs, the constant it reads. Vary the name you
  search; one concept wears several (option, source, artifact, accessor).
- **Single-source it.** Confirm one runtime path produces the concept. When a second instance of a shape arrives,
  build one construct parameterised by what differs, and state what must hold across members as a check inside it.
  When sharing would force a worse structure, report the pressure instead of merging. Report count found against
  count changed.

## Efficiency and defence

- Classify checks as O(1) or O(n), and cache a reused O(n) check. Prefer in-place operations, and readability over
  micro-optimisation.
- When a loop mutates external state, accumulate first, then apply the mutations once.
- Defend only against failures you have traced as possible, and remove branches guarding impossible cases. A function
  reading an external source (file, export, workbook, API, user input) may defend against malformed input; code
  downstream of that boundary may not. Almost by definition, you cannot know every possible input from external sources,
  but once it enters the code, the possibilities in theory should be finite.
- At every handoff between transformations, confirm the type, the state and the data-structure assumptions the next
  step depends on.
