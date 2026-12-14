# Key Components of Gravity Flip

There are certain systems that we’ve built that make Gravity Flip what it is. Below we’ll go over each of them with a simple explanation as to what they do:

## LevelManager

LevelManager controls what level the user opens into when opening Gravity Flip. If it’s a returning user who left off on a certain level, the manager will place them on that level. If they’ve never played before, LevelManger will notify the system that they need to go to first level.

## FirebaseManager

FirebaseManager controls what information about the users’ gameplay is being tracked. Here you can control when information is logged, what information is logged, and what database it’s being logged to. As referenced in the name, Gravity Flip uses Google’s Firebase API to save and store gameplay information.

## LevelState

LevelState controls everything that is required within any level. It stores information like the current level the users on, the amount of keys that are in the level at a given time, the amount of pressure plates and how many are pressed. All functionality within the game connects back to LevelState as it’s constantly changing as the state of the game changes.

## RunTimer

RunTimer tracks the amount of time that a user spends within the game. It monitors how much time is spent within a given level upon loading into any level, but it also keeps track of how much time a user has spent across the whole game. This allows developers to share an accurate depiction of how much time someone has spent completing a run from level 1 to finish in Gravity Flip.

