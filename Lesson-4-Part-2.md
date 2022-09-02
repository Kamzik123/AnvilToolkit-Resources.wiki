![179650361-a577e0fb-a8b6-4bff-b14d-d339ff0c9a29](https://user-images.githubusercontent.com/108436273/182040023-554c8198-e900-4220-b712-895f85eed823.png)
### Author: Aetiüs<br />
### Lesson 4 Part 2 - <br /><br /><br />

In this lesson we will discuss '' '' Things.

- **Adding a Mesh File** <br /><br /><br />
**-We will use (**Ezio Trilogy**) in this lesson.**<br /><br />

## Adding a Mesh File

In (**Lesson 4 Part 1**) we talked about deleting (Mesh) files or swapping them...<br />
Here we will talk about adding one.

AND YES, with this you can fix that eye problem when you swap any character<br />
or fix (Ezio's) beard in (Turkish Assassin Armor) when we removed his mask.<br /><br />

Weird problems that came with previous lessons, you will know how to solve them here.<br />

First let us start with (**ACB**).<br />
Let us make Desmond wear a helmet.<br /><br />
Ok, the helmet we need is in (_-_CR_U_Legionnaire_Ezio.data).<br /><br />

![Image 1](https://user-images.githubusercontent.com/108436273/188181871-9f38f391-170b-47e8-8af5-a50cdfbb279f.png)<br /><br />
Those files and write ''Helmet'' and copy every file you find.<br />
Now if you didn't update your tool, go and update it.<br />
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
Under the buildcolumns count, look that is the start of the buildcolumn and that is         </BuildColumn><br />
The end of the buildcoulumn.<br />
So you made +1 to buildcoulmn count to add a new buildcolumn, now how are you going to add new one?<br />
Just copy from the start of the buildcolumn that I showed you to the end and paste it like new one.<br />
There are a few thing that you need to edit, here Buildcolumn ID, change it, and that line.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/188186350-34b18065-4627-4fe8-9fcd-5c19bd1164ca.png)<br /><br />
You see that (1), change that number to another, I will change it into 49.<br />
You finished the first part, you created new buildcolumn, now let us get down to the BUILDROW.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/188188280-7a642262-18de-4f5c-9989-b8d0ed2a0da9.png)<br /><br />
Let us change that num 6 into num 7 as we are going to add a new buildrow.<br />
After you do that, remember that you extracted the buildtable file for the (**Legionnaire_Ezio**)?<br />
Open it and search for the word ''CASQUE''.<br /><br />
Copy that from the start of                 <DynamicProperty><br />
                    <FileReference><br /><br />
To                 </DynamicProperty><br />
                <DynamicProperty><br /><br />
Now you get back to (Desmond) buildtable and add those into the file like you added the new buildcolumn.<br />
And yeah "Index" Type change the number of it to the number you wrote in the buildcolumn.<br />
I changed it to 49 so I will change that number that to 49.<br />

Save your changes and copy the (Mesh) files for the helmet and the material and textures and open your game.<br />
From all of this you can understand that BuildColums are the titles for the buildtable files<br /> and the job for the buildrow is to
Guide (Buildcolums) on what files they should load.<br />
Here is your mod.<br /><br />
![Image 2](https://user-images.githubusercontent.com/108436273/188191445-2defd11f-4c73-4ce6-9fc4-c571f8f2814a.png)<br /><br />
Great work.<br />
Best wishes<br />
Aetiüs
