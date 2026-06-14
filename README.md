<p align="right">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

# Fusion

An open agent skill that brings [OpenRouter Fusion](https://openrouter.ai/blog/announcements/fusion-beats-frontier/)-style multi-agent deliberation to any coding agent.

Multiple independent subagents analyze your task in parallel, a judge compares their responses, and the final answer is synthesized from the strongest reasoning across all perspectives.

```
route → fan out → collect → judge comparatively → synthesize
```

## Supported Agents

Works with any agent that supports the [Agent Skills](https://agentskills.io) specification:

| Agent | Status |
|---|---|
| Claude Code | Tested |
| Codex | Tested |
| OpenCode | Tested |
| Cursor | Compatible |
| Kiro CLI | Compatible |
| Amp | Compatible |
| [67+ more](https://github.com/vercel-labs/skills#supported-agents) | Compatible |

## Install

```bash
npx skills add Eddie0521/Fusion-Skill
```

Or install for a specific agent:

```bash
npx skills add Eddie0521/Fusion-Skill -a claude-code
npx skills add Eddie0521/Fusion-Skill -a codex
npx skills add Eddie0521/Fusion-Skill -a opencode
```

### Manual Install

Copy `skills/fusion/` into your agent's skills directory:

```bash
# Claude Code
cp -r skills/fusion ~/.claude/skills/

# Codex
cp -r skills/fusion ~/.codex/skills/

# OpenCode
cp -r skills/fusion ~/.config/opencode/skills/
```

## Usage

Fusion triggers automatically when your task would benefit from multi-perspective analysis. You can also invoke it explicitly:

```
Use Fusion to analyze whether we should migrate from Django to FastAPI.
```

```
/fusion Review this architecture proposal with parallel subagents.
```

```
Help me evaluate the trade-offs between microservices and a modular monolith.
```

### When Fusion Activates

- Tasks with multiple plausible answers or real trade-offs
- High-stakes decisions where the cost of being wrong is significant
- Deep research, architecture, product strategy, or paper review
- Situations where independent criticism or red-teaming would improve the answer

### When Fusion Stays Out of the Way

Simple factual questions, short rewrites, small code snippets, ordinary calculations, and anything latency-sensitive.

## How It Works

1. **Route** — Decide if the task benefits from multi-agent deliberation
2. **Fan Out** — Spawn 3 independent subagents with different analytical lenses:
   - Direct Analyst (straightforward assessment)
   - Skeptical Critic (challenges assumptions, finds risks)
   - Alternative/Edge-Case Analyst (explores unconventional angles)
3. **Collect** — Gather independent responses without cross-contamination
4. **Judge** — Compare responses to extract consensus, contradictions, unique insights, and blind spots
5. **Synthesize** — Write the final answer from the judge analysis, leading with the conclusion

### Panel Models

By default, all panel subagents inherit the current model. You can request specific models:

```
Use Fusion with Kimi K2, DeepSeek, and Gemini as the panel.
```

The skill handles model resolution, fallback, and degradation automatically. See `skills/fusion/references/model-selection.md` for details.

### Graceful Degradation

- **Partial panel failure**: continues if at least one subagent produced useful work
- **No subagent support**: falls back to a clearly labeled single-agent approximation
- **Requested model unavailable**: asks before substituting

## Configuration

Default settings (override by telling the agent):

```yaml
panel_size: 3          # 2–8 subagents
judge: current_model
panel_models: inherit_current_model
recursion_depth: 1     # no nested Fusion
```

## Project Structure

```
skills/
└── fusion/
    ├── SKILL.md                          # Skill definition
    ├── agents/openai.yaml                # Codex UI metadata
    └── references/
        ├── panel-templates.md            # Task packets, roles, prompts
        ├── model-selection.md            # Model routing and fallback
        └── openrouter-fusion.md          # OpenRouter parity notes
```

## Credits

Inspired by [OpenRouter Fusion](https://openrouter.ai/blog/announcements/fusion-beats-frontier/). This skill mirrors publicly documented behavior and does not claim parity with unpublished internals.

## License

MIT
