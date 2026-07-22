# ray-skills

面向 AI 编程 Agent 的技能集合——每个 skill 是一份结构化指令文档，告诉 Agent 在特定场景下"怎么想、怎么做、以什么标准交付"。

## 理念

高质量的一次规划 > 低质量的反复修补。每个 skill 把一种工程任务的决策逻辑和执行流程固化下来，让 Agent 每次按同一套标准工作，不用重新"理解上下文"。

## 已有 Skills

| Skill | 定位 | 说明 |
|-------|------|------|
| [brain-and-hand](./brain-and-hand/SKILL.md) | 脑-手分离式项目执行计划生成器 | 用高阶模型把项目需求转化为详尽、面向低阶模型执行的全套工程文档（对照查表、分阶段任务单、Agent 执行规范） |

## 结构

```
ray-skills/
├── README.md
├── brain-and-hand/
│   └── SKILL.md          # skill 定义：触发条件、工作流、输出格式
└── ... (未来更多 skills)
```

每个 skill 目录下包含：
- `SKILL.md` — skill 的完整定义（Agent 加载后按其中指令工作）

## 使用方式

将 skill 目录放入 Agent 的 skills 加载路径（如 `~/.agents/skills/`），Agent 在匹配到触发词时自动加载对应 SKILL.md。

## 贡献

1. 每个 skill 放在独立目录下，目录名为 skill 名
2. 主文件统一命名为 `SKILL.md`
3. SKILL.md 顶部必须包含 YAML front matter（`name`、`description`）
4. 触发条件必须在文档中明确列出
