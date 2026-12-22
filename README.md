# devenv

**A repeatable Windows developer setup, powered by WinGet and PowerShell.**

[![License](https://img.shields.io/github/license/kasuken/devenv?style=flat-square)](LICENSE)

Set up a Windows workstation with a curated collection of development tools and everyday apps. The desired software is defined in WinGet Configuration, so you can review or customize it before applying.

> [!WARNING]
> `setup.ps1` deletes and downloads `winget-config.yaml` and `post-install.ps1` from the repository's `main` branch, then applies and runs them. Review the `main`-branch versions first; local edits to those files will be overwritten.

## Quick start

### Requirements

- Windows 10 or later
- Git and a current version of WinGet (provided by App Installer)
- Internet access
- Administrator privileges when requested by WinGet

Clone the repository, set a per-user PowerShell execution policy, and run the setup:

```powershell
git clone https://github.com/kasuken/devenv.git
Set-Location devenv
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
.\setup.ps1
```

`RemoteSigned` allows locally created scripts to run and requires downloaded scripts to be signed. The `CurrentUser` scope avoids changing the policy for other users or the whole machine. Confirm the prompt when asked.

To inspect the effective policies:

```powershell
Get-ExecutionPolicy -List
```

If `MachinePolicy` or `UserPolicy` is enforced by your organization, follow its guidance rather than trying to bypass it.
See Microsoft's [PowerShell execution policy documentation](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_execution_policies) for details.

## What gets installed

| Area | Software |
| --- | --- |
| AI and coding | Official ChatGPT for Windows (includes Codex), Codex CLI, Google Antigravity, Claude app and CLI, GitHub Copilot app and CLI, LM Studio, Foundry Local |
| Development | Visual Studio Code, Visual Studio Code Insiders, .NET 10 SDK, .NET 11 SDK, Git, GitHub Desktop, NVM for Windows, NuGet, PowerShell, Oh My Posh, SQLiteStudio |
| System and utilities | Docker Desktop, 7-Zip, PowerToys, Microsoft Edge Dev, Windows Terminal |
| Productivity | RescueTime, Discord, Slack, Proton Pass, Spotify |

The ChatGPT entry uses OpenAI's official Microsoft Store package. Codex is also available separately as the Codex CLI.
The configuration also enables Windows Developer Mode.

## Customize the setup

Edit [`winget-config.yaml`](winget-config.yaml) to add or remove packages. Find package identifiers with:

```powershell
winget search --id <package-id> --exact
```

To apply your local configuration without refreshing it from `main`:

```powershell
winget configure --file .\winget-config.yaml
```

The [`post-install.ps1`](post-install.ps1) script selects the NVM-managed Node.js LTS version and configures PSReadLine in your PowerShell profile. Review and run it separately if needed:

```powershell
.\post-install.ps1
```

`workloads.vsconfig` contains an optional Visual Studio workload list; it is not applied by the WinGet configuration. `winget-config_v2026.yaml` is a dated snapshot, not the active configuration.

## Repository files

| File | Purpose |
| --- | --- |
| `winget-config.yaml` | WinGet desired state for Developer Mode and installed packages |
| `setup.ps1` | Refreshes the active configuration and post-install script from `main`, then runs them |
| `post-install.ps1` | Applies additional PowerShell and Node.js setup |
| `workloads.vsconfig` | Optional Visual Studio workload selection |

## Validate

Validate the WinGet configuration before applying changes:

```powershell
winget configure validate --file .\winget-config.yaml
```

See the [WinGet Configuration documentation](https://learn.microsoft.com/windows/package-manager/configuration/) for details.
