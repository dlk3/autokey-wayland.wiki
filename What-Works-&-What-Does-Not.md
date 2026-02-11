Wayland is designed to close the X11 security holes that allowed one application to spy on another through the desktop.  Since AutoKey depended on these security holes to do what it does, there are some limitations under Wayland.  These limitaions only apply under Wayland, however.  On X11 desktops, AutoKey continues to work as it always has.

## What Works Under Wayland

* Phrases
* Abbreviations
* Hotkeys
* Scripts
  * Some of the "mouse" move/click API calls work, some don't.  More work is needed to figure out what's usable and/or fixable and what isn't.
  * Some of the "window" API calls work, some don't.  More work is needed to figure out what's usable and/or fixable and what isn't.

## What Does Not Work Under Wayland

* Anything involving cut and paste or the clipboard - Wayland security prevents background applications from accessing the clipboard
* The "highlevel" API calls.  (They depend on xautomation which is X11-only and doesn't work in Wayland.)
