# Welcome to the editor wiki!

Editor is an unofficial plugin editor for [Endless Sky](https://github.com/endless-sky/endless-sky). It currently supports modifying the following:

- Effects
- Fleets
- Hazards
- Governments
- Outfits
- Outfitters
- Ships
- Shipyards
- Systems
- Planets

It also includes a [map editor](https://github.com/quyykk/editor/wiki/Map-Editor) and a system editor.

# Getting Started

You can download the latest version [here](https://github.com/quyykk/editor/releases) (click on "Assets"). The editor is based on ES continuous and is available on Windows, macOS and Linux.

The editor can only manipulate plugins, not game source files. So, if you want to save your changes you'll need to create a new plugin (File -> New plugin) or you can open an existing one (File -> Open plugin). Any changes you make before opening a plugin will be lost so be sure to always open a plugin first. If you want to save your plugin to disk, you can click on "File -> Save All". This happens automatically if you close the editor too.

The editor considers the current save and any events done, but does not overwrite the loaded save file in any way.

Now you can start editing things. Have a look at the list above to learn more about the various editors you can use.

***

### Notice about editing existing plugins

This editor will unconditionally format every file that contains an object that the editor understands (see above) inside your plugin. In particular this means:

- Every comment will get stripped (this will get fixed in a future version).
- It will change the attribute order in most cases.
- Any relative definitions relative to objects defined inside your plugin will be broken as the editor will merge them together. This is really tricky to implement, so I don't think this will be supported anytime soon.

    In particular, this applies to plugins using a separate `omnis.txt` file to add various objects to systems defined inside the plugin for Omnis support.