Wayland is designed to close the X11 security holes that allowed on application to spy on another through the desktop.  Since AutoKey depended on these security holes to do what it does, there are some limitations under Wayland.

## What Works

## What Does Not

* Clipboard manipulation - Wayland security prevents AutoKey from reading or writing content to the clipboard
* 