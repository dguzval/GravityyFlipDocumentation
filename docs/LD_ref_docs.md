# Frequently Asked Questions (FAQs)

### **How come I keep falling through the platform in my level?**

Falling through platforms is a result of not adding a physics layer to your **`TileMapLayer`**. To fix this issue add a physics layer in the details panel of your **`TileMapLayer`**. For a step-by-step walkthrough navigate to the Configuring Tileset Physics section

### **Why isn’t my Gravity Button changing gravity?**

If you’re gravity button isn’t changing gravity this could be a result of two things:

1. The gravity button hasn’t been configured to the direction you expected   
2. The gravity button’s collision isn’t working as expected

To fix this issue you should:

1. make sure that **`gravity_button.tscn`** has a blue collision shape and has both the collision layer and mask on 2  
2. If the gravity button scene is correct, then navigate to the gravity button node in your level and modify the **Gravity Change** field to what direction you want the gravity to pull   
3. 

Note: Gravity Change only accepts the following values → `UP, LEFT, RIGHT, DOWN`

### **Why does my game crash when I jump into a teleporter?**

If you’re game is crashing when jumping through a teleporter it’s most likely caused by it not being connected to another teleporter. This could be a result of two things:

1. The landing zone wasn’t assigned to anything   
2. The landing zone was assigned to a game object that isn’t a teleporter

To fix this issue you should:

1. Click on the teleporter node in the Scene Dock  
2. Navigate to the details panel and find the **landing zone** variable  
3. Connect a teleporter by dragging another teleporter node from the Scene Dock into the landing zone box or by clicking the box and selecting the correct teleporter node

### **Can I modify a level after it has been committed to the repository?**

Yes, you can modify a level after it has been committed to a repository. However this does mean that you may need to create a new pull request so that the new edits get published as well. To create a new pull request navigate to the Publishing your Level to Gravity Flip section

### **Why does the Movable Box get stuck on platforms/walls when I push it in my level?**

If the pushable box is getting stuck on platforms or walls this is most likely due to an issue with the physics layer of your **TileMapLayer**. To fix this issue you need to run the BakedCollision script utilizing **`baked_collisions.tscn`**. For a step-by-step walkthrough navigate to the Running the Script section.

### **How should I name my level so the exit portal leads to it? What happens if I skip a number?** 

All levels must follow the same format: **`level_x.tscn`**, where *x* represents the level number. When creating the level title you make sure that you use the lowest available number that comes next in the ordering. If you do end up skipping a number then playing the level will be skipped when someone goes through the whole game. 

### **Do I need to re-run the baked collisions script after I edit tiles?** 

It depends. You only need to re-run the baked collisions script if you added or removed tiles that would result in different collision shapes, or in additional collision shapes. For example, you removed a tile in the bottom area of a platform or you added a new platform.

If you need to re-run the baked collisions script then there are needed steps you must do prior:

1. In the **`TileMapLayer`** details panel, you should open up the **`TilSet`** and re-create a physics layer  
2. Click on the **`TileSet`** tab at the bottom of the editor, and open up **`Paint`** to add the collisions back to the tiles  
3. Rebuild the the level utilizing the updated tiles with collisions

Once all of these are completed you may rebuild the level. For more details on how you can rebuild the TileSet physics navigate to the **Configuring Tileset Physics** section. For more details on how to re-run the baked collisions script navigate to **Running the Baked Collisions** section. 

### **Why can't I see the game object in when I play the level?** 

If you can’t see your exit portal it’s most likely because you added keys to your level. Adding keys automatically hides the exit portal until the player picks up the keys. If you don’t see your keys it’s most likely because you added a pressure plate to your level. Adding a pressure plate will hide the first key added to your level.

If neither of these are true or you’re dealing with a different game object, then you most likely hid the object in the scene dock. To fix this you should:

1. Find the node of the game object that you found in the SceneDock  
2. Look to the right of the node and make sure that the eyelid is open and not closed

If this doesn’t fix your issues then please navigate to the **Reporting an Issue** section

# Gameplay Mechanic Guide

| Mechanic Name | File Name | Description | Configurable Setttings | Tips |
| :---- | :---- | :---- | :---- | :---- |
| Gravity Button | `gravity_button.tscn` | Button to change gravity | Gravity Change | Gravity Change only accepts values \- **`UP, DOWN, LEFT, RIGHT`** |
| Key | `key.tscn` | Key to unlock exit portal | N/A | Keys can be placed anywhere but they must all be collected to unlock exit portal |
| Exit Portal | `exit.tscn` | Portal to take player to next level or victory screen | N/A | If a player touches any part of the portal they will exit the level |
| Movable Box | `movable_box.tscn` | Box to push around the level | N/A | Pushable boxes cannot tip over, but they can get stuck against walls |
| Pressure Plate | `pressure_plate.tscn` | Pressure plate to unlock keys | N/A | Pressure plates, are instantly switched on and off when colliding with an object |
| Passable Platform | `platform.tscn` | Platform that a player or box can go through from one side | N/A | The arrow shows what direction you can go through  |
| Teleporter | `teleporter.tscn` | Teleporter that a player can jump through to land in another location | Landing Zone | Landing Zones must be set to a teleporter |

### 

# Glossary 

**`Collision Shape:`** The blue outline showing the area of an object that can be touched or collided with   
**`FileSystem:`** The panel showing the project’s folders and files  
**`Ghost Collision:`** A bug where players and objects collide with a surface that isn't there  
**`Inspector:`** The panel for viewing and editing the selected node's settings  
**`Node:`** A single unit of functionality. Scenes are made up of nodes  
**`Physics Layer:`** The TileSet setting that gives tiles collision  
**`Scene:`** A collection of nodes saved as a **`.tscn`** file. Every level and game object is a scene  
**`Script:`** A **`.gd`** file that adds different behaviors and functionality to objects and systems  
**`Scene Dock:`** The panel listing every node in the current scene  
**`Soft-Locking:`** A term used to indicate that the player can no longer progress due to in-game blockers  
**`Transform:`** A node's position, rotation, and scale  
**`Tile:`** A single 16x16 square used to build platforms and walls  
**`TileSet:`** A collection of tiles created from an image, used to build levels  
**`TileMapLayer:`** The node you paint tiles onto to build a level's layout  
**`2D Viewport:`** The center panel of the editor, where you build and interact with the level

# Reporting an Issue

If at any point in your development process you encounter any issue that you can’t solve, please follow these instructions to notify the developer team:

1. Go to the Gravity Flip Github Repo ([https\://github.com/dguzval/GameCapstone](https://github.com/dguzval/GameCapstone))  
2. Navigate to the **Issues** Tab  
3. Click on New Issue and add preface your issue title with **`Level Design:`** before writing the title of the issue  
4. Describe the issue in as much detail as possible (include steps to reproduce, what you expected, and what actually happened)  
5. Attach screenshots, videos, or logs if they help