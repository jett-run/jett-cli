# Configuration

Jett reads settings from three layers, each with a clear scope:

1. **`jett.toml`** (repository root, committed) — shared project setup, profiles, exclusions, and firewall defaults.
2. **`.git/jett.toml`** (local Git directory, never committed or uploaded) — private per-checkout overrides such as extra `pass` environment variables or sibling `with` paths.
3. **`~/.config/jett/config.toml`** (user configuration, `$XDG_CONFIG_HOME/jett/config.toml`) — personal spend limits, firewall ceilings, console label preferences, and machine key policy.

Run `jett inspect` at any time to verify the effective configuration offline.

## Project settings (`jett.toml`)

```toml
# Machine size defaults
cpus = 4
memory = 24

# Run once before the first command on a fresh machine (Bash, strict error handling)
setup = """
curl -fsSL https://sh.rustup.rs | sh -s -- -y --default-toolchain stable
"""

# Extra paths to keep local (in addition to .gitignore)
exclude = ["large-fixtures/"]

# Static non-secret environment variables
[env]
RUST_BACKTRACE = "1"

# Outbound firewall: default package registries + explicit hosts, or "blockall"
firewall = ["api.example.com"]
firewall_tls = "1.3"

# Optional named profiles (`jett run --profile release` or `jett use release`)
[profile.release]
cpus = 8
memory = 48
```

Generate a starting point with `jett init` (or `jett init --from-ci` to import a GitHub Actions job, Dockerfile, dev container, or Compose stack) and review before adding `--apply`.

## Private checkout settings (`.git/jett.toml`)

Settings that should stay on your computer — such as forwarding specific local environment variable names or including a sibling directory — belong in `.git/jett.toml`:

```toml
# Local env var names to forward automatically (values are masked in output)
pass = ["NPM_TOKEN"]
```

`.git/jett.toml` is never uploaded to the build machine.

## User limits and safety settings (`~/.config/jett/config.toml`)

```toml
# Stop runs automatically before exceeding rolling spend caps (in USD)
[budget]
day = 10
week = 50

# Turn off short console run labels (folder/command hints)
run_names = "off"

# Refuse unknown build machine signing keys until accepted with `jett accept-key`
machine_keys = "refuse"
```

You can also scope project rules under `[project.<name>]` to tighten budgets or block specific repositories from running remotely.

## Environment variables

| Variable | Purpose |
|---|---|
| `JETT_PROFILE` | Default profile name for `jett run` (equivalent to `--profile`). |
| `JETT_ACCOUNT` | Name of the sign-in to use (equivalent to `--account`). |
| `JETT_AGENT` | Set to `1` in automated harnesses for non-interactive output. |
| `JETT_STATE_DIR` | Override local state directory (default `$XDG_STATE_HOME/jett` or `~/.local/state/jett`). |
| `JETT_API` | Override the Jett API endpoint URL. |
| `JETT_ACCESS_TOKEN` | Supply a bearer token directly instead of using a stored login (useful in CI). |
