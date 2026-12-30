<div align="center">

# 道 · Tao

**Plant a seed, not a blueprint.**

*A minimal Agent Skill for creative works without a reward function.*

English | [简体中文](./README.zh-CN.md)

</div>

---

## Why Tao Exists

Most AI rulebooks (`AGENTS.md`, `CLAUDE.md`, Cursor rules) treat frontier models like assembly-line interns: hundreds of steps, banned-word lists, pixel quotas, timing rules, and defensive clauses.

In engineering, strict contracts keep servers alive. **In creative work, micromanagement kills emergence.** When you hand a high-tier model fifty proxy rules, it optimizes for checking fifty boxes—and quietly surrenders the only thing that makes a film, game, song, illustration, or essay unforgettable.

`Tao` is built specifically for the half of human craft that **cannot be trained with a verifiable reward function**—work that never succeeds merely by avoiding mistakes:

- **Good products** (databases, APIs, deployments, compliance) have verifiable rewards. Use types, tests, permissions, and engineering specs for those.
- **Good works** (video, games, art, music, storytelling, visual design) have no reward function—only the creator's eye. **Tao exists to pass that eye down without fencing in the model's imagination.**

---

## Three Layers of Abstraction

> *"The Tao gives birth to One; One gives birth to Two; Two gives birth to Three; Three gives birth to ten thousand things."*

| Layer | What it is | What it governs |
| :--- | :--- | :--- |
| **Single Prompt** | Instructions for one output | One execution—breaks the moment the format changes |
| **Workspace Seed** (`AGENTS.md`) | A studio or channel's creative constitution | Keeps dozens of works with different formats, styles, and workflows unmistakably unified in spirit |
| **Tao** (`SKILL.md`) | The meta-seed that plants, distills, and evolves seeds | Transfers across creative domains—film, games, art, music, writing—while staying small enough to hold in one hand |

---

## Install

Compatible with **Claude Code**, **Codex CLI**, **Antigravity**, **Cursor**, **OpenCode**, and any host supporting the open [Agent Skills](https://agentskills.io) format.

### Option 1: Install via `skills` CLI

```bash
npx skills add Player-YN/tao
```

### Option 2: Manual Install (Global)

```bash
git clone https://github.com/Player-YN/tao.git ~/.tao
mkdir -p ~/.agents/skills
ln -s ~/.tao/skills/tao ~/.agents/skills/tao
```

For Claude Code specifically, you can also symlink into `~/.claude/skills/tao`:

```bash
mkdir -p ~/.claude/skills
ln -s ~/.tao/skills/tao ~/.claude/skills/tao
```

---

## Three Ways to Use It

1. **Plant a new creative workspace**
   > *"Use `tao` to plant a seed for my indie game channel workspace."*
   The agent looks at works you actually admire or rejected, asks only the sharpest trade-off questions, and grows a concise, non-quantitative `AGENTS.md` in your own language.

2. **Distill a bloated rulebook**
   > *"Use `tao` to clean and distill all the overgrown prompts and rules in this studio."*
   Strips away mechanical numbers, patch-on-patch bans, and lawyer prose, moving one-off mechanics back to scripts while preserving the studio's real taste.

3. **Grow rings after shipping work**
   > *"Use `tao` to review what we learned from the last five pieces and evolve our seed."*
   Folds back only truths that survive across different subjects and formats—and looks for an old sentence to remove for every new one added.

---

## What a Grown Seed Looks Like

See a real, sanitized seed grown with Tao in [`examples/narrative-video-studio/`](./examples/narrative-video-studio/):

- [English Example (`AGENTS.md`)](./examples/narrative-video-studio/AGENTS.md)
- [中文范本 (`AGENTS.zh-CN.md`)](./examples/narrative-video-studio/AGENTS.zh-CN.md)

Notice what is **not** inside it: no timestamps, no word counts, no fixed pipeline steps, no banned-word tables—yet every line pulls a frontier model away from the internet's bland average toward a unmistakable point of view.

---

## Scope & Anti-Patterns

- **Do use Tao for:** video channels, indie game studios, visual art direction, music/sound craft, storytelling, editorial voice, design exploration.
- **Do not use Tao for:** production database guardrails, financial/security invariants, CI/CD release runbooks, or API contracts. Use deterministic tools, schemas, tests, and permissions where failure is irreversible.

---

## License

[MIT](./LICENSE) © 2026 Player-YN
