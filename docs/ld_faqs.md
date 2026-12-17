# Frequently Asked Questions (FAQ)

## How come I keep falling through the platform in my level?

Falling through platforms is a result of not adding a physics layer to your **`TileMapLayer`**. To fix this issue, add a physics layer in the details panel of your **`TileMapLayer`**. For a step-by-step walkthrough, see the [Configuring Tileset Physics section](ld_create_new_level.md#configuring-tileset-physics).

## Why isn’t my Gravity Button changing gravity?

If your gravity button isn’t changing gravity this could be a result of two things:

* The gravity button hasn’t been configured to the direction you expected
* The gravity button’s collision isn’t working as expected

To fix this issue:

1. Make sure that **`gravity_button.tscn`** has a blue collision shape and has both the collision layer and mask on 2.
2. If the gravity button scene is correct, navigate to the gravity button node in your level and modify the **Gravity Change** field to the direction you want the gravity to pull.

> **Note:** Gravity Change only accepts the following values → `UP, LEFT, RIGHT, DOWN`

## Why does my game crash when I jump into a teleporter?

If you’re game is crashing when you jump through a teleporter it’s most likely caused by it not being connected to another teleporter. This could be a result of two things:

* The landing zone wasn’t assigned to anything.
* The landing zone was assigned to a game object that isn’t a teleporter.

To fix this issue:

1. Click on the teleporter node in the Scene Dock.
2. Navigate to the details panel and find the **landing zone** variable.
3. Connect a teleporter by dragging another teleporter node from the Scene Dock into the landing zone box or by clicking the box and selecting the correct teleporter node.

## Can I modify a level after it has been committed to the repository?

Yes, you can modify a level after it has been committed to a repository by creating a new pull request. To create a new pull request navigate to the [Publishing your Level to Gravity Flip section](ld_publish_level.md#publishing-your-level-to-gravity-flip)

## Why does the Movable Box get stuck on platforms/walls when I push it in my level?

If the pushable box is getting stuck on platforms or walls this is most likely due to an issue with the physics layer of your **TileMapLayer**. To fix this issue run the BakedCollision script utilizing **`baked_collisions.tscn`**. For a step-by-step walkthrough, navigate to the [Running the Script section](ld_run_baked_collisions.md#running-the-script).

## How should I name my level so the exit portal leads to it? What happens if I skip a number?

All levels must follow the same format: **`level_x.tscn`**, where *x* represents the level number. When creating the level title, make sure that you use the lowest available number that comes next in the ordering. If you do end up skipping a number, then the level will be skipped when someone goes through the whole game and instead the user will go to the victory page.

## Do I need to re-run the baked collisions script after I edit tiles?

It depends. You only need to re-run the baked collisions script if you added or removed tiles that would result in different collision shapes, or in additional collision shapes. For example, you removed a tile in the bottom area of a platform or you added a new platform.

To re-run the baked collisions script::

1. In the **`TileMapLayer`** details panel, open the **`TileSet`** and re-create a physics layer
2. Click on the **`TileSet`** tab at the bottom of the editor, and open **`Paint`** to add the collisions back to the tiles
3. Rebuild the the level utilizing the updated tiles with collisions

Once these steps are completed you may rebuild the level. For more details on how you can rebuild the TileSet physics navigate to the [Configuring Tileset Physics section](ld_create_new_level.md#configuring-tileset-physics). For more details on how to re-run the baked collisions script navigate to **Running the Baked Collisions** section.

## Why can't I see the game object when I play the level?

If you can’t see your exit portal, it’s most likely because you added keys to your level. Adding keys automatically hides the exit portal until the player picks up the keys. If you don’t see your keys, it’s most likely because you added a pressure plate to your level. Adding a pressure plate will hide the first key added to your level.

If neither of these are true or you’re dealing with a different game object, then you most likely hid the object in the scene dock. To fix this you should:

1. Find the node of the game object that you found in the SceneDock.
2. Look to the right of the node and make sure that the eyelid is open and not closed.

If this doesn’t fix your issues, see [Reporting an Issue](ld_reporting_issue.md#reporting-an-issue)
