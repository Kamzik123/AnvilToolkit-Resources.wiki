# Introduction
This page will tell you everything you need to know about the [Mesh Viewer](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Mesh-Viewer) so you can start creating custom mesh mods as soon as possible.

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
Files can be loaded either by double clicking the files or right clicking and selecting "Open Mesh Viewer".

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
<img src="https://github.com/Kamzik123/AnvilToolkit-Resources/blob/main/Wiki/Images/Mesh_Viewer/Exporting_Individual_Skeletons_XMLs.gif" max-height="512">