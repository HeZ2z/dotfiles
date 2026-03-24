# hezzz dotfiles

Personal dotfiles for Ubuntu and day-to-day development.

This repository is my fork of [thoughtbot/dotfiles](https://github.com/thoughtbot/dotfiles). I keep the upstream structure, then adapt it for my own Linux shell, Git, Vim, tmux, and local workflow preferences.

Languages: [中文](README.zh-CN.md)

This branch is the Ubuntu-focused version of the repository. Clone the `ubuntu` branch if you want the setup described here.

## Requirements

- Ubuntu
- `zsh` as the login shell
- `git`
- [rcm](https://github.com/thoughtbot/rcm)
- Optional: Homebrew on Linux if you want `brew`-managed tooling

Install the base packages you will usually need:

```bash
sudo apt update
sudo apt install -y git zsh curl
```

Set `zsh` as your login shell if needed:

```bash
chsh -s "$(which zsh)"
```

## Install

Clone the Ubuntu branch:

```bash
git clone -b ubuntu git@github.com:HeZ2z/dotfiles.git ~/dotfiles
```

Install `rcm` using one of these methods.

Preferred on modern Ubuntu:

```bash
sudo apt update
sudo apt install -y rcm
```

If you already use Homebrew on Linux:

```bash
brew install rcm
```

If you prefer building from source:

```bash
curl -LO https://thoughtbot.github.io/rcm/dist/rcm-1.3.4.tar.gz
tar -xvf rcm-1.3.4.tar.gz
cd rcm-1.3.4
./configure
make
sudo make install
```

Install the dotfiles:

```bash
env RCRC="$HOME/dotfiles/rcrc" rcup
```

After the first run, `rcup` will symlink this repo's `rcrc` to `~/.rcrc`, so future runs can use:

```bash
rcup
```

`rcup` creates symlinks for the files in this repository. The included `rcrc` excludes repository documentation and gives precedence to files in `~/dotfiles-local`.

## Update

Pull the latest changes from this branch and relink:

```bash
git -C ~/dotfiles pull --ff-only origin ubuntu
rcup
```

If you also track upstream:

```bash
git -C ~/dotfiles fetch upstream
```

## Local Overrides

Keep machine-specific or private changes in `~/dotfiles-local`:

```bash
mkdir -p ~/dotfiles-local
```

Common override files:

- `~/dotfiles-local/aliases.local`
- `~/dotfiles-local/gitconfig.local`
- `~/dotfiles-local/git_template.local/*`
- `~/dotfiles-local/psqlrc.local`
- `~/dotfiles-local/tmux.conf.local`
- `~/dotfiles-local/vimrc.local`
- `~/dotfiles-local/vimrc.bundles.local`
- `~/dotfiles-local/zshrc.local`
- `~/dotfiles-local/zsh/configs/*`

Example `~/dotfiles-local/aliases.local`:

```bash
alias todo='$EDITOR ~/.todo'
```

Example `~/dotfiles-local/gitconfig.local`:

```gitconfig
[user]
  name = hezzz
  email = you@example.com
```

## Ubuntu Notes

- `zprofile` auto-detects `brew` if it is already on `PATH`
- Linuxbrew locations under `$HOME/.linuxbrew` and `/home/linuxbrew/.linuxbrew` are supported
- `zshrc` does not depend on the macOS-only `/opt/homebrew` path

## What's Included

- `zsh` setup with support for layered config in `~/.zsh/configs`
- Git defaults, hooks, aliases, and template support
- Vim config with plugin management through `vim-plug`
- tmux defaults for a cleaner terminal workflow
- Rails and Ruby helpers used in my development setup

## Upstream

The upstream repository is [thoughtbot/dotfiles](https://github.com/thoughtbot/dotfiles). This fork keeps their foundation and adapts it for my own environment.

## License

This project is distributed under the terms of the [MIT License](LICENSE). Copyright for the original project remains with thoughtbot.
