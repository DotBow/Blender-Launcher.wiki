## Settings Window

![Settings Window](https://raw.githubusercontent.com/DotBow/Blender-Launcher/master/wiki/settings_window.png)

To open the **Settings Window** use button with gear icon on top left of the **Main Window**.\
All changes saved automatically.

## Library Folder

**Library Folder** - a directory on hard drive, where all downloaded builds are stored. \
Please, read [Note for Windows users](Installation#note-for-windows-users) and [Note about Library Folder](Installation#note-about-library-folder) for additional information. \
**Library Folder** have the following structure:

<pre>
|-- %Library Folder%
    |-- bl_symlink
    |-- .temp
    |-- custom
    |-- daily
    |-- experimental
    |-- stable
    |-- template
</pre>

* **bl_symlink** is a symbolic link that creates via [library build context menu](User-Interface#library-build-context-menu).
* **.temp** folder is used to store downloaded *.zip and *.tar files
* **custom** folder is used to store builds downloaded by user manually (e.g. from [GraphicAll](https://blender.community/c/graphicall/)). \
To use custom builds with Blender Launcher they must be placed inside **custom** folder manually:

<pre>
|-- %Library Folder%
    |-- custom
        |-- %custom blender build 1%
            |-- ...
            |-- blender.exe
            |-- ...
        |-- %custom blender build 1%
            |-- ...
            |-- blender.exe
            |-- ...
        |-- ...
</pre>

* **daily** folder is used to store [daily builds](https://builder.blender.org/download/).
* **experimental** folder is used to store [experimental branches builds](https://builder.blender.org/download/branches/).
* **stable** folder is used to store [stable builds](https://download.blender.org/release/).
* **template** folder is used to store custom Blender preferences and scripts (e.g. [HEAVYPOLY config](https://github.com/HEAVYPOLY/HEAVYPOLY_Blender)). \
Template represents a file structure similar to one existing in Blender build (e.g. blender-2.91.0-windows64\2.91):

<pre>
|-- %Library Folder%
    |-- template
        |-- ...
        |-- config
        |-- datafiles
        |-- scripts
            |-- ...
            |-- addons
            |-- startup
            |-- ...
        |-- ...
</pre>

## System

### Taskbar Icon Color

Determines the color of the **Blender Launcher** icon in taskbar so it is both readable in light and dark system themes. \
To apply changes application should be restarted.

### Launch When System Starts [Windows only]

Determines if **Blender Launcher** will run when system starts.

### Launch Minimized To Tray

Determines if **Main Window** will pop up when user execute **Blender Launcher** or only tray icon will be shown.

## Interface

### Enable High DPI Scaling

Determines if **Blender Launcher** user interface will automatically scale based on the monitor's pixel density. \
To apply changes application should be restarted.