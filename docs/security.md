# Security and Upload Boundaries

Run `jett info security` and `jett inspect` at any time to verify these rules offline before uploading anything.

## Two-layer post-quantum encryption

Every remote run is protected by two independent layers of encryption:

1. **Transport:** TLS 1.3 with hybrid post-quantum key exchange (`X25519 + ML-KEM-768`), `AES-256-GCM`, and pinned `ML-DSA-87` signatures.
2. **End-to-end sealing:** HPKE (`ML-KEM-1024 + P-384`, `HKDF-SHA-384`, `AES-256-GCM`) sealed directly from the CLI to the build VM's ephemeral key.

Because requests, file bundles, environment variables, streamed output, and uncollected results are sealed end to end, gateways, the control-plane service, and object storage cannot read your source files, paths, command arguments, forwarded environment variables, or logs.

## What leaves your computer (and what stays local)

By default, `jett run` syncs:

- Git-tracked files in the current worktree (including uncommitted modifications), preserving timestamps for warm incremental builds.
- Untracked files that are not ignored by `.gitignore` and do not look like secrets.

Jett **never** uploads:

- `.git/`, commit history, Git config, or `.git/jett.toml`
- Git submodules
- Files ignored by `.gitignore` or `exclude` in `jett.toml`
- Other checkouts or sibling directories (unless explicitly listed in private `.git/jett.toml`)
- Your home directory, filesystem root, or Jett's local state directory
- Uploads larger than 2 GB of new/changed data without `--allow-large-upload`

## Automatic secret protection

- **Untracked secret files** (such as `.env`, `*.pem`, `*.key`, `id_rsa`, `.aws/credentials`, `.npmrc`) and files containing common token prefixes are automatically skipped.
- **Tracked files** are assumed intentional and are not secret-scanned — use `exclude` in `jett.toml` if a tracked file should stay local.
- **Environment variables** stay local unless explicitly named with `--env NAME` or private `.git/jett.toml` (`pass`). Forwarded values are masked as `***` in command output.

## Outbound firewall

The outbound firewall is enforced by the host outside the VM so build processes (including `root` inside the VM) cannot bypass it:

- Allowlists restrict outbound connections to package registries plus explicitly named hosts.
- `--firewall blockall` (or `firewall = "blockall"` in `jett.toml`) blocks all outbound network traffic, including package registries.
- `--firewall-tls 1.2|1.3|pq` enforces minimum outbound TLS security.
- Account and project firewall ceilings set in the console can only narrow what a command requests.
- `jett firewall` shows the effective policy and every host a build attempted to contact.

## Machine key verification and safe downloads

- Each project tracks build machine signing keys (similar to SSH `known_hosts`). Setting `machine_keys = "refuse"` in `~/.config/jett/config.toml` stops on any unrecognized key until approved via `jett accept-key`.
- Files fetched via `--get` or `jett get` are verified against path traversal and symlinks so nothing can be written outside the local worktree.
