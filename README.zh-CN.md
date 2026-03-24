# hezzz 的 dotfiles

这是我个人使用的 dotfiles 仓库，主要服务于 macOS 和日常开发环境配置。

这个仓库 fork 自 [thoughtbot/dotfiles](https://github.com/thoughtbot/dotfiles)。我保留了上游的整体结构，再在此基础上加入自己的 shell、Git、Vim、tmux 和本地工作流配置。

语言版本：[English](README.md)

当前分支是面向 macOS 的版本。如果你想直接使用这里的配置，请克隆 `mac` 分支。

## 运行环境

- macOS
- 登录 shell 使用 `zsh`
- [Homebrew](https://brew.sh/)
- [rcm](https://github.com/thoughtbot/rcm)

如果还没有把 `zsh` 设为登录 shell，可以先执行：

```bash
chsh -s "$(which zsh)"
```

## 安装

先克隆 macOS 分支：

```bash
git clone -b mac git@github.com:HeZ2z/dotfiles.git ~/dotfiles
```

安装 `rcm`：

```bash
brew install rcm
```

安装 dotfiles：

```bash
env RCRC="$HOME/dotfiles/rcrc" rcup
```

首次执行后，`rcup` 会把仓库里的 `rcrc` 链接到 `~/.rcrc`，后续通常只需要执行：

```bash
rcup
```

仓库内自带的 `rcrc` 会排除 Markdown、`LICENSE` 和 `CODEOWNERS` 这些不需要软链接到家目录的文件，并优先使用 `~/dotfiles-local` 里的个人覆盖配置。

## 更新

拉取这个 fork 的最新内容后，重新执行一次 `rcup`：

```bash
git -C ~/dotfiles pull --ff-only origin mac
rcup
```

如果你也保留了上游远程，可以顺手同步上游变化：

```bash
git -C ~/dotfiles fetch upstream
```

## 本地覆盖配置

建议把机器相关、敏感或不想提交到仓库的配置放到 `~/dotfiles-local`：

```bash
mkdir -p ~/dotfiles-local
```

常见的覆盖文件包括：

- `~/dotfiles-local/aliases.local`
- `~/dotfiles-local/gitconfig.local`
- `~/dotfiles-local/git_template.local/*`
- `~/dotfiles-local/psqlrc.local`
- `~/dotfiles-local/tmux.conf.local`
- `~/dotfiles-local/vimrc.local`
- `~/dotfiles-local/vimrc.bundles.local`
- `~/dotfiles-local/zshrc.local`
- `~/dotfiles-local/zsh/configs/*`

`~/dotfiles-local/aliases.local` 示例：

```bash
alias todo='$EDITOR ~/.todo'
```

`~/dotfiles-local/gitconfig.local` 示例：

```gitconfig
[user]
  name = hezzz
  email = you@example.com
```

## 仓库内容

- 提供 `zsh` 基础配置，并支持通过 `~/.zsh/configs` 分层加载自定义脚本
- 提供 Git 默认配置、模板目录、hooks 和常用别名支持
- 提供基于 `vim-plug` 的 Vim 配置
- 提供适合终端开发的 tmux 默认配置
- 包含我日常使用的 Ruby 与 Rails 辅助配置

## 上游来源

上游仓库是 [thoughtbot/dotfiles](https://github.com/thoughtbot/dotfiles)。这个 fork 延续了它的基础能力，但内容以我自己的开发环境和习惯为准。

## 许可证

本仓库沿用 [MIT License](LICENSE)。原始项目的版权归 thoughtbot 所有。
