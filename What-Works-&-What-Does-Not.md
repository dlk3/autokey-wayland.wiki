Wayland is designed to close the X11 security holes that allowed one application to spy on another through the desktop.  Since AutoKey depended on these security holes to do what it does, there are some limitations under Wayland.  These limitaions only apply under Wayland, however.  On X11 desktops, this version of AutoKey continues to work as it always has.

## What Works Under Wayland

* Phrases
* Abbreviations
* Hotkeys
* Scripts
  * Some API methods are not supported or have limitations.  See [this table](https://github.com/dlk3/autokey-wayland/wiki/Wayland%E2%80%90Supported-AutoKey-Scripting-API--Methods) for a list of what works and what does not.

## What Behaves Differently Under Wayland

*  Using <ctrl+v>, the clipboard, and the clipboard API in scripts:<br /><br />Wayland security prevents any application that does not have focus on the desktop from accessing the clipboard.  For hot keys and abbreviations, AutoKey functions as a background application.  Wayland will not allow it to push content onto the clipboard, so sending text and images via the clipboard won't work there.  If you put those same functions into AutoKey's notification menu, however, they will work just fine.  When the notification menu is open, AutoKey now has a window that has focus on the desktop, and Wayland will allow it to interact with the clipboard.


## What Does Not Work Under Wayland

* The "highlevel" API calls.  (They depend on xautomation which is X11-only and doesn't work in Wayland.)

## Which Desktops Support Wayland

Updated: February 22, 2025

| Desktop / WM | Wayland Support | AutoKey Support |
| -- | -- | -- |
| GNOME Shell | ✔️ Default | ✔️ |
| KDE Plasma | ✔️ Stable |
| XFCE | 🚧 Experimental |
| Cinnamon | 🚧 Experimental |
| MATE | 🚧 In development |
| Sway | ✔️ Native |
| River | ✔️ Native |
| Hyprland | ✔️ Native |
| Wayfire | ✔️ Native |
| Weston | ✔️ Reference |
