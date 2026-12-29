# ClaymeCall's NixOS configs

This repo holds all of my config files for the various NixOS machines I use.

---

## Main characteristics

### Multi-hosts

I have multiple configs, from physical machine to VMs to WSL envs.

### CLI & keyboard centric

I'm a VIM & CLI enthousiast so my whole workflow and config reflect that.

### Incremental

I'm learned from scratch coming from Linux Mint, so I tackled aspects of the
config one by one, with many in-between imperfect step.

~~### Modular~~ **WIP**

## Software choices

## 📓 Components

|                             |              NixOS + Sway               |
| --------------------------- | :-------------------------------------: |
| **Window Manager**          |              [Sway][Sway]               |
| **Bar**                     |            [Waybar][Waybar]             |
| **Application Launcher**    |              [rofi][rofi]               |
| **Notification Daemon**     |            [swaync][swaync]             |
| **Terminal Emulator**       |           [Ghostty][Ghostty]            |
| **Shell**                   |               [zsh][zsh]                |
| **Text Editor**             |            [Neovim][Neovim]             |
| **network management tool** |                                         |
| **System resource monitor** |            [Btop++][Btop++]             |
| **File Manager**            |       [nemo][nemo] + [yazi][yazi]       |
| **Fonts**                   |    [JetBrains Mono][JetBrains Mono]     |
| **Color Scheme**            |  [Catppuccin-Mocha][Catppuccin-Mocha]   |
| **GTK theme**               | [Colloid gtk theme][Colloid gtk theme]  |
| **Cursor**                  | [Bibata-Modern-Ice][Bibata-Modern-Ice]  |
| **Icons**                   |      [Papirus-Dark][Papirus-Dark]       |
| **Lockscreen**              |           [Waylock][Waylock]            |
| **Image Viewer**            |               [imv][imv]                |
| **Media Player**            |               [vlc][vlc]                |
| **Music Player**            |         [audacious][audacious]          |
| **Screenshot Software**     |         [grimblast][grimblast]          |
| **Screen Recording**        | [wf-recorder][wf-recorder] + [OBS][OBS] |
| **Clipboard**               |   [wl-clip-persist][wl-clip-persist]    |
| **Color Picker**            |        [hyprpicker][hyprpicker]         |

## AI Usage Disclosure

AI assistance on this project was marginal: mostly documentation and learning. The implementation was written and maintained manually — NixOS configs being niche, AI tools were largely unhelpful early on, and help came mainly from forums and Discord. The dendritic refactor was done entirely without AI; afterwards AI was used only marginally for maintenance.

