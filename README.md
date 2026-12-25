# traceable-work

If you are like me and mediocre at writing code, AI agents are a godsend: you finally don't have to worry about remembering specific syntax, bespoke library classes, or other tedium that gets in the way of making your computer do things. By the same token, as you probably know by now, this means the sloppiness of automated code development grows exponentially relative to your ability to review it. I made this skill to make it easier for myself to babysit AI agents and be able to trace what they're doing without having to spend aeons decrypting inscrutable incantations of the machine-gods.

An AI agent using this skill will try to make a coherent plan to execute your commands rather than tossing bits of code together ad hoc, review for redundancies, and try to make it all legible to you. Of equal importance, it will avoid tripping itself up in an endless loop of testing and re-testing its output, which tends to degrade execution and accelerate so-called "context collapse," a polite way of describing how Large Language Models can go insane if you don't refresh them regularly. This tendency to over-test to a comical degree is an issue that many friends and acquaintances of far greater coding abilities than mine have reported running into with the Opus model series in particular, so I am hopeful that this would be helpful even if you are less of a "noob" than me or even a "l33t" coder.

One word of caution: the actual language in the skill document is, of course, AI slop. This is not an oversight, but rather the result of months of iterative back-and-forth rewrites with successive Opus models to narrow down my own articulations into actionable chunks that Opus itself would parse. Inevitably, it has an awkward or stilted style I call "Claude-ese" but I feel this has reduced the prevalence of misunderstandings between myself and the agents in following my stated rules. I cannot conclude whether less awkward, 100% human writing would be better or worse for what this skill is trying to accomplish, and for the same reason, I would not discourage anyone from departing from this framework in their own style. Robots seem to understand each other better than their human operators, which I suppose is the whole reason I had to bother with this in the first place.

## Case study: 130,000 words for 32 lines of code

In September 2026, AI agents repaired a buffer bug in the delay effect of [my synthesizer](https://github.com/daguilarc/frogg3rs). The bug was real, and the fix added 32 lines of code. The agents also produced 64 documents, about 130,000 words, including six rounds of attacking and rewriting the tests for one feature.

In December I played the instrument and found two knobs on the same page that made no audible difference. That bug was already there in September. The reviews had asked whether the tests could be fooled, not whether the knobs worked for the person turning them.

This skill requires every check to name someone outside the process who would be affected if it were skipped. A fresh review of the plan, and another of the finished code, are both normal. Re-auditing the repairs, or running another round that finds the same kind of problem, is not.

## Install

```bash
git clone https://github.com/daguilarc/traceable-work.git ~/.claude/skills/traceable-work
```

Claude Code loads the skill when a task matches its description, or when you type `/traceable-work`.

## Layout

- `SKILL.md`: core rules, and when to read each reference.
- `references/`: planning, checks, delegating, review and code structure.

## License

[MIT](LICENSE)
