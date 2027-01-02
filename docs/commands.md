# CLI Command Reference

All commands support `-h` / `--help` for compact and detailed usage. Many commands accept
`--json` for structured machine-readable output.

## Offline commands (no account required)

| Command | Description |
|---|---|
| `jett info [security\|files\|secrets\|pricing] [--json]` | Print offline reference on encryption, upload rules, secret handling, and pricing. |
| `jett inspect [--files] [--json]` | Preview which files would be synced, skipped secrets, forwarded env var names, firewall policy, spend limits, and compute rate. |
| `jett init [--from-ci] [--workflow FILE:JOB] [--apply]` | Preview (or apply) `jett.toml` settings, CI imports, and coding-agent instructions. |
| `jett optimize [--static\|--local\|--watch SEC\|--benchmark] [-- CMD]` | Observe local builds and generate a build-optimization prompt. Use `--agent` for plain Markdown in automated harnesses. |
| `jett version [--json]` | Show the CLI version (and JSON contract version with `--json`). |

## Account and project setup

| Command | Description |
|---|---|
| `jett login [--agent]` | Sign in via browser device flow (`--agent` creates a delegated agent sign-in approved by a human). |
| `jett logout` | End the sign-in and remove stored tokens from this computer. |
| `jett link [PROJECT] [--organization ID] [--remove]` | Link this repository to a Jett project (or inspect/remove the link). |
| `jett use [PROFILE]` | Select a default profile from `jett.toml` for this worktree. |
| `jett accept-key KEY` | Trust a build machine signing key when `machine_keys = "refuse"` is configured. |

## Running commands and interactive shells

```sh
jett run [OPTIONS] -- COMMAND [ARGS...]
jett run --ci
jett run --workflow FILE:JOB
jett shell [--timeout 15m] [--attach ID]
```

Common `jett run` flags:

- `--dry-run` — run `jett inspect` for the given options without starting a machine.
- `--profile NAME` — use a named profile from `jett.toml` (also `JETT_PROFILE`).
- `--cpus N` / `--memory GIB` — request a specific machine size from the service catalog.
- `--smart-scaling[=true|false]` — allow Jett to adjust machine size based on prior runs.
- `--timeout DURATION` — command time limit such as `90s`, `20m`, or `1h` (default `20m`, max `24h`).
- `--expected DURATION` — expected runtime hint for placement (does not change `--timeout`).
- `--env NAME` — forward a local environment variable (repeatable; values are masked in output).
- `--get PATH` — copy a file or directory back to the local worktree after the command finishes (repeatable).
- `--firewall SITE|blockall` — restrict outbound access to listed hosts (plus package registries), or `blockall` for offline builds.
- `--firewall-tls 1.2|1.3|pq` — enforce a minimum outbound TLS level.
- `--scratch GB` / `--reuse-scratch` — attach a scratch disk at `/scratch`.
- `--no-files` / `--skip-sync` / `--allow-large-upload` — control file synchronization.
- `--job NAME` — assign an idempotent job name so repeating it returns the existing result.
- `--name TEXT` — say what the run is for. The console shows it, unless `run_names = "off"`.
- `--replace` / `--queue` / `--parallel` / `--no-wait` — control concurrency and queueing.
- `--json` / `--result PATH` / `--receipt PATH` / `--timings` / `--report` / `--strict-exit` — structured reporting and exit codes.

## Monitoring, recovery, and lifecycle

| Command | Description |
|---|---|
| `jett jobs [--json]` | List unfinished or uncollected jobs across all local folders. |
| `jett find ID [--output \| --json]` | Explain a run from the local record: purpose, full command, result, estimated cost, and output. Never uploaded. |
| `jett wait [NAME] [--json]` | Reattach to a running or completed job and collect its output, exit code, and `--get` artifacts. |
| `jett logs [--json]` | Show and follow the output of the last command in this folder. |
| `jett get PATH... [--json]` | Copy files or directories back from the remote machine. |
| `jett stop [NAME] [--json]` | Stop the running command in this folder. |
| `jett status [--json]` | Show machine state, active profile, credit balance, and spend caps. |
| `jett firewall [--json]` | Show configured firewall policy, account/project ceilings, and hosts contacted by commands. |
| `jett pause` | Pause the machine now. |
| `jett reset` | Delete the machine for this folder so the next run starts clean. |
| `jett abort [--all]` | Stop running builds and delete the machine and its files (`--all` covers all worktrees of the repository). |
| `jett warm` | Prewarm a machine before a build. |
| `jett verify` | Run a configured verification suite (prior failures first, optional Git revision comparison). |
| `jett base` | Prepare or manage shared clean bases for a project. |
| `jett daemon` | Keep a local file scanner running for this checkout until Ctrl-C. |
| `jett vault` | Plan or execute one approved HTTPS request through the vault. |

## Exit codes

- When the remote command completes, `jett run` and `jett wait` return the command's own exit code.
- `124` — stopped by credit balance, rolling budget, or policy limit (`out_of_credit`, `over_budget`, `blocked`).
- `125` — Jett client, configuration, transport, or interruption failure.
- With `--strict-exit`, all non-command failures exit with `199` so callers can distinguish them from command exit codes.
