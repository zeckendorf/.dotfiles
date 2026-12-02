# zeckendorf’s dotfiles
adapted from [jenrzzz](https://github.com/jenrzzz/dotfiles)

## Installation
### Using Git and the bootstrap script

Clone this repo to ~/.dotfiles, then run bootstrap.sh to symlink everything to that directory.

### Sensible OS X defaults

Though I prefer not to, when setting up a new Mac, you may want to set some sensible OS X defaults:

```bash
./.osx
```

### Install Homebrew formulae

When setting up a new Mac, you may want to install some common Homebrew formulae (after installing Homebrew, of course):

```bash
./.brew
```

### Caveats
- ```.tmux.conf``` expects [reattach-to-user-namespace](https://github.com/ChrisJohnsen/tmux-MacOSX-pasteboard) to be on your PATH.
- Run ```:BundleInstall``` to install bundles in vim
- [Install powerline](https://powerline.readthedocs.org/en/latest/installation/osx.html#installation-osx)
- Reinstall vim with clipboard support with ```brew install vim --enable-clipboard```
- .sshrc file requires [sshrc](https://github.com/Russell91/sshrc)
- `ssh/AGENTS.md` is linked to `~/.ssh/AGENTS.md`: which SSH key is for Ceres work (default `id_ed25519`, GitHub `ceres-sam`) and which for personal use (`id_ed25519_civ`, GitHub `zeckendorf`)
