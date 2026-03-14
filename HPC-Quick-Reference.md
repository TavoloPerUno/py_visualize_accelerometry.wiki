# HPC Quick Reference

Condensed guide for daily use. For full details, see the [Slurm Deployment docs](https://tavoloperuno.github.io/py_visualize_accelerometry/slurm-deployment.html).

## One-Time Setup

Edit `hpc_utils/connect.sh` and set these variables (or export them before running):

| Variable | Default | Description |
|----------|---------|-------------|
| `SSH_USER` | `$(whoami)` | Your HPC username |
| `LOGIN_NODE` | `randi.cri.uchicago.edu` | SSH gateway |
| `REMOTE_DIR` | *(UChicago NSHAP path)* | Project directory on the cluster |
| `JOB_NAME` | `py_accel_viewer` | Slurm job name |
| `LOCAL_PORT` | `7860` | Local port for SSH tunnel |

## Daily Use

```bash
# Start or connect to the server (one command does everything)
bash hpc_utils/connect.sh
```

This script will:
1. Check if a Slurm job is already running
2. If not, submit one via `start_server.sh`
3. Wait for the server to start (up to 2 minutes)
4. Create an SSH tunnel to the compute node
5. Open the app in your browser at `http://localhost:7860/app`

Press `Ctrl+C` to close the tunnel (the server keeps running).

## Reconnecting

Just run `connect.sh` again. It detects the existing job and reconnects.

## Stopping the Server

```bash
bash hpc_utils/stop_server.sh
```

Or cancel the Slurm job directly:

```bash
ssh <user>@<login-node> "scancel -n py_accel_viewer"
```

## Quick Troubleshooting

| Problem | Fix |
|---------|-----|
| Blank page | Wait 10–15 seconds and refresh |
| "Port in use" | Script auto-tries ports 7860–7880. Kill stale tunnels: `ps aux \| grep "ssh.*-L.*7860"` |
| Job stuck in PENDING | Cluster is busy. Check: `squeue -u $USER` |
| Tunnel won't connect | Check VPN, verify job is RUNNING: `squeue -u $USER -n py_accel_viewer` |
| `REMOTE_DIR` not found | Verify path exists on login node |

For detailed troubleshooting, see the [Troubleshooting](Troubleshooting) wiki page.
