---
name: kgsh-remote
description: Use `kgsh` (`kaggle-shell-mcp`) in Antigravity Remote Agents to offload GPU training, inference, fine-tuning, and CUDA workloads to free 12h Kaggle GPUs, with strict quota hygiene.
---

# kgsh-remote (Kaggle GPU via `kgsh`)

Antigravity Remote Agents runs in a CPU-only cloud Linux container. Whenever a task requires a GPU (PyTorch/CUDA training, LLM inference/fine-tuning, heavy batch compute, or Kaggle competition runs), use `kgsh` (`kaggle-shell-mcp`) to run it on Kaggle's free GPU workers.

## 1. Prerequisites & Pre-flight Check

Credentials are injected via Antigravity Environment Variables (`KAGGLE_USERNAME` and `KAGGLE_KEY`). Never print, echo, or commit these values.

Before booting a GPU slot for the first time in a session, verify the CLI and credentials:

```bash
kgsh doctor
```

If `kgsh` is missing (for example, if `.agents/environment.json` did not run), install it first:

```bash
python3 -m pip install -U kaggle-shell-mcp
```

## 2. Standard GPU Workflows

### A. One-shot script or notebook run (recommended — auto-pulls outputs & shuts down)

```bash
kgsh run train.py --pull ./outputs --down -- --epochs 5
kgsh run notebook.ipynb --nb-out executed.ipynb -s 1 --down
```

### B. Interactive / Multi-step GPU session

1. **Boot a worker slot**:
   - Fast interactive session (~12s, no Cloudflare):
     ```bash
     kgsh up -s 1 --transport direct
     ```
   - Unattended long-running worker (up to 12h):
     ```bash
     kgsh up -s 1 --transport cloudflare --queue-timeout 180 --queue-retries 3
     # or P2P without Cloudflare:
     kgsh up -s 1 --transport iroh
     ```
2. **Sync code/data to Kaggle**:
   ```bash
   kgsh push ./my_project /kaggle/working -s 1
   ```
3. **Run training as a managed background job & follow logs**:
   ```bash
   kgsh spawn -s 1 --gpus 0 "python /kaggle/working/my_project/train.py" --name exp1
   kgsh logs <job_id> -s 1 -f
   ```
4. **Inject runtime secrets into worker RAM only (never disk)**:
   ```bash
   kgsh secret set --from-env WANDB_API_KEY -s 1
   ```
5. **Pull artifacts & ALWAYS shut down**:
   ```bash
   kgsh down -s all
   ```

## 3. Quota & Safety Rules (Mandatory)

- **Always shut down slots** (`kgsh down -s all`) as soon as a task finishes, fails unrecoverably, or is cancelled—Kaggle's free GPU quota is 30h/week.
- **Check quota & clean stale resources** when unsure:
  ```bash
  kgsh gc          # dry-run preview
  kgsh gc --apply  # clean only stale kgsh-managed resources
  ```
- **Never hardcode secrets** in scripts, `kgsh.toml`, or `.agents/environment.json`.
- **Respect Kaggle Terms of Service**: use only for legitimate ML experimentation, training, and competition workflows on the user's own account.
