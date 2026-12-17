# Base Git Configuration
Include `base.gitconfig` at the top of your default `.gitconfig`.

```
[include]
  path = ~/.config/git/base.gitconfig
```

Make sure to use the absolute path to where this repo is cloned.
Add further configurations or override the existing configurations below the include.

## Recommendations
Use with `delta` to take advantage of the existing configurations in `base.gitconfig`

```bash
sudo apt install delta
```

