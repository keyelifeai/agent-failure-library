# Agent Failure Library

**Most AI agent repos show happy-path demos. This repo stores the failures that actually break production agents — as Git-versioned YAML cases with a strict JSON Schema, CLI, and human-approval gates.**

```text
agent fails ─► fb new ─► cases/failure-YYYYMMDD-NN.yaml (pending)
                             │
                             ▼  human review (never self-approved)
                        FB_APPROVER=you fb approve <id> --memory --skill
                             │
                             ▼
                  Agent Reflection / Skill Prompts / Regression Tests
```

## Why Not Just Use Vector Memory?

When an agent fails in real work, dumping raw chat logs into a vector DB pollutes future prompts with stale or unverified guesses. Keeping failures in **one tiny YAML file per case** gives you:

- **Git diff & reviewability**: PR-friendly postmortems you can actually audit.
- **No self-approval**: New cases start `verification_status: pending` with `approved_for_memory: false` and `approved_for_skill_update: false`. Only a human sets `FB_APPROVER` to promote a case into agent memory or skill updates.
- **Built-in secret scan**: `bin/fb` scans for common API keys, tokens, and credential assignments.
- **Zero framework lock-in**: Works with Claude Code, Codex, OpenCode, Grok, Antigravity, or custom agent loops via `skill/SKILL.md`.

## Included Starter Cases (Real Sanitized Production Failures)

| Case ID | Carrier | Category | What Actually Broke |
| --- | --- | --- | --- |
| `failure-20261201-01` | `openmausbots` | `wrong-assumption` | Cloud-to-local agent migration double-fired overlapping cron schedules & broke Linux paths |
| `failure-20261204-01` | `codex` | `context-loss` | Missing ingestion timestamps + append-only memory caused silent wrong-result answers |
| `failure-20261208-01` | `claude-code` | `tool-misuse` | 200+ global skills bloated fixed token cost and degraded tool-selection routing |
| `failure-20261212-01` | `codex` | `insufficient-verification` | 3D procedural level passed all unit tests while door frames clipped player collision |
| `failure-20261216-01` | `claude-code` | `insufficient-verification` | Agent trusted an automated memory summary as completion proof without checking live state |
| `failure-20261218-01` | `antigravity` | `insufficient-verification` | Text-only pre-publish lint missed visual/OCR frame issues and banned path strings |

## Quick Start

Requires Python 3 and `PyYAML`.

```bash
# Enable the pre-commit gate (schema check, human-only approval, secret scan)
git config core.hooksPath .githooks

# Validate every YAML case against schema.json
./bin/fb validate

# List all cases or only pending review items
./bin/fb list
./bin/fb list --pending

# Log a new failure case (always starts pending)
./bin/fb new --agent claude-code --task-type tool-routing

# Human-gated approval
FB_APPROVER=yourname ./bin/fb approve failure-20261220-01 --memory --skill
```

## 中文简介

**生产级 AI Agent 翻车图书馆** —— 全网都在晒 Agent 成功演示，但真正决定它能不能上线干活的，是**它到底怎么翻车的、下次怎么防复发**。

- **一案例一 YAML**：自带严格 JSON Schema、CLI 校验工具与密钥扫描；
- **禁止 Agent 自我审批**：新记录默认 `pending` + 两个 `approved_* = false`，只有人工设置 `FB_APPROVER` 才能进入长期记忆与 Skill 更新；
- **开箱即用**：内置 6 个脱敏真实生产级翻车案例（双跑定时任务、记忆时间错位、200+ Skills 膨胀、3D 门框穿模、轻信旧记忆索引、纯文本合规漏检视觉帧），兼容 Claude Code / Codex / OpenMausBot 等任意工具。

Created by **Keye (`@keyelifeai`)** · MIT Licensed. Contributions of sanitized real-world failure cases are welcome via PR!

## Community

Thanks to the [LINUX DO](https://linux.do/) community for supporting open-source sharing and engineering discussions around reliable AI agents.
