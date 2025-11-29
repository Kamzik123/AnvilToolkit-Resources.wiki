<img width="300" height="150" alt="Duo_Github_pfp" src="https://github.com/user-attachments/assets/2284fb88-7575-42c4-9b0a-e6a7185c54e2" /><br />

### Author: Pharaoh & BELIAR<br />
### Revised by: BELIAR<br /><br />

## Lesson 2 - Textures & Materials<br />

This lesson will over the following topics.

- **TextureMaps for models**<br />
- **Materials**<br /><br />

**Note:** For this you will need to know the fundamentals of editing textures using the AnvilToolKit.<br />
Check the [Texture Viewer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer) tutorial, unless you already know what to do.<br /><br />

## Texturemap Files
Allow me to give you the basics on Texturemap files for models, and how they work.<br />
There are usually 3 (or more in later entries) types of Texturemap file types the main ones to note are **"Diffuse", "Normal", "Specular,** and **"Mask"**.<br />
- **Diffuse**: The "main" texture and contains the colors and general appearance of a model.<br />
- **Normal**: For details that would help give a visible texure to a model **e.g. wrinkles, scratches and dents**.<br />
- **Specular**: Controls how a model reflects the game's lights. In later entries it can contain masks in some of its channels.<br />
- **Mask**: Stores multiple texture properties within a single texture file. (not as common as the others stated above)<br /><br />

For this lesson we are going to make Ezio look like his younger self in **Assassin's Creed: Brotherhood**.<br />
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

## Materials
Materials are crucial to models in Anvil Engine games, they are one of the main pillars that control a model's texture.<br />
There can be multiple **material** files for one character and this can be due to different parts needing a different look.<br />
A good example of multiple material uses, can be seen in the image below.<br /><br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_2/Custom_material_example_1-2.png?raw=true" width="500" height="300"><br /><br />

As you can see, each part of this sword model has different materials used, the amount could be 1 or even 4+ all together.<br />
In the image you see there are 4 materials with the most notable one being the blue highlighted grip.<br />
- The sword's blade highlighted in grey, would be using a metal material template. 
- The sword's grip highlighted in blue would use a leather material template.<br /><br />

**Note: The highlight colors in the mesh viewer can be random, depending on the model**.<br /><br />

### Custom Materials

You can make your own materials for custom models you swap, add or make for the games.<br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_2/Material_custom_xml_example_1.png?raw=true" width="500" height="150"><br />

This would require giving the **file ID** highlighted in **red** a unique number that is **NOT** used by any other material in the game.<br />
**Note:** It is also ideal in most cases to remove a "**TextureSet**", from a material you are modifying and make it call for an **override** texture instead.<br />
This makes it easier to add/change textures you use for a model, as you won't need to constantly edit a TextureSet file with new texture file IDs.<br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_2/Material_custom_xml_example_2.png?raw=true" width="500" height="25"><br />

**As seen in the image above, removing the reference number is enough to remove the TextureSet from a material**.<br />
- You are free to also delete the "**TextureSet**" files once you've done that.<br /><br />

**Here is a quick rundown of converting texture set calls into "**overrides**"**.<br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_2/Material_xml_override_texture_example_1.png?raw=true" width="750" height="200"><br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_2/Material_xml_override_texture_example_2.png?raw=true" width="750" height="200"><br />

Basically change the line:<br />
" **Value Name="SpecificationMethod" Type="Enum" EnumName="TextureSpecificationMethod" ValueName="MaterialTextureSet">0</Value** "<br />
into: " **Value Name="SpecificationMethod" Type="Enum" EnumName="TextureSpecificationMethod" ValueName="OverridenTextureMap">2</Value** "<br /><br />

## Extra Material Stuff

### Transparency in Materials
**Note:** Some **material templates** cannot use transparency. A prime example being the **templates** used for a model's "skin".<br />

If you wish to make a material transparent, you must have a texture with the proper transparency<br />
then you will need to make sure the material that texture is linked to, has the **AlphaTestValue** set to **128**<br />
Then look for the **AlphaTestEnabled** setting and set to "**True**"<br /><br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_2/Material_AlphaTestValue_Example_1.png?raw=true" width="700" height="40"><br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_2/Material_xml_trans_example_1.png?raw=true" width="700" height="80"><br />


Here is a comparison of when a transparent texture is not working, next to when it is done correctly:

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_2/Material_trans_example_1.png?raw=true" width="700" height="400"><br />

(**Psst! It's the belt buckles around Ezio's spine!**)<br /><br />

### Two Sided Materials

This is relatively self explanatory by it's name.<br />
It will have a **texture** appear on both sides of the mesh it is applied to.<br />
To make a material "**two sided**" you will need to change the value named "**TwoSided**" in the material xml from False to "**True**".<br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_2/AC_TwoSided_xml_example_1.png?raw=true" width="500" height="25"><br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_2/AC_TwoSided_xml_example_2.png?raw=true" width="500" height="25"><br /><br />

Here's a comparison of having a material's "**TwoSided**" value changed from "**False**" to "**True**" in **Assassin's Creed Mirage**:<br />

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Lesson_2/AC_TwoSided_example_1.png?raw=true" width="700" height="400"><br />

(the character's red sash is what has been altered for the **two sided** example)

END OF LESSON 2