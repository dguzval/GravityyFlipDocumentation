# Frequently Asked Questions (FAQ)

### How does FirebaseManager communicate with Firebase?

Godot does not have an official firebase plugin to utilize within Gravity Flip. To work with FirebaseManager we utilized a Realtime Database within Firebase that relies on a third party open sourced Godot Plugin created by GodotNuts. WIth the plugin, FirebaseManager uses **`_log_event()`** to log events and write to the Realtime Database. To learn more about how Gravity Flip uses this third party plugin navigate to the [Github Wiki](https://github.com/GodotNuts/GodotFirebase/wiki) created by the developers. 

### Do I need direct access to Firebase to add gameplay event tracking? 

No, you do not need any access to Firebase to add gameplay event tracking. To add new events you need to create a log function in **`FirebaseManager.gd`** and call it from your game object. To learn more about how you can start gameplay tracking navigate to the **Adding Player Information to Firebase** section

### Can I use a different version of Godot for Gravity Flip?

No, Gravity Flip is built on Godot 4.5.1 and you should use that exact version. If you open the project in a newer version, Godot will ask to convert the project files. If those converted files get committed to the repository, the project can break for anyone still on 4.5.1, and older versions of Godot can't open it at all. Newer versions may also cause you to lose different tools that we rely on and may be incompatible with the Firebsae plugin.

Note: The Godot Project Manager may show an "Update available" notice. It’s important that you **DO NOT** open the project in an updated version of Godot

### How does Gravity Flip keep player progress up to date?

Gravity Flip saves player progress to a file in Godot's user data folder: **`user://`**, a location on the player's computer that's separate from the project files. LevelState writes the save file to the path set in **`save_location`** inside of **`level_state.gd`**. We decide what goes inside of the save folder using **`scene_data.gd`**.

To view the save file:

1. Click **Project** in the top left of the editor to open a dropdown menu  
2. Click **Open User Data Folder** to open your local user data folder

Tip: To reset your progress while testing, delete the save file from this folder. The next time you run the game, it will start at level 1.

Note: In the web build, progress is saved in the player's browser instead, so clearing the browser's site data resets it.

### How should a new mechanic change gravity? 

To change gravity, Gravity Flip originally utilized godot’s built-in physics class: **`PhysicsServer2D`**. However, to make things easier for developers we asked you to create the function **`change_gravity()`** and call it when needed: 

**`LevelState.change_gravity(LevelState.GravityDirection.UP, body)`** 

Inside of **`change_gravity()`**, the function changes the world gravity, sets the player's up direction so that players jumping works, and rotates the player sprite. If you haven’t implemented this function yet please navigate to the **Updating the Level State** section.

### Which systems are autoloaded, and how do I call them in my script? How do I access the autoload menu?

Gravity Flip currently autoloads LevelState, FirebaseManager, and RunTimer. Godot loads these when the game starts and keeps them running across every level, so any script can use them at any time.

To access an autoloaded system, call it by name from any script:

**`FirebaseManager.log_jumppad_activated()`**  
**`LevelState.change_gravity(LevelState.GravityDirection.UP, body)`**

To see the full list of autoloads, click **Project \> Project Settings**, open the **Globals** tab, and select **Autoload**.

Note: Because autoloads stay loaded between levels, their variables keep their values when a new level loads. If you add a variable to LevelState that should reset each level, add a reset line in **`reset_for_level()`**.

# Godot Functions and Signals Reference

| Name | Functionality | Gravity Flip Use Case | Coding Example |
| :---- | :---- | :---- | :---- |
| **`body_entered()`** | A signal that emits when a a node2D body enters the area | Utilized for colliding with game objects and triggering events | \_on\_body\_entered(body: Node2D) \-\> void: |
| **`body_exited()`** | A signal that emits when a Node2D exits the area | Utilized for when an object or player moves off of a game object like the pressure plate | \_on\_area\_2d\_body\_exited(body: Node2D) \-\> void: |
| **`is_in_group()`** | A function called to see if an object was labeled with this group  | Utilized to check if the body interacting with a game object is a player | body.is\_in\_group("player") |
| **`_ready() / @onready`** | A function that is set in a gdscript on initial runtime of the object | Utilized to load values and states of different game objects and systems | func \_ready() \-\> void |
| **`_physics_process()`** | A function that is set in a gdscript and that is called every frame | Utilized to update the physics interactions and key presses for the player | func \_physics\_process() \-\> void |
| **`@export`** | A call that makes the variable connected to it editable in the editor | Utilized for game objects that need to be customized when creating levels | @export var landing\_zone : Area2D |
| **`visible()`** | A functional call that allows developers to customize the visibility of the object | Utilized on object animated sprites to update when a player picks up or interacts with an object | animated\_sprite.visible \= false |
| **`get _tree().change_scene_to_file()`** | A function call that allows developers to change the current scene to a specific file | Utilized when a player enters an exit portal | get\_tree().change\_scene\_to\_file(path) |
| **`AnimatedSprite2D.play()`** | A function call on an AnimatedSprite2D that allows developers to play a certain animation | Utilized on different game objects to showcase an animation | animated\_sprite.play("gate\_open") |
| **`call_deferred()`** | A function call that allows you to call another function before an object/process is deleted/finished | Utilized in different scripts to make sure that actions are completed before another function is called to not break any processess | call\_deferred("\_go\_to\_next\_level", next\_level\_path, next\_level\_number) |
| **`print()`** | A built-in Godot function call that allows developers to print information into the console | Utiized across different game objects to help developers with debugging issues | print("keys amount", LevelState.key\_acquired) |

# Error Messages and Troubleshooting Guide

### **Common Troubleshooting Issues**

**`Why isn’t on_body_entered()/on_body_exited() being called in game?`**  
These signal functions not being called correctly can be a result of incorrect connections. Make sure that if at any point you delete this function that you don’t just paste it back into a script but utilize the script menu to reimport the function. These signals are built-in functions that Godot has and they must be connected directly to an Area2D node. 

**`Why is the player not able to interact with a new game object that I created?`**  
If the player can’t interact with a new game object then it’s most likely due to an issue with the collision layer of the object. Players collide with any object that are on collision layer 2\. Make sure that your object is also on that layer.

**`Why is the new mechanic that I created not resetting when I go to the next level?`**  
If the new mechanic you created is needed to reset when going to the next level you must do that manually inside of level\_state.gd in the function **reset\_for\_level()**. This function is automatically called at the end of each level so once you add the reset value then nothing else must be done. 

**`Why does the timer say 0:00 when I go to the victory screen?`**   
This is a normal behavior that is expected when testing out levels individually. To actually see the correct time you must complete the game all the way through and utilize the play button to go back to where the game last saved your progress.

### **Common Error Messages**

**`Cannot call method 'get_node' on a null value.`**  
The node that you’re trying to get is null at runtime. This can be either due to you choosing the wrong node, or because the node wasn’t loaded. Follow the error message back to where this call was made and make sure that the correct node was called and add print statements in the node’s class so that you can see when it’s loaded.

**`Invalid access to property or key 'global_position' on a base object of type 'null instance'.`**  
The node that you’re trying to call global\_position on is null when you called it. This can be due to a lot of reasons so follow the line of code that the error message points to and ensure that the node you’re looking at is the correct node.

**`Expected statement, found "Indent" instead.`**  
GDScript uses indentation and spacing to know which lines belong to a function or statement. When writing in these scripts you can often encounter this error whether it’s because you missed an indentation or wrote too close to an indented code block. Follow the error message back to the line of code where this is stated and make sure that you indent the line if it’s meant to be within a statement, or you add a line in between the statements code block.

**`Remove with call_deferred() instead. Consider using call_deferred() instead. Use call_deferred() or set_deferred() to change monitoring state instead.`**  
Each of these error messages usually have a preface of what might be happening and suggest utilizing call\_deferred(). If you receive a message that suggests call\_deferred() this most likely means that your current function call is not working correctly because you’re calling something after or in the middle of another call/process. Utilizing call\_deferred() allows you to call a function and expect the update once the game is available to do so. 

# Reporting an Issue

If at any point in your development process you encounter any issue that you can’t solve, please follow these instructions to notify the developer team:

1. Go to the Gravity Flip Github Repo ([https\://github.com/dguzval/GameCapstone](https://github.com/dguzval/GameCapstone))  
2. Navigate to the **Issues** Tab  
3. Click on New Issue and add preface your issue title with **`Game Development:`** before writing the title of the issue  
4. Describe the issue in as much detail as possible (include steps to reproduce, what you expected, and what actually happened)  
5. Attach screenshots, videos, or logs if they help

