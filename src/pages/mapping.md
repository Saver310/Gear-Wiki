# Mapping Guide

This document serves as a hybrid guide/advisory in making maps for SS14. First of all - nothing here should be taken as gospel; if you can find a good reason to ignore any of these guidelines - do so. We aren't here to stifle your creativity, but to try and ensure that map quality is consistent for all players.

## Getting started

If you want to get into mapping, you will start with [setting up a development environment](https://github.com/space-wizards/docs/blob/master/src/en/general-development/setup/setting-up-a-development-environment.md). The linked tutorial for Wizards Den also works for Gear Station, and almost every other codebase of SS14.

### Tools Build

Once you have your codebase set up and built, start a client and local server in tools mode. A local server is like any other server you see in SS14, except it runs on your computer and only you can access it.

You will want to start your server and client in tools mode. Tools mode will provide access to many of the debug tools needed for mapping, while not including the artificial lag or breakpoints that Debug mode has.

Tools mode can be started in several ways.
Using the runclient-Tools.bat and runserver-Tools.bat batch files, found in the root directory of your codebase. 
<img alt="ToolsmodeBatFiles.png" src="../assets/ToolsmodeBatFiles.png" />
- Using the command line to build and run the server yourself.  
    ``dotnet run --project Content.Server --configuration Tools; dotnet run --project Content.Client --configuration Tools``
- Switching the build configuration of your IDE. This will differ depending on what IDE you're using.

### Preparing to map

Once you've started up your server and client, you will be spawned in on Dev Station.

Open up the command console (default tilde), then use the ``lsmap`` command to see all currently loaded maps in the session. Pick any map ID that is not in use, and use the command ``mapping [mapID]`` to bring up a new empty map to start building in.

If you want to edit an existing map file, use ``mapping [mapID] [path]`` with an unused mapID and a path to the map you want to edit. Alternatively, use ``loadgrid`` or ``loadmap`` to simply load a map without being teleported and given action buttons.

You will also be given action buttons for common tiles and entities - if it didn't come up, try using ``mappingclientsidesetup``.

When first loaded, maps will be uninitialised. This means all components will be paused and non-functional. Mobs cannot move, including non-admin ghosts. **Do not edit an initialised map**.

### Handy hotkeys

- **B** to open the sandbox menu, with access to handy toggles and menus
- **F5** to open the entity spawn panel
- **F6** to open the tile spawn panel
- **F8** to open the decal spawn panel
- **Ctrl+Left Mouse** to place a rectangle
- **Shift+Left Mouse** to place a line
- **P** to pick a tile or entity
- **Middle Mouse** to rotate
- **Ctrl+Middle Mouse** to flip

Most hotkeys can be edited in the game options in the controls tab, under *"Map Editor"*.

### Saving your maps

Maps can be saved using ``savemap`` or ``savegrid``.   
*Savemap* will save the entire level - and should be used for stations and entire scenes.   
*Savegrid* will save a single grid and should be used for shuttles and ruins.

Maps will be saved to the ``/bin/Content.Server/data/`` folder. You will need to move it later if you intend to make it into a station.

Your map will also be autosaved at a fixed interval (10 minutes by default) if you have used the mapping command. Autosaves will be stored in ``/bin/Content.Server/data/Autosaves/``.

### 🚨 DO NOT EDIT AN INITIALISED MAP 🚨

When first loaded, maps will start *uninitialised*. This means all components will be frozen and fixed in place. Mobs will not move, devices will not operate, and everything is static. This is ideal for mapping - but does prevent you from testing your map out.

Despite the temptation, you must absolutely not attempt to do mapping with an initialised map. Saving initialised maps is unsupported and will likely lead to your map being corrupted if it even saves at all.

If you want to test out your map, save it first, then initialise it. When done testing, load your map into a new MapID (or restart the server) and edit it there.

## Glossary

A lot of synonymous-sounding terms are used in mapping - but they have different meanings depending on context.  
A question mark in a command argument (``[example?]``) means it is optional.

### Map/Z Level

SS14 separates the universe into individual maps (sometimes called Z levels). Maps contain information about them such as the parallax, weather, and the grids inside them. Maps are given a **numeric Map ID** for the session - which is like a parking spot for the map to sit in during the game. When the round restarts, all maps and their contents are deleted, and the new maps are placed at the next available map IDs.

Useful commands:

- ``addmap [mapID] [pre-init?]`` Add a new, empty map to the session.
- ``lsmap`` List all maps in the current session, with their numeric ID, name, and information about them.
- ``rmmap [mapID]`` Removes a map from the session, deleting it entirely.
- ``loadmap [mapID] [path] [x?] [y?] [rotation?] [consistentUids?]`` Loads a map from the disk into the session, either from ``/bin/Content.Server/data/`` or ``/Resources/`` folders. Can only load maps into unused mapIDs, and cannot load maps onto existing maps.
- ``savemap [mapID] [path] [force?]`` Saves a map from the session to the disk. In a developer environment, the resulting files are usually found in ``/bin/Content.Server/data/``. **Do not save maps that have been initialized.**
- ``tp [x] [y] [mapID?]`` Teleport to any global coordinate. Can also be used to teleport to other maps with ease.
- ``mapinit [mapID]`` Initialise the map, starting all of the components as if they had just been loaded into a new game. **Do not save maps that have been initialized. If you are testing your map, save before using this command.**


### Grid

A grid is a singular connected mass of tiles with entities on top of it, which exists inside of a map. Most stations are one singular grid. Shuttles, wreckages, and everything similar are separate grids. All grids have a **numeric Entity ID** for the session, which is seperate from map IDs.

Shuttles, wreckages, and similar objects should be saved as grids. Stations should be saved as maps.

Useful commands:

- ``lsgrid`` Lists all grids in the current session, with their entity ID, map ID, and position. You can also use the admin menu, and navigate to the objects tab to see a list of grids.
- ``rmgrid [gridID]`` Removes a grid from the session, deleting it entirely.
- ``loadgrid [mapID] [path] [x?] [y?] [rotation?] [storeUids?]`` Load a grid from the disk into the session, either from ``/bin/Content.Server/data/`` or ``/Resources/`` folders. Unlike *loadmap*, loadgrid can only load grids into existing maps.
- ``savegrid [gridID] [path]`` Saves a grid from the session to the disk. In a developer environment, the resulting files are usually found in ``/bin/Content.Server/data/``. **Do not save grids that have been initialized**.
- ``physics com`` Toggles a debug display showing the center of mass of entities. Can be used to check if you have accidentally split your grid apart - as every grid will have its own center of mass shown. Very important when starting.
- ``griddrag`` Toggles grid drag, allowing you to drag grids with the mouse. Be careful when using grid drag to not send yourself flying into deep space. Also be certain to toggle it off when done.
- ``fixgridatmos [gridID]`` Resets the atmosphere of the grid. Grids will always start without air - so make sure to use this command after making changes. Use atmos fix markers to change what gases are placed in each tile.
- ``variantize [gridID]`` Shuffles the tile variants of the grid, making tiles look varied. The tile picker will show a preview of all tile variants.

### GameMaps and Stations

Differing from a map, a GameMap is a prototype file that links to a map file and contains information about all the stations in that map file.

Stations are linked to grids that belong to that station. There is usually only one station, but there can be multiple stations in theory. Every grid that belongs to a station should be given the **BecomesStation** component.

You can find examples of gamemaps in ``/Resources/Prototypes/Maps/``. When making your own map it is recommended to duplicate one of the existing maps as a starting point.

<img alt="miku" src="../assets/miku.png" />