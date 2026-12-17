# Configuring Gameplay Mechanics

With a foundation of being able to design a level with tiles, you also need to consider gameplay mechanics in your designs. Make sure that there is enough space for these different gameplay mechanics. In this section, we’ll go over how to add these gameplay mechanics to your scene, and any extra steps that might be needed.

## Adding Game Object to Level

Most objects in Gravity Flip follow these steps when being added to a level:

1. In the FileSystem, locate the object's **`.tscn`** file inside the **`scenes`** folder
2. Drag the file into your scene. Its collision area should appear in blue
3. Position and orient the object using the **Transform** dropdown in the Details Panel

Use these steps for the following objects:

* Exit Portal (**`exit.tscn`**)
* Gravity Button (**`gravity_button.tscn`**)
* Key (**`key.tscn`**)
* Movable Box (**`movable_box.tscn`**)
* Pressure Plate (**`pressure_plate.tscn`**)
* Passable Platform (**`platform.tscn`**)
* Teleporter (**`teleporter.tscn`**)

## Configuring Individual Objects

Some objects have additional settings that you can modify through the Details Panel.

**Gravity Button**

1. Find Gravity Change in the Details Panel and enter the direction you want gravity to change

> **Note:** Only four values are supported, and they must be written in all caps: **`RIGHT, UP, DOWN, LEFT`**

**Teleporter**

Teleporters require two objects to function. One acts as the entrance, while the other acts as the landing zone.

1. Add a second teleporter to your scene. You can either drag another **`teleporter.tscn`** into the scene or select your existing teleporter in the Scene Dock and press **Ctrl + D** to duplicate it
2. Select the first teleporter and locate **Landing Zone** in the Details Panel
3. Assign the second teleporter as its landing zone by by dragging the teleporter node from the Scene Dock into the **Assign…** box or by clicking the box and selecting the node

> **Note:** The Landing Zone must reference another teleporter. Leaving it unassigned or assigning a different type of game object will cause the game to crash when a player enters the teleporter.