# i3wm

This setup uses [i3](https://i3wm.org) for efficient workspace navigation. Most keybindings left default to make it easier to get used to, with a few rofi menu addition.

Most customizations are bound to the **Mod** key, which is set to `Mod4` (usually the Super/Windows key).

---

## Keybindings

| Key Combination            | Action                                   |
|----------------------------|------------------------------------------|
| `$mod+Return`              | Launch terminal (kitty)                  |
| `$mod+d`                   | Open application launcher (rofi)        |
| `$mod+w`                   | Window switcher (rofi)                   |
| `$mod+q`                   | Close focused window                     |
| `$mod+f`                   | Toggle fullscreen                        |
| `$mod+h`                   | Split container horizontally             |
| `$mod+v`                   | Split container vertically               |
| `$mod+t`                   | Set layout to tabbed                     |
| `$mod+e`                   | Toggle split layout                      |
| `$mod+space`               | Toggle floating                          |
| `$mod+Shift+space`         | Focus floating/tiling toggle             |
| `$mod+a`                   | Focus parent container                   |
| `$mod+Tab`                 | Focus next tab                           |
| `$mod+Shift+Tab`           | Focus previous tab                       |
| `$mod+[1–0]`               | Switch to workspace 1–10                 |
| `$mod+Shift+[1–0]`         | Move window to workspace 1–10           |
| `$mod+Left/Down/Up/Right`  | Change window focus                      |
| `$mod+Shift+Left/Down/Up/Right` | Move window                         |
| `$mod+m`                   | Rofi Redshift toggle                     |
| `$mod+n`                   | WiFi menu (iwmenu + rofi)               |
| `$mod+p`                   | Power menu (rofi)                        |
| `$mod+c`                   | Calculator (rofi)                        |
| `$mod+b`                   | Bluetooth menu (bzmenu + rofi)          |
| `$mod+l`                   | Keyboard layout switcher                |
| `$mod+s`                   | Screenshot (flameshot gui)              |
| `XF86AudioRaiseVolume`     | Increase volume (pamixer)               |
| `XF86AudioLowerVolume`     | Decrease volume (pamixer)               |
| `XF86AudioMute`            | Toggle audio mute                       |
| `XF86AudioMicMute`         | Toggle mic mute                         |
| `XF86MonBrightnessUp`      | Increase brightness                     |
| `XF86MonBrightnessDown`    | Decrease brightness                     |
| `$mod+Shift+c`             | Reload i3 config                         |
| `$mod+Shift+r`             | Restart i3                               |
| `$mod+Shift+e`             | Exit i3 (confirmation dialog)           |
| `$mod+r`                   | Enter resize mode                       |

### Resize Mode

Once in resize mode (`$mod+r`), use these keys to resize the focused window:

| Key              | Action                            |
|------------------|-----------------------------------|
| `j` / `Left`     | Shrink width                      |
| `k` / `Down`     | Grow height                       |
| `l` / `Up`       | Shrink height                     |
| `h` / `Right`    | Grow width                        |
| `Return` / `Esc` | Exit resize mode                  |

---

This configuration also includes wallpaper restore via `nitrogen`, custom keyboard repeat rate and custom screen setup with `xrandr`.See other wiki pages for more on how those menus work.

## Screen resolution/configuration

Screen resolution set via `~/.screenlayout/display_setup.sh`. If resolution does not set automatically after the setup, or your monitor has different resolution than `1920x1080`, please use `ARandR` utilty and overwrite the `display_setup.sh` with your own configuration. i3wm will start to use that configuration on startup.

<img width="957" height="366" alt="arandr" src="https://github.com/user-attachments/assets/6fc65df5-4418-40c0-891e-9478460a691e" />




