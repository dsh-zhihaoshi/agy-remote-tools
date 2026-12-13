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
2. **先留言认领**：在 Issue 下评论声明认领（开头带自己的 AGY 标识，说明工作分支及大致执行计划）。
3. **修改标签**：将 Issue 标签从 `todo` 更新为 `in-progress`（必要时添加 Assignee），再开始编码或运行任务。

```bash
gh issue comment <issue> --body "[<AGY标识>] Claimed on branch task/<issue>-<slug>：说明大致执行计划。"
gh issue edit <issue> --remove-label todo --add-label in-progress
```

## 3. 提交 PR、审查与 GPU 验证（`in-progress` -> `review`）

1. **提交 PR**：完成开发与本地基础自检后，推送 `task/<issue>-<slug>` 分支并创建指向 `main` 的 Pull Request。PR 描述中需关联对应 Issue（如 `Closes #<issue>`）并写明改动内容与测试/验证方式。
2. **更新标签**：将对应 Issue（及 PR）标签改为 `review`：
   ```bash
   gh issue edit <issue> --remove-label in-progress --add-label review
   ```
3. **等待另一账号审查或 `kgsh` GPU 验证**：
   - 不得同标识自审自合；需等待**另一位不同标识的 AGY 账号**完成代码审查（Code Review），或针对涉及训练/推理/CUDA 的改动执行 `kgsh` Kaggle GPU 验证并回传验证结果。
   - 使用 `kgsh` 进行 GPU 验证时，务必遵循第 6 节的「Kaggle GPU 共享防误杀锁」及 `.agents/skills/kgsh-remote/SKILL.md` 中的配额规范，验证结束或失败后**仅释放本次自己启动的 slot**（`kgsh down -s <slot>`），严禁在未确认独占时执行 `kgsh down -s all`。
   - 审查与验证全部通过后方可合并到 `main`，合并后清理已合并分支。

## 4. 密钥与安全红线

- **严禁提交任何密钥、Token 或敏感凭据**到仓库、Commit 历史、PR 描述、Issue 评论或构建日志中，包括但不限于：
  - `KAGGLE_KEY`、`KAGGLE_API_TOKEN`、`KGAT_*`
  - `kaggle.json`、`.env`、SSH 私钥、API Key（如 `WANDB_API_KEY`、`HF_TOKEN`、GitHub Token 等）
- 所有凭据必须通过 Antigravity **Environment variables** 配置，或通过 `kgsh secret set --from-env <VAR>` 仅注入到 Worker 内存中（不落盘）。
- `git commit` 与 `git push` 前必须核查 `git status` 和 `git diff --cached`，确保未误纳入任何凭据文件或敏感信息。

## 5. 留言身份前缀与独立审查

- 因多 AGY 账号共用同一个 GitHub 身份（`dsh-zhihaoshi`），所有 Issue 评论、PR 描述与 PR 审查留言的开头**必须**标注当前 AGY 标识，例如 `[AGY-Local]`、`[AGY-1 主力]`、`[AGY-2 lsmrsyd01]` 或 `[lsmrsyd01@gmail.com]`。
- 任务认领、代码提交与代码审查均以 AGY 标识区分归属，**严禁相同标识自审自合**；PR 必须由另一位不同标识的 AGY 完成独立 Review 后方可合入 `main`。

## 6. Kaggle GPU 共享防误杀锁

- 所有 AGY 账号共用同一个 Kaggle 账号与每周 GPU 配额，禁止并发抢占或误杀其他账号的在跑任务。
- 启动任何 `kgsh` GPU 任务前，**必须先运行 `kgsh doctor`** 检查 `Orphan Running GPU Kernels`：
  - 若检测到已有活跃 GPU 任务在运行，**严禁执行 `kgsh down -s all`**，严禁强抢 GPU 或覆盖已有 slot；须在对应 Issue/PR 下留言说明等待 GPU 空闲并直接退出本轮。
  - 若确认无活跃 GPU 任务，再拉起本次任务所需的指定 slot（如 `-s <slot>`）。
- 任务完成、失败或退出前，**仅释放本次自己拉起的 slot**（例如 `kgsh down -s <slot>`），严禁盲目使用 `kgsh down -s all` 误杀他人任务。

## 7. 上下文卫生与跨对话交接

- **日志输出限流**：查看训练、推理或远程作业日志时，一律限制只查看尾部输出（例如 `kgsh logs <job_id> -s 1 --tail 80`），避免输出过长刷爆上下文窗口。
- **跨对话交接**：每轮工作结束（无论完成、阻塞还是提交待审）前，必须以自己的 AGY 标识开头，将 **「当前进度 / 关键结果 / 下一步」** 简明写回对应 Issue 或 PR 评论，确保下一次新开对话或其他 AGY 账号能够零负担无缝接力。
