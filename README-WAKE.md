# prime-agent — PrimeIntellect AI 自我改进 RLM Agent

| 维度 | 内容 |
|------|------|
| **用途** | 开源 coding & research agent，面向通用和长时运行任务。核心是 **Recursive Language Model (RLM)** 抽象——把上下文当变量（prompt-as-a-variable）、把子 agent 当函数调用（programmatic sub-agent calling），运行在持久 REPL 中；配 **Continual Harness**（arXiv:2605.09998）把补充 prompt/记忆/skill 描述存为可自我精炼的持久状态 |
| **fork 源** | `PrimeIntellect-ai/prime-agent` → `weikejia123/prime-agent` |
| **标签** | coder-agent / TypeScript / RLM / Self-improving / IPython / Harness |
| **技术栈** | TypeScript monorepo（packages/agent、ai、coding-agent、tui）+ Python（prime-agent-runtime，IPython 持久控制环境），npm + biome + vitest |
| **内部版本** | V1-20260812 |
| **关联** | badlogic/pi-mono（README 引用，pi 作者生态）、prime-rl、verifiers（PrimeIntellect 系） |

## 位置

`projects/coder-agent/prime-agent/` — 按 fork 分类目录规范置于 coder-agent。

## Git 远程

- `origin` — `weikejia123/prime-agent.git`（个人 fork）
- `upstream` — `PrimeIntellect-ai/prime-agent.git`（官方上游）
- `gitea` — `http://localhost:3000/dzsoft/prime-agent.git`（本地备份）

## 分支

- `main` — 跟踪 upstream/main（纯同步，保持纯净）
- `wkj-dev` — 主开发分支（基于 upstream/main，本地文档/改动均在此分支）

## 目录速览

- `packages/coding-agent/` — 核心 coding agent（v0.7.2），docs/ 含完整文档，skills/ 可执行技能
- `packages/agent/` — agent 运行时
- `packages/ai/` — LLM provider 层（`src/models.generated.ts` 勿手改，改 `scripts/generate-models.ts`）
- `packages/tui/` — 终端 UI
- `prime-agent-runtime/` — Python 持久控制环境（IPython），pyproject.toml
- `prime-agent.sh` / `install.sh` / `test.sh` — 入口与安装脚本

## 核心特性（README 依据，代码待深挖）

- **一切皆程序化**：持久 IPython 是内置模型工具，文件操作/shell/工具/子 agent/上下文管理都走代码
- **子 agent 内建**：`rlm(...)` 生成真实子 agent（并行/后台），结果程序化返回
- **harness 可自我改进**：`/refine` 审查轨迹并对补充 harness 状态做小步证据驱动更新，永不重写不可变 base system prompt，快照可回滚
- **技能可执行**：skills 是可导入的 Python 包，内置 skill creator 把重复工作流固化为项目/个人技能
- **会话后台运行**：长任务可持续执行

## 本地开发注意

- 上游自带 AGENTS.md（自动注入本目录会话）：`npm run check` 全量检查、**禁止** `npm run dev/build/test`（用 vitest 定向跑）、依赖更新 7 天最低发布年龄（.npmrc min-release-age=7）
- 包根目录跑测试（非仓库根）
- 项目为 monorepo，包各自有 CHANGELOG.md（flat bullets 格式，新条目进 `[Unreleased]`，已发布版本不可改）

## 分析报告

见 `my-docs/`（fork 深度分析报告，六维度框架）。
