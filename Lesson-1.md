<img width="200" height="200" alt="Rayne_Github_pfp" src="https://github.com/user-attachments/assets/8ec0372f-0a59-46c4-a85a-5a5bde65ddac" /><br />
### Author: BELIAR<br /><br />
### Lesson 1 - Introduction + UI, Text & Fonts<br /><br />

# Introduction
The Assassin's Creed series is one of Ubisoft's most prominent IPs.<br />
Over the years there has been numerous entries with different characters, in different settings, during different time periods.<br />
These games have been using different versions of Ubisoft's in-house game engine known as the "Anvil Engine"<br /><br />

**The various types of files and how to modify them using Anviltoolkit will be covered over 4 lessons**<br />
**Each lesson will go cover the following subjects:**<br />
- UI, Text & Fonts<br />
- Textures<br />
- Meshes<br />
- Buildtables & Materials<br />
- Animations<br />

### Things You Will Need:
- **A personal computer (PC)**<br />
- **AnvilToolkit**<br />
- **Notepad++**<br />
- **Image editing apps** (e.g. Adobe Photoshop & Paint.NET)<br />
- **Blender** (ideally version 4.0 - 4.1)<br />

# Lesson 1 - UI, Text & Fonts
**This lesson will over 3 topics**<br />
(skip the parts you already know)<br />
- **AnvilToolkit basics**  
- **Game files**
- **Editing UI, text & font files**<br /><br />

## AnvilToolkit
The main tool required to edit the files within the supported "Anvil Engine" games.<br />
First, to start your work you will need to add the right "path" for the game you wish to modify.<br />
Click or add the icon for the game you want to edit and you will see this message.<br /><br /><br />
![Image 1](https://user-images.githubusercontent.com/108436273/177728088-070e62a8-529e-4429-b5a6-c7c935edc3f3.png)


Click Yes and then proceed to add the coresponding game's executable (**.exe**) path.<br />
Example: **D:\Games\Assassin's Creed II\steamapps\common\Assassin's Creed 2**

Once done correctly you will see the game's files and with that done, we can now begin.<br /><br />

## Game Files
We will be using **Assassin's Creed 2**'s files for this lesson's example and will explain the most important files.<br />
**Note:** File names tend to resemble things in the games such as **locations** and **characters**, so prior experience does help.<br /><br />

<img src="https://user-images.githubusercontent.com/108436273/177626316-2ec81407-648c-4c06-a585-d1388dcf937f.png" width="1000" height="500"><br /><br />

## **Basic explanation for the files and what they contain:**<br />
### DataPC.forge 
- You will mostly find the main playable character files and their various costumes. (**e.g. Ezio, Altair and Desmond**)
- All the texts files in the game<br />
### DataPC_extra.forge
- Contains most of the game's UI files
- Fonts used in the game's texts<br />
### DataPC_Abstergo.forge
- Contains the relevant "modern day" characters and assets that were used in the Abstergo section of the campaign.<br />
### DataPC_Altair_Memory.forge
- Contains the relevant files used in the infamous Altair "dream sequence".<br />
### DataPC_Firenze.forge
- Contains assets used in the Firenze map (A.K.A Florence)<br /><br />

As stated earlier having prior knowledge of the game, it's characters and locations will be extremely useful in finding which **Forge** or **Data** file you wish to edit.<br />
Inside the **"Forge"** files are **"Data"** files which contains the files you want to edit.<br />
Keep in mind that you will usually find texts files inside **DataPC.forge**.<br /><br />

## Modifying The Game UI
**Assassin's Creed: Revelations**, will be used for this lesson.<br />
Ok, so let's say I want to turn ACR's "**Armor of Brutus**" outfit into a custom one i.e. the "Auditore's Robes" from AC2.<br />
I will need to edit both the **text** and the **image** in the **outfits menu**'s UI to make it look legit, right? Let's go.<br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_1/ACR_Outfit_Menu_example_1.png?raw=true" width="650" height="450"><br />

### UI Image File Editing
To understand the fundamentals of editing textures using the AnvilToolKit, consult the [Texture Viewer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer) tutorial.<br /><br />

To find the relevant **image files** I will need to unpack **DataPC_extra.forge** and look for the correct "**MapDesc**" data file.<br />
In this instance I will be looking for one with the name "**Brutus**" attached.<br />
**Note:** some files will have typos in their names and will be trickier to find than usual.

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_1/ACR_Outfit_Menu_Image_Location.png?raw=true" width="1000" height="150"><br />

Now open file up and export it's **TextureMap** to a DDS and use an image editing software e.g. Photoshop or Paint.net.<br />
Make your edits or replacement from scratch, then replace the texture in the **MapDesc** file.<br />
Repack all the edited files as usual and there you go.<br /><br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_1/ACR_Outfit_Menu_Image.png?raw=true" width="250" height="450"><br />

### UI Text File Editing
To find the relevant **text files** I will need to unpack **DataPC.forge** and look for the correct "**LocalizationPackage**" data file.<br />
For example; if your primary language is English, you should open **xx_-_LocalizationPackage_English.data**.<br />
(**Edit the one which contains the language you primarily use**.)<br /><br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_1/Language_Local_Example_1.png?raw=true" width="700" height="200"><br />


Now I will export it into an xml file. Search for the corresponding outfit's name in the xml via Notepad++<br />
(**ideally use Notepad++'s search feature to find the name**)<br /><br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_1/Notepad_Example.png?raw=true" width="900" height="300"><br />
After finding the name and changing it to **"Auditore's Robes"**, I will now import my modified xml file in place of where the original localization Package was.<br /><br />
![Image 6](https://user-images.githubusercontent.com/108436273/177303454-4ab54541-b7b8-4d2b-ba39-6228bd05fd75.png)<br />

As you can see the name is now "**Auditore's Robes**".

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_1/ACR_Outfit_Menu_Text.png?raw=true" width="500" height="200"><br />

Here is the end result of changing both aspects of the UI

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_1/ACR_Outfit_Menu_example_2.png?raw=true" width="650" height="450"><br /><br /><br />

## Font Editing<br />
**Assassin's Creed 2, will be used for this demonstration.**<br /><br />

**DataPC_extra.forge** should contain the fonts for Anvil Engine games.<br />
Open up the forge file and you will see a group of files like in the picture below.<br />
You will see fonts for various languages **e.g. Russian or Asian font etc.**<br />
For my demonstration, I will use the Latin font.<br /><br />

<img src="https://user-images.githubusercontent.com/108436273/179254516-bce6eae1-680f-4556-a500-4066061ae2bd.png" width="1000" height="500"><br />

The following files are for the Latin font:<br />
**6_-_AC2Aaux_ProBold_Latin_1_MapDesc.data**<br />
**8_-_AC2Aaux_ProMedium_Latin_1_MapDesc.data**<br />
**14_-_AC2Aaux_ProLight_Latin_1_MapDesc.data**<br /><br />

Once you open them, you will see images like the ones shown below.<br />

![Image 4](https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_1/AC_fonts_example.png?raw=true)<br />

You can edit them akin to any other texture.

Here is a collage of examples after changing most of the font into the beloved "Comic Sans" style in Assassin's Creed 2.<br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_1/Cumsans.PNG?raw=true" width="700" height="300"><br /><br /><br />

End of Lesson 1