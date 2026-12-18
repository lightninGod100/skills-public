# skills-public

Agent skills for Claude Code and other tools that read `SKILL.md` files.

| Skill | What it does |
|---|---|
| [`asd-ste100`](skills/asd-ste100/SKILL.md) | Answers a question or task in ASD-STE100 Simplified Technical English |
| [`just-acknowledge`](skills/just-acknowledge/SKILL.md) | Replies with one short acknowledgement and does nothing else |

## Install

Copy the skill folders into your personal skills folder:

```bash
git clone https://github.com/lightninGod100/skills-public
mkdir -p ~/.claude/skills
cp -r skills-public/skills/* ~/.claude/skills/
```

Then call them by name: `/asd-ste100 <question>` or `/just-acknowledge`.

### Extra step for `asd-ste100`

This skill uses the writing rules and linter from
[danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) (MIT), v0.4.0.
Put a copy where the skill looks for it:

```bash
git clone https://github.com/danyuchn/asd-ste100-skill ~/.claude/vendor/asd-ste100
git -C ~/.claude/vendor/asd-ste100 checkout d714e5364e16825dbb6fe7194671d6a435e9fb3f
```

The linter needs Python 3. If `python3` does not work on Windows, use `python`.
