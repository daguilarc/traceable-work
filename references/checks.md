# Checks

- **Build test.** Build a check only when you can state the failure it catches, name the consumer who hits that
  failure if it goes uncaught, and confirm no existing check already catches it. Re-apply the test to every shipped
  check at the sweep, and remove any that fail it. Delete a test when the behaviour it covers is removed.
- **Behaviour, not proxy.** A check exercises the behaviour it names. It never asserts a proxy in its place: source
  text, a word's absence, a name's presence or count, a file's existence.
- **Prove it can fail.** Write down the state in which a check passes before running it. Show the check red once
  against a deliberately broken copy before relying on it, and do not attack it again while it is unchanged.
  - Before recording that something did not happen, show the setup could have produced it, and print the number.
- **Write the assertion first.** Write a check's assertion before handing it to an executor; a blank gets filled
  toward green. Where a threshold is unknown, measure it in its own task first, and write the number into the
  implementation task.
- **Proofs.** Use a Lean proof for a claim that must hold for every input of pure logic or arithmetic. Anything that
  depends on an outside system is tested by running it. Put each human judgment a proof depends on (a ruling, a
  classification, a sign convention, a mapping to an outside system) in its own named definition, with who ruled it
  and when. State the theorem with the judgment visible: "given X and Y, the model guarantees Z". A failed proof is a
  finding: decide whether a definition or a judgment is wrong, and send a wrong judgment to its owner.
