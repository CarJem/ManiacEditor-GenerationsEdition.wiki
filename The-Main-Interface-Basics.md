[[https://github.com/carjem/ManiacEditor-GenerationsEdition/blob/master/Wiki/UI Overview.png|alt=Overview]]
## Contents
* Red - [Main Menu Bar](https://github.com/CarJem/ManiacEditor-GenerationsEdition/wiki/The-Main-Interface-Basics/_edit#main-menu-bar)
* Light Blue - [Main Toolbar](https://github.com/CarJem/ManiacEditor-GenerationsEdition/wiki/The-Main-Interface-Basics/_edit#main-toolbar)
* Yellow/Green - [Edit/View Toolbar Section](https://github.com/CarJem/ManiacEditor-GenerationsEdition/wiki/The-Main-Interface-Basics/_edit#editview-toolbar-section)
* Purple - [Left Toolstrip](https://github.com/CarJem/ManiacEditor-GenerationsEdition/wiki/The-Main-Interface-Basics/_edit#left-toolstrip)
* Dark Blue - [Lower Toolstrip](https://github.com/CarJem/ManiacEditor-GenerationsEdition/wiki/The-Main-Interface-Basics/_edit#lower-toolstrip)

## Main Menu Bar
[[https://github.com/carjem/ManiacEditor-GenerationsEdition/blob/master/Wiki/Menu Bar Overview.png|alt=Menu Bar Overview]]

1. File - Functions related to saving, loading, exporting and quitting.
2. Edit - Undo,Redo,Copy,Cut,Paste,Flip and Duplicate Functions
3. Stage - Tools to Handle Various functions of the scene (Layer Editor, Entity Manager, Import Sounds)
4. Scene/Data - Shortcuts to folders related to the current scene/data folder setup
5. Tools - Contains some tools that may be included in Maniac Editor, or launchable via the editor as shortcuts
6. Other - Contains Settings, Controls, and the About Page
7. Developer - Contains Development Tools for the People who work on the Editor

## Main Toolbar
[[https://github.com/carjem/ManiacEditor-GenerationsEdition/blob/master/Wiki/Toolbar Buttons Overview.png|alt=Toolbar Buttons Overview]]

1. New File - Unimplemented

2. Open Data Directory - Open a Sonic Mania Data Folder

3. Open Recent Data Directory - Open a Data Folder that you Recently Opened. Holds up to 10 entries max.

4. Save - Allows you to save your edits to the scene file

5. Zoom In/Zoom Out - Adjust the Zoom Level of the Display

6. Run Scene - Run the Current Scene in Sonic Mania (only works properly when the scene is loaded directly from the scene explorer section of the scene select menu)

7. Reload Device - If for some reason the edit gets stuck you can click this button to reload the DirectX Device (Currently Broken; Do not touch)

8. Undo/Redo - Undo/Redo any of your current edits to the scene

9. Reload Textures/Entities - Reloads the Images used by the Stage and Objects, effectively reloading textures that you may have changed outside of the editor

10. Pointer Mode (Tile Edit Mode Only) - Allows you to click and drag tiles.

11. Selection Mode (Tile Edit Mode Only) - Allows you to select a group of tiles via a selection box

12. Stamp Mode (Tile Edit Mode Only) - Allows you to place tiles 

13. Magnet Mode (Tile Edit Mode Only) - Unimplemented Feature with no planned functionality

14. Show Encore Palette - Show the Color Pallete that is used in Encore Mode (only works on the scene itself, not the entities or the tiles toolbar)

15. Tile ID Mode - Overlays Numbers over all of the stage tiles, pointing to their order in the scene's 16x16Tiles.gif

16. Show Grid - Displays a Grid on the scene, default options are 16x16, 128x128 and 256x256 with the ability to customize the grid size as well.

17. Show Collision Path Type A / Type B - Shows the collision map of the placed stage tiles as they are seen in Sonic Mania's Debug Mode.

## Edit/View Toolbar Section
[[https://github.com/carjem/ManiacEditor-GenerationsEdition/blob/master/Wiki/Edit Buttons Overview.png|alt=Edit Buttons Overview]]

1. Layer Visibility Toggles - Allows you to Toggle the Visibility of Major Scene Layers

2. Show Entities - Toggles the Visibility of the Scene Entities

3. Show Animations - Toggles the ability for the sprites of entities to animate, and platforms to move.

4. Edit Layer Buttons - Allows you to edit the specified layer and enter tile edit mode.

5. Edit Entities - Allows you to change the placement and or add/remove entities from the scene using entity edit mode.

6. Extra Edit Layer Buttons - Allows you to edit the non-main layers within the scene.

## Left Toolstrip
[[https://github.com/carjem/ManiacEditor-GenerationsEdition/blob/master/Wiki/Left Toolstrip Overview.png|alt=Left Toolstrip Overview]]

1. Virtual Walkaround (Pre-Load Scene) - Automatically Goes to all of the corners in the scene in an attempt to improve performance (if you are using the x86 version you may not be able to use this feature correctly)

2. Multi-Layer Select - Currently Unavailable; Allows you to edit the major layers all at once without changing the layer they are on

## Lower Toolstrip
[[https://github.com/carjem/ManiacEditor-GenerationsEdition/blob/master/Wiki//Info Strip Overview (Enlarged).png|alt=/Info Strip Overview (Enlarged))]]

1. Mouse Position - gives you the X, Y coordinates on where your mouse is in relationship to the pixels within the scene

2. Amount of Tiles in Selection - Shows how many tiles you currently have selected, if using pixel mode, it will multiply this by 16, effectively giving you the length of the selection in pixels when used correctly.

3. Selected Tile Position - The X, Y Tile Position where you last clicked, if using pixel mode, it will calculate it in pixels

4. Selection Box Size - Gives you the current size of the selection box in Tile and Entity Edit Mode (may be off by one pixel, be sure to add 1 to both x and y)

5. Scroll Bar Position Values - Developer Related; Subject to Removal

6. Toggle Pixel Mode Button - Show some of the tool strip values counted in pixels rather than counted by tiles.

7. Nudge Faster Toggle - Makes you selection by arrow keys move faster; can be adjusted in the options menu

8. Scroll Lock - Lock the Axis to Which the Mouse Wheel Scrolls

9. More Options - Contains other various options; clicking the gear will trigger the most recent item you selected from the drop-down selector

10. Level ID Status - The Level ID #; Important when using the Run Scene Function, if this is -1, your scene cannot autoboot.

11. Data Directory Path - The Path of the Data Directory you are Currently Using

12. Scroll Lock Direction - Shows the Axis Scroll Lock is Currently Set to.
