<p align="right">
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

# Fusion

一个开放的 Agent Skill，将 [OpenRouter Fusion](https://openrouter.ai/blog/announcements/fusion-beats-frontier/) 风格的多智能体审议引入任何编程代理。

多个独立子代理并行分析你的任务，评审者比较它们的回答，最终答案从所有视角中最强的推理综合而来。

```
路由 → 扇出 → 收集 → 比较评审 → 综合输出
```

## 支持的代理

兼容所有支持 [Agent Skills](https://agentskills.io) 规范的代理：

| 代理 | 状态 |
|---|---|
| Claude Code | 已测试 |
| Codex | 已测试 |
| OpenCode | 已测试 |
| Cursor | 兼容 |
| Kiro CLI | 兼容 |
| Amp | 兼容 |
| [67+ 更多](https://github.com/vercel-labs/skills#supported-agents) | 兼容 |

## 安装

```bash
npx skills add Eddie0521/Fusion-Skill
```

或为特定代理安装：

```bash
npx skills add Eddie0521/Fusion-Skill -a claude-code
npx skills add Eddie0521/Fusion-Skill -a codex
npx skills add Eddie0521/Fusion-Skill -a opencode
```

### 手动安装

将 `skills/fusion/` 复制到你的代理 skills 目录：

```bash
# Claude Code
cp -r skills/fusion ~/.claude/skills/

# Codex
cp -r skills/fusion ~/.codex/skills/

# OpenCode
cp -r skills/fusion ~/.config/opencode/skills/
```

## 使用方法

当你的任务适合多视角分析时，Fusion 会自动触发。你也可以显式调用：

```
用 Fusion 分析一下我们是否应该从 Django 迁移到 FastAPI。
```

```
/fusion 用 parallel subagents 评审这个架构方案。
```

```
帮我评估微服务和模块化单体之间的取舍。
```

### Fusion 会介入的场景

- 有多个合理答案或需要真实权衡的任务
- 出错代价高的重要决策
- 深度研究、架构设计、产品策略、论文评审
- 独立批评或红队测试能改善答案的场景

### Fusion 不会介入的场景

简单事实问题、短文改写、小代码片段、普通计算，以及对延迟敏感的任务。

## 工作原理

1. **路由** — 判断任务是否适合多代理审议
2. **扇出** — 生成 3 个独立子代理，各持不同分析视角：
   - 直接分析师（正面评估）
   - 怀疑论批评者（挑战假设、发现风险）
   - 替代方案/边界分析师（探索非常规角度）
3. **收集** — 收集独立回答，不交叉污染
4. **评审** — 比较回答，提取共识、矛盾、独特洞见和盲点
5. **综合** — 基于评审分析写出最终答案，结论先行

### 面板模型

默认情况下，所有面板子代理继承当前模型。你可以指定模型：

```
用 Fusion，面板用 Kimi K2、DeepSeek 和 Gemini。
```

skill 自动处理模型解析、降级和回退。详见 `skills/fusion/references/model-selection.md`。

### 优雅降级

- **部分面板失败**：只要有一个子代理产出有用结果就继续
- **不支持子代理**：回退到明确标注的单代理近似模式
- **请求的模型不可用**：替换前会征求确认

## 配置

默认设置（可通过对话覆盖）：

```yaml
panel_size: 3          # 2–8 个子代理
judge: current_model
panel_models: inherit_current_model
recursion_depth: 1     # 不嵌套 Fusion
```

## 项目结构

```
skills/
└── fusion/
    ├── SKILL.md                          # Skill 定义
    ├── agents/openai.yaml                # Codex UI 元数据
    └── references/
        ├── panel-templates.md            # 任务包、角色、提示词
        ├── model-selection.md            # 模型路由与回退
        └── openrouter-fusion.md          # OpenRouter 对齐说明
```

## 致谢

灵感来自 [OpenRouter Fusion](https://openrouter.ai/blog/announcements/fusion-beats-frontier/)。本 skill 基于公开文档行为实现，不声称与未公开的内部实现完全一致。

## 许可证

MIT
