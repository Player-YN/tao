<p align="center">
  <img src="./assets/hero-zh.png" alt="道 · Tao — 种下一颗种子，而不是画一张图纸。" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/Player-YN/tao/stargazers"><img src="https://img.shields.io/github/stars/Player-YN/tao?style=flat-square&color=C9A96E&labelColor=14161B&logo=github&logoColor=E8DFCE" alt="GitHub Stars" /></a>
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/Agent_Skills-标准兼容-C9A96E?style=flat-square&labelColor=14161B" alt="Agent Skills 标准兼容" /></a>
  <img src="https://img.shields.io/badge/支持宿主-Claude_Code_%C2%B7_Codex_%C2%B7_Antigravity_%C2%B7_Cursor-222733?style=flat-square&labelColor=14161B" alt="支持宿主" />
  <img src="https://img.shields.io/badge/依赖-零依赖-C9A96E?style=flat-square&labelColor=14161B" alt="零依赖" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/协议-MIT-222733?style=flat-square&labelColor=14161B" alt="MIT 协议" /></a>
</p>

<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <strong>简体中文</strong>
</p>

<p align="center">
  <a href="#术业有专攻reward-function-分水岭">为什么需要道</a> &nbsp;·&nbsp;
  <a href="#图纸-vs-种子一眼看懂差距">图纸 vs. 种子</a> &nbsp;·&nbsp;
  <a href="#道生一一生二二生三三生万物">三层结构</a> &nbsp;·&nbsp;
  <a href="#安装">安装</a> &nbsp;·&nbsp;
  <a href="#三种用处">三种用处</a> &nbsp;·&nbsp;
  <a href="#试读一颗真实长成的种子">真实范本</a>
</p>

---

> **今天绝大多数 AI 规则文件，都在把最强的高阶模型当成流水线实习生来管。**
> 当你把几十条步骤、像素指标、秒数规定与禁词清单塞给高阶模型，它就会把全部智力拿去逐条“打勾合规”——悄悄交出一部工整、无错、却毫无生命力的平庸作品。

**道（Tao）** 是一颗极简的开放 [Agent Skill](./skills/tao/SKILL.md)，专为宇宙里**写不出客观 Reward Function 的另一半创作**而生。它不帮你画流水线图纸，而是帮你为创作工作区种下、蒸馏并进化一颗极简的**工作区种子（`AGENTS.md`）**——把主理人独一无二的那双眼睛传下去，把自由涌现的空间完整还给高阶模型。

---

## 术业有专攻：Reward Function 分水岭

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/diagram-divide-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/diagram-divide-zh-light.svg" />
    <img src="./assets/diagram-divide-zh-dark.svg" alt="术业有专攻：好产品 vs 好作品" width="100%" />
  </picture>
</p>

> [!IMPORTANT]
> **明确边界，绝不乱用。**
> 请**不要**把「道」拿去管生产数据库护栏、资金权限、CI/CD 发布清单或严密接口契约。凡是出错不可逆的工程产品，请交给类型系统、单元测试、权限与工程规约。「道」只服务于**无法靠“不犯错”成立的好作品**——视频、游戏、绘画、音乐、叙事与一切依赖品味和灵气的创作。

---

## 图纸 vs. 种子：一眼看懂差距

文字本身就在营造创作的精神气候。具体而有性格的眼光，会把高阶模型的生成分布从全网平庸均值里拽出来，拽进罕见而迷人的深水区：

| 流水线图纸怎么写 | 「道」种出的种子怎么写 |
| :--- | :--- |
| *“口播保持温暖亲切的聊天语气，响度标准化至 -16 LUFS，段落间停顿 0.6 秒。”* | ***“声音是一个人坐在你旁边。听得见他的呼吸、停顿和分寸。”*** |
| *“采用高反差明暗对比布光，主辅光比不低于 4:1，暗部占比超过 45%。”* | ***“光是有态度的。照亮什么、藏起什么，就是在讲故事。处处都亮，等于什么也没说。”*** |
| *“避免学术化或说教口吻，严禁出现附录 B 所列的 42 个 AI 高频套词。”* | ***“有趣比有意义更有意义。没有人喜欢在放松时听课。”*** |
| *“至少执行 3 轮自动化质检打分，修复全部扣分项直至综合评分 ≥ 9.0 分。”* | ***“让没听过你解释的人来看——作品得自己站住。但当再改只会更光滑、不会更活时，立刻停手，留住让你心动的那点毛边。”*** |

---

## 道生一，一生二，二生三，三生万物

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/diagram-layers-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/diagram-layers-zh-light.svg" />
    <img src="./assets/diagram-layers-zh-dark.svg" alt="道生一，一生二，二生三，三生万物" width="100%" />
  </picture>
</p>

一颗种子里**只写三样东西**：
1. **基本原则与创作哲学**——我们相信什么、站在哪一侧、何为令人屏息、何为让人反胃。
2. **具体而偏执的眼光**——靠真实心服与反胃的作品锚定，而不是一页漂亮的空洞形容词。
3. **真正不可让步的边界**——底线是什么，以及为什么这是底线。

除此之外，一概留白。

---

## 安装

遵循开放 [Agent Skills](https://agentskills.io) 规范，原生兼容 **Claude Code**、**Codex CLI**、**Antigravity**、**Cursor**、**OpenCode**。

### 一键安装

```bash
npx skills add Player-YN/tao
```

<details>
<summary><strong>手动安装到全局目录（Git + 软链）</strong></summary>

```bash
# 克隆仓库
git clone https://github.com/Player-YN/tao.git ~/.tao

# 通用 Agent Skills 全局目录（Antigravity / Codex / OpenCode 等）
mkdir -p ~/.agents/skills
ln -sfn ~/.tao/skills/tao ~/.agents/skills/tao

# 可选：Claude Code 全局目录
mkdir -p ~/.claude/skills
ln -sfn ~/.tao/skills/tao ~/.claude/skills/tao
```

</details>

---

## 三种用处

<table>
  <tr>
    <td width="33%" valign="top">
      <h4><code>01</code> · 种新种 <sub>（落土）</sub></h4>
      <p>为一个全新的视频频道、游戏项目或艺术工作室立下灵魂。</p>
      <p><em>“用 <code>tao</code> 给我的游戏频道工作区种一颗种子。”</em></p>
      <p>先看你真实留下或忍痛毙掉的作品，再追问最锋利的几个取舍，顺着这片土壤用你的母语长出极简 <code>AGENTS.md</code>。</p>
    </td>
    <td width="33%" valign="top">
      <h4><code>02</code> · 洗旧土 <sub>（蒸馏）</sub></h4>
      <p>拯救堆满又长又脏的规范、机械数字与补丁禁词的老工作室。</p>
      <p><em>“用 <code>tao</code> 清洗并蒸馏这个工作室里冗长的提示词和规则。”</em></p>
      <p>把只管那一次的办法降格回脚本，只留下换个题材依然成立的眼光与判准。</p>
    </td>
    <td width="33%" valign="top">
      <h4><code>03</code> · 结年轮 <sub>（进化）</sub></h4>
      <p>做完一批作品后，把真正跨题材涌现出的道理沉淀下来。</p>
      <p><em>“用 <code>tao</code> 复盘这五期作品，把跨题材依然成立的道理反哺回种子。”</em></p>
      <p>每添一句新悟，先审视能否拿走一句旧话，让种子永远小得能握在手里。</p>
    </td>
  </tr>
</table>

---

## 试读一颗真实长成的种子

完整脱敏范本见 [`examples/narrative-video-studio/`](./examples/narrative-video-studio/)（[简体中文](./examples/narrative-video-studio/AGENTS.zh-CN.md) · [English](./examples/narrative-video-studio/AGENTS.md)）。

<details>
<summary><strong>点击展开试读：<code>examples/narrative-video-studio/AGENTS.zh-CN.md</code></strong></summary>

```markdown
# 种子

这里存放的是一颗种子，不是一片树林的图纸。
题材是土壤，画风是气候，每支片子都该长成自己的样子。

## 我们相信

- 有趣比有意义更有意义。
- 一支片子只有一颗心。找到那个让你自己先愣住的念头，其余的都为它服务。
- 画面自己会说话。关掉声音，仍有一件事正在发生；
  遮住文字，仍看得懂人心里起了什么变化。
- 光是有态度的。照亮什么、藏起什么，就是在讲故事。处处都亮，等于什么也没说。
- 声音是一个人坐在你旁边。听得见他的呼吸、停顿和分寸。
- 每次都重新长。上一支的好办法会变成下一支的套路。继承精神，不继承样子。
```

</details>

---

## 仓库结构

```text
tao/
├── skills/
│   └── tao/
│       └── SKILL.md                       # 整套元种子 Skill（小得能握在手里）
├── examples/
│   └── narrative-video-studio/
│       ├── AGENTS.md                      # 脱敏真实创作种子（英文）
│       └── AGENTS.zh-CN.md                # 脱敏真实创作种子（中文）
├── assets/                                # 暗金艺术封面 & 暗/亮双主题自适应矢量图
├── README.md
├── README.zh-CN.md
└── LICENSE
```

---

<p align="center">
  <em>“种子要一直小得能握在手里。”</em><br />
  <sub>阅读完整 Skill：<a href="./skills/tao/SKILL.md"><code>skills/tao/SKILL.md</code></a> &nbsp;·&nbsp; <a href="./LICENSE">MIT License</a> © 2026 Player-YN</sub>
</p>
