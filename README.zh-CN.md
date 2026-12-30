<div align="center">

# 道 · Tao

**种下一颗种子，而不是画一张流水线图纸。**

*专为「没有客观 Reward Function 的好作品创作」打造的极简 Agent Skill。*

[English](./README.md) | 简体中文

</div>

---

## 为什么会有「道」

今天绝大多数 AI 规则文件（`AGENTS.md`、`CLAUDE.md`、Cursor Rules）都在做同一件事：把最强的高阶模型当成流水线实习生来管——写几百行固定步骤、禁词清单、像素与秒数指标、律师式免责条款。

在工程世界里，严密契约能保住服务器不炸；**但在创作世界里，微操会直接杀死涌现。** 当你把几十条量化指标塞给高阶模型，它就会把全部智力拿去逐条“打勾合规”，悄悄交出一部工整、正确、却毫无生命力的平庸作品。

**术业有专攻。** 「道 / `tao`」从一开始就不打算去管生产数据库、写 CRUD 或做合规审计：

- **好产品**（数据库、接口、安全、发布）有明确可验证的 Reward Function——交给类型系统、单元测试、权限与工程规范去管。
- **好作品**（视频、游戏、绘画、音乐、叙事、设计）写不出 Reward Function，也从来不是靠“不犯错”成立的——裁判只有主理人的那双眼睛。**「道」存在的唯一理由，就是把这双眼睛低熵地传承下去，同时把自由涌现的空间完整还给高阶模型。**

---

## 三层结构：道生一，一生二，二生三，三生万物

| 层级 | 它是什么 | 它解决什么 |
| :--- | :--- | :--- |
| **单次 Prompt** | 交代眼前这一件事的指令 | 单次交付；换个形式或题材就失效 |
| **工作区种子**（`AGENTS.md`） | 某个频道/工作室的创作宪法 | 让同一个工作区持续长出题材、画风、流程各不相同，却**形散神聚**的大量好作品 |
| **道**（`skills/tao/SKILL.md`） | 种下、蒸馏并进化种子的元法则 | 跨领域通用（视频、游戏、艺术、音乐、写作），且自身同样小得能握在手里 |

---

## 安装

遵循开放 [Agent Skills](https://agentskills.io) 规范，原生兼容 **Claude Code**、**Codex CLI**、**Antigravity**、**Cursor**、**OpenCode**。

### 方式一：通过 `skills` CLI 一键安装

```bash
npx skills add Player-YN/tao
```

### 方式二：手动安装到全局目录

```bash
git clone https://github.com/Player-YN/tao.git ~/.tao
mkdir -p ~/.agents/skills
ln -s ~/.tao/skills/tao ~/.agents/skills/tao
```

如单独使用 Claude Code，也可软链至 `~/.claude/skills/tao`：

```bash
mkdir -p ~/.claude/skills
ln -s ~/.tao/skills/tao ~/.claude/skills/tao
```

---

## 三种用法

1. **种新种（落土）**
   > “用 `tao` 给我的游戏频道工作区种一颗种子。”
   Agent 会先看你真实留下、欣赏或忍痛毙掉的作品，再抛出最直击本质的几个取舍问题，顺着这片土壤用你的母语长出一份极简 `AGENTS.md`。

2. **洗旧土（蒸馏）**
   > “用 `tao` 清洗并蒸馏这个工作室里又长又脏的提示词和规则。”
   把机械数字、补丁式禁词与律师腔全部剥离，把只管那一次的技巧降格回工具脚本，只留下真正属于这片土壤的眼光与判准。

3. **结年轮（进化）**
   > “用 `tao` 复盘这五期作品，把真正跨题材成立的道理反哺回种子。”
   每添一句新悟，先审视能否拿走一句旧话，让种子永远小得能握在手里。

---

## 一颗真实长成的种子长什么样？

可以在 [`examples/narrative-video-studio/`](./examples/narrative-video-studio/) 查看一颗从真实视频创作工坊长出、脱敏后的种子范本：

- [中文范本 (`AGENTS.zh-CN.md`)](./examples/narrative-video-studio/AGENTS.zh-CN.md)
- [English Example (`AGENTS.md`)](./examples/narrative-video-studio/AGENTS.md)

留意里面**没有**什么：没有精确到秒的节奏规定、没有字数与像素配额、没有固定步骤、没有禁词表——但每一句都在把高阶模型从全网平庸均值里拽出来，拽向独属于主理人的创作气候。

---

## 适用边界

- **适合**：视频频道、独立游戏工坊、视觉艺术指导、音乐/声音创作、叙事写作、品牌审美探索。
- **不适合**：生产数据库护栏、资金/权限安全红线、CI/CD 发布清单、严密接口契约——这些请交给测试、类型、权限与工程规范。

---

## 开源协议

[MIT](./LICENSE) © 2026 Player-YN
