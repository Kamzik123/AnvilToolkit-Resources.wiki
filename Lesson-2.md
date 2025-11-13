<img width="300" height="150" alt="Duo_Github_pfp" src="https://github.com/user-attachments/assets/2284fb88-7575-42c4-9b0a-e6a7185c54e2" /><br />

### Author: Pharaoh<br />
### Revised by: BELIAR<br /><br />

## Lesson 2 - Textures<br /><br />

This lesson will over the following topic.

- **TextureMaps for models etc**<br />

## Texturemap Files
**We are now going knee-deep into modding!**<br /><br />

For this lesson, we are going to make Ezio look like his younger self in **Assassin's Creed: Brotherhood**.<br />
First we will need to extract **DataPC.forge**, as mentioned in lesson 1, it contains the main playable character files.<br />
**Remember** it will be in the following order of unpacking Forge files > Data files > the files that you want to edit.<br /><br />

![Image 3](https://user-images.githubusercontent.com/108436273/177728923-3ff1f9e4-f1fd-43b6-b141-c5f78b71224a.png)<br /><br />

**91_-__Ezio_Florentin.data** is the file we want, as it contains Ezio's young face texture.<br />
When you Open it and look for the Texturemap files for Ezio's head/face.<br /><br />

## Texturemap file types
Allow me to give you the basics on what Texturemap files are and how they work.<br />
There are usually 3 (or more in later entries) types of Texturemap file types the main ones to note are **"Diffuse", "Normal", "Specular,** and **"Mask"**.<br />
- **Diffuse**: The "main" texture and contains the colors and general appearance of a model.<br />
- **Normal**: For details that would help give a visible texure to a model **e.g. wrinkles, scratches and dents**.<br />
- **Specular**: Controls how a model reflects the game's lights etc.<br />
- **Mask**: For merging 2 textures and isn't as common as the others stated above.<br /><br />

The most important file you need in this instance is the "Diffuse" Texturemap. "Normal" is nearly just as important, so grab that one as well<br />
Search for the word "Head".<br /><br />
![Image 4](https://user-images.githubusercontent.com/108436273/177729622-b8b39be7-fdf1-4e93-844e-2d031c1b99a0.png)<br /><br />

**213-cr_u_ezio_head_FlorentineNoScars_DiffuseMap**<br />
**214-cr_u_ezio_head_FlorentineNoScars_NormalMap**<br /><br />

Save them as a .DDS file.<br />
Now that we have Ezio's young face texture, let's go to the old one.<br />
You know what to do now, so open up the **86_-__Ezio_Rome.data** file and do the same thing.<br />

**445-CR_U_ezio_Head_Old_DiffuseMap**<br />
**446-CR_U_ezio_Head_Old_NormalMap**<br /><br />
Replace them using the texture viewer. Click on that replace icon on the left and you should be set.<br />
Once you have done all of that, repack the edited **86_-__Ezio_Rome.data**<br /><br />

![Image 5](https://user-images.githubusercontent.com/108436273/177732102-fc662768-7d64-4d93-92ce-156e49572fd5.png)<br />

![Image 6](https://user-images.githubusercontent.com/108436273/177732413-8e937502-a82c-44c6-bfa1-c6a3c5d60177.png)<br /><br />

Here is the end result. <br /><br />
![Image 7](https://user-images.githubusercontent.com/108436273/176695796-c3732e47-e5f4-4d20-87b8-e7a7927f6c14.png)<br /><br />

Now what about editing a texture file?<br />
Lets use the **Drachen Armor** for this test.<br />
Open **DataPC.forge** then **103_-__Ezio_Ultimate_2_HelmschmiedDrachenArmor_EXCpreorder.data**.<br />
We will now edit the cape, therefore search for the word "cape" in the files.<br /><br />

**35_-_CR_U_Ezio_Ultimate2_Cape_NormalMap.TextureMap**<br />
**34_-_CR_U_Ezio_Ultimate2_Cape_DiffuseMap.TextureMap**<br /><br />
![Image 8](https://user-images.githubusercontent.com/108436273/177755926-e13f3e4b-5afb-4097-ae8c-382192aec3eb.png)<br /><br />

Extract them.<br />
Open them in an image editing software/app **e.g. Adobe Photoshop or Paint.net**.<br />
I am going to change the color of the cape, using the process shown below.<br /><br />

![Image 9](https://user-images.githubusercontent.com/108436273/177759595-915fc480-657f-4fb9-b5ba-beb63202d8b1.png)<br /><br />
![Image 10](https://user-images.githubusercontent.com/108436273/177759801-cc2cce18-a520-45b3-911d-a8f14d6d35e5.png)<br /><br />
![Image 11](https://user-images.githubusercontent.com/108436273/177760308-ac7a59d8-d7fa-4384-88fa-793b87cfc4ae.png)<br /><br />
![Image 12](https://user-images.githubusercontent.com/108436273/177760560-44647f90-3096-4006-8ac3-a7883ecd5f5e.png)<br /><br />
After that, save all your work.<br />
**Don't forget to repack.**<br />
Here is your mod.<br /><br />
![Image 13](https://user-images.githubusercontent.com/108436273/179299655-f9513f94-86c0-4e9e-9d73-665610052bd6.png)<br /><br />

Best of luck.<br />
Pharaoh