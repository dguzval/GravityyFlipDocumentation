# Understanding Gravity Flip's Structure & User Flow

Gravity Flip has a lot of different components that are all working together. Within the project you can review all of these components in-depth and learn how they work on their own. However, what makes each of these components useful and important is how they interact with the user while the game is progressing. Any interaction that the user makes is directly tied to an existing function of Gravity Flip, and any important interactions are tracked both within the game and within an external database.

This section will show you the existing folder structure of Gravity Flip, alongside the user flow that Gravity Flip has and how it interacts with some of these major components

## User Flow

![Gravity Flip User Flow](/images/user_flow.png)

## Folder Structure

```text
GravityFlip/
|———— assets/ #contains game assets (audio, images, sprites, tilesets)
|———— docs/ #contains exported game for web
|———— levels/ #contains all game levels
|———— scenes/ #contains all game objects and important systems
|———————— FirebaseManager.tscn
|———————— LevelState.tscn
|———————— RunTimer.tscn
|———— scripts/ #contains all scripts connected to game objects and systems
|———————— gravity_button.gd
|———————— exit.gd
|———————— firebase_manager.gd
|———————— levelmanager.gd
```

