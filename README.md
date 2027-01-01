# Jett CLI

`jett` runs builds, test suites, and verification commands on a warm remote x86-64 Linux
machine as if they ran locally:

```sh
jett run -- cargo test
```

It syncs your working tree as it is — uncommitted edits included — runs the command on an
isolated machine, streams output live, and returns the exact exit code. Your editor, coding
agents, credentials, and Git history stay on your computer.

## Install

### npm (recommended)

Requires Node.js 22.15 or later on macOS (Apple silicon or Intel) or Linux (`x64` or `arm64`):

```sh
npm install -g jett.run
```

Or run without a global install:

```sh
npx jett.run --version
```

### Prebuilt binaries

No Node.js is needed. Archives for `linux-x64`, `linux-arm64`, `darwin-x64`, and `darwin-arm64` are
on [GitHub Releases](https://github.com/jett-run/jett-cli/releases). For example, on Linux `x64`:

```sh
version=X.Y.Z platform=linux-x64
base=https://jett.run/cli/v$version
curl -fLO "$base/jett-v$version-$platform.tar.gz" -O "$base/SHA256SUMS"
sha256sum --check --ignore-missing SHA256SUMS    # on macOS: shasum -a 256 --check --ignore-missing
tar -xzf "jett-v$version-$platform.tar.gz"
mkdir -p ~/.local/bin && mv "jett-v$version-$platform/jett" ~/.local/bin/    # or any directory on your PATH
```

On macOS, download with `curl` as above. The binary is not notarized by Apple, so macOS blocks it
when a browser downloaded it.

`SHA256SUMS` is signed with the ML-DSA-87 key that signs Jett releases. To check the signature with
OpenSSL 3.5 or later, also download `SHA256SUMS.sig` and `jett-release-ml-dsa-87.pub.pem`:

```sh
openssl pkeyutl -verify -rawin -pubin -inkey jett-release-ml-dsa-87.pub.pem \
  -in SHA256SUMS -sigfile SHA256SUMS.sig
```

A key that comes with the files it signs proves nothing by itself. So compare its fingerprint with
[the one in the documentation](https://docs.jett.run/understand/security/#release-key):

```sh
openssl pkey -pubin -in jett-release-ml-dsa-87.pub.pem -outform DER | sha256sum
```

Remote commands always run on x86-64 Linux regardless of your client platform.

## Quickstart

Inspect what Jett would upload, skip, and allow before signing in:

```sh
jett inspect             # preview files, skipped secrets, env vars, firewall, budgets, and rate
jett info                # offline reference on security, uploads, secrets, and pricing
jett init                # preview jett.toml and agent instructions
jett optimize --static   # local build-review prompt
```

Sign in and run a remote build or test:

```sh
jett login
jett run -- cargo test
jett run --cpus 8 --get target/release/app -- cargo build --release
jett status              # machine state, credit, and active spend caps
jett stop                # stop the running command in this folder
jett pause               # pause the machine now
jett reset               # delete the machine so the next run starts clean
```

## Documentation

- [CLI command reference](docs/commands.md)
- [Configuration (`jett.toml`, `.git/jett.toml`, user limits)](docs/configuration.md)
- [Security, encryption, and upload boundaries](docs/security.md)
- Full online docs: <https://docs.jett.run> · For agents: <https://docs.jett.run/llms.txt>

## License

The Jett CLI binaries and documentation in this repository are licensed under the
Apache License, Version 2.0. See [LICENSE](LICENSE) and
[THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).
