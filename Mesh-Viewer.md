# Introduction
This page will tell you everything you need to know about the [Mesh Viewer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Mesh-Viewer) so you can start creating custom mesh mods as soon as possible.

## Bone Count Limitations
All of pre-Assassin's Creed Unity games have a limit of 255 bones for each character, if you exceed the limit on a character, the game will crash.<br>
All post-Unity games, Ghost Recon Breakpoint included, have a limit of 65535 bones.

## Blender Versions
The toolkit has been made with Blender 4.0 and 4.1 in mind, it has not been tested on older Blender versions and probably won't work with older versions.

## Mesh Viewer Window
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Mesh_Viewer_Window.png" max-height="512">

### 1. Save Button
Saves your edits into the separate Mesh and Skeleton files.

### 2. Save As Button
Allows you to save the Meshes/Skeletons as either Mesh/Skeleton formats for other supported games or exporting the Scene or individual Meshes into the glTF format.

### 3. Add Button
Allows you to load more Mesh/Skeleton files.

### 4. Tools Button
This button houses an extra set of tools for editing the Mesh files. Currently there is only the option to merge two Mesh files into one Mesh file, however, this is no longer necessary as it can be done in Blender.

### 5. Scene Tree View
Shows a tree view of the currently loaded files.

### 6. Viewport
Shows a preview of the loaded Meshes and Skeletons.

### 7. Details Panel
Shows the details of the currently selected Mesh/Skeleton and allows you to edit them.

# Loading files

## Loading meshes
Files can be loaded either by double clicking the files or right clicking and selecting "Open mesh viewer".

### Loading each mesh one by one
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Loading_Meshes_1_by_1.gif" max-height="512">

### Loading multiple meshes at once
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Batch_Loading_Meshes.gif" max-height="512">

## Loading skeletons

### Loading skeleton files
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Loading_Skeletons.gif" max-height="512">

### Skeleton order
When loading skeletons, it is important to load the "main" skeleton first. It is easy to see when the skeletons were loaded in the incorrect order, as they will look deformed. In this example the main skeleton is the "Generic_Unique_Male" skeleton.<br>
Is is possible to set which skeleton is the main one after loading all the skeleton files.<br>

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Mesh_Viewer_Skeleton_Order.jpg" max-height="512">

### Setting skeleton as the main skeleton
Right click on the desired skeleton and click "Set as main".<br>

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Setting_Main_Skeleton.png" max-height="512">

# Exporting files
This section will show you how to export Meshes/Skeletons to either glTF, BuildTables or XMLs.

## Exporting to glTF
You can either export the whole scene as one glTF file or you can export all of the individual meshes as separate glTF files.

### Exporting the scene from the tree view
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Exporting_Scene_GLB_TreeView.gif" max-height="512">

### Exporting the scene using the Save As button
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Exporting_Scene_GLB_Save_As.gif" max-height="512">

### Exporting each Mesh into an individual glTF file
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Exporting_Separate_Meshes_Save_As.gif" max-height="512">

## Exporting to BuildTables
You can either export the whole scene into a BuildTable set or export Mesh/Skeleton BuildTables individually.<br>
The scene BuildTable set will consist of three BuildTables, one for Meshes, one for Skeletons and a master BuildTable which loads the other two BuildTables. This way all you need to do is reference the master BuildTable in the EntityBuilder or another BuildTable to load all of the Meshes and Skeletons.<br>
When exporting the scene or the individual Skeletons BuildTable, you have the option to include only addon Skeletons or all Skeletons. Including only addon Skeletons will skip the "main" skeleton we discussed earlier.<br>

### Exporting the scene to a BuildTable set with all Skeletons
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Exporting_Scene_BuildTable_All_Skeletons.gif" max-height="512">

### Exporting the scene to a BuildTable set with just addon Skeletons
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Exporting_Scene_BuildTable_Addon_Skeletons.gif" max-height="512">

### Exporting the Skeletons BuildTable with all Skeletons
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Exporting_All_Skeletons_BuildTable.gif" max-height="512">

### Exporting the Skeletons BuildTable with just addon Skeletons
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Exporting_Addon_Skeletons_BuildTable.gif" max-height="512">

### Exporting the Meshes BuildTable
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Exporting_Meshes_BuildTable.gif" max-height="512">

## Exporting to XML
You can also export all of the loaded Skeletons to the XML format for editing.<br>

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Exporting_Individual_Skeletons_XMLs.gif" max-height="512">

# Importing files
Importing is done by drag and dropping a GLB file onto the Mesh Viewer window.<br>
If you have any meshes loaded in the Mesh Viewer while you are dropping a GLB file onto it, all Meshes with matching IDs will be replaced, if a Mesh has a unique ID or no Meshes are loaded, the Meshes will be added.

## Importing a GLB file
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Importing_GLB.gif" max-height="512">

# Blender exporting and importing

## Blender import settings
When importing a GLB file into Blender, it is very important to use these import settings.<br>

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Mesh_Viewer_Blender_Import_Settings.png" max-height="512">

## Creating a GLB file
It is recommended to use the [AnvilToolkit Blender export preset](https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Blender/AnvilToolkit_Blender_4.0_ImportExport_Preset.zip) when creating GLB files.<br>
If you have meshes which you would not like to get exported, you must change the export settings to include only the selected files as shown in this gif.<br>

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Blender_Export.gif" max-height="512">

# Blender naming conventions

## Materials
Since materials are used for defining the [separate Mesh Primitives](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Mesh-Viewer#exceeding-the-bone-limit), it is useful to follow this naming convention so all materials get assigned correctly automatically.<br>
The toolkit ignores everything after the dot in the material names, so, for example, Material_1.001 and Material_1.002 will import with the same ID.<br>
If a material name is not numeric, the toolkit will automatically convert it to a numeric ID.<br>

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Materials_Naming_Convention.png" max-height="512">

## Vertex colors
Due to Blender's limitations, Vertex color must follow a set naming convention in order for the toolkit to import them correctly.<br>
- Color 0: This color can have any name you want
- Colors 1 - 4: These colors must be named "_COLOR_n", with n representing the index of the color, so for example Color 1 would be "_COLOR_1". It is case sensitive.<br>

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Vertex_Color_Naming_Convention.png" max-height="512">

# Common errors

## Missing camos in GRB or weird shading on some Meshes
This is usually caused by either not importing the necessary Vertex Colors or each Vertex Color being the wrong color.<br>
When creating custom Meshes, it is best to try to match the Vertex Colors of the original Meshes as close as possible.<br>
You must also select the required Vertex Colors in the Mesh Import Settings.<br>

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Mesh_Import_Settings.png" max-height="512">

## Greyed out Tangents
This is caused by the Mesh not being triangulated before exporting it from Blender. It can be fixed by first triangulating the Mesh, using the "Triangulate" modifier, in Blender and then exporting it.

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Mesh_Viewer_Triangulating_Mesh.gif" max-height="512">

## Missing Tangents error
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Mesh_Import_Missing_Tangent.png" max-height="512">

Same thing as [Greyed out Tangents](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Mesh-Viewer#greyed-out-tangents)

## Exceeding the bone limit
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Mesh_Import_Too_Many_Bones.png" max-height="512">

This is caused by having a Mesh Primitive exceed the game's limit for bones per Primitive. In most games it is 42. This can be fixed by assigning a separate material to some vertices in Blender and reexporting the mesh.<br>
The Mesh Primitive number tells you which material you have to separate into two or more materials, it is a direct index in the materials list. You can follow the [Materials naming convention](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Mesh-Viewer#materials) so all of the separated Mesh Primitives import with the same Material ID.<br>

<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Separating_Mesh_Primitives.gif" max-height="512">