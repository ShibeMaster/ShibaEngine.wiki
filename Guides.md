### Creating a Project
When you first load up the engine, you really won't be able to do anything until you've created or opened an existing project. To do this, all you need to do is click the "File" tab on the menu bar, hover over the "New" section and click "Project". You'll then be prompted to provide a name and directory for the project. Once you've filled out both of the fields just press the "Add" button at the bottom and you'll be all good to go.

![image](https://user-images.githubusercontent.com/40011157/212503075-e3723151-ba61-45c8-ab32-6d1226cf0b13.png)

### Creating a Script
To create a script, you need to go to the new section of the file menu and press "Script", you'll then need to give a name to the script that you just created. Once you've created it, it should generate a visual studio project in the "Scripts" folder of the project directory. You just need to open the visual studio solution to edit the scripts.


![image](https://user-images.githubusercontent.com/40011157/212503082-39404bc5-6881-45c3-b9eb-a07be80aa5d3.png)

### Using Components
To use components in the ShibaEngine you need to drag them from the project hierarchy to the "Add Component" field at the bottom of the inspector, this adds the component to the scene entity currently selected in the inspector. To select a new inspector entity you need to double-click on any of the entities in the scene hierarchy.

![image](https://user-images.githubusercontent.com/40011157/212503185-ee46628f-fab8-4729-b7a2-12b00b6fbab2.png)

### Using Custom Scripts
To use any scripts as components in the engine, you'll first need to build an assembly using visual studio. You need to right-click on the project name in the solution explorer window and press "build", and in a few moments, an assembly will be produced. Once we return to the engine after doing the previous step, we need to click "File" in the main menu bar and click reload. This will reload the assets in the project hierarchy tab, you should now see your script in the "Scripts" section of the project. You'll now be able to use the script just as you would use components and even edit public fields in the inspector!

![image](https://user-images.githubusercontent.com/40011157/212503244-f3d23f1a-5abb-461a-b29d-3598a7390afb.png)
![image](https://user-images.githubusercontent.com/40011157/212503278-f91a4366-f950-4dcc-bdda-c0cc4881dbcb.png)

### Importing Assets
You just need to drag the assets that you want to use into the "Assets" folder in the project directory in the file explorer.

### Saving a Scene
You pretty much just need to click the "Save" button in the file section in the menu to save a scene, and you need to double-click on a scene file in the project hierarchy to load one.

### Testing a Game
To test a game you pretty much just need to click the "Play" button in the management window. Once the runtime starts, you'll have access to a button that can pause or stop the runtime if required.

### Compiling
Compiling a game to a final executable can be done by clicking the "Compile" button in the main menu and selecting the directory in the popup that would be just shown. Inside the selected directory, an executable of the project should be there, you definitely shouldn't be changing any of the files inside that folder as it could lead to it breaking entirely.