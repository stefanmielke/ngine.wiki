# Engine Settings

[[Images/Engine-Settings.png]]

Located on the right panel, provides the user with common configurations that are not related to any project.

It creates a file called `ngine.engine.json` on the app location that stores the current configuration.

## Emulator Path

Is used by the `Run` actions to know what is the executable it should use.

The command will be appended with the rom name. Using the first example below, the command would be `/n64/tools/mupen64plus/mupen64plus-gui PATH/TO/ROM_NAME.z64`

With that in mind, you can add more options in case the emulator requires it (eg. cen64).

### Examples

Using mupen64plus-gui:
> /n64/tools/mupen64plus/mupen64plus-gui

Using cen64 with controller pack file and is-viewer:
> /n64/tools/cen64 -is-viewer -eep4k /n64/tools/eep4k.bin /n64/tools/pifdata.bin

## Editor Path

It is used by the action `Open in Editor` and for editing 'scripts' and the 'custom content build script'.

The editor of choice should support opening both files and folders (`Open in Editor` will send the folder as a command).

The command executed will be whatever is here appended with the file or folder. Using VSCode as an example, it would be `code path/to/folder`.

### Examples

Using VS Code:
> code

## Libdragon Exe Path

This is the path for the Libdragon CLI executable. By default it will use the version bundled with NGine, but you can un-check `Use Bundled` and set the path for a version you prefer.

It supports the PATH variable, so, if you are used to running just 'libdragon', you can do the same here.

### Examples

Using PATH environment variable:
> libdragon

Using a custom path to the exe:
> /usr/local/bin/libdragon

## Theme

We support 4 different themes (no customization yet):

### Dark

[[Images/Dark-Theme.png]]

### Light

[[Images/Light-Theme.png]]

### Classic

[[Images/Classic-Theme.png]]

### Dark Gray

[[Images/DarkGray-Theme.png]]

## Engine Settings File

> new on 1.2.0

The buttons here provide ways to open and reload the file that has all the settings in case you want to check or manually edit it.

When you open the file, it will use the editor configured.

> new on 2.0

You can also open the engine folder on file explorer by clicking the `Open Engine Folder` button.