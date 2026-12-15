# Creating a New Level in Godot

Now that you have Gravity Flip installed and running on your computer you should be able to create any levels you want within it. This guide will still walk you through how to do everything with what’s already inside of Gravity Flip, but in case you’re interested we’re going to show you how to setup new tilesets and how to begin creating a level. Now tilesets are the blocks that is utilize inside of gravity flip, it’s what the character runs around on. Gravity Flip already has tilesets within the project, but this section will walk you through how to import a tileset in case you’re interested in diversifying the look of Gravity Flip.

## Finding and Importing a Tileset (Optional)

1. Navigate to your default browser and search [itch.io](http://itch.io). Itch.io is a common game website for indie games and assets.
2. On the left handside, find **Game Assets** and click on it to narrow all searches to assets for a game

   ![Itch.io Game Assets Filter](images/itch_game_assets.png)

3. In the search bar type in and enter the following
   1. **`16x16`** to narrow down all assets to those following a 16x16 pixel proportions
   2. **`Tileset`** to narrow down assets to tilesets only
4. Download a tileset of your choosing
5. If you don’t want to search for a tileset but still want to import a new tileset, then navigate here : [https://marcopg.itch.io/sci-fi-lab-starter-pack-16x16-pixel-art](https://marcopg.itch.io/sci-fi-lab-starter-pack-16x16-pixel-art)
6. Once downloaded, drag the tileset file into the **`assets`** folder

   ![Dragging Tileset into Assets Folder](images/asset_folder.png)

## Creating a Scene

1. In the FileSystem near the bottom left, find the **`levels`** folder and right click on it to open up a small menu of options

   ![Right Click Levels Folder](images/levels_folder_menu.png)

2. Click on **+ Create New** to see a sidepanel with the different types of content you can create

   ![Create New Menu](images/create_new_menu.png)

3. In the sidepanel, click on **Scene** to open up a Create New Scene Menu

   ![Create New Scene Option](images/create_new_scene.png)

4. In the Scene Name text field type in **`level_24`** and click **OK**

## Setting up a TileSet in your Level

1. In the top left side of the deck in your Scene Dock, right click on the **Level24** node and select **+ Add New Child** to open up a new node menu

   ![Add New Child Node](images/add_new_child.png)

2. In the Create New Node menu, click on the text box and search for **`TileMapLayer`** and click **Create** to add it to your scene

   ![Create TileMapLayer Node](images/create_tilemaplayer.png)

3. If the **TileMapLayer** node isn’t selected in the SceneDock, click on it
4. In the details panel on the righthand side, click on the **<empty>** box right next to the Tile Set.

   ![Empty Tile Set Box](images/tileset_empty.png)

5. In the small panel click on **TileSet**

   ![Select TileSet](images/select_tileset.png)

6. At the bottom of your screen you should see the TileMapLayer Editor, click on the **TileSet** button

   ![TileMapLayer Editor TileSet Button](images/tilemaplayer_tileset_button.png)

7. Now find a tileset png in the project and drag it into the Tile Sources column. A popup should appear

   ![Drag Tileset PNG into Tile Sources](images/tileset_sources.png)

8. Click **yes** on the popup menu

## Configuring Tileset Physics

1. In the Details Panel of your TileMapLayer, click on the **Tileset** box to open up TileSet options

   ![TileSet Options in Details Panel](images/tileset_options.png)

2. Click on the **Physics Layer** Dropdown and then click on **+ Add Element**

   ![Add Physics Layer Element](images/add_physics_layer.png)

3. In the TileMapLayer Editor, click on the tileset png you want to configure
4. Near the top of the editor, click on the **Paint** button
5. Click on the **Select a Property Editor** and click on **Physics Layer 0**. The editor will slightly change with a blue square representing the collision box

   > **Note:** You can customize the collision box utilizing the Painting tools within this editor. We’re going to focus on simple collision squares for platforms so we won’t modify it here, but we’ll explain the tools you can use to customize collisions in the Conceptual Overview.

6. Click on all of the tiles that fit perfectly within one tile

## Adding Tilesets to Scene

1. At the bottom of TileMapLayer Editor, click on **Tilemap**
2. If the Line Tool isn’t highlighted blue either click on the pen icon ( 🖋️) or press **L** on your keyboard
3. Click on the tile that you want to add to the scene
4. Move your mouse onto the scene and click to place it within the level
5. If you want to view the grid lines, click on the grid icon in the top left of the TileMapLayer Editor

Now that you know how to add tiles to your scene and have some basic physics to them, you can begin designing your level. Don’t be afraid to mix in different tilesets from the existing Gravity Flip levels.

?> **Note:** Our player can jump 2 blocks high and roughly 3 blocks wide. Try to keep this in mind when developing your level.