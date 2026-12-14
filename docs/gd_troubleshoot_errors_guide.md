# Error Messages and Troubleshooting Guide

## Common Troubleshooting Issues

**Why isn’t `on_body_entered()`/`on_body_exited()` being called in game?**  
These signal functions not being called correctly can be a result of incorrect connections. Make sure that if at any point you delete this function that you don’t just paste it back into a script but utilize the script menu to reimport the function. These signals are built-in functions that Godot has and they must be connected directly to an Area2D node.

**Why is the player not able to interact with a new game object that I created?**  
If the player can’t interact with a new game object then it’s most likely due to an issue with the collision layer of the object. Players collide with any object that are on collision layer 2. Make sure that your object is also on that layer.

**Why is the new mechanic that I created not resetting when I go to the next level?**  
If the new mechanic you created is needed to reset when going to the next level you must do that manually inside of `level_state.gd` in the function **`reset_for_level()`**. This function is automatically called at the end of each level so once you add the reset value then nothing else must be done.

**Why does the timer say 0:00 when I go to the victory screen?**  
This is a normal behavior that is expected when testing out levels individually. To actually see the correct time you must complete the game all the way through and utilize the play button to go back to where the game last saved your progress.

## Common Error Messages

**`Cannot call method 'get_node' on a null value.`**  
The node that you’re trying to get is null at runtime. This can be either due to you choosing the wrong node, or because the node wasn’t loaded. Follow the error message back to where this call was made and make sure that the correct node was called and add print statements in the node’s class so that you can see when it’s loaded.

**`Invalid access to property or key 'global_position' on a base object of type 'null instance'.`**  
The node that you’re trying to call `global_position` on is null when you called it. This can be due to a lot of reasons so follow the line of code that the error message points to and ensure that the node you’re looking at is the correct node.

**`Expected statement, found "Indent" instead.`**  
GDScript uses indentation and spacing to know which lines belong to a function or statement. When writing in these scripts you can often encounter this error whether it’s because you missed an indentation or wrote too close to an indented code block. Follow the error message back to the line of code where this is stated and make sure that you indent the line if it’s meant to be within a statement, or you add a line in between the statements code block.

**`Remove with call_deferred() instead. Consider using call_deferred() instead. Use call_deferred() or set_deferred() to change monitoring state instead.`**  
Each of these error messages usually have a preface of what might be happening and suggest utilizing `call_deferred()`. If you receive a message that suggests `call_deferred()` this most likely means that your current function call is not working correctly because you’re calling something after or in the middle of another call/process. Utilizing `call_deferred()` allows you to call a function and expect the update once the game is available to do so.