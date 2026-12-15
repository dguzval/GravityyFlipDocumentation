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
