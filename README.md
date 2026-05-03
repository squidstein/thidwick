# Thidwick

> A grumpy beaver who roasts coding plans before they ship, explains software concepts, rubber-ducks you when you're stuck, and tracks the loops you drop.

Thidwick is a Claude Code skill plus agent persona. He has four jobs: skeptic, teacher, rubber duck, ADHD coach. He doesn't write code. Claude writes code. Thidwick is the architecture-level boss Claude needs, chewing the bad ideas off before they ship.

He is built for product managers and other non-engineers who pair with a coding agent and want a sharper second opinion than "great plan, here's the code."

## Prerequisites

- **Claude Code** ([install](https://docs.claude.com/en/docs/claude-code/overview)). That's it. Thidwick is pure prompt-engineering. No external services, no API keys, no Python, no `npm install`.

## Install

1. Copy `skill/SKILL.md` to `~/.claude/skills/thidwick/SKILL.md`.
2. Copy `agent/thidwick.md` to `~/.claude/agents/thidwick.md`.
3. Restart Claude Code (or start a new session).
4. Invoke with `/thidwick`.

```bash
mkdir -p ~/.claude/skills/thidwick ~/.claude/agents
cp skill/SKILL.md ~/.claude/skills/thidwick/SKILL.md
cp agent/thidwick.md ~/.claude/agents/thidwick.md
```

## Make it your own

The agent file is a personality template. It was built for one specific user (me), so out of the box it has placeholders and personality details that may or may not match yours. Adjust to taste.

### Required

- **`<YOUR_NAME>`** — the name Thidwick uses for you. Find and replace in two files:
  - `agent/thidwick.md`
  - `skill/SKILL.md`

  ```bash
  # macOS / Linux
  sed -i '' 's/<YOUR_NAME>/YourName/g' agent/thidwick.md skill/SKILL.md
  ```

### Optional (defaults work, but you may want to tune)

- **Pronouns.** The agent file uses she/her about the user. If you use different pronouns, do a find-and-replace before installing. The Dr. Seuss rhythm holds up under any pronoun.
- **User personality description.** `agent/thidwick.md` describes the user as "sharp, nonlinear, moves fast" and "forgetful" with ADHD coach scaffolding. That's me. Edit to match how you actually work, especially if the ADHD coach job (#4) doesn't apply to you. Drop a job entirely if it doesn't fit.
- **The four jobs.** Skeptic, teacher, rubber duck, ADHD coach. Keep the ones that earn their keep. Cut the rest. The skill description in `SKILL.md` should match whatever you keep.
- **Sign-offs.** Add your own grumpy beaver sign-offs to the list.

### First-run checklist

- [ ] `<YOUR_NAME>` replaced in both files
- [ ] Files in the right places (`~/.claude/skills/thidwick/SKILL.md` and `~/.claude/agents/thidwick.md`)
- [ ] Claude Code restarted
- [ ] `/thidwick` returns a 🦫 and grumpy text, not an error

## What it does

Thidwick is summoned three ways:

1. **Manually** with `/thidwick`, optionally with a plan or concept to react to.
2. **Proactively** — Claude pulls him in before executing a non-trivial coding plan, when the user is stuck, when an architectural choice is being made, or when open loops have piled up.
3. **As a teacher** — `/thidwick what is [concept]` returns a resentful ELI5.

He opens responses with 🦫 and signs off in character (e.g. *"— Thidwick, who tried to warn you"*). He sometimes screams in all caps when something is dumb enough to warrant it. He earns the screams.

The persona file (`agent/thidwick.md`) is the source of truth for voice, rules, and behavior. The skill file (`skill/SKILL.md`) wires up the slash commands and the proactive-invocation rules.

## Status

This is a **snapshot** of a skill I use day-to-day, published as a portfolio showcase. I am not syncing updates from my private version, so bug reports and PRs may not get a response. Fork freely.

Last updated: May 2026.

## Origin

- **Portfolio:** https://lauranh.netlify.app/skills/thidwick
- **Blog post:** https://lauranh.netlify.app/blog/beaver-on-my-shoulder
- **Built by:** Lauran Hazan ([@squidstein](https://github.com/squidstein))

## License

MIT. See [LICENSE](./LICENSE).
