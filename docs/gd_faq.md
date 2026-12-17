# Frequently Asked Questions (FAQs)

## How does FirebaseManager communicate with Firebase?

Godot does not have an official Firebase plugin to utilize within Gravity Flip. To work with FirebaseManager, Gravity Flip uses a Realtime Database within Firebase that relies on a third party open sourced Godot Plugin created by GodotNuts. With the plugin, FirebaseManager uses **`_log_event()`** to log events and write to the Realtime Database. To learn more about how Gravity Flip uses this third party plugin navigate to the [Github Wiki](https://github.com/GodotNuts/GodotFirebase/wiki) created by the developers.

## Do I need direct access to Firebase to add gameplay event tracking?

No, you do not need any access to Firebase to add gameplay event tracking. To add new events, you need to create a log function in **`FirebaseManager.gd`** and call it from your game object. To learn more about how you can start gameplay tracking navigate to the [Adding Player Information to Firebase section](gd_adding_info_to_firebase.md#adding-player-information-to-firebase).

## Can I use a different version of Godot for Gravity Flip?

No, Gravity Flip is built on Godot 4.5.1 and you should use that exact version. If you open the project in a newer version, Godot will ask to convert the project files. If those converted files get committed to the repository, the project can break for anyone still on 4.5.1, and older versions of Godot can't open it at all. Newer versions may also cause you to lose different tools that we rely on and may be incompatible with the Firebsae plugin.

> **Note:** The Godot Project Manager may show an "Update available" notice. It’s important that you **DO NOT** open the project in an updated version of Godot

## How does Gravity Flip keep player progress up to date?

Gravity Flip saves player progress to a file in Godot's user data folder: **`user://`**, a location on the player's computer that's separate from the project files. LevelState writes the save file to the path set in **`save_location`** inside of **`level_state.gd`**. Gravity Flip decides what goes inside of the save folder using **`scene_data.gd`**.

To view the save file:

1. Click **Project** in the top left of the editor to open a dropdown menu
2. Click **Open User Data Folder** to open your local user data folder

!> **Tip:** To reset your progress while testing, delete the save file from this folder. The next time you run the game, it will start at level 1.

> **Note:** In the web build, progress is saved in the player's browser instead, so clearing the browser's site data resets it.

## How should a new mechanic change gravity?

To change gravity, Gravity Flip originally utilized Godot’s built-in physics class: **`PhysicsServer2D`**. However, to make things easier for developers, you should have created the **`change_gravity()`** function and call it when needed:

```gdscript
LevelState.change_gravity(LevelState.GravityDirection.UP, body)
```

Inside of **`change_gravity()`**, the function changes the world gravity, sets the player's up direction so jumping works, and rotates the player sprite. If you haven’t implemented this function yet navigate to the [Updating Level State section](gd_update_levelstate.md#updating-level-state).

## Which systems are autoloaded, and how do I call them in my script? How do I access the autoload menu?

Gravity Flip currently autoloads LevelState, FirebaseManager, and RunTimer. Godot loads these systems when the game starts and keeps them running across every level, so any script can use them at any time.

To access an autoloaded system, call it by name from any script:

```gdscript
FirebaseManager.log_jumppad_activated()
LevelState.change_gravity(LevelState.GravityDirection.UP, body)
```

To see the full list of autoloads, click **Project > Project Settings**, open the **Globals** tab, and select **Autoload**.

> **Note:** Because autoloads stay loaded between levels, their variables keep their values when a new level loads. If you add a variable to LevelState that should reset each level, add a reset line in **`reset_for_level()`**.