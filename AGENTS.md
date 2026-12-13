# AGENTS.md — 多 AGY 账号协作规范

本仓库（`dsh-zhihaoshi/agy-remote-tools`）由多个 Antigravity（AGY）账号协同维护。所有参与开发、测试、GPU 验证与审查的 Agent 均须严格遵守以下规则。

## 1. 分支规范（禁止直推 `main`）

- **严禁直接向 `main` 分支提交或推送代码**。
- 所有任务必须基于最新的 `origin/main` 新建独立分支，命名格式统一为：
  ```text
  task/<issue>-<slug>
  ```
  示例：`task/12-add-training-script`、`task/27-fix-kgsh-timeout`。
- 分支创建前先同步远端主干：
  ```bash
  git fetch origin
  git checkout -b task/<issue>-<slug> origin/main
  ```

## 2. Issue 认领流程（`todo` -> `in-progress`）

为避免多个 AGY 账号重复认领同一任务，认领带有 `todo` 标签的 Issue 时必须按顺序执行：

1. **检查状态**：确认该 Issue 当前仍为 `todo` 且无人留言认领。
2. **先留言认领**：在 Issue 下评论声明认领（说明当前负责账号/工作分支及大致执行计划）。
3. **修改标签**：将 Issue 标签从 `todo` 更新为 `in-progress`（必要时添加 Assignee），再开始编码或运行任务。

```bash
gh issue comment <issue> --body "认领该任务，将在分支 task/<issue>-<slug> 上开发。"
gh issue edit <issue> --remove-label todo --add-label in-progress
```

## 3. 提交 PR、审查与 GPU 验证（`in-progress` -> `review`）

1. **提交 PR**：完成开发与本地基础自检后，推送 `task/<issue>-<slug>` 分支并创建指向 `main` 的 Pull Request。PR 描述中需关联对应 Issue（如 `Closes #<issue>`）并写明改动内容与测试/验证方式。
2. **更新标签**：将对应 Issue（及 PR）标签改为 `review`：
   ```bash
   gh issue edit <issue> --remove-label in-progress --add-label review
   ```
3. **等待另一账号审查或 `kgsh` GPU 验证**：
   - 不得自审自合；需等待**另一个 AGY 账号**完成代码审查（Code Review），或针对涉及训练/推理/CUDA 的改动执行 `kgsh` Kaggle GPU 验证并回传验证结果。
   - 使用 `kgsh` 进行 GPU 验证时，务必遵循 `.agents/skills/kgsh-remote/SKILL.md` 中的配额规范，验证结束或失败后立即执行 `kgsh down -s all` 释放 GPU 配额。
   - 审查与验证全部通过后方可合并到 `main`，合并后清理已合并分支。

## 4. 密钥与安全红线

- **严禁提交任何密钥、Token 或敏感凭据**到仓库、Commit 历史、PR 描述、Issue 评论或构建日志中，包括但不限于：
  - `KAGGLE_KEY`、`KAGGLE_API_TOKEN`、`KGAT_*`
  - `kaggle.json`、`.env`、SSH 私钥、API Key（如 `WANDB_API_KEY`、`HF_TOKEN`、GitHub Token 等）
- 所有凭据必须通过 Antigravity **Environment variables** 配置，或通过 `kgsh secret set --from-env <VAR>` 仅注入到 Worker 内存中（不落盘）。
- `git commit` 与 `git push` 前必须核查 `git status` 和 `git diff --cached`，确保未误纳入任何凭据文件或敏感信息。
