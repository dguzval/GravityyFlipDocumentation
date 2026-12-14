# Overview

This guide is meant for level designers wanting to add levels inside of Gravity Flip. Throughout this guide we’ll walk you through building and designing a level within Gravity Flip. You’ll learn all the necessary steps to building, designing, publishing a fully integrated level in Gravity Flip.

# Setting up the Gravity Flip Environment

We’re going to walk you through how to setup your computer with all of the necessary installs and tools. Once you have everything installed we’ll make sure you can run Gravity Flip.

## Installing Godot

1. Navigate to the Godot Engine Download Archives Page ([godotengine.org/download/archive/](http://godotengine.org/download/archive/))
2. Scroll down till you find the download **4.5.1-stable** and click the download button. This will take you to the 4.5.1 stable download page
3. To begin downloading the correct version, find your computers operating system and click on the **Standard** button to the right of it
4. Once the download finishes, open the folder using your computers native folder system
5. Extract the contents of the folder to be able to run the project on your computer

## Installing Git onto your Computer

1. Go to your desktop search bar and type in one of the following: **`command prompt`** or **`windows powershell`**. When you click enter a black window should pop up onto your desktop
2. In this command prompt type in: **`git --version`**, then hit enter
3. If you see an output that starts with *“git version …”*, then you have github on your computer and can move on to Cloning the Github Repository
4. Navigate to the Git Install page ([https://git-scm.com/install/](https://git-scm.com/install/))
5. Click on your operating system and follow the steps listed

## Cloning the Github Repository

1. Navigate to the Gravity Flip Repository ([github.com/dguzval/GameCapstone](http://github.com/dguzval/GameCapstone))
2. If you don’t have a Github account, create an account before moving forward
3. Click on the **<>Code** button
4. Copy the https url to your clipboard
5. Open up the command prompt/terminal
6. Type out **`git clone`** and then paste the repository url
7. Press enter and you’ll have downloaded Gravity Flip to your computer

## Opening the Project and Running

1. Open File Explorer and search for the folder called GameCapstone. This is where your local version of Gravity Flip is stored
2. Click on the search bar in your File Explorer to copy the project's path

   > **Note:** The Projects path is unique to a person's computer. This depends on where you decided to import the project. If you followed the steps exactly the project should be something similar to `C:\Users\YOURLAPTOPUSER\GameCapstone`

3. Open up the Godot Engine by searching it up in your desktop browser
4. In the top left part of the interface, you should see a button that says **Import**. Click on it to open up a file explorer within the Godot Engine

   ![Godot Import Button](images/godot_import_button.png)

5. In the search bar at the top of the new menu, paste in the project’s path and click enter. You should see the files in the menu change to what’s inside of Gravity Flip

   ![Godot File Explorer Path](images/godot_import_path.png)

6. At the bottom of the screen click on Select Current Folder a new pop-up should appear saying: Valid project found at path.

   ![Select Current Folder Popup](images/godot_select_folder.png)

7. Click Import to have Gravity Flip set up within your Godot Engine
8. If the project doesn’t automatically open, double click on the new project tab to open the project
9. In the top right corner of the project editor, click on the play button to run Gravity Flip locally

   ![Godot Play Button](images/godot_play_button.png)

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

## Setting up a tileset in your Level

1. In the top left side of the deck in your Scene Dock, right click on the **Level24** node and select **+ Add New Child** to open up a new node menu

   ![Add New Child Node](images/add-new-child.png)

2. In the Create New Node menu, click on the text box and search for **`TileMapLayer`** and click **Create** to add it to your scene

   ![Create TileMapLayer Node](images/create-tilemaplayer.png)

3. If the **TileMapLayer** node isn’t selected in the SceneDock, click on it
4. In the details panel on the righthand side, click on the **<empty>** box right next to the Tile Set.

   ![Empty Tile Set Box](images/tileset-empty.png)

5. In the small panel click on **TileSet**

   ![Select TileSet](images/select-tileset.png)

6. At the bottom of your screen you should see the TileMapLayer Editor, click on the **TileSet** button

   ![TileMapLayer Editor TileSet Button](images/tilemaplayer-tileset-button.png)

7. Now find a tileset png in the project and drag it into the Tile Sources column. A popup should appear

   ![Drag Tileset PNG into Tile Sources](images/tileset-sources.png)

8. Click **yes** on the popup menu

## Configuring Tileset Physics

1. In the Details Panel of your TileMapLayer, click on the **Tileset** box to open up TileSet options

   ![TileSet Options in Details Panel](images/tileset-options.png)

2. Click on the **Physics Layer** Dropdown and then click on **+ Add Element**

   ![Add Physics Layer Element](images/physics-layer-add.png)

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

# Configuring Gameplay Mechanics

With a foundation of being able to design a level with tiles, you also need to consider gameplay mechanics in your designs. Make sure that there is enough space for these different gameplay mechanics. In this section, we’ll go over how to add these gameplay mechanics to your scene, and any extra steps that might be needed.

## Adding Game Object to Level

Most objects in Gravity Flip follow the same process when being added to a level:

1. In the FileSystem, locate the object's **`.tscn`** file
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

?> **Note:** Only four values are supported, and they must be written in all caps: **`RIGHT, UP, DOWN, LEFT`**

**Teleporter**

Teleporters require two objects to function. One acts as the entrance, while the other acts as the landing zone.

1. Add a second teleporter to your scene. You can either drag another **`teleporter.tscn`** into the scene or select your existing teleporter in the Scene Dock and press **Ctrl + D** to duplicate it
2. Select the first teleporter and locate **Landing Zone** in the Details Panel
3. Assign the second teleporter as its landing zone by by dragging the teleporter node from the Scene Dock into the **Assign…** box or by clicking the box and selecting the node

!> **Note:** The Landing Zone must reference another teleporter. Leaving it unassigned or assigning a different type of game object will cause the game to crash when a player enters the teleporter.

# Running the Baked Collisions Script

In order to create a level within Gravity Flip you don’t need to understand a whole lot about Godot’s physics besides the fact that it’s extremely complex. This complexity is meant to make games run smoother but can also add unexpected bugs like Ghost Collisions. Ghost Collisions are a common bug within game design where a player collides with an object or surface that is not there. Within Gravity Flip these collisions can occur causing many issues with pressure plates and movable boxes specifically. To resolve this we’ve found an online script to remove these collisions. In this section we’ll walk you through how to run the script and ensure you limit ghost collisions.

## Running the Script

1. In the FileSystem, find **`baked_collisions.tscn`**
2. Drag it onto the scene
3. If the **`baked_collisions`** node is not selected, click on it in the Scene Dock
4. In the details panel, find **Tilemaplayers Nodepath**
5. Click on the **Add Element** box. The property should now update with a new **Assign** button
6. Click on the **Assign** button to assign a tilemaplayer to bake collisions into. A popup menu should appear
7. Select on the **tilemaplayer** that your player interacts with and click **OK**
8. In the Details Panel, find **Run Script** and click on the empty box to the right of it. This will generate Collision shapes in your scene dock and will uncheck the **Run Script** box

## Cleaning up the Physics Layer

1. In the scene dock, click on your **tilemaplayer**
2. In the details panel, click on the **physics layer** dropdown if it’s not already opened
3. Click on the trash can within the **physics layer** property to delete the old physics connected to your tiles

?> **Note:** This last step is required to get rid of most of the ghost collisions within the project.

# Testing and Validating a Level

You might not be finished designing your level yet, and that's okay! Testing is something you can (and should) do throughout the development process. It is an important part of level design because it helps you identify potential issues, evaluate difficulty, and determine whether players can successfully complete your level. Without testing, it can be difficult to tell whether a puzzle is too challenging, whether the level is properly designed, or whether players can navigate it as intended.

This section will walk you through how to test and validate your level without having to play through the entire game each time.

## Running your Level

1. If your level isn’t open in Godot, open it so that your scene shows up in the viewport
2. If you haven’t added a player to your level, navigate to the FileSystem and find **`player.tscn`** and drag it onto your scene
3. Near the top of the viewport, you’ll see the title of your scene, right click on that title to open up a menu of options
4. Click on **Play This Scene** to begin running your level. A game viewport should popup with your level running

## Validating your Level

1. Play the level as if you know the puzzle
2. If there is any issues with placement of game objects either, exit the game viewport and do one of the following:
   * Click on the game object you want to move, and orient it using the **Transform** option in the details panel
   * Click on the game object you want to move, and use the options in the top left side of the scene editor viewport to scale, rotate or move the object

# Publishing your Level to Gravity Flip

Now that you’ve finished designing, developing and testing your level. It’s time to publish it to Gravity Flip’s repository. Now you won’t automatically be able to publish it, the owners will have to review your design before letting you push it to development. However, the process for you should be straightforward.

This section will go over how you can set up your level for review by owners

1. Open the terminal, command prompt, or powershell on your desktop
2. Find the path to your local repository and type in the following command into the terminal:

   ```bash
   cd YOUR_LOCAL_PATH
   ```

3. In your repository, type in the following command in the terminal to check any changes stored on your computer. You should see files that are labeled as untracked files. These should be files that you’ve added within the project.

   ```bash
   git status
   ```

4. Type in the following command to name your branch

   ```bash
   git branch level_24
   ```

   > **Note:** You can name the branch whatever you want however keeping the title focused on what you’ve worked on is the best format

5. Type in the following command to switch to the branch that you just created

   ```bash
   git switch level_24
   ```

6. For each of the files that were labeled untracked, do the following until all files are added:

   ```bash
   git add FILE_PATH
   ```

7. If all files are added you should now add a commit message to your branch by doing the following:

   ```bash
   git commit -m "added new level"
   ```

8. Type in the following to push the changes to the repository branch

   ```bash
   git push --set-upstream origin new_level
   ```

9. Open up github, and click on the **compare & pull request** to write a summary of your added files and changes and make a pull request for the owners to review

   ![GitHub Compare and Pull Request](images/github-pull-request.png)