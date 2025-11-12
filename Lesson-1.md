<img width="400" height="200" alt="Unt214itled" src="https://github.com/user-attachments/assets/dbd5743f-19aa-4e1e-a812-47568623232b" /><br />
### Author: Pharaoh<br />
### Revised by: BELIAR<br /><br />
### Lesson 1 - Introduction + Text & UI Editing<br /><br />

# Introduction
The Assassin's Creed series is one of Ubisoft's most prominent IPs.<br />
Over the years there has been numerous entries with different characters, in different settings, during different time periods.<br />
These games have been using different versions of Ubisoft's in-house game engine known as the "Anvil Engine"<br /><br />

**The various types of files and how to modify them using Anviltoolkit will be covered over 4 lessons**<br />
**Each lesson will go cover the following subjects:**<br />
- UI, Text & Fonts<br />
- Textures<br />
- Meshes<br />
- Materials & Buildtables<br />
- Animations<br />

### Things You Will Need:
- **A personal computer (PC)**<br />
- **AnvilToolkit**<br />
- **Notepad++**<br />
- **Image editing apps** (e.g. Adobe Photoshop & Paint.NET)<br />
- **Blender** (ideally version 4.0 - 4.1)<br />
- **Hex editing program** (e.g. HxD)<br />

# Lesson 1 - Text & UI Editing
**This lesson will over 3 topics**<br />
Note: you can skip the parts you already know<br />
- **AnvilToolkit basics**  
- **Game files**
- **Editing UI, Text & Fonts**<br /><br />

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
note: **The file names tend to resemble things in the game you pick such as locations and characters**, so prior experience does help<br /><br />

![Image 2](https://user-images.githubusercontent.com/108436273/177626316-2ec81407-648c-4c06-a585-d1388dcf937f.png)<br /><br />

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
I will need to edit both the **text** and the **image** in the **outfits menu**'s UI to make it look legit, right? Let's roll.<br />

![Image 3](https://user-images.githubusercontent.com/108436273/177189756-7bb5e24a-8e91-4d72-bd2d-ae3dc4e086c7.png)<br />

### UI Image File Editing
To find the relevant **image files** I will need to unpack **DataPC_extra.forge** and look for the correct "**MapDesc**" data file.<br />
In this instance I will be looking for one with the name "**Brutus**" attached.<br /><br />

![Image 4](LINK HERE)<br />

### UI Text File Editing
To find the relevant **text files** I will need to unpack **DataPC.forge** and look for the correct "**LocalizationPackage**" data file.<br />
For example; if your primary language is English, you should open **xx_-_LocalizationPackage_English.data**.<br />
(**Edit the one which contains the language you primarily use**.)<br /><br />

![Image 5](https://user-images.githubusercontent.com/108436273/177303010-f276b2ef-d571-492a-a259-852082155d38.png)<br />

Now export it into a .xml file. Search for the corresponding outfit's name in the xml via Notepad++<br />
(**ideally use Notepad++'s search feature to find the name**)<br />
After finding the name and editing it **"Giovanni's Robes"** I will now import my modified xml file in place of where the original localization Package was<br /><br />
![Image 6](https://user-images.githubusercontent.com/108436273/177303454-4ab54541-b7b8-4d2b-ba39-6228bd05fd75.png)<br /><br />


FONT STUFF HERE!!!!!!!!

END.<br /><br />

Welcome aboard.<br />
Pharaoh