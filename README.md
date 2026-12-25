# Global Terminal Settings

**English** | [한국어](README.ko.md)

One terminal environment for Windows, macOS, and Linux, including WSL and SSH-only servers. A single installer per OS sets up `WezTerm`, `NuShell`, `Starship`, and `LazyVim` with shared configuration.

![Terminal preview](./docs/main_preview.png)

## What You Get

| Area | Tools |
| --- | --- |
| Terminal | `WezTerm` (nightly), Catppuccin Mocha theme, Monoplex KR Wide Nerd font |
| Shell | `NuShell`, `Starship`, `zoxide`, `carapace` |
| CLI tools | `rg`, `fd`, `fzf`, `bat`, `lazygit`, and more, managed by [`aqua`](shared/aqua/aqua.yaml) |
| Editor | `Neovim` with a `LazyVim` configuration |
| Runtimes | Java, Node.js, and Python, managed by [`mise`](shared/mise/config.toml) |

NuShell completions for `claude` and `openclaude` are included, but the CLIs themselves are not installed.

Compilers, build toolchains, and per-language project setup are out of scope.

## Quick Start

Before you start:

- **Windows** requires PowerShell 7 (`pwsh`) and `winget`. Run the installer as Administrator, or [install WezTerm manually](docs/windows-setup.md#wezterm-nightly-only) first.
- **Linux** requires Ubuntu 22.04 or newer and `sudo` access.
- **WSL** uses WezTerm and fonts from the Windows host, so run the Windows installer on the host too.
- **Headless** installs skip WezTerm and fonts.

> [!WARNING]
> The macOS and Linux installers also configure the root account to use your tools and settings, so root runs binaries from your home directory. On shared machines, pass `--skip-root` to disable this. See the security notes for [macOS](docs/mac-setup.md#root-environment) and [Linux](docs/linux-setup.md#root-environment).

Clone the repository:

```bash
git clone https://github.com/TraceofLight/global-terminal-settings.git
cd global-terminal-settings
```

Then run the installer for your platform. To preview the changes first, add `-DryRun` on Windows or `--dry-run` on macOS and Linux.

| Platform | Command | Guide |
| --- | --- | --- |
| Windows | `pwsh -NoProfile -File .\windows\install.ps1` | [Windows](docs/windows-setup.md) |
| macOS | `bash ./mac/install.sh` | [macOS](docs/mac-setup.md) |
| Linux desktop | `bash ./linux/install.sh` | [Linux](docs/linux-setup.md) |
| WSL Ubuntu | `bash ./linux/install.sh` | [WSL notes](docs/linux-setup.md#wsl-notes) |
| Headless Linux | `bash ./linux/install.sh --headless` | [Linux](docs/linux-setup.md) |

## How It Works

1. The OS package manager (`winget`, `brew`, or `apt` with `brew`) installs the bootstrap packages.
2. Managed configuration is staged in `~/.config/terminal-bootstrap/`, then copied to each application's config location.
3. `aqua` installs the CLI tools, and `mise` installs the language runtimes.

On macOS and Linux, the installers use `$XDG_CONFIG_HOME` instead of `~/.config` when it is set.

Configuration is copied by default, so you can delete the repository after installation. Keep the staging directory, because WezTerm loads its fonts from there.

Existing configuration is backed up to `<target>.pre-terminal-bootstrap` before it is replaced. Generated NuShell autoload files and root shell profiles are not backed up.

**Only the latest backup is kept, so running the installer again overwrites the backup of your original files.**

Put personal aliases and scripts in `~/.config/nushell/autoload/user-overrides.nu`. Reinstalling does not overwrite this file.

Each setup guide covers exact paths, copy and link modes, and verification steps.

## Repository Layout

```text
global-terminal-settings/
├─ docs/      # setup guides, UX contract, and design plans
├─ linux/     # Linux and WSL installer
├─ mac/       # macOS installer
├─ shared/    # managed configuration and fonts
├─ tests/     # installer and NuShell tests
└─ windows/   # Windows installer
```

The [UX contract](docs/ux-contract.md) defines what must stay consistent across platforms. Past design documents are in [docs/plans/archive](docs/plans/archive/).
