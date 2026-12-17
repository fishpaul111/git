# Base Git Configuration
Include `base.gitconfig` at the top of your default `.gitconfig`.

```
[include]
  path = ~/.config/git/base.gitconfig
```

Make sure to use the absolute path to where this repo is cloned.
Add further configurations or override the existing configurations below the include.

## Recommendations
Install [git-delta](https://dandavison.github.io/delta/installation.html) to use the delta
settings in `base.gitconfig`. If delta is unavailable, Git falls back to `less` and
interactive diffs.

On Ubuntu/WSL (x86-64), install the official release:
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
