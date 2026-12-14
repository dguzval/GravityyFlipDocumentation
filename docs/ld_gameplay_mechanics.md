# Gameplay Mechanics of Gravity Flip

Gravity Flip contains numerous mechanics both visible and invisible to the user. For creating levels only those visible to the user are important, since all mechanics the user can see they can interact with. To build good levels, a general understanding of the mechanics functionality is required. You’ll go over each gameplay mechanic explaining how the user can interact with it, and it’s effects. Later on you’ll also walkthrough how to add each of these mechanics into a level.

## Gravity Buttons

Gravity buttons are the keystone mechanic to Gravity Flip. Player’s can interact with a gravity button by running onto or colliding with the button from any angle. When you interact with a gravity button, the entire level’s gravity changes to the direction that is predetermined by that specific gravity button. You can set this direction in the Godot Level Editor to one of four directions: UP, DOWN, LEFT, RIGHT which will determine the direction that the gravity will be pulling.

![Gravity Buttons](images/gravity_button.png)

## Exit Portals

Exit Portals are the most common mechanic found in Gravity Flip. Player’s can interact with a Exit Portal by colliding or running into it from any angle. When you enter an Exit Portal you’re transported to the next level or to the victory page. The portal will automatically place you in the next level if one exists, based on the title of the current level. For example, if your scene is titled **`level_5.tscn`** and you enter through an exit portal, the level will automatically send you to **`level_6.tscn`**. However, if there is no level 6, you’ll be placed in the victory page since you’ve successfully gone through all of the levels.

![Exit Portals](images/exit_portal.png)

## Keys

Keys go hand in hand with Exit Portals. Player’s can interact with a Key by colliding or running into it from any angle. When you interact with a key, it will disappear and play a noise to signify you’ve collected it. It’s important to note that introducing a key into a level will automatically hide and disable the exit portal until all keys are collected.

![Keys](images/key.png)

## Pushable Box

Pushable boxes are a fun way to increase the puzzle difficulty in a level. Player’s can interact with a pushable box by going on one of it’s sides and pushing towards it. When you interact with a pushable box, it will move based on the direction that you’re pushing it. Pushable boxes are also affected by gravity buttons so they can move across the screen if the gravity changes in an instant. Make sure to remember that when working on levels.

![Pushable Box](images/movable_box.png)

## Pressure Plate

Pressure plates go hand and hand with keys. Player’s can interact with a pressure plate, by standing on top of the pressure plate or pushing a box onto it. When you interact with a pressure plate, the plate will change from a hollow square to a filled-in square. It’s important to note that introducing a pressure plate into a level will also automatically hide all the keys within the level as a result. When all pressure plates in a level are pressed then all keys will be visible until a pressure plate is no longer pressed.

![Pressure Plate](images/pressure_plate.png)

## Passable Platforms

Passable Platforms are uniquely difficult mechanic added in Gravity Flip. Player’s can interact with a passable plate, by going through the platforms based on the direction of the arrow. When you interact with a passable platform, the platform will let you go through it from a single direction, however from the opposite direction it will cause a collision. It’s important to note that the same rules apply for the movable box when it interacts with a passable platform.

![Passable Platforms](images/passable_platform.png)

## Teleporters

Teleporters are the last mechanic that has been added into Gravity Flip. Player’s can interact with a teleporter, by running or jumping into it from any angle, similar to a Exit Portal. When you enter a teleporter, you will be transported to the teleporter that is connected to it. Teleporters do not automatically connect to another teleporter, so one must be assigned in the Godot Scene Editor. It’s also important to note that since teleporters are reliant on each other for functionality, you cannot simply add one teleporter into an editor; at least two can be added.

![Teleporters](images/teleporter.png)
