# Base Git Configuration

Download examples assume x86-64 (Intel/AMD) Linux or WSL. On ARM64, use the corresponding release
files and checksums. Commands that install packages by name or build from source stay the same.

Include `base.gitconfig` at the top of your default `.gitconfig`.

```
[include]
  path = ~/.config/git/base.gitconfig
```

Make sure to use the absolute path to where this repo is cloned.
Add further configurations or override the existing configurations below the include.

## Recommendations
### Git Delta
Install [git-delta](https://dandavison.github.io/delta/installation.html) to use the delta
settings in `base.gitconfig`. If delta is unavailable, Git falls back to `less` and
interactive diffs.

On Debian/Ubuntu or WSL, install the official release:
```bash
curl -fLO https://github.com/dandavison/delta/releases/download/0.24.0/git-delta_0.24.0_amd64.deb
sudo apt install ./git-delta_0.24.0_amd64.deb
delta --version
```

On Windows, install delta separately for Git for Windows:
```powershell
winget install dandavison.delta
delta --version
```

### Optional Zsh Git pickers
It is recommended to use fuzzy search widgets to make git cli even better.
See the [Zsh README](https://github.com/fishpaul111/zsh#optional-fuzzy-git-pickers)
for setup and shortcuts.
