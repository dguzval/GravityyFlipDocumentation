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