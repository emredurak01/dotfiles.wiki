In this setup, [Yazi](https://github.com/sxyazi/yazi) is used as the default file manager and can be launched with the alias: `y`. The configuration is located in `~/.config/yazi/`

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0ad83164-b2b0-4a70-9787-f3bc53471e03" />


---

# Custom Keybindings

| Key         | Action                            | Description           |
|-------------|-----------------------------------|-----------------------|
| `!`         | Launch shell in current dir       | Open terminal session |
| `Ctrl + n`  | Start drag-and-drop with `dragon` | Drag selected file    |

---

# Openers

File types are opened using custom commands based on MIME type. These are defined in the `[opener]` section.

## Default Openers

| Type      | Command                      | Description      |
|-----------|------------------------------|------------------|
| `edit`    | `$EDITOR` (default: `nvim`)  | Edit in terminal |
| `pdf`     | `zen-browser`                | Open PDFs        |
| `image`   | `feh`                        | View images      |
| `video`   | `vlc`                        | Play videos      |

---

# MIME Rules

The `[open.prepend_rules]` section maps file types to openers:

| MIME Type           | Used Openers         |
|---------------------|----------------------|
| `application/pdf`   | `pdf`, `reveal`      |
| `image/*`           | `image`              |
| `video/*`           | `video`              |

You can expand these rules or override them with your own opener groups in the same config.