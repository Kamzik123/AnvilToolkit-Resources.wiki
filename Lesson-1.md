![ImageStart](https://user-images.githubusercontent.com/108436273/179650361-a577e0fb-a8b6-4bff-b14d-d339ff0c9a29.png)
### Author: Aetiüs<br />
### Revised by: BELIAR<br /><br />
### Lesson 1 - Introduction + Text & UI Editing<br /><br />

# Introduction
The Assassin's Creed series is one of Ubisoft's most prominent IPs.<br />
Over the years there has been numerous entries with different characters, within different settings, during different time periods.<br />
These games have been using different versions of Ubisoft's in-house game engine known as the "Anvil Engine"<br /><br />

**The various types of files and how to modify them using Anviltoolkit will be covered over 4 lessons**<br /><br />
**Each lesson will go cover the following subjects:**<br />
- Text and UI modification<br />
- Texture, material and model modification<br />
- Character animation swapping and modifying<br />
- Fonts and video file modification<br />
- Unique IDs (can be retroactively used for almost all the previous subjects stated here)

Note: **The Ezio Trilogy will be used as the main example for modding as it's easier to use for beginners compared to later entries**<br /><br />

### Things You Will Need:
- **A personal computer (PC)**<br />
- **AnvilToolkit**<br />
- **Notepad++**<br />
- **Image editing apps** (e.g. Adobe Photoshop & Paint.NET)<br />
- **Blender** (Ideally version 4.0 - 4.1)<br />
- **Hex editing program** (e.g. HxD)<br />
- **Rad Game Tools**<br /><br />

# Lesson 1 - Basics + Text & UI Editing
**This lesson will over 3 Topics**<br />
Note: you can skip the parts you already know<br />
- **AnvilToolkit fundamentals**  
- **Game files**
- **Editing text, font and UI**<br /><br />

## AnvilToolkit
The main tool required to edit the files within the supported "Anvil Engine" games.<br />
First, to start your work you will need to add the right "path" for the game you wish to modify.<br />
Click or add the icon for the game you want to edit and you will see this message.<br /><br /><br />
![Image 1](https://user-images.githubusercontent.com/108436273/177728088-070e62a8-529e-4429-b5a6-c7c935edc3f3.png)


Click Yes and then proceed to add the coresponding game's executable (**.exe**) path.<br />
Example: **D:\Games\Assassin's Creed II\steamapps\common\Assassin's Creed 2\AssassinCreedIIGame.exe**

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

## Editing Any Text In The Game
**Assassin's Creed: Brotherhood, will be used for this lesson.**<br />
Ok, we are going to edit the highlighted text and change it to "Giovanni's Robes".<br />

![Image 3](https://user-images.githubusercontent.com/108436273/177189756-7bb5e24a-8e91-4d72-bd2d-ae3dc4e086c7.png)<br />

To find the relevant text files you will need to unpack **DataPC.forge**.<br />
My game's language for example is set to German, so I would open **50_-_LocalizationPackage_German.data**.<br />
If your primary language is English, open **41_-_LocalizationPackage_English.data**.<br /><br />
![Image 4](https://user-images.githubusercontent.com/108436273/177303010-f276b2ef-d571-492a-a259-852082155d38.png)<br />

Now export it into a .xml file. Search for the corresponding outfit's name in the xml via Notepad++<br />
(**ideally use Notepad++'s search feature to find the name**)<br />
After finding the name and editing it **"Giovanni's Robes"** I will now import my modified xml file in place of where the original localization Package was<br /><br />
![Image 5](https://user-images.githubusercontent.com/108436273/177303454-4ab54541-b7b8-4d2b-ba39-6228bd05fd75.png)<br /><br />

## Modifying The Game UI
Now here's an example for editing images inside the game, by swapping the original Florentine Ezio image into a custom one.<br /><br />
![Image 6](https://user-images.githubusercontent.com/108436273/177193690-491bd04c-2eb5-47b3-af55-96beea176c09.png)
![Image 7](https://user-images.githubusercontent.com/108436273/177194884-3509b96a-a37b-4961-917a-73e4557ec3ac.png)<br />

**Reminder:** you will find most of the UI related files inside **DataPC_extra.forge**.<br />
Open it and search for **1888_-_ACB_Inventory_Outfits_YoungFlorentinEzio_MapDesc.data**.<br />
for this example I will be using this [Image 7.zip](https://github.com/Kamzik123/AnvilToolkit-Resources/files/9041188/Image.7.zip)<br />
Do your editing then repack everything.<br /><br />
Voila! There's your custom UI mod.<br /><br />
![Image 8](https://user-images.githubusercontent.com/108436273/177197923-4262034f-3151-44c6-a06f-0f19a7e64df3.png)<br /><br />

![Image 9](https://user-images.githubusercontent.com/108436273/177197936-5cdb7ef1-c0f7-4842-a7a9-a734dadefca1.png)<br />
**2nd example in Assassin's Creed: Revelations** <br />

I'll count on you to use/make better pictures. Best of luck!<br /><br />

Aetiüs