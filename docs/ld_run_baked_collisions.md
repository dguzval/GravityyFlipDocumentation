# Running the Baked Collisions Script

In order to create a level within Gravity Flip you don’t need to understand a whole lot about Godot’s physics besides the fact that it’s extremely complex. This complexity is meant to make games run smoother but can also add unexpected bugs like Ghost Collisions. Ghost Collisions are a common bug within game design where a player collides with an object or surface that is not there. Within Gravity Flip these collisions can occur causing many issues with pressure plates and movable boxes specifically. To resolve this we’ve found an online script to remove these collisions. In this section we’ll walk you through how to run the script and ensure you limit ghost collisions.

## Running the Script

1. In the FileSystem, find **`baked_collisions.tscn`**
2. Drag it onto the scene
3. If the **`baked_collisions`** node is not selected, click on it in the Scene Dock
4. In the details panel, find **Tilemaplayers Nodepath** and click on the property box next to it to open a small menu.
5. Click on the **Add Element** box. The property should now update with a new **Assign** button
6. Click on the **Assign** button to assign a tilemaplayer to bake collisions into. A popup menu should appear
7. Select on the **tilemaplayer** that your player interacts with and click **OK**
8. In the Details Panel, find **Run Script** and click on the empty box to the right of it. Collision shapes will now be generated in your scene dock and the **Run Script** box should be unchecked.

## Cleaning up the Physics Layer

1. In the scene dock, click on your **tilemaplayer**
2. In the details panel, click on the **physics layer** dropdown if it’s not already opened
3. Click on the trash can next to the **physics layer** property to delete the old physics connected to your tiles

> **Note:** This last step is required to get rid of most of the ghost collisions within the project.
