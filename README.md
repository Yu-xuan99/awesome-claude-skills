# Awesome Claude Code Skills Collection

从 GitHub 热门仓库收集的 Claude Code Skills、Slash Commands 和 Agents 合集。

## 统计

| 类型 | 数量 |
|------|------|
| Slash Commands | 450+ |
| Claude Code Skills | 102 |
| Claude Code Agents | 17 |
| OMC Agents | 19 |
| OMC Skills | 2 |

## 目录结构

```
├── claude-code/
│   ├── commands/       # 450+ 斜杠命令
│   ├── skills/         # 102 个 SKILL.md 技能
│   └── agents/         # 17 个子代理
├── omc/
│   ├── agents/         # 19 个 OMC 代理
│   └── skills/         # 2 个 OMC 技能
└── README.md
```

## 来源仓库

| 仓库 | Stars | 说明 |
|------|-------|------|
| [anthropics/skills](https://github.com/anthropics/skills) | 108k+ | Anthropic 官方技能集 |
| [obra/superpowers](https://github.com/obra/superpowers) | 40k+ | 完整开发生命周期技能 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 23k+ | TypeScript 大师 Matt Pocock 的技能集 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 22k+ | OMC 多智能体编排 |
| [danielrosehill/Claude-Slash-Commands](https://github.com/danielrosehill/Claude-Slash-Commands) | - | 350+ 斜杠命令 |
| [joneqian/claude-skills-suite](https://github.com/joneqian/claude-skills-suite) | - | Claude 技能套件 |
| [glittercowboy/taches-cc-resources](https://github.com/glittercowboy/taches-cc-resources) | - | Claude Code 资源集 |
| [komeadanagito/oh-my-skills](https://github.com/komeadanagito/oh-my-skills) | - | 跨平台 AI 技能 |
| [mxyhi/ok-skills](https://github.com/mxyhi/ok-skills) | - | 40 个精选技能 |

## 使用方式

### Claude Code Skills (当前系统)
将技能复制到 `~/.claude/skills/` 目录：
```bash
cp -r claude-code/skills/<skill-name> ~/.claude/skills/
```

### Slash Commands (旧版，仍可用)
将命令复制到 `~/.claude/commands/` 目录：
```bash
cp claude-code/commands/<command>.md ~/.claude/commands/
```

### OMC Agents/Skills
```bash
cp -r omc/agents/* ~/.claude/agents/
cp -r omc/skills/* ~/.omc/skills/
```
