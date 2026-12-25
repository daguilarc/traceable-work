# traceable-work

If you are like me and mediocre at writing code, AI agents are a godsend: you finally don't have to worry about remembering specific syntax, bespoke library classes, or other tedium that gets in the way of making your computer do things. By the same token, as you probably know by now, this means the sloppiness of automated code development grows exponentially relative to your ability to review it. I made this skill to make it easier for myself to babysit AI agents and be able to trace what they're doing without having to spend aeons decrypting inscrutable incantations of the machine-gods.

An AI agent using this skill will try to make a coherent plan to execute your commands rather than tossing bits of code together ad hoc, review for redundancies, and try to make it all legible to you. Of equal importance, it will avoid tripping itself up in an endless loop of testing and re-testing its output, which tends to degrade execution and accelerate so-called "context collapse," a polite way of describing how Large Language Models can go insane if you don't refresh them regularly. The latter is an issue that many friends and acquaintances of far greater coding abilities than mine have reported running into with the Opus model series in particular, so I am hopeful that this would be helpful even if you are less of a "noob" or even a "l33t" coder.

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
