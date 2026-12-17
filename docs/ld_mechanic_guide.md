# Gameplay Mechanic Guide

| Mechanic Name | File Name | Description | Configurable Setttings | Tips |
| :---- | :---- | :---- | :---- | :---- |
| Gravity Button | `gravity_button.tscn` | Button to change gravity | Gravity Change | Gravity Change only accepts values - **`UP, DOWN, LEFT, RIGHT`** |
| Key | `key.tscn` | Key to unlock exit portal | N/A | Keys can be placed anywhere but they must all be collected to unlock the exit portal |
| Exit Portal | `exit.tscn` | Portal to take player to next level or victory screen | N/A | If a player touches any part of the portal they will exit the level |
| Movable Box | `movable_box.tscn` | Box to push around the level | N/A | Pushable boxes cannot tip over, but they can get stuck against walls |
| Pressure Plate | `pressure_plate.tscn` | Pressure plate to unlock keys | N/A | Pressure plates, are instantly switched on and off when colliding with an object |
| Passable Platform | `platform.tscn` | Platform that a player or box can go through from one side | N/A | The arrow shows what direction you can go through |
| Teleporter | `teleporter.tscn` | Teleporter that a player can jump through to land in another location | Landing Zone | Landing Zones must be set to a teleporter |