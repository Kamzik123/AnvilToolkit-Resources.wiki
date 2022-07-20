# Introduction
This lesson will teach you the basics of the AnvilToolkit program, so that you can start creating or installing mods as soon as possible.

## .NET Requirement pop-up
If you get a pop-up saying you need to install .NET in order to start the program, you must download and install the Microsoft .NET5 Desktop runtime, which can be found [here](https://download.visualstudio.microsoft.com/download/pr/3aa4e942-42cd-4bf5-afe7-fc23bd9c69c5/64da54c8864e473c19a7d3de15790418/windowsdesktop-runtime-5.0.17-win-x64.exe).

## Console
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_0/Lesson_0_Console.png?raw=true" max-height="512">

This window will tell you everything AnvilToolkit is doing, including when something goes wrong.<br/>
When unpacking or repacking files, you should wait for the console to display a message saying the unpack/repack process was successful.

## Game Selector
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_0/Lesson_0_Game_Selector.png?raw=true" max-height="768">

### 1. Game Entries
This element contains all of the currently loaded game entries, to open the [Game Explorer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Lesson-0#game-explorer), double click on one of the entries.<br/>
If you add more than 10 items, you can scroll down to see the rest of the added entries.

### 2. Game Entry Edit Button
Clicking this will open the [Game Editor](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Lesson-0#game-editor) for the selected Game Entry.

### 3. Add Game Entry Button
This will add a blank Game Entry and open the [Game Editor](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Lesson-0#game-editor) for it.

### 4. Settings Button
As the name suggests, this will open the Settings window.<br/>
If you plan on creating mods using the toolkit, it is recommended to enter your name or nickname in the "User nickname" field, as it is used in the data file signing.

### 5. Extra Utilities Button
This button opens a pop-up menu containing additional utilities the toolkit has.<br/>
Currently the utilities are: "Hash Converter" and "Export FGFL". However, there will probably be more utilies added in the future.<br/>
The Hash Converter can be used to hash any string using various different algorithms, or to access the toolkit's hash database, which can turn a numerical value into its original string, granted the toolkit has that numerical value in its database.<br/>
The Export FGFL utility serves for exporting FGFL files, which can be found [here](https://github.com/Kamzik123/AnvilToolkit-Resources/tree/main/Full%20File%20Lists), into human readable text files. These text files can then be used to find files and their duplicates in the game by just simply searching by the file ID.

### 6. Information Button
As the name suggests, this opens a window containing the information about the program and a special thanks section.

## Game Editor
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_0/Lesson_0_Game_Editor.png?raw=true" max-height="768">

### 1. Game Presets
Provides basic presets to fill the rest of the values with default ones.

### 2. Name
This is the name of the entry, which will apear under the image in the [Game Selector](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Lesson-0#game-selector).

### 3. Path To Game Executable
This field contains the path to the executable of the game you are planning on editing, to change the path, click on the three dots next to the text box and navigate to the game directory, then double click on the executable file.

### 4. Path To Entry Icon
This field contains the path to the icon that will appear on the Game Entry in the [Game Selector](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Lesson-0#game-selector), to edit the path, click on the three dots next to the text box and navigate to the directory containing the desired image, then double click on the image.

### 5. Icon Preview
This allows you to visualise the icon as it will appear in the [Game Selector](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Lesson-0#game-selector).

## Game Explorer
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_0/Lesson_0_Game_Explorer.png?raw=true" max-height="1024">

### 1. Search Bar
Searches the folder for the specified text, same as Windows Explorer search. To search for mutiple terms, separate each term with an asterisk (*).

### 2. Folder Navigation
Same folder navigation functionality as Windows Explorer.

### 3. Home Button
Reopens the [Game Selector](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Lesson-0#game-selector) window.

### 4. Open Folder
Opens the game directory in Windows Explorer.

### 5. Start Game
Runs the executable you have specified in the Game Entry.

### 6. Settings Button
As the name suggests, this will open the Settings window.<br/>
If you plan on creating mods using the toolkit, it is recommended to enter your name or nickname in the "User nickname" field, as it is used in the data file signing.

### 7. Extra Utilities Button
This button opens a pop-up menu containing additional utilities the toolkit has.<br/>
Currently the utilities are: "Hash Converter" and "Export FGFL". However, there will probably be more utilies added in the future.<br/>
The Hash Converter can be used to hash any string using various different algorithms, or to access the toolkit's hash database, which can turn a numerical value into its original string, granted the toolkit has that numerical value in its database.<br/>
The Export FGFL utility serves for exporting FGFL files, which can be found [here](https://github.com/Kamzik123/AnvilToolkit-Resources/tree/main/Full%20File%20Lists), into human readable text files. These text files can then be used to find files and their duplicates in the game by just simply searching by the file ID.

### 8. Information Button
As the name suggests, this opens a window containing the information about the program and a special thanks section.

### 9. Shut Down
Closes the entire program.

### 10. File Context Menu
Contains file specific actions and some basic file manipulation actions.

### 11. File Information
Contains all information about the currently selected file or folder.

### 12. Action Buttons
Displays a set of buttons, each corresponding to an action which can be executed on the selected file or folder.