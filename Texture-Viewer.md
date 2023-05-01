# Introduction
This page will tell you everything you need to know about the [Texture Viewer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer) so you can start creating texture mods as soon as possible.

### Note: This tutorial has been made for the version 1.2.7 of the toolkit, which has not been released yet.

## Texture Viewer Window
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Texture_Viewer/Texture_Viewer_Window.png" max-height="512">

### 1. Save Button
Saves your edits into the TextureMap file and, if the game requires it, into the CompiledMip files.

### 2. Save As Button
Allows you to save the TextureMap as either TextureMap formats for other supported games or other image formats, such as DDS, JPG, PNG or TGA.

### 3. Replace Button
Allows you to select an image which will replace the current TextureMap image data. The process of replacing the image is discussed in more detail [here](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer#replacing-the-image).

### 4. Tools Button
This button houses an extra set of tools for editing the Texture Maps. These are discussed in more detail [here](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer#extra-tools).

### 5. Texture Info
This part of the viewer shows extra information about the TextureMap file. The most important value is "Pixel Format", this is what you should try to match when editing textures. Note: DXT1 and DXT1A are treated the same by the game.

### 6. Info Enums
These categories are not very important. You should edit them only if your texture ends up looking darker ingame compared to the preview.

### 7. File ID
This is the ID of the TextureMap file which is used to reference it in TextureSet and Material files.

### 8. Vertical and Horizontal Flip Buttons
These buttons allow you to mirror the texture either vertically or horizontally without the need of exporting it and editing it in an external program.

## Opening Textures
### Simple TextureMap files
Double click a TextureMap file in the [Game Explorer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Lesson-0#game-explorer).

### TextureMap files with CompiledMip files
Some games store parts of the textures in separate "CompiledMip" files. These are generally found in separate data files in the same forge file as the TextureMap files, without them the texture cannot be exported.  Double click a TextureMap file in the [Game Explorer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Lesson-0#game-explorer) and the [Texture Viewer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer) will ask you to load these files if the game requires it.

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/raw/main/Wiki/Images/Texture_Viewer/Opening_Textures_With_CompiledMip.gif" max-height="512">

## Replacing the Image
It is recommended to replace the image with another DDS image file, as that allows you to control the [Pixel Format](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer#5-texture-info), but basically any image format will work.<br>
There are two ways of replacing the image in the [Texture Viewer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer).<br>
The first one is by clicking on the [Replace Button](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer#3-replace-button) and selecting a new image file.<br>
The second one is drag & dropping a new image file onto the [Texture Viewer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer) window.

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/raw/main/Wiki/Images/Texture_Viewer/Replacing_Image_File.gif" max-height="512">

## Extra Tools
### Convert an Assassin's Creed III Remastered Normal Map to a Standard Normal Map
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/raw/main/Wiki/Images/Texture_Viewer/AC3R_To_Standard.png" max-height="512">

### Convert an Assassin's Creed II/Brotherhood Normal Map to a Standard Normal Map
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/raw/main/Wiki/Images/Texture_Viewer/AC2ACB_To_Standard.png" max-height="512">

### Convert a Standard Normal Map to an Assassin's Creed II/Brotherhood Normal Map
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/raw/main/Wiki/Images/Texture_Viewer/Standard_To_AC2ACB.png" max-height="512">