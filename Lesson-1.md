![ImageStart](https://user-images.githubusercontent.com/108436273/179650361-a577e0fb-a8b6-4bff-b14d-d339ff0c9a29.png)
### Author: Aetiüs<br />
### Lesson 1 - Introduction and Texture editing<br /><br /><br />

# Introduction
(Assassin's Creed) is one of the best adventure games ever and it is the most important title for (Ubisoft).<br />
Over a period of time not less than a decade, we lived with the stories of her great characters.

Here we will discuss how to deal with the game and how to modify it to add special touches to the series using (AnvilToolkit).

## Notes
- **This tutorial is targeting beginners**
- **The game files will be discussed in** **(4 lessons)**<br />
We will discuss the necessary things that will help you to do your own modification, such as...<br />
-Adding models<br />
-Editing any text in the game<br />
-Modifying the game UI<br />
-Modify the animation of the characters<br />
-Game font editing<br />
- **We will focus on (Ezio Trilogy)**<br />
(Ezio Trilogy) is a game that you can edit easily without facing weird problems, learning it will make you learn the other.
### Things You Will Need
- **PC**<br />
- **AnvilToolkit**<br />
- **HxD** (hex editor)
- **Adobe Photoshop & Paint.NET**
- **Rad Game Tools**
- **Notepad++**
- **Blender**
# Lesson 1
In this lesson we will discuss 3 Things (Skip the part you know).
- **AnvilToolkit**  
- **The Game Files**
- **(Texturemap) Files**

## AnvilToolkit
We will use this tool in our journey to explore and edit every (File) in the game.<br />
The tool is simple to use.<br />
First, if you wish to start your work you will need to add the right path for this game that you want to edit.<br />
Click the icon for the game you want to edit and you will see this message.<br /><br /><br />
![Image 1](https://user-images.githubusercontent.com/108436273/177728088-070e62a8-529e-4429-b5a6-c7c935edc3f3.png)


Click (Yes) and then add the path.<br />
Maybe you will face more than one icon when you add the path, just click on one of them.

After doing that you will see the files of the game and with this coming, we have finished the current part, so let's move on to the next part.<br />
## The Game Files
We will view here (**AC2**) files and we will explain the most important files.<br />
First if you played the game well you will pick up the files with no problem.<br />
Let's view the most important files in (**AC2**).<br /><br /><br />
![Image 2](https://user-images.githubusercontent.com/108436273/177626316-2ec81407-648c-4c06-a585-d1388dcf937f.png)<br /><br />
As you can see.<br />
Now, let's explain them.<br />
### In (DataPC.forge) 
- You will find (Ezio or Altair and desmond files) (The main characters that you play)
- All the texts of the game<br />
### In (DataPC_Abstergo.forge)
- You will find there all the modern characters that the game contain<br />
### In (DataPC_Altair_Memory.forge)
- From the file name, you will find there most things about (Altair) or that memory environment (Altair dream sequence)<br />
### In (DataPC_extra.forge)
- There you will find most of the (UI)
- Fonts of the game<br />
### In (DataPC_Firenze.forge)
- There you will find any character in (Firenze) and the world of this city<br />

(**DataPC_LGS505_Forli_Citadel.forge**) (**DataPC_LGS08_Monteregionni.forge**) (**DataPC_Hideout.forge**)<br />
not too much in them.<br />
But it will grab your attention.<br />
There is no real difference between the files of (**AC2**) and (**ACB**) or (**AC2**) and (**ACR**).<br />
It is the issue of knowing the names of the cities. If you understand well what I have presented to you here and know the names of the cities, you will know without thinking what the file contains.<br />
After (Forge files) comes (Data files) then the files that you want to edit.<br />
Put in your mind that you will always find the texts in (**DataPC.forge**).<br />
**Next part?**
## (Texturemap) Files
We are now going to do something real.<br />

Today we are going to make (Ezio) go back in time to his younger days In (**ACB**).<br />
You learn this, then you can make a little and nice mod.<br />
Open (**DataPC.forge**), as we said there you can find (The main characters that you play) in (Ezio Trilogy).<br />
You will find in it (Data files), remember it's (Forge files) then (Data files) then the files that you want to edit.<br /><br /><br />
<br />
![Image 3](https://user-images.githubusercontent.com/108436273/177728923-3ff1f9e4-f1fd-43b6-b141-c5f78b71224a.png)<br /><br />

(**91_-__Ezio_Florentin.data**) that is the file we want, it contains (Ezio's young head).<br />
When you Open it you see so much files, I know, just search for (Head).<br />
You need (Texturemap) files.<br />
Now let us explain what are (Texturemap) files.<br />
Look, if you read the file well you will find that there is a (Diffuse) file and a (Normal) file.<br />
(Diffuse) used to Define the colors of the texture.<br />
(Normal) is for details.<br />
There is another file but you will not face it too much, it's (Mask).<br />
(Mask) is for merging 2 textures.<br />
Focus, most important file you need is (Diffuse) you need it in order to do anything, also (Normal) file but if you wish to make a successful mod, you need the (Diffuse) file.<br />
I picked up the file, here.<br />
Search for the word (Head).<br /><br />
![Image 4](https://user-images.githubusercontent.com/108436273/177729622-b8b39be7-fdf1-4e93-844e-2d031c1b99a0.png)<br /><br />


**213-cr_u_ezio_head_FlorentineNoScars_DiffuseMap**<br />
**214-cr_u_ezio_head_FlorentineNoScars_NormalMap**<br /><br />
Save them as a (DDS) file.<br />
Now we have (Ezio's young face), let's go to the old one.<br />
You know what to do now, so here is a test for you, I give you the name and you go there.<br />
(**86_-__Ezio_Rome.data**) there is nothing different, do the same thing.<br />
after you find (Ezio's old face).<br />
Here is the name...<br /><br />
**445-CR_U_ezio_Head_Old_DiffuseMap**<br />
**446-CR_U_ezio_Head_Old_NormalMap**<br /><br />
Replace them, just click on that replace icon and replace them.<br />
Now let us repack, after you end the work, get back to the previous page, get back again, you see (**86_-__Ezio_Rome.data**)?<br />
Repack it.<br /><br />
![Image 5](https://user-images.githubusercontent.com/108436273/177732102-fc662768-7d64-4d93-92ce-156e49572fd5.png)<br /><br />

Get back twice and repack (**DataPC.forge**).<br /><br />
![Image 6](https://user-images.githubusercontent.com/108436273/177732413-8e937502-a82c-44c6-bfa1-c6a3c5d60177.png)<br /><br />

Here is your mod. <br /><br />
![Untitled](https://user-images.githubusercontent.com/108436273/189012818-2cacdd6c-600a-42b2-970f-d1d8e60cb5fa.png)
![Image 7](https://user-images.githubusercontent.com/108436273/176695796-c3732e47-e5f4-4d20-87b8-e7a7927f6c14.png)<br /><br />
Now what about editing the texture?<br />
Watch, we will edit (**Drachen Armor**).<br />
Open (**DataPC.forge**) and then open (**103_-__Ezio_Ultimate_2_HelmschmiedDrachenArmor_EXCpreorder.data**).<br />
We will edit the cape, search for the word (Cape).<br /><br />

(**35_-_CR_U_Ezio_Ultimate2_Cape_NormalMap.TextureMap**)<br />
(**34_-_CR_U_Ezio_Ultimate2_Cape_DiffuseMap.TextureMap**)<br /><br />
![Image 8](https://user-images.githubusercontent.com/108436273/177755926-e13f3e4b-5afb-4097-ae8c-382192aec3eb.png)<br /><br />

Extract them.<br />
Open them in (**Adobe Photoshop**).<br />
I am going to change the color of the cape.<br />
Click on that icon in the picture.<br /><br />
![Image 9](https://user-images.githubusercontent.com/108436273/177759595-915fc480-657f-4fb9-b5ba-beb63202d8b1.png)<br /><br />
Select (**Hue/Saturation**).<br /><br />
![Image 10](https://user-images.githubusercontent.com/108436273/177759801-cc2cce18-a520-45b3-911d-a8f14d6d35e5.png)<br /><br />
Click on that (Hand Icon) and click on the (Red Cape).<br /><br />
![Image 11](https://user-images.githubusercontent.com/108436273/177760308-ac7a59d8-d7fa-4384-88fa-793b87cfc4ae.png)<br /><br />
Use this to change the color.<br /><br />
![Image 12](https://user-images.githubusercontent.com/108436273/177760560-44647f90-3096-4006-8ac3-a7883ecd5f5e.png)<br /><br />
After that, save all your work.<br />
Don't forget to repack.<br />
Here is your mod.<br /><br />
![Image 13](https://user-images.githubusercontent.com/108436273/179299655-f9513f94-86c0-4e9e-9d73-665610052bd6.png)<br /><br />


Best Wishes<br />
Aetiüs