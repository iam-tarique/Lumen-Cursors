# Lumen Cursors

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20%7C%20Linux-0078D4)
![Display](https://img.shields.io/badge/display-Wayland%20%7C%20X11-512BD4)
![Cursors](https://img.shields.io/badge/cursors-17%20Roles%20%7C%20141%20Targets-2ea043)
![License](https://img.shields.io/badge/license-LGPL--3.0-orange)

**Cross-platform light cursor pack** with animated spinners and multi-DPI scaling (`24px`–`96px`) for **Windows 10/11** and **Linux (Wayland & X11)**.

![Lumen Cursors preview](assets/preview.png)

## Contents

- [Features](#features)
- [Install](#install)
- [Repository Layout](#repository-layout)
- [Included Cursors](#included-cursors)
- [Uninstall](#uninstall)
- [Credits and License](#credits-and-license)

---

## Features

- **Self-contained folders:** Windows assets are in `Lumen-Windows/`; Linux Xcursor binaries and aliases are in `Lumen-Linux/`.
- **Full role coverage:** All 17 Windows pointer roles and 141 Linux/Wayland cursor targets covering standard X11, FreeDesktop, and CSS names.
- **Smooth spinners:** Animated *Working in Background* (37 frames) and *Busy* (36 frames) cursors at 33 ms per frame.
- **Multi-DPI scaling:** Crisp rendering from `24px` up to `96px` for high-DPI and fractional-scaled displays.

---

## Install

### Linux (Wayland / X11)

Run the installer script to copy the theme to `~/.local/share/icons/Lumen` and `~/.icons/Lumen` and apply it:

```bash
git clone https://github.com/iam-tarique/Lumen-Cursors.git
cd Lumen-Cursors
bash Lumen-Linux/install.sh
```

<details>
<summary><b>Manual install &amp; compositor / desktop setup</b></summary>

Copy files manually (user or system-wide):
```bash
mkdir -p ~/.local/share/icons/Lumen
cp -r Lumen-Linux/* ~/.local/share/icons/Lumen/

# Optional system-wide install:
# sudo mkdir -p /usr/share/icons/Lumen && sudo cp -r Lumen-Linux/* /usr/share/icons/Lumen/
```

- **Hyprland:** Set `XCURSOR_THEME`, `XCURSOR_SIZE`, `HYPRCURSOR_THEME`, and `HYPRCURSOR_SIZE` to `Lumen` / `24` in `~/.config/hypr/hyprland.conf`, or run `hyprctl setcursor Lumen 24`.
- **GNOME:** Run `gsettings set org.gnome.desktop.interface cursor-theme 'Lumen'` or pick **Lumen** in GNOME Tweaks.
- **KDE Plasma:** Choose **Lumen** under **System Settings -> Colors & Themes -> Cursors** and apply.
- **XFCE / Cinnamon / MATE:** Select **Lumen** in your Mouse / Cursor settings.
- **X11 (`~/.Xresources`):** Add `Xcursor.theme: Lumen` and `Xcursor.size: 24`, then run `xrdb -merge ~/.Xresources`.

</details>

---

### Windows 10 & 11

1. Open **`Lumen-Windows`**, right-click **`Install.inf`**, and choose **Install** *(click **Show more options** first on Windows 11 if needed)*.
2. Open **Settings -> Bluetooth & devices -> Mouse -> Additional mouse settings**.
3. Under the **Pointers** tab, pick **Lumen** from **Scheme** and click **Apply**.

---

## Repository Layout

```text
Lumen-Cursors/
├── Lumen-Windows/        # Windows 10/11 cursors, Install.inf, and Uninstall.cmd
├── Lumen-Linux/          # Linux/Wayland/X11 cursors (index.theme, cursors/, install/uninstall.sh)
├── assets/               # Preview assets
│   └── preview.png
├── LICENSE
└── README.md
```

---

## Included Cursors

<details>
<summary><b>17 Windows roles &amp; 141 Linux / Wayland targets</b></summary>

| Role | Windows (`Lumen-Windows/`) | Linux / Wayland (`Lumen-Linux/`) |
| :--- | :--- | :--- |
| **Normal Select** | `arrow.cur` | `default`, `left_ptr`, `arrow`, `top_left_arrow`, `right_ptr` |
| **Link Select** | `link.cur` | `pointer`, `pointing_hand`, `hand`, `hand1`, `hand2`, `openhand` |
| **Working in Background** | `working.ani` | `progress`, `half-busy`, `left_ptr_watch` |
| **Busy** | `busy.ani` | `wait`, `watch` |
| **Text Select** | `beam.cur` | `text`, `ibeam`, `xterm`, `vertical-text` |
| **Help Select** | `help.cur` | `help`, `left_ptr_help`, `question_arrow`, `whats_this` |
| **Precision Select** | `precision.cur` | `crosshair`, `cross`, `tcross`, `cell`, `plus` |
| **Unavailable** | `unavailable.cur` | `not-allowed`, `circle`, `crossed_circle`, `forbidden`, `no-drop` |
| **Move / Pan** | `move.cur` | `move`, `fleur`, `size_all`, `all-scroll`, `grabbing`, `closedhand` |
| **Vertical Resize** | `vert.cur` | `ns-resize`, `n-resize`, `s-resize`, `size_ver`, `v_double_arrow` |
| **Horizontal Resize** | `horz.cur` | `ew-resize`, `e-resize`, `w-resize`, `size_hor`, `h_double_arrow` |
| **Diagonal Resize 1** | `dgn1.cur` | `nwse-resize`, `nw-resize`, `se-resize`, `size_fdiag` |
| **Diagonal Resize 2** | `dgn2.cur` | `nesw-resize`, `ne-resize`, `sw-resize`, `size_bdiag` |
| **Alternate Select** | `alternate.cur` | `up-arrow`, `up_arrow`, `sb_up_arrow` |
| **Handwriting** | `handwriting.cur` | `pencil`, `draft`, `pen` |
| **Person Select** | `person.cur` | `person`, `user` |
| **Location Select** | `pin.cur` | `pin`, `location`, `target` |

</details>

---

## Uninstall

### 🐧 Linux (Wayland / X11)

Run the uninstall script:
```bash
bash Lumen-Linux/uninstall.sh
```
Or delete the installed folder manually:
```bash
rm -rf ~/.local/share/icons/Lumen ~/.icons/Lumen
```

### 🪟 Windows 10 & 11

#### Option 1: Automated 1-Click Uninstaller (Recommended)
1. Open the `Lumen-Windows` folder.
2. Right-click **`Uninstall.cmd`** and select **Run as administrator**.  
   *(The script deletes the registry scheme and removes the installed files from `C:\Windows\Cursors\Lumen_Cursors`)*.

#### Option 2: Manual Removal
1. Open **Additional mouse settings** → **Pointers** tab.
2. Select **Windows Default** from the drop-down menu and click **Apply**.
3. Select **Lumen** in the drop-down and click **Delete**.
4. Delete the folder `C:\Windows\Cursors\Lumen_Cursors`.

---

## Credits and License

Derived in part from [Capitaine Cursors](https://github.com/keeferrourke/capitaine-cursors) by Keefer Rourke, licensed under LGPL-3.0. All rights to original artwork remain with their respective authors.

Licensed under the [GNU Lesser General Public License v3.0](LICENSE).