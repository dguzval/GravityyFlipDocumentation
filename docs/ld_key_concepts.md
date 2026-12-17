# Key Concepts

## What is a Node?

A node is a single unit of functionality that can be combined to create new game objects and scenes. You can think of nodes as templates of code that have pre-built functions for you to use and manipulate as needed.

Within Gravity Flip, nodes are essential to every aspect of the game. As a level designer, you’ll be utilizing different nodes to help create levels. Most of the nodes you’ll be dealing with will be TileMapLayer, Node2D, and Camera2D. You’ll learn more how you’ll use these in the [task documentation](LD_task_docs.md).

## What is a Scene?

A scene is a collection of nodes that are arranged in a way to define some reusable game object or environment. Scenes will have one root node, and can have as many subnodes with them. Scenes can create any game object, system, or User Interface within Godot. They are contained within files ending in `.tscn`.

Within Gravity Flip, scenes are what create every level and game object. As a level designer, most of your work will be within Scenes since this is where you’ll be able to create levels.

## What is a Script?

A script is a piece of code that tells a game object how to behave and respond. Scripts are usually connected to Nodes to give them more functionality besides what’s built into the nodes themselves. Scripts can be written in C# or GDScript which is Godot’s built-in language.

Within Gravity Flip, scripts are typically connected to each game mechanic. As a level designer you won’t interact with any of the scripts directly. It’s important that you do not modify any of the scripts or remove any of the scripts from their game object, as that could break a function within the game. All scripts that you’ll see inside Gravity Flip are written using GDScript and have a file extension `.gd`.

## What is a Sprite?

A sprite is an image that represents a game object or character.Sprites can be combined so that when played sequentially they display an animation. Sprites are utilized as a way to make your game look nice and give life to the interactions within.

Within Gravity Flip, you won’t be dealing with many of the spritesheets besides those that are connected to a game object.

## What is a TileSet?

A TileSet is a collection of tiles that can be used to create game levels. The tileset usually gets the tiles from tilesheet images, usually in a `png` format. The TileSet allows developers and designers to customize how players interact with the different tiles.