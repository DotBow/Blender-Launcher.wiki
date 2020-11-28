## Main Window

**Main Window** is a face of Blender Launcher where all main features can be accessed.

The top horizontal menu bar contains following buttons from left to right:

1. Settings Menu
1. Wiki link
1. Minimize to taskbar
1. Minimize to tray

**Main Window** layout consists of two main tabs:

* **Library** - list of local builds ready to use
* **Downloads** - list of available official builds

The bottom status bar shows following information from left to right:

1. Status of application
1. Blender Launcher version number

## Library

Library tab is a place where all local builds are shown based on category. \
Each category contains a list of items which represents a build information. \
Library build item shows following information from left to right:

1. Version number including subversion or phase (Alpha, Beta)
1. Branch name
1. Date and time of build commit target \
Note: builder.blender.org shows when build was uploaded to server
1. Commit hash number
1. Number of running instances
1. Favorite indicator

Local builds loads from **Library Folder** corresponding to it file structure:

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

* **bl_symlink** is a symbolic link that creates via [library build context menu](User-Interface#library-build-context-menu)
* **.temp** folder is used to store downloaded *.zip and *.tar files
* **custom** folder is used to store builds downloaded by user manually (e.g. from [GraphicAll](https://blender.community/c/graphicall/))
* **daily** folder is used to store [daily builds](https://builder.blender.org/download/)
* **experimental** folder is used to store [experimental branches builds](https://builder.blender.org/download/branches/)
* **stable** folder is used to store [stable builds](https://download.blender.org/release/)
* **template** folder is used to store custom Blender preferences

To use custom builds with Blender Launcher it should be placed inside **custom** folder manually:

<pre>
|-- %Library Folder%
    |-- custom
        |-- %custom blender build 1%
        |-- %custom blender build 1%
        |-- ...
</pre>

### Library Build Context Menu

Build context menu can be accessed via right click on build item. \
It contains following features:

* **Mark As Favorite** - set selected build as favorite so it can be accessed from tray icon
* **Register Extension (Windows only)** - silently register blend-file extension (show thumbnails in file explorer and use selected build as default to open .*blend files)
* **Create Shortcut** - create shortcut for selected build on desktop
* **Create Symlink** - create [symbolic link](https://en.wikipedia.org/wiki/Symbolic_link) for selected build pointing to **%Library Folder%/blender_symlink**
* **Show Folder** - open folder containing selected build in system file explorer
* **Delete From Drive** - delete selected build from drive and remove it from Blender Launcher

## Downloads

Downloads tab is a place where all available official builds are shown based on category. \
Each category contains a list of items which represents a build information. \
Downloadable build item shows following information from left to right:

1. Version number
1. Branch name
1. Date and time of build commit target
1. Commit hash number
