# DEPRECATED
AnvilToolkit now does all of this for you as explained in the [Texture Viewer tutorial](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Viewer).
<br/><br/><br/>

## Assassin's Creed 3 Remastered Normal Map
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Remastered_Normal_Maps/RemasteredMap.png?raw=true" width="512" height="512">

## Fixed Normal Map
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Remastered_Normal_Maps/FixedMap.png?raw=true" width="512" height="512">

## Requirements
### 1. A program that can edit DDS files and the color channels separately
An example is Adobe Photoshop with nVidia Texture Tools plugin, which is what I will use.

## Fixing Process
### 1. Open the exported texture in Photoshop and make sure to select "Load Alpha as Channel Instead of Transparency"
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Remastered_Normal_Maps/Photoshop_1.png?raw=true" width="1256">

### 2. Delete the Alpha Channel
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Remastered_Normal_Maps/Photoshop_2.png?raw=true" width="1256">

### 3. Save the texture as BC7 DDS
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Remastered_Normal_Maps/Photoshop_3.png?raw=true" width="784">

### 4. Navigate to your AnvilToolkit folder and go to Utils
### 5. Open a Command line window in that folder
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Remastered_Normal_Maps/Texconv_1.png?raw=true" width="784">

### 6. Type the command "texconv -reconstructz -sx _Fixed PathToTexture" without quotes into the command line and hit enter
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Remastered_Normal_Maps/Texconv_2.png?raw=true" width="784">

### 7. Navigate to the folder containing the original texture, you will now have a "Fixed" version in that folder