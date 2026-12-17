# Updating Level State

As you progress through a game, there are various interactions and collectibles that need to be tracked. As the player interacts with the game world, the game state changes to reflect those actions. In Gravity Flip, it's important to keep track of these interactions to determine the player's current progress and what needs to happen next. This is where the LevelState system comes in. It acts as a central hub for tracking and managing changes throughout the level.

This section will cover how to update the level state. We'll walk through creating a function to change gravity, adding a variable to track the current gravity value, and updating the existing gravity-changing mechanics to use this new functionality.

## Modifying the LevelState

1. Open the **`level_state.gd`** script
2. Add this variable just below the `save_location` constant to always grab the player variable from a level

   ```gdscript
   @onready var player : CharacterBody2D = $"../Player"
   ```

3. Add an enum and variable just below the current variables in the script

   ```gdscript
   ####OTHERVARIABLES########
   # The different options that our gravity will be and the currentGravity
   # which will default to pull players down
   enum GravityDirection {DOWN, LEFT, RIGHT, UP}
   var currentGravity = GravityDirection.DOWN
   ```

4. Within the script copy and paste the function at the end of the script:

   ```gdscript
   # Changes the direction gravity pulls in the game. It updates the world's
   # gravity, tells the player which way is "up" for jumping, and rotates the
   # player so they sprite is oriented the right way
   func change_gravity(gravity_direction : GravityDirection, player: Node2D):
       # the if and elif statements ask what direction gravity should pull
       if(gravity_direction == GravityDirection.UP):
           # this is what changes the gravitational physics of the level scene
           PhysicsServer2D.area_set_param(get_viewport().find_world_2d().space, PhysicsServer2D.AREA_PARAM_GRAVITY_VECTOR, Vector2.UP)
           # setup what is up to the player so that jumping works
           # and rotate the sprite as needed
           player.set_up_direction(Vector2.DOWN)
           player.rotation_degrees = 180
           # change the gravity tracker to the new gravity direction
           currentGravity = gravity_direction
       elif(gravity_direction == GravityDirection.DOWN):
           PhysicsServer2D.area_set_param(get_viewport().find_world_2d().space, PhysicsServer2D.AREA_PARAM_GRAVITY_VECTOR, Vector2.DOWN)
           player.set_up_direction(Vector2.UP)
           player.rotation_degrees = 0
           currentGravity = gravity_direction
       elif(gravity_direction == GravityDirection.LEFT):
           PhysicsServer2D.area_set_param(get_viewport().find_world_2d().space, PhysicsServer2D.AREA_PARAM_GRAVITY_VECTOR, Vector2.LEFT)
           player.set_up_direction(Vector2.RIGHT)
           player.rotation_degrees = 90
           currentGravity = gravity_direction
       elif(gravity_direction == GravityDirection.RIGHT):
           PhysicsServer2D.area_set_param(get_viewport().find_world_2d().space, PhysicsServer2D.AREA_PARAM_GRAVITY_VECTOR, Vector2.RIGHT)
           player.set_up_direction(Vector2.LEFT)
           player.rotation_degrees = -90
           currentGravity = gravity_direction
   ```

5. Add this line at the end of **`reset_for_level`** to make sure that it resets on level change

   ```gdscript
   currentGravity = GravityDirection.DOWN
   ```

## Updating Current Gravity Mechanics

1. Open up the **`gravity_button.gd`** script and replace the code that changes gravity to rely on `change_gravity`
2. Open up the **`teleporter.gd`** script and replace the code that changes gravity to rely on `change_gravity(...)`
