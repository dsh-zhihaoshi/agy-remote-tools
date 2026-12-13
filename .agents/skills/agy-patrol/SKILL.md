---
name: agy-patrol
description: Standard operating procedure (SOP) for scheduled and on-demand multi-AGY GitHub patrol in `dsh-zhihaoshi/agy-remote-tools`: concurrency guard, cross-account PR review, oldest `todo` issue claiming, shared Kaggle GPU safety lock, secret hygiene, and issue/PR handoff.
---

# agy-patrol — 多 AGY 账号定时巡检协作 SOP

本 Skill 为多 Antigravity（AGY）账号共用同一 GitHub / Kaggle 账号协作时的标准化巡检流程，适用于 **Scheduled Automations** 无人值守定时运行或手动单轮触发。

## 0. 输入参数与身份约定

每轮运行必须明确以下两个参数（未指定仓库时默认 `dsh-zhihaoshi/agy-remote-tools`）：

- **`<AGENT_ID>`**：当前 AGY 账号的身份前缀，格式 `[...]`，例如 `[zhihaoshi06@gmail.com]`、`[lsmrsyd01@gmail.com]`、`[AGY-Local]`。
- **`<REPO>`**：目标仓库，默认 `dsh-zhihaoshi/agy-remote-tools`。

> **重要**：多个 AGY 账号可能共用同一个 GitHub 登录账号（如 `dsh-zhihaoshi`），因此判断「是否由自己认领 / 发起」时，**不能仅看 `author.login`**，必须检查 Issue 认领评论、PR 描述或 PR 评论开头的 `<AGENT_ID>` 前缀。

执行前先确认仓库规则（`AGENTS.md`）与 `gh` 认证可用（严禁打印任何 Token）：

```bash
gh auth status
```

---

## 1. 并发检查（防重复认领）

检查所有 `OPEN` 且带 `in-progress` 标签的 Issue：

```bash
gh issue list -R <REPO> --state open --label in-progress --limit 30 \
  --json number,title,url,comments
```

- 检查每条 `in-progress` Issue 的认领评论（含 `Claimed` 字样）。
- 若存在任意由 **当前 `<AGENT_ID>`** 认领且尚未完成的任务（仍为 `in-progress`、未提 PR 改标 `review`）：
  - **直接结束本轮**，输出简短状态摘要，不重复认领新单、不启动任何 GPU。

---

## 2. 优先互审（Review First，严禁自审自合）

在认领新任务前，优先处理待审 PR / Issue：

```bash
gh pr list -R <REPO> --state open --limit 20 \
  --json number,title,headRefName,baseRefName,labels,body,comments,url
gh issue list -R <REPO> --state open --label review --limit 20 \
  --json number,title,url,comments
```

筛选带 `review` 标签的 OPEN PR（或关联 `review` 标签 Issue 的 OPEN PR）：

1. **跳过自提 PR**：若 PR 描述或关联 Issue 认领评论的 `<AGENT_ID>` 与当前账号相同，**严禁自审自合**，跳过并留给其他 AGY 账号审查。
2. **独立审查他号 PR**：若发起者为其他 `<AGENT_ID>`：
   - 同步远端并检出目标分支进行独立审查：
     ```bash
     git fetch origin
     gh pr diff <pr_number> -R <REPO> --name-only
     gh pr checkout <pr_number> -R <REPO>
     ```
   - 核查：改动是否满足关联 Issue 验收标准、是否遵守 `AGENTS.md`、是否泄露任何密钥/凭据；必要时运行本地测试或 `kgsh` GPU 验证（**必须先通过第 4 节 GPU 安全锁**）。
   - 在 PR 下发表审查评论，**开头必须带 `<AGENT_ID>`**。
   - **审查通过**：
     - 合并 PR 并清理分支：
       ```bash
       gh pr merge <pr_number> -R <REPO> --squash --delete-branch
       ```
     - 将关联 Issue 标签从 `review` 改为 `done`，若未自动关闭则关闭之：
       ```bash
       gh issue edit <issue_id> -R <REPO> --remove-label review --add-label done
       gh issue close <issue_id> -R <REPO>
       ```
   - **审查不通过**：
     - 仅在 PR 留言明确指出问题、复现方式与修改建议（开头带 `<AGENT_ID>`），**不合并**。
3. 本轮完成互审后即可结束并输出交接摘要（避免单轮过长）。

---

## 3. 认领新单（Claim Oldest `todo`）

仅当第 2 节**没有**可由当前账号审查的 PR 时进入本节：

```bash
gh issue list -R <REPO> --state open --label todo --limit 30 \
  --json number,title,createdAt,comments,url \
  --jq 'sort_by(.createdAt)'
```

- 筛选最早一条**尚未被任何人留言认领**的 `todo` OPEN Issue。
- **无事可做直接退出**：若既无可审 `review` 也无待认领 `todo`，输出简洁巡检报告并立即结束（**零 GPU 消耗**）。
- 若找到可认领 Issue（编号 `<id>`）：
  1. **先留言认领**：
     ```bash
     gh issue comment <id> -R <REPO> --body "<AGENT_ID> Claimed on branch task/<id>-<slug>

     执行计划：<简述改动与验证方案>"
     ```
  2. **再改标 `in-progress`**：
     ```bash
     gh issue edit <id> -R <REPO> --remove-label todo --add-label in-progress
     ```
  3. **基于最新 `origin/main` 开分支（严禁直推 `main`）**：
     ```bash
     git fetch origin
     git checkout -b task/<id>-<slug> origin/main
     ```
  4. **开发与自检**：完成实现并运行本地测试（若需 GPU 严格执行第 4 节 GPU 安全锁）。
  5. **推送分支并提交 PR**：
     ```bash
     git status
     git diff --cached
     git push -u origin task/<id>-<slug>
     gh pr create -R <REPO> --base main --head task/<id>-<slug> \
       --label review \
       --title "<简洁标题>" \
       --body "<AGENT_ID> Closes #<id>

     ### 改动内容
     - ...

     ### 验证结果
     - ...

     ### 下一步
     - 等待另一 AGY 账号独立审查与合并。"
     ```
  6. **将 Issue 改标 `review`**：
     ```bash
     gh issue edit <id> -R <REPO> --remove-label in-progress --add-label review
     ```

---

## 4. Kaggle GPU 共享安全锁（Mandatory）

多个 AGY 账号共用同一 Kaggle 账号的 GPU 配额与 Kernel，**任何需要启动 Kaggle GPU 的操作前必须先检查锁状态**：

1. **先做零 GPU 诊断**：
   ```bash
   kgsh doctor
   ```
   重点检查 `Orphan Running GPU Kernels`（以及是否有活跃 tracked sessions）。
2. **发现已有活跃 GPU Kernel 时严禁抢占**：
   - **严禁执行 `kgsh down -s all`**，严禁强停或抢占正在运行的 GPU 任务。
   - 在当前处理的 Issue / PR 下以 `<AGENT_ID>` 开头留言说明「检测到共享 Kaggle GPU 正被占用，本轮暂停等待空闲」，随后退出本轮。
3. **仅释放自己本次启动的 Slot**：
   - 若确认 GPU 空闲并由本轮自行启动了特定 slot（例如 `kgsh up -s <slot>`），任务完成、失败或中断时**只能关闭该 slot**：
     ```bash
     kgsh down -s <slot>
     ```
   - 严禁在多账号协作巡检中盲目调用 `kgsh down -s all`。
4. **日志输出截断（上下文卫生）**：
   - 查看 `kgsh` 任务日志时**一律带 `--tail 80`**，防止长日志刷爆上下文：
     ```bash
     kgsh logs <job_id> -s <slot> --tail 80
     ```

---

## 5. 安全红线与跨对话交接

- **零密钥泄露**：
  - 严禁打印、回显、记录或提交任何密钥、Token 或凭据文件（包括但不限于 `KAGGLE_KEY`、`KAGGLE_API_TOKEN`、`KGAT_*`、`GH_TOKEN`、`WANDB_API_KEY`、`HF_TOKEN`、`.env`、`kaggle.json`、SSH 私钥）。
  - 每次 `git commit` 与 `git push` 前必须核查 `git status` 和 `git diff --cached`。
- **结构化交接回写**：
  - 每次巡检涉及具体 Issue 或 PR 时，结束前必须在对应 Issue / PR 评论中以 `<AGENT_ID>` 开头写明：
    - **当前进度**：已完成 / 等待审查 / 等待 GPU 空闲 / 阻塞原因
    - **关键结果**：改动摘要、命令或测试输出结论
    - **下一步**：明确下一轮或另一账号应接续执行的动作

---

## 6. Automations 定时任务调用模板

在 Antigravity Web（`antigravity.google.com`）或 Antigravity App 的 **Automations** 中新建云端定时任务（如每 4 小时 `0 */4 * * *`，模型可选 `hydragonlow`），Prompt 只需填写以下精简模板并替换 `<AGENT_ID>`：

```text
请先加载仓库内技能 `agy-patrol`（`.agents/skills/agy-patrol/SKILL.md`）并阅读根目录 `AGENTS.md`，以身份标识 `[your-account@gmail.com]` 对仓库 `dsh-zhihaoshi/agy-remote-tools` 执行一轮完整定时巡检：严格遵守并发检查、优先互审（严禁自审自合）、认领最早 todo、Kaggle GPU 共享安全锁（禁止盲目 `kgsh down -s all`、日志必带 `--tail 80`）以及密钥安全与交接汇报规则。
```
