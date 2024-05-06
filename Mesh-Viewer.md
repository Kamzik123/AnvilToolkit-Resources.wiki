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
This section will show you how to export Meshes/Skeletons to either glTF or BuildTables.

## Exporting to glTF
You can either export the whole scene as one glTF file or you can export all of the individual meshes as separate glTF files.

### Exporting the scene from the tree view

### Exporting the scene using the Save As button

### Exporting each Mesh into an individual glTF file
