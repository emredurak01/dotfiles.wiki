# Zsh

This configuration uses [Zsh](https://www.zsh.org) with [Oh My Zsh](https://ohmyz.sh) and several plugins to enhance usability in `~/.zshrc`. The theme is [Powerlevel10k](https://github.com/romkatv/powerlevel10k).

---

## Features

- **Theme**: `powerlevel10k` with prompt configuration in `~/.p10k.zsh`
- **Plugin manager**: Oh My Zsh
- **History**: Shared, deduplicated, persistent history with `Ctrl+R`
- **Completions**: Case-insensitive, hyphen-insensitive
- **Autosuggestions**: Inline suggestion as you type
- **Fuzzy Completion**: With fzf-tab integration
- **Preview**: Directory previews in `cd` completions
- **Aliases**: Replacements for common commands like `ls`, `cat`, `cd`, `vim`

---

## Plugins

The following plugins are enabled:

- [`git`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/git) – Git aliases and helpers  
- [`zsh-syntax-highlighting`](https://github.com/zsh-users/zsh-syntax-highlighting) – Command syntax highlighting  
- [`zsh-autosuggestions`](https://github.com/zsh-users/zsh-autosuggestions) – Suggests previous commands as you type  
- [`fzf-tab`](https://github.com/Aloxaf/fzf-tab) – Adds fzf-powered completion to Zsh tab completion  
- [`zsh-autopair`](https://github.com/hlissner/zsh-autopair) – Auto-pairs brackets and quotes

---

## Aliases

| Alias  | Expands To                       |
|--------|----------------------------------|
| `ls`   | `eza --color --icons -G`         |
| `cat`  | `bat`                            |
| `vim`  | `nvim`                           |
| `nv`   | `nvim`                           |
| `y`    | `yazi`                           |
| `f`    | `fuck` (alias from `thefuck`)    |

---

## Tools Integrated

| Tool       | Description                                             |
|------------|---------------------------------------------------------|
| [`fzf`](https://github.com/junegunn/fzf)           | Fuzzy file and history search with completion integration |
| [`zoxide`](https://github.com/ajeetdsouza/zoxide)   | Smarter `cd` command with learning from usage patterns    |
| [`bat`](https://github.com/sharkdp/bat)             | Syntax-highlighted replacement for `cat`                  |
| [`eza`](https://github.com/eza-community/eza)       | Modern replacement for `ls` with icons and colors         |
| [`thefuck`](https://github.com/nvbn/thefuck)        | Corrects mistyped commands with `fuck` or `f`             |
| [`pfetch`](https://github.com/dylanaraps/pfetch)    | System info tool displayed at shell startup               |
