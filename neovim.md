This setup uses [Neovim](https://neovim.io) as the primary coding editor, built on top of the [NvChad](https://nvchad.com) configuration framework. NvChad provides a fast, modular, and highly extensible Neovim setup with sensible defaults and a modern UI. Configuration in `~/.config/nvim`

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/14b02b46-086b-4a80-9088-03c85c0455ee" />

---

# LSP Support

LSPs are installed via a script included in this dotfiles setup. The following language servers are installed automatically:

| Language        | LSP Server  |
|-----------------|-------------|
| HTML            | `html`      |
| CSS             | `cssls`     |
| C/C++           | `clangd`    |
| TypeScript/JS   | `tsserver`  |
| Python          | `pyright`   |
| Java            | `jdtls`     |
| Bash            | `bashls`    |

After running the install script, each server should be automatically attached when editing relevant file types. Formatting, linting, and diagnostics are integrated out of the box.

---

# Plugins

This setup includes [folke/flash.nvim](https://github.com/folke/flash.nvim)

- **Keybinding**: Press `s` in normal mode to activate Flash motion
- **Use**: Type a character pattern to jump directly to that location

---

# Usage

Once Neovim is installed and launched, the environment is ready for coding. To install/update plugins or LSPs, follow standard NvChad workflows (`:NvChadUpdate`, `:Mason`, etc).

---

# For More Customization

Refer to the official [NvChad documentation](https://nvchad.com/docs) for detailed instructions on:

- Adding custom plugins
- Modifying keybindings
- Overriding default configuration
- Theme customization
- Lua-based user configurations
