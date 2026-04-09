---
name: ilc-access
description: Use this skill when the user needs to run code, submit jobs, or access data on the SNAP/ILC cluster at Stanford. Covers SLURM job submission (with correct account, partitions, GPU types), the three-tier storage system, and uv/pixi virtual environment management on compute nodes. Do NOT use this for Sherlock — ILC has a different account, storage layout, and cluster configuration.
---

# SNAP/ILC Cluster Access

This skill teaches the agent how to interact with the SNAP (Stanford Networking and Analysis Platform) cluster, also known as ILC. The login node is reachable via `ssh ilc`.

## Setup (one-time, user-side)

Before this skill can be used, the user must have:

1. An active SNAP/ILC account with membership in the `infolab` SLURM account.
2. SSH access configured as `ilc` in `~/.ssh/config` (may require Stanford VPN when off-campus).
3. Their `~/.bashrc` on ILC set up for their shell environment (not strictly required — SLURM jobs don't source `.bashrc`).

If the user cannot `ssh ilc` or gets "Invalid account" errors when submitting jobs, ask them to check with the SNAP admins or Jure's lab manager.

## Core rules

1. **Never run code on the login node.** Always submit via SLURM (`sbatch` or `srun`).
2. **Every job must specify `--account=infolab`** or it will fail.
3. **When debugging/testing**, use `srun` so stdout/stderr streams directly; for production, use `sbatch`.
4. **Check resource availability** before submitting big jobs:
   ```bash
   sinfo -p il-interactive -O NodeHost:.20,Gres:.40,GresUsed:.60,CPUsState:.15,AllocMem:.10,Memory:.10
   ```
5. **Be generous with time and memory** allocation — jobs that crash from OOM waste the queue more than over-allocation does.

## Partitions

| Partition | Time limit | Use case |
|-----------|------------|----------|
| `il-interactive` | 1 day | **Debugging, testing, short iterations** (use this by default) |
| `il` | 7 days | Production runs |
| `il-lo` | 21 days | Long runs (requires special request) |

**Recommendation:** Default to `il-interactive` unless the user explicitly asks for a production run.

## Nodes (GPU inventory)

| Node | GPU Type | GPUs | Mem (GB) | CPUs | Notes |
|------|----------|------|----------|------|-------|
| `blackwell1` | B200 | 7 | 3090 | 288 | Best performance (check if up) |
| `ampere{1,4,8,9}` | A100 80G | 8 | 2048 | 128 | Default production nodes |
| `hyperturing2` | RTX8000 | 10 | 2050 | 252 | Preferred for testing |
| `turing3` | 2080Ti | 10 | 1480 | 80 | Lighter workloads; no `/lfs/local/0` |

**Node recommendation for agents:**
- Heavy production → B200 (`blackwell1`) if up, otherwise A100 (`ampere*`)
- Testing/debugging → RTX8000 (`hyperturing2`)
- Do NOT use `turing3` unless explicitly instructed (uses `/lfs/turing3/0` instead of `/lfs/local/0`, breaking most venv setups)

## Storage architecture

ILC has a three-tier storage system. **This is the single most common source of errors.**

| Location | Quota | Speed | Purpose |
|----------|-------|-------|---------|
| `/sailhome/$USER` | **20 GB** | NFS, medium | Code, configs, small files. **Cannot fit venvs!** |
| `/dfs/user/$USER` | 2 TB | NFS, slow | Large datasets, results, archives |
| `/lfs/local/0/$USER` | Large, fast SSD | **Node-local!** | Venvs, caches, temp computation |

**Critical constraints:**

- `/sailhome` is quota-limited to 20 GB. A single vLLM venv is ~10 GB — you cannot store venvs here.
- `/lfs/local/0` is **per-compute-node**. Files you write on `ampere1` are NOT visible on `ampere4`. The login node has no access to `/lfs/local/0` at all.
- `/tmp` is also node-local and ephemeral.

## uv virtual environment strategy

Use `uv` for all Python dependency management. The recommended pattern lets `uv run` auto-create a venv on each compute node:

1. **In every SLURM job script**, set these environment variables *before* running `uv`:

   ```bash
   export UV_PROJECT_ENVIRONMENT=/lfs/local/0/$USER/uv-envs/$(basename $PWD)
   export XDG_CACHE_HOME=/lfs/local/0/$USER/.cache
   export XDG_BIN_HOME=/lfs/local/0/$USER/.local/bin
   export XDG_DATA_HOME=/lfs/local/0/$USER/.local/share
   ```

2. **First job on each node** will auto-install the venv (~5–10 min for large deps).
3. **Subsequent jobs on the same node** start instantly.

**Why this works:** Each compute node has its own `/lfs/local/0`. When your job lands on `ampere1`, it creates/uses a venv there; when it lands on `ampere4`, a separate venv is created/used there. No NFS congestion, no quota issues.

**Important:** SLURM jobs do NOT source `~/.bashrc`, so you must set these env vars explicitly in the job script or `--wrap` command.

## Job submission patterns

### Interactive GPU job (for debugging)

```bash
ssh ilc "srun --account=infolab --partition=il-interactive \
  --gres=gpu:b200:1 --cpus-per-task=8 --mem=100G --time=04:00:00 \
  bash -c 'export UV_PROJECT_ENVIRONMENT=/lfs/local/0/\$USER/uv-envs/my_project \
  && cd /sailhome/\$USER/my_project \
  && uv run python train.py'"
```

### Batch GPU job

```bash
ssh ilc "sbatch --account=infolab --partition=il --gres=gpu:a100:1 \
  --cpus-per-task=8 --mem=100G --time=24:00:00 \
  --output=/lfs/local/0/\$USER/logs/job_%j.out \
  --error=/lfs/local/0/\$USER/logs/job_%j.err \
  my_script.sh"
```

### CPU-only job

```bash
ssh ilc "sbatch --account=infolab --partition=il-interactive \
  --cpus-per-task=4 --mem=16G --time=02:00:00 \
  --wrap='cd /sailhome/\$USER/my_project && uv run python analysis.py'"
```

### One-shot inline job via `--wrap`

```bash
ssh ilc "sbatch --account=infolab --partition=il-interactive \
  --mem=80G --time=01:00:00 \
  --output=\$HOME/jobname_%j.out --error=\$HOME/jobname_%j.err \
  --wrap='<command>'"
```

## API key injection (never write keys to disk)

Keys must be injected ephemerally from the local machine via `pass` or equivalent. **Never** write them to `~/.bashrc`, `.env` files, or any file on the server.

```bash
ssh ilc "ANTHROPIC_API_KEY=$(pass api_keys/anthropic) sbatch \
  --account=infolab --partition=il-interactive \
  --export=ALL --wrap='uv run python my_script.py'"
```

## What to do if the skill fails

If any of the above fails with errors like:

- `Invalid account or account/partition combination specified` → user is not in `infolab`; tell the user to contact SNAP admins.
- `Disk quota exceeded` → `UV_PROJECT_ENVIRONMENT` is not set to `/lfs/local/0/...`; check the job script.
- `command not found: uv` → the job script isn't setting `XDG_BIN_HOME` correctly, or uv isn't installed for this user.
- `Permission denied` on `/lfs/local/0` from the login node → you're trying to install a venv from the login node; submit a SLURM job instead.

## What this skill does NOT cover

- **Sherlock cluster** — different account (`zinaida`), different storage, different conda-based env strategy. Ask the user or use a different skill.
- **Snakemake profiles** — not covered here; refer to individual project repos.
- **Sherlock/ILC file syncing** — see the wish-listed `lsyncd` skill.
