# learn-skills

Learning agent skills by building one: `greet` replies to any greeting in Spanish, stamped with the current date and time.

![The finished greet skill open in the editor, with SKILL.md and its references folder in the file tree](images/one.png)

## Layout

```
.agents/skills/greet/
├── SKILL.md                 # trigger, greetings, pointer to the format
└── references/
    └── output_format.md     # line template, date command, example
```

## Try it

Claude Code discovers skills in `.claude/skills/`, so link it once:

```bash
mkdir -p .claude/skills
ln -s ../../.agents/skills/greet .claude/skills/greet
```

Then type `/greet` — or just say hello.

![Invoking /greet in the chat panel, which replies "¡Hola!" followed by "Today is Saturday, 08 August 2026 — 22:39"](images/invoke.png)

## Tutorial

[building-your-first-agent-skill.html](building-your-first-agent-skill.html) — the full walkthrough, from empty folder to finished skill.
