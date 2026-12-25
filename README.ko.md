# Global Terminal Settings

[English](README.md) | **한국어**

Windows, macOS, Linux 어디서나 같은 터미널 환경을 쓰기 위한 저장소입니다. WSL과 SSH로만 접속하는 서버도 지원합니다. OS별 설치 스크립트 하나로 `WezTerm`, `NuShell`, `Starship`, `LazyVim`을 공통 설정으로 구성합니다.

![터미널 미리보기](./docs/main_preview.png)

## 구성

| 영역 | 도구 |
| --- | --- |
| 터미널 | `WezTerm` (nightly), Catppuccin Mocha 테마, Monoplex KR Wide Nerd 폰트 |
| 셸 | `NuShell`, `Starship`, `zoxide`, `carapace` |
| CLI 도구 | `rg`, `fd`, `fzf`, `bat`, `lazygit` 등 ([`aqua`](shared/aqua/aqua.yaml)로 관리) |
| 에디터 | `Neovim` (`LazyVim` 설정 포함) |
| 런타임 | Java, Node.js, Python ([`mise`](shared/mise/config.toml)로 관리) |

`claude`와 `openclaude`용 NuShell 자동 완성 설정을 포함하지만, CLI 자체는 설치하지 않습니다.

컴파일러, 빌드 툴체인, 언어별 프로젝트 설정은 다루지 않습니다.

## 빠른 시작

설치 전에 확인하세요.

- **Windows**: PowerShell 7(`pwsh`)과 `winget`이 필요합니다. 설치 스크립트를 관리자 권한으로 실행하거나, 먼저 [WezTerm을 직접 설치](docs/windows-setup.md#wezterm-nightly-only)하세요.
- **Linux**: Ubuntu 22.04 이상과 `sudo` 권한이 필요합니다.
- **WSL**: WezTerm과 폰트는 Windows 호스트에 설치된 것을 사용하므로, 호스트에서도 Windows 설치 스크립트를 실행하세요.
- **헤드리스**: WezTerm과 폰트는 설치하지 않습니다.

> [!WARNING]
> macOS와 Linux 설치 스크립트는 root 계정도 현재 사용자의 도구와 설정을 쓰도록 구성합니다. 따라서 root가 사용자 홈 디렉터리의 바이너리를 실행하게 됩니다. 여러 사람이 함께 쓰는 장비에서는 `--skip-root`로 이 기능을 끄세요. 자세한 내용은 [macOS](docs/mac-setup.md#root-environment)와 [Linux](docs/linux-setup.md#root-environment) 보안 안내를 참고하세요.

저장소를 클론합니다.

```bash
git clone https://github.com/TraceofLight/global-terminal-settings.git
cd global-terminal-settings
```

플랫폼에 맞는 설치 스크립트를 실행합니다. 변경 내용을 미리 확인하려면 Windows에서는 `-DryRun`, macOS와 Linux에서는 `--dry-run`을 붙이세요.

| 플랫폼 | 명령어 | 가이드 |
| --- | --- | --- |
| Windows | `pwsh -NoProfile -File .\windows\install.ps1` | [Windows](docs/windows-setup.md) |
| macOS | `bash ./mac/install.sh` | [macOS](docs/mac-setup.md) |
| Linux 데스크톱 | `bash ./linux/install.sh` | [Linux](docs/linux-setup.md) |
| WSL Ubuntu | `bash ./linux/install.sh` | [WSL 안내](docs/linux-setup.md#wsl-notes) |
| 헤드리스 Linux | `bash ./linux/install.sh --headless` | [Linux](docs/linux-setup.md) |

## 동작 방식

1. OS별 패키지 매니저(`winget`, `brew` 또는 `apt`와 `brew`)로 부트스트랩에 필요한 패키지를 설치합니다.
2. 관리 대상 설정을 `~/.config/terminal-bootstrap/`에 모은 뒤 각 애플리케이션의 설정 위치로 복사합니다.
3. `aqua`로 CLI 도구를, `mise`로 언어 런타임을 설치합니다.

macOS와 Linux에서 `$XDG_CONFIG_HOME`이 설정되어 있으면 `~/.config` 대신 그 경로를 사용합니다.

기본적으로 설정을 복사하므로 설치한 뒤에는 저장소를 지워도 됩니다. 단, WezTerm이 `terminal-bootstrap/`에서 폰트를 불러오므로 이 디렉터리는 남겨 두세요.

기존 설정은 교체하기 전에 `<target>.pre-terminal-bootstrap`으로 백업합니다. 자동 생성되는 NuShell autoload 파일과 root 셸 프로필은 백업하지 않습니다.

**가장 최근 백업만 남으므로, 설치 스크립트를 다시 실행하면 원본 설정의 백업을 덮어씁니다.**

개인 alias와 스크립트는 `~/.config/nushell/autoload/user-overrides.nu`에 작성하세요. 다시 설치해도 이 파일은 덮어쓰지 않습니다.

정확한 경로, 복사·링크 모드, 검증 방법은 플랫폼별 가이드에 정리되어 있습니다. 가이드 문서는 영어로만 제공됩니다.

## 저장소 구조

```text
global-terminal-settings/
├─ docs/      # 설치 가이드, UX 규약, 설계 문서
├─ linux/     # Linux 및 WSL 설치 스크립트
├─ mac/       # macOS 설치 스크립트
├─ shared/    # 관리 대상 설정과 폰트
├─ tests/     # 설치 스크립트 및 NuShell 테스트
└─ windows/   # Windows 설치 스크립트
```

플랫폼 간에 동일하게 유지해야 하는 항목은 [UX 규약](docs/ux-contract.md)에 정의되어 있습니다. 이전 설계 문서는 [docs/plans/archive](docs/plans/archive/)에 있습니다.
