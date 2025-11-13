<img width="300" height="150" alt="Duo_Github_pfp" src="https://github.com/user-attachments/assets/2284fb88-7575-42c4-9b0a-e6a7185c54e2" /><br />

### Author: Pharaoh<br />
### Revised by: BELIAR<br /><br />

## Lesson 2 - Textures<br />

This lesson will over the following topics.

- **TextureMaps types for models**<br />
- **The basic logic behind the TextureMaps**<br /><br />

**Note:** For this you will need to know the fundamentals of editing textures using the AnvilToolKit.<br />
Check the [Texture Viewer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer) tutorial, unless you already know what to do.<br /><br />

## Texturemap File types
Allow me to give you the basics on what Texturemap files for models, and how they work.<br />
There are usually 3 (or more in later entries) types of Texturemap file types the main ones to note are **"Diffuse", "Normal", "Specular,** and **"Mask"**.<br />
- **Diffuse**: The "main" texture and contains the colors and general appearance of a model.<br />
- **Normal**: For details that would help give a visible texure to a model **e.g. wrinkles, scratches and dents**.<br />
- **Specular**: Controls how a model reflects the game's lights etc.<br />
- **Mask**: For merging 2 textures and isn't as common as the others stated above.<br /><br />

With that explained let's get started. For this lesson we are going to make Ezio look like his younger self in **Assassin's Creed: Brotherhood**.<br />
First we will need to extract **DataPC.forge**, as mentioned in lesson 1, it contains the main playable character files.<br />
**Remember** it will be in the following order of unpacking Forge files > Data files > the files that you want to edit.<br /><br />

<img src="https://user-images.githubusercontent.com/108436273/177728923-3ff1f9e4-f1fd-43b6-b141-c5f78b71224a.png" width="1000" height="500"><br /><br />

**xx_-_Ezio_Florentin.data** is the file we want, as it contains Ezio's young face texture.<br />
When you Open it and look for the Texturemap files for Ezio's head/face.<br />
The most important file you need in this instance is the "**Diffuse**" and "**Normal**" Texturemap.<br /><br />

Search for the word "Head" and you will see files named.<br /><br />

**xxx-cr_u_ezio_head_FlorentineNoScars_DiffuseMap**<br />
**xxx-cr_u_ezio_head_FlorentineNoScars_NormalMap**<br /><br />

Save them as a .DDS file.<br />
Now that we have Ezio's young face texture, let's go to the one main one **ACB** uses for Ezio's default **ACB** look.<br />
Open up the **xx_-_Ezio_Rome.data** file and look for the texture files it uses for Ezio's head.<br /><br />

**xxx-CR_U_ezio_Head_Old_DiffuseMap**<br />
**xxx-CR_U_ezio_Head_Old_NormalMap**<br /><br />

Replace them using the [Texture Viewer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer). Click on the "**replace**" button, to swap the texture with the DDS you grabbed.<br />
Once you have done all of that, repack the edited **xx_-_Ezio_Rome.data**<br /><br />

![Image 5](https://user-images.githubusercontent.com/108436273/177732102-fc662768-7d64-4d93-92ce-156e49572fd5.png)<br />

![Image 6](https://user-images.githubusercontent.com/108436273/177732413-8e937502-a82c-44c6-bfa1-c6a3c5d60177.png)<br /><br />

**Here is the end result.**<br />

<img src="https://user-images.githubusercontent.com/108436273/176695796-c3732e47-e5f4-4d20-87b8-e7a7927f6c14.png" width="700" height="400"><br /><br />

**You can use this knowledge to add in your own custom DDS files for textures and make your own look as shown here:**<br />
<img src="https://user-images.githubusercontent.com/108436273/179299655-f9513f94-86c0-4e9e-9d73-665610052bd6.png" width="700" height="400"><br />
(Ezio's Drachen Armor cape is now green instead of the default red)<br /><br />

Best of luck.<br />
Pharaoh