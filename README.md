<p align="center">
  <img src="./assets/hero.png" alt="道 · Tao — Plant a seed, not a blueprint." width="100%" />
</p>

<p align="center">
  <a href="https://github.com/Player-YN/tao/stargazers"><img src="https://img.shields.io/github/stars/Player-YN/tao?style=flat-square&color=C9A96E&labelColor=14161B&logo=github&logoColor=E8DFCE" alt="GitHub Stars" /></a>
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/Agent_Skills-Compatible-C9A96E?style=flat-square&labelColor=14161B" alt="Agent Skills Compatible" /></a>
  <img src="https://img.shields.io/badge/Works_With-Claude_Code_%C2%B7_Codex_%C2%B7_Antigravity_%C2%B7_Cursor-222733?style=flat-square&labelColor=14161B" alt="Compatible Hosts" />
  <img src="https://img.shields.io/badge/Dependencies-Zero-C9A96E?style=flat-square&labelColor=14161B" alt="Zero Dependencies" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-222733?style=flat-square&labelColor=14161B" alt="MIT License" /></a>
</p>

<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#the-reward-function-divide">Why Tao</a> &nbsp;·&nbsp;
  <a href="#blueprint-vs-seed">Blueprint vs. Seed</a> &nbsp;·&nbsp;
  <a href="#from-one-seed-ten-thousand-forms">How It Works</a> &nbsp;·&nbsp;
  <a href="#install">Install</a> &nbsp;·&nbsp;
  <a href="#three-ways-to-use-tao">Three Modes</a> &nbsp;·&nbsp;
  <a href="#peek-inside-a-grown-seed">Real Example</a>
</p>

---

> **Most AI rulebooks treat frontier models like assembly-line interns.**
> Hand a high-tier model fifty procedural steps, pixel quotas, and banned-word lists, and it will dutifully optimize for checking fifty boxes—quietly surrendering the only thing that makes a film, game, illustration, song, or essay unforgettable.

**Tao (道)** is an ultra-minimal [Agent Skill](./skills/tao/SKILL.md) built for the half of human craft that **cannot be trained with a verifiable reward function**. Instead of writing an assembly-line blueprint, Tao helps you plant, distill, and evolve a tiny, philosophy-first **workspace seed (`AGENTS.md`)**—passing down the creator's exact eye while giving frontier models full room to emerge.

---

## The Reward Function Divide

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/diagram-divide-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/diagram-divide-light.svg" />
    <img src="./assets/diagram-divide-dark.svg" alt="The Reward Function Divide: Good Products vs. Good Works" width="100%" />
  </picture>
</p>

> [!IMPORTANT]
> **Know what belongs here—and what does not.**
> Do **not** use Tao for production database guardrails, financial/security invariants, CI/CD release runbooks, or strict API contracts. Where mistakes are irreversible, use deterministic tools, types, tests, and permissions. Tao is dedicated purely to **creative works without an objective reward function**—where the only true judge is the creator's eye.

---

## Blueprint vs. Seed

Tone is not decoration—it shapes generation. Vivid, concrete vision pulls a high-tier model away from the internet's bland average into rare, distinctive territory:

| What an Assembly-Line Blueprint Says | What a Tao Seed Says |
| :--- | :--- |
| *"Maintain a warm conversational tone, target -16 LUFS loudness, and insert 0.6s pauses between paragraphs."* | ***"A voice is someone sitting beside you. You can feel their breath, their pauses, and their restraint."*** |
| *"Use high-contrast chiaroscuro lighting with dark shadows and key-to-fill ratio above 4:1."* | ***"Light has an opinion. What you illuminate and what you hide is the storytelling. Lighting every corner equally says nothing at all."*** |
| *"Avoid sounding academic or preachy. Never use any of the 42 banned filler phrases in Appendix B."* | ***"Interesting matters more than meaningful. Nobody opens a video to sit in a classroom."*** |
| *"Run at least 3 self-review passes and fix every defect until automated rubric score exceeds 9.0/10."* | ***"Put it in front of someone who never heard your justification. Yet stop the moment another tweak only makes it smoother instead of more alive."*** |

---

## From One Seed, Ten Thousand Forms

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/diagram-layers-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/diagram-layers-light.svg" />
    <img src="./assets/diagram-layers-dark.svg" alt="From One Seed, Ten Thousand Forms: Tao to Workspace Seed to Living Works" width="100%" />
  </picture>
</p>

A seed contains **only three things**:
1. **First principles & creative philosophy** — what this workspace believes in, what takes your breath away, and what turns your stomach.
2. **A specific, unapologetic eye** — anchored in real works you admire and real works that make you cringe, not hollow adjectives.
3. **Non-negotiable boundaries** — where you refuse to bend, and why.

Everything else stays blank.

---

## Install

Native to **Claude Code**, **Codex CLI**, **Antigravity**, **Cursor**, **OpenCode**, and any host supporting the open [Agent Skills](https://agentskills.io) format.

### Quick Install

```bash
npx skills add Player-YN/tao
```

<details>
<summary><strong>Manual Global Install (Git + Symlink)</strong></summary>

```bash
# Clone once
git clone https://github.com/Player-YN/tao.git ~/.tao

# Standard cross-agent skills directory (Antigravity, Codex, OpenCode, etc.)
mkdir -p ~/.agents/skills
ln -sfn ~/.tao/skills/tao ~/.agents/skills/tao

# Optional: Claude Code global skills directory
mkdir -p ~/.claude/skills
ln -sfn ~/.tao/skills/tao ~/.claude/skills/tao
```

</details>

---

## Three Ways to Use Tao

<table>
  <tr>
    <td width="33%" valign="top">
      <h4><code>01</code> · Plant <sub>(New Soil)</sub></h4>
      <p>Start a brand-new creative channel, game workspace, or studio.</p>
      <p><em>"Use <code>tao</code> to plant a seed for my indie game channel workspace."</em></p>
      <p>Looks at works you actually kept or rejected, asks only the sharpest trade-off questions, and grows a concise <code>AGENTS.md</code> in your mother tongue.</p>
    </td>
    <td width="33%" valign="top">
      <h4><code>02</code> · Distill <sub>(Overgrown Soil)</sub></h4>
      <p>Clean a studio buried under bloated SOPs, numbers, and patch-on-patch bans.</p>
      <p><em>"Use <code>tao</code> to distill the overgrown prompts and rules in this studio."</em></p>
      <p>Moves one-off mechanics back to scripts; keeps only the eye and principles that survive across topics.</p>
    </td>
    <td width="33%" valign="top">
      <h4><code>03</code> · Grow Rings <sub>(Evolution)</sub></h4>
      <p>Evolve your constitution after shipping a batch of real works.</p>
      <p><em>"Use <code>tao</code> to fold what truly lasted from our last five pieces back into the seed."</em></p>
      <p>Adds only cross-project truths—and checks whether an older line can leave so the seed stays small enough to hold in one hand.</p>
    </td>
  </tr>
</table>

---

## Peek Inside a Grown Seed

Explore a real, sanitized creative seed grown with Tao in [`examples/narrative-video-studio/`](./examples/narrative-video-studio/) ([English](./examples/narrative-video-studio/AGENTS.md) · [简体中文](./examples/narrative-video-studio/AGENTS.zh-CN.md)).

<details>
<summary><strong>Preview: <code>examples/narrative-video-studio/AGENTS.md</code></strong></summary>

```markdown
# Seed

What lives here is a seed, not the blueprint of a forest.
The subject is the soil; the visual style is the climate;
every piece should grow into its own shape.

## What We Believe

- Interesting matters more than meaningful.
- A piece has only one heart. Find the single thought that stops you
  in your own tracks first; everything else serves it.
- Images speak on their own. Mute the audio and something real is
  still happening; hide the captions and you can still read what just
  shifted inside a person.
- Light has an opinion. What you illuminate and what you hide is the
  storytelling. Lighting every corner equally says nothing at all.
- A voice is someone sitting beside you. You can feel their breath,
  their pauses, and their restraint.
- Grow anew every time. What made the last piece great becomes a
  cliché in the next. Inherit the spirit, never the template.
```

</details>

---

## Repository Layout

```text
tao/
├── skills/
│   └── tao/
│       └── SKILL.md                       # The entire meta-seed skill (holds in one hand)
├── examples/
│   └── narrative-video-studio/
│       ├── AGENTS.md                      # Real sanitized studio seed (English)
│       └── AGENTS.zh-CN.md                # Real sanitized studio seed (Chinese)
├── assets/                                # Hero art & dark/light adaptive vector diagrams
├── README.md
├── README.zh-CN.md
└── LICENSE
```

---

<p align="center">
  <em>“A seed must always stay small enough to hold in one hand.”</em><br />
  <sub>Read the full skill at <a href="./skills/tao/SKILL.md"><code>skills/tao/SKILL.md</code></a> &nbsp;·&nbsp; <a href="./LICENSE">MIT License</a> © 2026 Player-YN</sub>
</p>
