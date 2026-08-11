# prime-agent fork 初始化记录

> V1-20260812

## 基本信息

- 上游：`PrimeIntellect-ai/prime-agent`（★14,020，MIT，TypeScript + Python）
- Fork：`weikejia123/prime-agent`
- 本地：`projects/coder-agent/prime-agent/`
- Gitea 备份：`dzsoft/prime-agent`（private）

## 分支策略

- `main` — 跟踪 upstream/main（纯同步，不含本地 commit）
- `wkj-dev` — 主开发分支（基于 upstream/main，本地文档/改动均在此分支）

```
upstream/main ── main（追踪上游，纯净）
                    │
               wkj-dev（主开发分支）
```

## 远程配置

| 远程 | URL |
|------|-----|
| origin | https://github.com/weikejia123/prime-agent.git |
| upstream | https://github.com/PrimeIntellect-ai/prime-agent.git |
| gitea | http://localhost:3000/dzsoft/prime-agent.git |

## 同步上游流程

```bash
git checkout main
git fetch upstream
git merge --ff-only upstream/main
git checkout wkj-dev
git rebase main
git push gitea main wkj-dev
```

## Fork 策略

**Add-only**：不修改上游代码文件，仅新增 my-docs/、README-WAKE.md 等本地文档。

## 项目要点

- 核心概念：RLM（Recursive Language Model）+ Continual Harness（arXiv:2605.09998）
- 持久 IPython 为内置模型工具；skills 是可导入 Python 包；`/refine` 自我改进 harness
- 上游 AGENTS.md 规则：`npm run check` 全量检查；禁止 npm run dev/build/test；依赖 7 天最小发布年龄
