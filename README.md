# Celobus CLI

`celobus` (also `celo` and `clb`) is the command line of [Celobus](https://celobus.com): sign in, manage your
workspaces, and build, check, publish and install Celobus plugins. It also gives Claude Code, Codex and Pi the skill
that builds Celobus plugins for you.

## Install

### Linux and macOS

```sh
curl -fsSL https://github.com/celobus/cli/releases/latest/download/install.sh | sh
```

The script picks the build for your system, checks it against the release's `SHA256SUMS` and installs `celobus`,
`celo` and `clb` into `~/.local/bin` without `sudo`. It sets up tab completion for your login shell (zsh, bash or
fish) and, if `~/.local/bin` is not on your `PATH`, adds it in your shell's startup file. Options, as environment
variables before `sh`:

- `CELOBUS_VERSION=v0.8.0`: a given release instead of the latest;
- `CELOBUS_INSTALL_DIR=/usr/local/bin`: another directory (run with `sudo sh` if it needs root);
- `CELOBUS_NO_COMPLETION=1`: no tab completion;
- `CELOBUS_NO_MODIFY_PATH=1`: leave your shell's startup files alone.

The Linux builds are static: the same file runs on Ubuntu, Debian, Fedora, RHEL, Alpine and in containers.

### Windows

Use WSL (Windows Subsystem for Linux), then the Linux command above inside it:

```powershell
wsl --install -d Ubuntu
```

### By hand

Download the archive for your system from the [latest release](https://github.com/celobus/cli/releases/latest),
check it against `SHA256SUMS`, unpack it and put `celobus` on your `PATH`:

| System | Archive |
|---|---|
| Linux, x86-64 (Intel, AMD) | `celobus-<version>-linux-x86_64.tar.gz` |
| Linux, ARM64 | `celobus-<version>-linux-arm64.tar.gz` |
| macOS, Apple silicon (M1 and later) | `celobus-<version>-macos-arm64.tar.gz` |
| macOS, Intel | `celobus-<version>-macos-x86_64.tar.gz` |

```sh
tar -xzf celobus-<version>-<system>.tar.gz
install -m 0755 celobus-<version>-<system>/celobus ~/.local/bin/celobus
```

### Check

```sh
celobus --version
```

## Set up

```sh
celobus login              # opens the browser to sign in; add --device on a machine without one
celobus ws list            # your workspaces
celobus ws use <slug>      # the workspace the commands work in
celobus claude install     # the Celobus plugin for Claude Code (needs the claude command)
celobus codex install      # or the same skill for Codex (needs the codex command)
celobus pi install         # or for Pi (needs the pi command)
```

`celobus update` keeps each of them at the CLI's version.

Celobus on your own servers: add it as a context, with the addresses your administrator gives you, before
`celobus login`:

```sh
celobus context add mine --api https://api.example.com --issuer https://id.example.com/realms/celobus \
  --app https://app.example.com
celobus context use mine
```

## Build a plugin

```sh
celobus plugin new orders --lang rust   # or ts, csharp: the SDK comes from crates.io, npm or NuGet
cd orders
celobus plugin check
celobus plugin publish                  # to your workspace

# once the plugin has a screen: its screens as pictures, from sample answers you edit
celobus plugin preview --init
celobus plugin preview
```

`celobus` with no arguments lists the commands; `celobus <command> --help` explains one. The SDKs are at
[celobus/sdk](https://github.com/celobus/sdk).

## What the CLI records

On Celobus's own cloud, `celobus` keeps a record of how its commands are used: a command's name, the names of its
flags, how it ended and how long it took. Never paths, values or code. It says so once, the first time it records.
`CELOBUS_TELEMETRY=off` or `DO_NOT_TRACK=1` turns it off. Commands run against your own platform (a context you
added) are not recorded, and neither is adding or choosing a context. The details are in the
[docs](https://celobus.com/docs/reference/cli/session#the-record-of-use) and the
[Privacy Policy](https://celobus.com/privacy).

## Update and remove

```sh
celobus update             # the latest release; it also updates the plugin in each coding agent that has it
celobus update --check     # only say whether a newer one is out
```

Once a day the CLI looks for a newer release in the background and says so after a command;
`CELOBUS_NO_UPDATE_CHECK=1` turns that off.

Remove: `celobus claude uninstall` (and `celobus codex uninstall` or
`celobus pi uninstall`, for each you installed), then delete `celobus`, `celo` and `clb`
from `~/.local/bin`, the blocks marked `celobus completion` and `celobus path` from your shell's startup file and,
if you want, `~/.local/share/celobus` and your settings in `~/.config/celobus`.

## License

The Celobus Tools License in `LICENSE`. Copyright (c) Celobus, https://celobus.com.
