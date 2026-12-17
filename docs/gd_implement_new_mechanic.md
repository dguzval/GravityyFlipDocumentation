# Implementing a New Game Mechanic

Gravity Flip features a variety of game mechanics that allow players to interact with the game world in different ways. Implementing a new mechanic can be challenging, as it often requires multiple components to work together to create the intended functionality.

In this section, you will learn how to implement a new bounce pad mechanic in Gravity Flip, allowing players to launch themselves into the air when interacting with it.

## Creating the Scene

1. Create a new scene and label it **`jumppad`** in the gravity flip project using one of the following:
   * Navigate to FileSystem, right click and create a new scene
   * Just above the viewport, click on the + button to create a new scene
2. In the scene dock create an AnimatedSprite2D and a CollisionShape2D

   ![AnimatedSprite2D and CollisionShape2D in the Scene Dock](images/jumppad_scene_dock.png)

3. In the AnimatedSprite2D details panel, click on the **SpriteFrames** variable and add a SpriteFrame
4. If it doesn’t automatically open, click on the **SpriteFrames** button at the bottom of the screen to open the AnimatedSprite2D editor
5. Near the top of the AnimatedSprite2D editor, click on the spritesheet button and select the **`tiles.png`** asset

   ![AnimatedSprite2D Editor](images/animatedsprite_editor.png)
6. Open the spritesheet editor and do the following:
   ![SpriteSheet Editor](images/spritesheet_editor.png)
   1. Change the **Size** to **`20px`** and **`20px`**
      ![SpriteSheet Editor Size Edit](images/edit_spritesheet_size.png)
   2. Select on the jumppads like in the image below and click **OK**
      ![Jumppad Sprites in Spritesheet](images/jumppad_spritesheet.png)
   3. Change the **FPS** to **`10.0`**
   4. Change the animation name to **`idle`**
   5. Create another animation named **`activated`** that utilizes these jumppads
7. In the CollisionShape2D details panel, add a **RectangleShape2D** in the Shape variable and adjust it to fit the smaller red portion of the jumppad
8. In the Scene Dock, right-click on the **Jumppad** node and **change type** to an **area2d** node
9. In the Details Panel of the **Jumppad** node, find **collision layer** and **mask** and click on **`2`**

   ![Jumppad Collision Layer and Mask Settings](images/jumppad_collision.png)

## Creating a Script

1. While the **Jumppad** node is highlighted in the Scene Dock, click on the **add script button** and **create the script**

   ![Add Script Button in Scene Dock](images/jumppad_add_script.png)

2. In the script, add a reference variable to your animated2dsprite and create a launch_strength variable by copy and pasting the following code:

   ```gdscript
   @onready var animation: AnimatedSprite2D = $AnimatedSprite2D
   @export var launch_strength := 450.0
   ```

3. With the Jumppad selected in the scene dock, navigate to the details panel and change the tab to **Node**

   ![Node Tab in Details Panel](images/jumppad_node_tab.png)

4. Double click on the **body_entered** signal and click **connect** on the popup menu
5. Copy and paste the following code in the `_on_body_entered` function that appears:

   ```gdscript
   # this signal checks if any type of body enters the jumppads area
   func _on_body_entered(body: Node2D) -> void:
       # this makes sure to check that the body is the player
       if(body.is_in_group("player")):
           # the body get's launched with this
           # amount of strength dependent on the
           # position of the jumppad, that way jumpppads can be placed on any
           # platform and still function as expected
           body.launch(-global_transform.y * launch_strength)
   ```

6. Navigate to the *player.gd* script and paste this global variable and function into the code:

   ```gdscript
   func launch(launch_vector: Vector2):
       velocity = launch_vector
   ```

Congrats! You’ve now created a new jumppad mechanic that you can utilize to create more complex puzzles. There are many other aspects to consider within building a new game mechanic and we’ll walk through those in the next steps.

