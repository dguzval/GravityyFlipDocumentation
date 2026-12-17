# Modifying an Existing Game Mechanic

Now that you know how to create a new game mechanic, let's explore how to work with one that already exists. Modifying an existing mechanic can be more challenging because you need to understand how its current functionality works before making changes. It's important to ensure that any modifications don't interfere with existing behavior while introducing new functionality.

In this section, you'll learn how to modify the teleporter mechanic to change the player's gravity when they exit a teleporter.

## Adding a Dropdown Variable

1. Open the *teleporter.gd* script, paste this under the **`landing_zone`** variable and save the script:

   ```gdscript
   # the enum limits the options that the variable can be
   enum ExitGravity { KEEP, DOWN, UP, LEFT, RIGHT }
   # auto assign the variable to a value which can
   # be later customized in the details panel
   @export var exit_gravity := ExitGravity.KEEP
   ```

2. Open the *teleporter.tscn* scene and verify that the Exit Gravity variable is in the details panel
   ![Exit Gravity Variable in the Details Panel](images/exit_gravity_variable.png)

## Modifying the Functionality

1. In the **`teleporter.gd`** script, copy and paste this segment into the `_on_body_entered` function right under **`body.global_position = tp_point`**:

   ```gdscript
   # this section check what value we've set the exit_gravity variable to
   if(exit_gravity == ExitGravity.UP):
       # This is for debugging, you can delete this later but it's nice
       # to have in case something gets broken down the road
       print("TELEPORTER ACTIVATED : gravity UP")
       # This is how we change the gravity that affects the actual world environment
       PhysicsServer2D.area_set_param(get_viewport().find_world_2d().space, PhysicsServer2D.AREA_PARAM_GRAVITY_VECTOR, Vector2.UP)
       # these two lines of code help us make sure that the jump functionality
       # stays consistent and that our character is oriented in the right position
       body.set_up_direction(Vector2.DOWN)
       body.rotation_degrees = 180
   elif(exit_gravity == ExitGravity.DOWN):
       print("TELEPORTER ACTIVATED : gravity DOWN")
       PhysicsServer2D.area_set_param(get_viewport().find_world_2d().space, PhysicsServer2D.AREA_PARAM_GRAVITY_VECTOR, Vector2.DOWN)
       body.set_up_direction(Vector2.UP)
       body.rotation_degrees = 0
   elif(exit_gravity == ExitGravity.LEFT):
       print("TELEPORTER ACTIVATED : gravity LEFT")
       PhysicsServer2D.area_set_param(get_viewport().find_world_2d().space, PhysicsServer2D.AREA_PARAM_GRAVITY_VECTOR, Vector2.LEFT)
       body.set_up_direction(Vector2.RIGHT)
       body.rotation_degrees = 90
   elif(exit_gravity == ExitGravity.RIGHT):
       print("TELEPORTER ACTIVATED : gravity RIGHT")
       PhysicsServer2D.area_set_param(get_viewport().find_world_2d().space, PhysicsServer2D.AREA_PARAM_GRAVITY_VECTOR, Vector2.RIGHT)
       body.set_up_direction(Vector2.LEFT)
       body.rotation_degrees = -90
   ```

2. Save the script with **ctrl+S** and add teleporters to a test level
3. Change the **Exit Gravity** variable to be different than the original gravity and verify it works by testing it in game!

Congrats! You’ve just added new functionality to an existing mechanic. This skill will allow you to make more advanced puzzles utilizing teleporters.

