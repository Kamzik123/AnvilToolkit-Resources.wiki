![179650361-a577e0fb-a8b6-4bff-b14d-d339ff0c9a29](https://user-images.githubusercontent.com/108436273/182040023-554c8198-e900-4220-b712-895f85eed823.png)
### Author: Aetiüs<br />
### Lesson 4 Part 2 - Adding Meshes to BuildTables<br /><br /><br />

## NOTE<br />
**Required version is at least 1.2.4**<br /><br />
**There is a mesh limit for the (Ezio trilogy) games**<br /> **it can take 15 meshes, after that the character will not load.**<br /><br />
------------------------------------------------------------------------------------------------------------------------------------------------------------------------<br /><br /><br />
In this lesson we will discuss 1 thing.<br />

- **Adding a Mesh File** <br /><br />
**-We will use (**Ezio Trilogy**) in this lesson.**<br /><br />

## Adding a Mesh File

In (**Lesson 4 Part 1**) we talked about deleting (Mesh) files or swapping them...<br />
Here we will talk about adding one.

Yes, with this you can fix that eye problem when you swap any character<br />
or fix (Ezio's) beard in (Turkish Assassin Armor) when we removed his mask.<br /><br />

Weird problems that came with previous lessons, you will know how to solve them here.<br />

First let us start with (**ACB**).<br />
Let us make Desmond wear a _helmet_.<br /><br />
Ok, the helmet we need is in (**_-_CR_U_Legionnaire_Ezio.data**).<br /><br />

![Image 1](https://user-images.githubusercontent.com/108436273/188181871-9f38f391-170b-47e8-8af5-a50cdfbb279f.png)<br /><br />
We need these files and also write ''Helmet'' and copy every file you will find.<br />
Write in the search ''Visual'' and double click on the buildtable file and extract it.<br />
Let us go to (Desmond) file.<br />
Extract (**_-_CU_Desmond_HB**).<br /><br />
![image](https://user-images.githubusercontent.com/108436273/188182909-9f049538-6d99-41d7-87f2-230bce0278e2.png)<br /><br />
You see that line? if you are going to add any mesh file, first thing look for that line at the start.<br />
"BuildColumns" Count, as you are going to add a new Buildcolumn in order to make what you wish.<br />
So you are going to add +1 to that number in the BuildColums Count if you are thinking to add one mesh file.<br />
So now it's 8, you are going to make it 9.
Now you see that?
        <BuildColumn ID<br /><br />
Under the buildcolumns count, that is the start of the buildcolumn and that is<br />
</BuildColumn<br />
The end of the buildcoulumn.<br />
So you made +1 to buildcoulmn count to add a new buildcolumn, now how are you going to add new one?<br />
Copy from the start of the buildcolumn that I showed you to the end and paste it.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/188205128-6ce7aab0-74f5-4394-9241-4a7bf196be86.png)<br /><br />

There are a few thing that you need to edit, Buildcolumn ID, change it, and that line.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/188186350-34b18065-4627-4fe8-9fcd-5c19bd1164ca.png)<br /><br />
You see that (1), change that number to another, I will change it into 49.<br />
You finished the first part, you created new buildcolumn, now let us get down to the BUILDROW.<br /><br /><br /><br />
![image](https://user-images.githubusercontent.com/108436273/188197665-7c3d64ab-d8de-4639-b77b-203f86c9bf82.png)<br /><br />

Let us change that num 6 into num 7 as we are going to add a new buildrow.<br />
After you do that, remember that you extracted the buildtable file for the (**Legionnaire_Ezio**)?<br />
Open it and search for the word ''CASQUE''.<br /><br />
Copy that from the start of                 <DynamicProperty<br />
                    <FileReference<br /><br />
To                 </DynamicProperty<br />
                </FileReference<br /><br />
![image](https://user-images.githubusercontent.com/108436273/188204977-ca1abcfc-f106-4eb0-9d47-edf940ff502f.png)<br /><br />

Now you get back to (Desmond) buildtable and add those into the file like you added the new buildcolumn.<br />
And yeah "Index" Type change the number of it to the number you wrote in the buildcolumn.<br />
I changed it to 49 so I will change that number to 49.<br />

Save your changes and copy the (Mesh) files for the helmet and the material and textures and open your game.<br />
From all of this you can understand that BuildColums are the titles for the buildtable files<br /> and the job for the buildrow is to
Guide (Buildcolums) on what files they should load.<br /><br />
We are now finished.<br />
I hope you benefited from this tutorial and previous lessons, put this knowledge to good use.<br />
Here is your mod.<br /><br />
![Image 2](https://user-images.githubusercontent.com/108436273/188198304-15b10fcd-5267-46e0-bcf2-4634dea08c98.png)<br /><br />
Great work.<br />
Best wishes<br />
Aetiüs
