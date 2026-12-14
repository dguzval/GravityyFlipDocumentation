# Godot Functions and Signals Reference

| Name | Functionality | Gravity Flip Use Case | Coding Example |
| :---- | :---- | :---- | :---- |
| **`body_entered()`** | A signal that emits when a a node2D body enters the area | Utilized for colliding with game objects and triggering events | `_on_body_entered(body: Node2D) -> void:` |
| **`body_exited()`** | A signal that emits when a Node2D exits the area | Utilized for when an object or player moves off of a game object like the pressure plate | `_on_area_2d_body_exited(body: Node2D) -> void:` |
| **`is_in_group()`** | A function called to see if an object was labeled with this group | Utilized to check if the body interacting with a game object is a player | `body.is_in_group("player")` |
| **`_ready() / @onready`** | A function that is set in a gdscript on initial runtime of the object | Utilized to load values and states of different game objects and systems | `func _ready() -> void` |
| **`_physics_process()`** | A function that is set in a gdscript and that is called every frame | Utilized to update the physics interactions and key presses for the player | `func _physics_process() -> void` |
| **`@export`** | A call that makes the variable connected to it editable in the editor | Utilized for game objects that need to be customized when creating levels | `@export var landing_zone : Area2D` |
| **`visible()`** | A functional call that allows developers to customize the visibility of the object | Utilized on object animated sprites to update when a player picks up or interacts with an object | `animated_sprite.visible = false` |
| **`get _tree().change_scene_to_file()`** | A function call that allows developers to change the current scene to a specific file | Utilized when a player enters an exit portal | `get_tree().change_scene_to_file(path)` |
| **`AnimatedSprite2D.play()`** | A function call on an AnimatedSprite2D that allows developers to play a certain animation | Utilized on different game objects to showcase an animation | `animated_sprite.play("gate_open")` |
| **`call_deferred()`** | A function call that allows you to call another function before an object/process is deleted/finished | Utilized in different scripts to make sure that actions are completed before another function is called to not break any processess | `call_deferred("_go_to_next_level", next_level_path, next_level_number)` |
| **`print()`** | A built-in Godot function call that allows developers to print information into the console | Utiized across different game objects to help developers with debugging issues | `print("keys amount", LevelState.key_acquired)` |