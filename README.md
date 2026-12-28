# win-bash-terminal
Zero-WSL, native Windows Terminal &amp; PowerShell 7 setup with Bash/Zsh keybindings, fzf, Neovim (vi), OpenSSH, Git aliases, and a two-line Oh My Posh prompt.

# win-bash-terminal

A complete, zero-WSL, native Windows setup guide to transform **PowerShell 7** and **Windows Terminal** into a fast, Bash/Zsh-like development environment using **WinGet**.

---
<img width="1114" height="894" alt="image" src="https://github.com/user-attachments/assets/527bddf9-a8e6-471b-9143-2db2e6361608" />

## Table of Contents

1. [Prerequisites & Dependency Overview](#1-prerequisites--dependency-overview)
2. [Step 1: Install All Dependencies via WinGet](#step-1-install-all-dependencies-via-winget)
3. [Step 2: Install Nerd Font & Configure Windows Terminal](#step-2-install-nerd-font--configure-windows-terminal)
4. [Step 3: Configure PowerShell 7 Profile (`Microsoft.PowerShell_profile.ps1`)](#step-3-configure-powershell-7-profile-microsoftpowershell_profileps1)
5. [Step 4: Generate Oh My Posh Two-Line Theme (`mytheme.omp.json`)](#step-4-generate-oh-my-posh-two-line-theme-mythemeompjson)
6. [Step 5: Configure Native Neovim (`init.vim`)](#step-5-configure-native-neovim-initvim)
7. [Step 6: Configure OpenSSH & `ssh-agent`](#step-6-configure-openssh--ssh-agent)
8. [Step 7: Configure Global Git Defaults](#step-7-configure-global-git-defaults)
9. [Verification Checklist](#verification-checklist)
10. [Daily Cheat Sheet](#daily-cheat-sheet)

---

## 1. Prerequisites & Dependency Overview

- **OS:** Windows 10 (version 1809+) or Windows 11 with **App Installer (`winget`)** installed.
- **Permissions:** Most steps run in a standard terminal; one step requires an **Administrator** terminal to enable the Windows `ssh-agent` background service.

### Dependency Matrix

| Component | WinGet Package ID | Purpose |
| :--- | :--- | :--- |
| **PowerShell 7** | `Microsoft.PowerShell` | Modern cross-platform shell with `PSReadLine` |
| **Windows Terminal** | `Microsoft.WindowsTerminal` | GPU-accelerated tabbed terminal emulator |
| **Git for Windows** | `Git.Git` | Version control CLI (`git`) |
| **Neovim** | `Neovim.Neovim` | Fast native `vi` / `vim` terminal editor |
| **fzf** | `junegunn.fzf` | Interactive fuzzy finder for history, files, branches, and SSH |
| **Oh My Posh** | `JanDeDobbeleer.OhMyPosh` | Prompt theme engine with Git & Python `.venv` segments |
| **Win32-OpenSSH** | `Microsoft.OpenSSH.Preview` | Latest OpenSSH client & `ssh-agent` |
| **Microsoft Coreutils** | `Microsoft.Coreutils` | Native Windows GNU/UNIX utilities (`grep`, `sed`, `awk`, `head`, `tail`, `touch`, etc.) |
| **ripgrep** | `BurntSushi.ripgrep.MSVC` | Ultra-fast recursive text search (`rg`) |
| **fd** | `sharkdp.fd` | Fast, user-friendly file finder (`fd`) used by `fzf` |
| **PSFzf** *(PowerShell Module)* | `Install-Module PSFzf` | Binds `fzf` to `Ctrl+R` (history), `Ctrl+T` (files), and `Alt+C` (`cd`) |

---

## Step 1: Install All Dependencies via WinGet

Open **Command Prompt** or **PowerShell** and run the commands below to install all core tools and utilities in one pass:

~~~powershell
# 1. Core Shell, Terminal & Git
winget install -e --id Microsoft.PowerShell --source winget
winget install -e --id Microsoft.WindowsTerminal --source winget
winget install -e --id Git.Git --source winget

# 2. Editor, Fuzzy Finder & Prompt Engine
winget install -e --id Neovim.Neovim --source winget
winget install -e --id junegunn.fzf --source winget
winget install -e --id JanDeDobbeleer.OhMyPosh --source winget

# 3. Latest Native OpenSSH Client
winget install -e --id Microsoft.OpenSSH.Preview --source winget

# 4. Native UNIX Coreutils & Fast Search Tools
winget install -e --id Microsoft.Coreutils --source winget
winget install -e --id BurntSushi.ripgrep.MSVC --source winget
winget install -e --id sharkdp.fd --source winget
~~~

### Important: Restart Windows Terminal
Close all open terminal windows and launch **Windows Terminal** (selecting **PowerShell** with the black icon) so your updated system `PATH` loads all newly installed binaries.

### Install the PowerShell `PSFzf` Module
Inside your new **PowerShell 7** tab, install `PSFzf`:

~~~powershell
Install-Module -Name PSFzf -Scope CurrentUser -Force
~~~

*(Optional)* If you also want `Tab` autocompletion for Git subcommands and branch names:

~~~powershell
Install-Module -Name posh-git -Scope CurrentUser -Force
~~~

---

## Step 2: Install Nerd Font & Configure Windows Terminal

### 1. Install a Nerd Font
Run this command in PowerShell 7 to install **MesloLGM Nerd Font** (so Git, folder, and Python icons render cleanly without `?` placeholders):

~~~powershell
oh-my-posh font install MesloLGM
~~~

### 2. Configure Windows Terminal Settings (`settings.json`)
1. Open **Windows Terminal** and press `Ctrl + ,` to open **Settings**.
2. **Startup Tab:**
   - Set **Default profile** to **PowerShell** (`pwsh.exe`).
   - Set **Default terminal application** to **Windows Terminal**.
   - Click **Save**.
3. **Profiles -> PowerShell -> Appearance:**
   - Set **Font face** to **MesloLGM Nerd Font**.
   - Click **Save**.
4. **Interaction Tab:**
   - Enable **Automatically copy selection to clipboard** (gives Linux-style highlight-to-copy and right-click-to-paste).
   - Click **Save**.
5. **Unbind `Ctrl+V` so Visual Block Mode works in `vi`:**
   Click **Open JSON file** (bottom-left of Settings) and add these rules inside the `"actions"` array so `Ctrl+V` passes directly to Neovim while `Ctrl+Shift+V` handles pasting:

~~~json
{
    "command": "unbound",
    "keys": "ctrl+v"
},
{
    "command": "paste",
    "keys": "ctrl+shift+v"
}
~~~

---

## Step 3: Configure PowerShell 7 Profile (`Microsoft.PowerShell_profile.ps1`)

Create and open your PowerShell profile:

~~~powershell
if (!(Test-Path -Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }
notepad $PROFILE
~~~

Paste the complete profile below, save (`Ctrl + S`), and close Notepad:

~~~powershell
# ==============================================================================
# Bash-Like PowerShell 7 Profile
# Location: $HOME\Documents\PowerShell\Microsoft.PowerShell_profile.ps1
# ==============================================================================

# --- 1. History & Bash/Emacs Keybindings ---
Set-PSReadLineOption -HistorySaveStyle SaveIncrementally
$MaximumHistoryCount = 10000
Set-PSReadLineOption -MaximumHistoryCount 10000

# Enable Bash/Emacs shortcuts (Ctrl+A, Ctrl+E, Ctrl+K, Ctrl+U, Ctrl+R, etc.)
Set-PSReadLineOption -EditMode Emacs

# Show history predictions (press F2 anytime to toggle ListView / InlineView)
Set-PSReadLineOption -PredictionSource History -PredictionViewStyle ListView

# Make Tab completion behave like Bash (show all matches instead of cycling)
Set-PSReadLineKeyHandler -Key Tab -Function Complete

# --- 2. Native Editors & General Utilities ---
if (Get-Command nvim -ErrorAction SilentlyContinue) {
    Set-Alias -Name vi -Value nvim
    Set-Alias -Name vim -Value nvim
}

function ll { Get-ChildItem -Force }
function la { Get-ChildItem -Force }
function which ($name) { (Get-Command $name -ErrorAction SilentlyContinue).Source }

function reload {
    if (Test-Path $PROFILE.CurrentUserAllHosts) { . $PROFILE.CurrentUserAllHosts }
    if (Test-Path $PROFILE) { . $PROFILE }
    Write-Host "Profile reloaded!" -ForegroundColor Green
}

# --- 3. PSFzf Integration (Ctrl+R History & Ctrl+T File Finder) ---
if (Get-Module -ListAvailable -Name PSFzf) {
    Import-Module PSFzf
    Set-PsFzfOption -PSReadlineChordProvider 'Ctrl+t' -PSReadlineChordReverseHistory 'Ctrl+r'
}

# --- 4. SSH Host Autocomplete & Fuzzy Picker ---
Register-ArgumentCompleter -CommandName ssh, scp, sftp -Native -ScriptBlock {
    param($wordToComplete, $commandAst, $cursorPosition)
    $hosts = @()
    if (Test-Path "$HOME\.ssh\config") {
        $hosts += Get-Content "$HOME\.ssh\config" |
            Select-String -Pattern '^\s*Host\s+(.+)$' |
            ForEach-Object { $_.Matches.Groups[1].Value -split '\s+' } |
            Where-Object { $_ -notmatch '[*?]' }
    }
    if (Test-Path "$HOME\.ssh\known_hosts") {
        $hosts += Get-Content "$HOME\.ssh\known_hosts" |
            ForEach-Object { ($_ -split '\s+')[0] -split ',' } |
            ForEach-Object { $_ -replace '^\[(.+)\]:\d+$', '$1' }
    }
    $hosts | Sort-Object -Unique | Where-Object { $_ -like "$wordToComplete*" } | ForEach-Object {
        [System.Management.Automation.CompletionResult]::new($_, $_, 'ParameterValue', $_)
    }
}

function sshh {
    $hostChoice = Get-Content "$HOME\.ssh\config" -ErrorAction SilentlyContinue |
        Select-String -Pattern '^\s*Host\s+(.+)$' |
        ForEach-Object { $_.Matches.Groups[1].Value -split '\s+' } |
        Where-Object { $_ -notmatch '[*?]' } |
        Sort-Object -Unique | fzf --prompt="SSH Host > "
    if ($hostChoice) { ssh $hostChoice }
}

# --- 5. Git Shortcuts (Oh My Zsh Style) ---
if (Get-Module -ListAvailable -Name posh-git) {
    Import-Module posh-git
}

function gs   { git status -sb @args }
function ga   { git add @args }
function gaa  { git add --all @args }
function gc   { git commit -v @args }
function gcm  { git commit -m @args }
function gco  { git checkout @args }
function gcb  { git checkout -b @args }
function gd   { git diff @args }
function gds  { git diff --staged @args }
function gp   { git push @args }
function gpl  { git pull @args }
function gl   { git log --oneline --graph --decorate -n 20 @args }
function gst  { git stash @args }
function gstp { git stash pop @args }

function gbr {
    $branch = git branch --all --format="%(refname:short)" |
        ForEach-Object { $_ -replace '^origin/', '' } |
        Sort-Object -Unique |
        fzf --prompt="Git Branch > "
    if ($branch) { git checkout $branch }
}

# --- 6. Oh My Posh Two-Line Prompt ---
if (Test-Path "$HOME\mytheme.omp.json") {
    oh-my-posh init pwsh --config "$HOME\mytheme.omp.json" | Invoke-Expression
