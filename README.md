# agy-remote-tools

Antigravity Remote Agents 云端工具箱，当前内置 **`kaggle-shell-mcp` (`kgsh`)**，用于在无显卡的云端容器里调用 Kaggle 免费 12 小时 GPU。

## 目录结构

- `.agents/environment.json`：每次新建 Remote Agents 会话时自动执行 `python3 -m pip install -U kaggle-shell-mcp`。
- `.agents/skills/kgsh-remote/SKILL.md`：云端 Agent 使用 `kgsh` 启停 GPU、同步代码、查看日志与强制关机省额度的规范。
- `.agents/skills/agy-patrol/SKILL.md`：多 AGY 账号定时巡检协作 SOP（并发检查、优先互审、认领 `todo`、Kaggle GPU 共享安全锁与交接规范）。

## 启用步骤（`antigravity.google.com` 或 Antigravity App）

1. **配置 Kaggle 凭据（Environment variables）**
   在 **Settings > Environment > Environment variables** 添加：
   - `KAGGLE_USERNAME`：你的 Kaggle 用户名
   - `KAGGLE_KEY`：你的 Kaggle API Token（支持 `KGAT_...` 或旧版 key）
2. **挂载本仓库**
   在 Remote Project 的 **Resources** 中关联 `dsh-zhihaoshi/agy-remote-tools`。
3. **验证连通性**
   新建远程对话并执行：
   ```bash
   kgsh doctor
   ```
