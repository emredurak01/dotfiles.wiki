# Rofi

This setup uses [Rofi](https://github.com/davatorium/rofi) as a unified interface for several tasks: launching apps, switching windows, controlling system power, adjusting redshift, managing Bluetooth/WiFi, using a calculator, and switching keyboard layouts.

Rofi is launched with different modes through keybindings. Screenshots are provided below for each.

---

## Application Launcher

- **Keybinding**: `$mod+d`
- **Description**: Opens a launcher for installed desktop applications.

<img width="484" height="342" alt="image" src="https://github.com/user-attachments/assets/b2b58b9f-3352-4940-a267-1cc242854330" />


Custom `hide_desktop.sh` script inside `~/.config/i3` makes it possible to toggle on and off the desktop entries that are shown on rofi.

<img width="461" height="252" alt="image" src="https://github.com/user-attachments/assets/3553206a-3cb1-485e-9a13-d6f552f0a935" />


---

## Window Switcher

- **Keybinding**: `$mod+w`
- **Description**: Lists currently open windows to switch between them.

<img width="485" height="125" alt="image" src="https://github.com/user-attachments/assets/786e2c7d-8325-463c-856f-d5879639b192" />

---

## Power Menu

- **Keybinding**: `$mod+p`
- **Description**: Shutdown, reboot, suspend, and logout options.

<img width="484" height="231" alt="image" src="https://github.com/user-attachments/assets/4c65a3e8-1cd1-4dc1-a98b-c0f640e8bc51" />


---

## Redshift Toggle

- **Keybinding**: `$mod+m`
- **Description**: Toggles redshift (blue light filter) on or off.

<img width="487" height="234" alt="image" src="https://github.com/user-attachments/assets/63856681-b98b-41b9-bd0e-47aa4f4c6eeb" />


---

## Calculator

- **Keybinding**: `$mod+c`
- **Description**: Perform quick calculations

<img width="488" height="234" alt="image" src="https://github.com/user-attachments/assets/da03d68d-962b-4020-a35d-6cba20217225" />

---

## Network menu

- **Keybinding**: `$mod+n`
- **Description**: Show and connect to networks

<img width="492" height="198" alt="image" src="https://github.com/user-attachments/assets/488cd908-5405-4700-9e21-cb48a9a1ecca" />

---

## Bluetooth menu

- **Keybinding**: `$mod+n`
- **Description**: Show and connect to bluetooth devices

<img width="489" height="126" alt="image" src="https://github.com/user-attachments/assets/dbe5f6a6-89dd-4ea0-b2bf-1618fe6679eb" />


---

## Language switcher

- **Keybinding**: `$mod+l`
- **Description**: Switch keyboard layouts quickly

<img width="487" height="164" alt="image" src="https://github.com/user-attachments/assets/dac5bd65-62a4-40fd-9f00-c08e4aac7919" />

Layouts defined in `layouts.txt` inside `~/.config/i3/layouts.txt` with the format:

language,code\
English,us\
Turkish,tr\
German,de

For all layout options: `man xkeyboard-config`