# The Aced Guide to Contributing

Need a light?

This guide will teach you on how to add and PR your very own personal item (a lighter) to Gear Station!

Don't be afraid to write in the #help channel of the Discord if you're stuck on any step of the guide!

## Quick Start

This guide assumes you have [Git](https://git-scm.com/), [Python 3.7+](https://www.python.org/) and [.NET 10.0 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) installed and the basic knowledge of Git and the terminal.

To get started, you must first fork the repository and clone it to your computer.

Forking is simple enough, simply go to Gear Station's repository page and press the "Fork" button, then press the "Create fork" button. 

With that done, you should be redirected to your forked repo. Press the "Code" button and copy the web URL. Open up your terminal of choice and write:
```zsh 
git clone <YOUR URL HERE>
```
 After that's done, type in:
```zsh 
cd Gear-Station
git checkout -b <name_of_your_branch>
```

Congratulations, you have succesfully forked, cloned the repo and made yourself a new branch!

## Spriting

Now for the fun part. To start, you need software. My personal recommendations are:

- [Aseprite](https://aseprite.org/) (paid, $19.99)
- [LibreSprite](https://libresprite.github.io) (free fork)
- [GIMP](https://www.gimp.org/) (FOSS art package)

You can use any program of your choice. Take a look in the `Resources/Textures/Objects/Tools/Lighters` folder. This is where you'll find the sprites for the lighters. 
We will be taking `cheap_icon_base.png` as a base. 

Create a new folder at `Resources/Textures/_Gearstation/Objects/Tools/Lighters` (create the folders if they don't exist) titled `<sprite_name>.rsi`,  copy over the sprites `lighter_flame.png`, `cheap_icon_base.png` and `basic_icon_top.png` over to your new folder. Rename `cheap_icon_base.png` to `icon.png` and `basic_icon_top.png` to `top.png`.

You might've noticed that the folder has an ".rsi" at the end. This is to ensure that the game recognizes that the folder actually stores sprites. But wait, that's not all! You are also gonna need a `meta.json` file stored in said folder. Here's an example:

```
{
    "version": 1,
    "license": "CC-BY-SA-3.0",
    "copyright": "Sprites created by Saver310",
    "size": {
        "x": 32,
        "y": 32
    },
    "states": [
        {
            "name": "lighter_flame",
            "delays": [
                [
                    0.2,
                    0.1
                ]
            ]
        },
        {
            "name": "top"
        },
        {
            "name": "icon"
        }
    ]
}
```

This file ensures that the flame animation is, well, animated and that your sprite actually appears in-game. With that done, open up `icon.png` (you can edit `top.png` too if you wish) in an art program, edit the sprite, and save the file once you're happy with the result.

## Prototyping

With the sprites out of the way, you can now start actually implementing the lighter in. Create a new file at `Resources/Prototypes/_Gearstation/Entities/Objects/Tools/` (create the folders if they don't exist) named `lighters.yml` if it doesn't exist.

Here's an example of a basic prototype of a custom lighter:

```
- type: entity
  name: whiskey lighter
  parent: Lighter
  id: WhiskeyLighter
  description: "Despite its name, it should not be dipped in a glass of whiskey."
  components:
  - type: Sprite
    sprite: _Gearstation/Objects/Tools/Lighters/whiskey.rsi
    layers:
    - state: icon
    - state: top
    - state: lighter_flame
      visible: false
      shader: unshaded
      map: [ "flame" ]
```

Change the `id`, `name` and `description` fields to your liking. The `sprite` field must match whatever you named your RSI to display properly. Once the prototype is put in the `lighters.yml` file, it should be available in the sandbox menu.

## Testing

Run `RUN_THIS.py` with Python, then launch the client and server  (`runclient` and `runserver`). The client window should open up after a while, and you should be greeted to a main menu. Connect to localhost, and you should be teleported to a dev area if everything went right. Open the sandbox menu (default B) and click on "Spawn Entities". Search for your lighter. If you did everything correctly it should show up, and you should be able to spawn it, and well, use it, too.

## Committing Your Changes

With the tests out of the way, you should now be in the clear to commit your changes! Open your terminal in the repo's directory, and type in:
```zsh 
git add .
git commit -m "Added my awesome lighter!"
```
You can of course change the commit message to anything you like. After that, you can push your changes to your repo with:
```zsh 
git push
```

## The Dreaded PR

If you did every step correctly and go to your repo, there should be an alert that "Your branch had recent pushes". Press the compare and pull request button. Title your pull request creatively, the description should be self explanatory. Here's an example of a filled out PR description:

```
## Description
Adds a new whiskey lighter.

## Why/Balancing
I want to become contributor, for real!

## Media (Video/Screenshots)
insert screenshots of the lighter here

## Checks

- [X] I do not require assistance to complete the PR.
- [X] Before posting/requesting review of a PR, I have verified that the changes work.
- [X] I have added screenshots/videos of the changes, or this PR does not change in-game mechanics.
- [X] I affirm that my changes are licensed under the [MIT License](https://github.com/ss14Starlight/space-station-14/blob/Starlight/LICENSE.TXT) and grant permission for use in this repository under its conditions.
- [X] I affirm that this PR is not primarily AI generated. Any AI use was to assist or debug.

**Changelog**

:cl: Saver310
- add: Added a new whiskey lighter.
```

Remember to add screenshots of said lighter, and that every change must end with a dot for the changelog! With all filled out, you can now press the "Create pull request" button. Congratulations, you just PRed your own lighter! You now have the privilege to spam the "Merge my fucking PR" GIF all day long! (For legal reasons, that is a joke. Please refrain from spamming it in the chat.) 

Thank you for contributing to Gear!