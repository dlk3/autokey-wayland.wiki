## How Do I Use AutoKey?

AutoKey's documentation resides in the [official project's wiki](https://github.com/autokey/autokey/wiki).  Please see that wiki for any "how to" questions.  Any additional "how to" questions you may have should be directed to the official project's support channels.

## Attaching an AutoKey debug log to a problem (Issues) report

Whenever you report a problem, you should include a debug log in the problem report.  To generate a debug log:
 - [ ] Stop AutoKey,
 - [ ] Erase the existing log file: <code>~/.local/autokey/autokey.log</code>,
 - [ ] Start AutoKey with the "-v" command line option,
 - [ ] Perform whatever actions are required to recreate the problem,
 - [ ] Stop AutoKey,
 - [ ] If the actions you performed involved typing any personally identifiable information, or any passwords, edit the <code>~/.local/share/autokey/autokey.log</code> file to remove this information.  In debug mode, AutoKey logs every keystoke you make,
 - [ ] Drag and drop the <code>~/.local/share/autokey/autokey.log</code> file into the problem report.
 
