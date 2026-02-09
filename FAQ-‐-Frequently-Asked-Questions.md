## How Do I Use AutoKey?

AutoKey's documentation resides in the [official project's wiki](https://github.com/autokey/autokey/wiki).  Please see that wiki for any "how to" questions.  Any additional "how to" questions you may have should be directed to the official project's [support channels](https://github.com/autokey/autokey/wiki/Community).

## Nothing happens when I start AutoKey

When AutoKey starts, it does not open a window unless this is your very first time running AutoKey, i.e., the ```~/.config/autokey``` directory does not exist.  Instead, it places an "A" icon in the system tray through which its main window and other functions can be accessed.

If you are a GNOME desktop user, your desktop may not have a system tray and therefore it will appear that nothing happened when you started AutoKey.  To use AutoKey effectively you should install a GNOME Shell extension that adds a system tray to your desktop.  My personal favorite extension for this purpose is "AppIndicator and KStatusNotifierItem Support by 3v1n0" but there are other choices.  Ubuntu, for example, comes with the "Ubuntu Appindicators" extension already installed so this isn't a problem there.  Go to [https://extensions.gnome.org](https://extensions.gnome.org) to find, install, and manage GNOME Shell extensions on your desktop.

## AutoKey tells me it can't find my keyboard/mouse

AutoKey on Wayland tries to connect to all of the keyboards and mice attached to the system.  However, it only recognizes devices that have the word "keyboard" or "mouse" in their names so it may not have recognized your device(s).  You will get a popup error message from AutoKey if it can't recognize at least one keyboard and one mouse:

![popup error message screenshot](https://github.com/user-attachments/assets/c474afaa-dca5-458c-a7db-7e30a56824d2)

As the message says, you should enter the names of the keyboard and mouse devices into the AutoKey configuration file:

First step, you need the find and remember the exact names of the devices you want to add as they are given in the list provided by the popup message.  Then, when you click the "Open" button you will be placed into an edit session with the AutoKey configuration file.  You need to enter the keyboard and mouse names in the <code>keyboard: []</code> and <code>mouse: []</code> lists as shown in the edit session below:

![edit session](https://github.com/user-attachments/assets/6cbd0f3b-f2da-4606-a8ee-aefa39becc76)

This example demonstrates that the values can be a list of device names enclosed in brackets (<code>[]</code>) or a single device name as a string.  The Logitech K400 is a USB keyboard that I don't always have attached to the system, but I include it here so that AutoKey will recognize it when I do plug it in.  AutoKey can recognize new devices when they are plugged into a running system provided it knows their names, or their names have the words "keyboard" or "mouse" in them, same as before.

Now, when I restart AutoKey I see this in the debug log:
```
2026-02-09 12:44:53,562 DEBUG - autokey.uinput_interface - The following devices are available on this system:
        solaar-keyboard
        Logitech MX Ergo
        HDA Intel PCH Front Headphone
        HDA Intel PCH Line Out CLFE
        HDA Intel PCH Line Out Surround
        HDA Intel PCH Line Out Front
        HDA Intel PCH Line
        HDA NVidia HDMI/DP,pcm=9
        HDA NVidia HDMI/DP,pcm=8
        HDA Intel PCH Front Mic
        HDA Intel PCH Rear Mic
        HDA NVidia HDMI/DP,pcm=7
        HDA NVidia HDMI/DP,pcm=3
        Logitech K270
        Eee PC WMI hotkeys
        PC Speaker
        Power Button
        Power Button
        Sleep Button
2026-02-09 12:44:53,562 DEBUG - autokey.uinput_interface - I grabbed these devices from that list: 
        solaar-keyboard
        Logitech K270
        Logitech MX Ergo
```
AutoKey has recognized and "grabbed" my keyboard and mouse devices.

Once AutoKey is running, the keyboard and mouse device names can be adjusted in AutoKey's Edit ⮞ Preferences dialog.

![keyboard-mouse-dialog](https://github.com/user-attachments/assets/166432d9-7c11-42b3-b687-7d3208e8fe71)

## My hotkey definitions changed after I installed AutoKey for Wayland and I didn't do it
This version of AutoKey works under both X11 and Wayland.  If you switch back and forth between these two environments, the names used for some of the modifier keys used in hotkey combinations can change and this can mess with your hotkey definitions.  This will eventually get fixed but it won't be a trivial effort.  For now the assumption is that most people will stay in either the X11 or Wayland environments and won't switch back and forth, making this a low-priority issue.  If that's an incorrect assumption, let us know with [a bug report](https://github.com/dlk3/autokey-wayland/issues/new/choose).

## Attaching an AutoKey debug log to a problem (Issues) report

Whenever you report a problem, you should include a debug log in the problem report.  To generate a debug log:
 - [ ] Stop AutoKey,
 - [ ] Erase the existing log file: <code>~/.local/autokey/autokey.log</code>,
 - [ ] Start AutoKey with the "-v" command line option,
 - [ ] Perform whatever actions are required to recreate the problem,
 - [ ] Stop AutoKey,
 - [ ] If the actions you performed involved typing any personally identifiable information, or any passwords, edit the <code>~/.local/share/autokey/autokey.log</code> file to remove this information.  In debug mode, AutoKey logs every keystoke you make,
 - [ ] Drag and drop the <code>~/.local/share/autokey/autokey.log</code> file into the problem report.
 
