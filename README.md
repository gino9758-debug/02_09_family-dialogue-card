# family-dialogue-card

亲子对话卡 - 02_09_family-dialogue-card（课程笔记、文章或录音转写做成饭桌十分钟可用的对话卡）

## 这个技能做什么

把课程笔记原文、文章段落或家庭对话录音转写，做成一张饭桌十分钟能用的亲子对话卡。三板块（提问/可替换问法/可升华的方向）、双版本（一年级/三年级），并遵循硬规则、输出格式、批量模式（出五张）与伴侣版。当用户贴一段原文并要求出卡、说出卡、出五张、伴侣版，或要求把某段学习内容变成能开口问孩子的问题时使用。

## 安装

把本仓库整个目录放进你的 agent 技能目录（agent 读取 `SKILL.md` 的目录）：

```
<你的技能目录>/
└── family-dialogue-card/
    ├── SKILL.md
    └── ...
```

常见位置：Claude Code 的 `~/.claude/skills/`，豆包 Agent 模式的 `.user_skills/`。放好后重开一轮对话即可被识别。

## 目录结构

```
family-dialogue-card/
  ├── .gitignore
  ├── LICENSE
  ├── README.md
  ├── SKILL.md
  └── repo-name.txt
```

## 使用

不需要记命令：在对话里描述任务，agent 命中 `SKILL.md` 里的触发条件后会自动按其中流程执行。
也可以直接点名使用本技能。

## 许可

MIT
