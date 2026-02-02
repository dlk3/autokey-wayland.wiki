## How Do I Use AutoKey?

AutoKey's documentation resides in the [official project's wiki](https://github.com/autokey/autokey/wiki).  Please see that wiki for any "how to" questions.  Any additional "how to" questions you may have should be directed to the official project's support channels.


## Nothing happens when I start AutoKey

When AutoKey starts, it does not open a window unless this is your very first time running AutoKey, i.e., the ```~/.config/autokey``` directory does not exist.  Instead, it places an "A" icon in the system tray through which its main window and other functions can be accessed.

If you are a GNOME desktop user, your desktop may not have a system tray and therefore it will appear that nothing happened when you started AutoKey.  To use AutoKey effectively you should install a GNOME Shell extension that adds a system tray to your desktop.  My personal favorite extension for this purpose is "AppIndicator and KStatusNotifierItem Support by 3v1n0" but there are other choices.  Ubuntu, for example, comes with the "Ubuntu Appindicators" extension already installed so this isn't a problem there.  Go to [https://extensions.gnome.org](https://extensions.gnome.org) to find, install, and manage GNOME Shell extensions on your desktop.

## AutoKey doesn't respond to my my keyboard/mouse

AutoKey on Wayland tries to connect to all of the keyboards and mice attached to the system.  However, it only recognizes devices that have the word "keyboard" or "mouse" in their names so it may not have recognized your device(s).  You will get an error message from AutoKey if it can't recognize at least one keyboard and one mouse.  This section provides a more detailed explanation of the actions suggested by the error message.

To help AutoKey recognize all of the keyboards and mice that you use, you should add the names of the ones that AutoKey missed to the AutoKey configuration file to help it find them next time.

First step, you need the names of the devices you want to add.  When AutoKey is run with the "-v" option it outputs a list of all the devices it sees on the system, and the ones that it "grabbed" because it recognized them as keyboards or mice.  On my system that list looks like this:
```
2025-01-01 17:13:02,386 DEBUG - autokey.uinput_interface - The following devices are available on this system:
        Sleep Button
        Power Button
        Power Button
        Logitech K330
        Logitech ERGO M575
        PC Speaker
        Eee PC WMI hotkeys
        HDA NVidia HDMI/DP,pcm=3
        HDA NVidia HDMI/DP,pcm=7
        HDA NVidia HDMI/DP,pcm=8
        HDA NVidia HDMI/DP,pcm=9
        HDA Intel PCH Rear Mic
        HDA Intel PCH Front Mic
        HDA Intel PCH Line
        HDA Intel PCH Line Out Front
        HDA Intel PCH Line Out Surround
        HDA Intel PCH Line Out CLFE
        HDA Intel PCH Front Headphone
        Logitech K400
2025-01-01 17:13:02,386 DEBUG - autokey.uinput_interface - I grabbed these devices from that list: 
```
In my case, none of my devices have the words "keyboard" or "mouse" in their names so AutoKey wasn't able to recognize and didn't grab anything.  I got an error message saying that AutoKey couldn't find a keyboard device on my system.

To fix this I will update my AutoKey configuration file with the names of the keyboards and mice that AutoKey missed.

 1. I edit ~/.config/autokey/autokey.json and find these elements in the JSON object:

        "keyboard": null,
        "mouse": null,

 2. I add the names of my unrecognized keyboard and mouse devices.  In my case I have two keyboards so those are added as a list of names in the ```[ "name1", "name2" ]``` format.  I only use one mouse so its name can be entered as a single string.

        "keyboard": [
            "Logitech K330",
            "Logitech K400"
        ],
        "mouse": "Logitech ERGO M575",

Pay attention to where you put commas in JSON files.  JSON is very picky about that.

The Logitech K400 is a USB keyboard that I don't always have attached to the system, but I include it here so that AutoKey will recognize it when I do plug it in.  AutoKey can recognize new devices when they are plugged into a running system provided it knows their names, or their names have the words "keyboard" or "mouse" in them, same as before.

Now, when I restart AutoKey I see this in the log:

    2025-01-01 17:15:27,125 DEBUG - autokey.uinput_interface - I grabbed these devices from that list: 
            Logitech K330
            Logitech K400
            Logitech ERGO M575

AutoKey has recognized and "grabbed" all my input devices.

## My hotkey definitions changed and I didn't do it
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
 
