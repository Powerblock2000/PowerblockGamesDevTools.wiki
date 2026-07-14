# Powerblock Games Godot Plugin Docs

Welcome to the Powerblock Games Godot Plugin Docs!
This plugin for Godot is _SUPER_ helpful if you want to get started making games for **Powerblock Games**

but first you goatta install it!

## Installation (GITHUB)
1. Download zip from [here](https://github.com/Powerblock2000/PowerblockGamesDevTools/releases)
2. Extract into `addons` folder in godot
3. Enable plugin in godot settings and sign in
4. DONE!

## Intallation (Godot Assest Store)

**_Coming soon..._**

## Usage:

The plugin is generally pretty simple to use. you can do ANYTHING Nakama allows you to do.

To access everything Nakama you can use the global called `NakamaManager`.

Accessing the `client`, `server`, `socket`, etc. Can be done by referencing the `NakamaManager` with `nakama_` before the name (to access the `session`: `NakamaManager.nakama_session`)

You can also call NakamaManager for some specific functions like getting the `user` (Used for metatdata, username fetchin, etc) `account`, or an `avatar_url`

_**NONE**_ of these functions WORK in the plugin, they are placeholders for using it in the actual server, therefore when writing login you should always check for null responses

For information on how Nakama works, check out the [Docs](https://heroiclabs.com/docs/nakama/getting-started/?utm_source=NOSS%20Secure&utm_medium=Banner&utm_campaign=NOSS%20Documentation%20Secure)

Example:

```gdscript
if await NakamaManager.get_nakama_account() != null:
    # Logic here!
```

You could bypass this by setting up these functions and your _OWN_ Nakama server along with configuring connection, but for most games this is unnecessary.

## Formatting your project

When creating your game _**ALL**_ assets must be in a folder that has the name of your Game ID. For example: `res://pb_clicker/image.png`

Also when creating your start scene you _DO NOT_ need to specify the scene in godot bvut the scene must be named `main.tscn`. You can redirect as you like but that is the entrance to your game. (This should also be in res://YOUR_GAME_ID. ex: `res://pb_clicker/main.tscn`) 

## Exporting for **PowerblockGames**

Exporting is relatively simple, export for web (test you game there and make sure it works first!) but don't use export project. As you may have guessed, you should use `export PCK/ZIP` and make sure in resources you ONLY have your game_id folder selected as exporting. ( Select `Export all resources in the project **_except_** resources checked below` and then select everything _**BUT**_ your game_id folder)

![Image of godot export settings; export all resources except check below selected and addons selected below along with icon.svg selected](https://raw.githubusercontent.com/Powerblock2000/PowerblockGamesDevTools/refs/heads/main/Content/Screenshot_20260714_154820.png)

You can now upload this .PCK or .ZIP to PowerblockGames via the dev portal!