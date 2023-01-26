![179650361-a577e0fb-a8b6-4bff-b14d-d339ff0c9a29](https://user-images.githubusercontent.com/108436273/182040023-554c8198-e900-4220-b712-895f85eed823.png)
### Author: Aetiüs<br />
### Lesson 4 Part 2 - Adding Meshes to BuildTables<br /><br /><br />

## NOTE<br />
**Required version is at least 1.2.4**<br /><br />
**There is a mesh limit for the (Ezio trilogy) games**<br /> **it can take 15 meshes, after that the character will not load.**<br /><br />
--------------------------------------------------------------------------------<br /><br /><br />
In this lesson we will discuss 1 thing.<br />

- **Adding a Mesh File** <br /><br />
**-We will use (**Ezio Trilogy**) in this lesson.**<br /><br />

## Adding a Mesh File

In (**Lesson 4 Part 1**) we talked about deleting (Mesh) files or swapping them.<br />
Here we will talk about adding one.

Yes, with this you can fix that eye problem when you swap any character<br />
or fix (Ezio's) beard in (Turkish Assassin Armor) when we removed his mask.<br /><br />

Weird problems that came with previous lessons, you will know how to solve them here.<br />

First let us start with (**ACB**).<br />
What we want to do is to add for (Desmond) a hair and to do so we will<br /> have to get a hair mesh and make the buildtable file read it.
Remember buildtable are the ones who carry data like mesh files<br /> so if you want to add mesh file you will have to make<br />
the buildtable file read it and that's what are we going to do in this lesson.<br /><br />

So the hair that I am thinking to add to (Desmond) is (Cesare Borgia's) hair so his files are in<br /> (**DataPC_ACR_Rome<br /> then _-_CR_U_Cesare_Borgia_Visuals.data**).<br /> I want you to search for the word (hair) and grab that file (_-_CR_U_Cesare_Hair_LOD0).<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214844904-5649907c-07d3-4008-b474-15fd702d8527.png)<br /><br />

That's the hair mesh and I want you too to grab 2 things, Grab that file (_-_CR_U_Cesare_Hair.LODSelector).<br />

![image](https://user-images.githubusercontent.com/108436273/214846383-a7f56efc-cd67-4da5-bd4c-59f4ea7684a8.png)<br /><br />
That file holds all the hair meshes and what holds it is the buildtable, so here is some information the buildtable may hold a mesh file directly<br />
or just a (LODSelector) that holds in it the mesh files.<br /> Borgia's buildtable reads LODSelector so we took both<br />
The last thing I want you to get is from the buildtable file itself.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214847208-3d7bafe8-77eb-47d2-bc34-1cc72a69b668.png)<br /><br />
That's buildtable file for (Borgia).<br /> Ok, I want you to extract it into an xml file<br />
Right click on it and click (Export).<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214847542-1100f197-8d7a-467e-962f-fcf1937beb8d.png)<br /><br />
So I want you to focus with me, I want you to open the file and search for the word hair and then copy that.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214848273-aa5cc2eb-4ab3-48bd-8106-7fd33c14ecc4.png)<br /><br />
From (<DynamicProperty Index="2")<br />
Into (</DynamicProperty)<br />
And save it into another file (Create a txt file and save it in it).<br />
What you just copied is the ID of the (LODSelector) file, you are going to need it.<br />
If you focus well you will see that ID starts from (<DynamicProperty) and ends with (</DynamicProperty).<br />
So you understand where is the start and the end of the ID.<br /><br />
Before we go from (Borgia's) file grab these three files.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214850341-5d28c5a4-c7b4-4683-8e79-a7c46b7cc23b.png)<br /><br />
So you can see the textures of the hair and here is some information, the mesh file reads the (Material) file and the (Material) reads the (TextureSet)<br />
and the (TextureSet) reads the (TextureMap) files.<br /><br />
Ok, we finished our work with (Borgia's) file.<br /><br /><br />
Let us go into (Desmond) file that in (**DataPC.forge then _-_CR_U_Desmond_Uplay_OverrideBuilder.data**)<br /><br />
Paste all the files you took from (Borgia), (LODSelector Mesh Material Textureset Texturemap).<br />
And extract (Desmond) buildtable file into xml that is (_-_CU_Desmond_HB).<br />
That's the last step so focus with me.<br /><br />
You are going to add 1 mesh file so you are going to edit that line and add 1 into this.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214853159-9b82da3d-cae3-4e9b-b4af-6252d0c114cd.png).<br />
Because you are going to add 1 buildcolumn.<br />
So if you are adding 2 mesh files you will have to add 2 buildcolumns and that means that you will add 2 in "BuildColumns" Count.<br />
I hope you understand that.<br /> so I am going to change that 8 in "BuildColumns" Count into 9.<br />
So how we add a buildcolumn? Simply copy one of the buildcolumns in the file and paste it as a new one with the others.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214853945-f68e4997-3d75-49a8-8f8a-d31b5adc5990.png)<br /><br />
The buildcolumn starts with (BuildColumn ID=) and it ends with (</BuildColumn).<br />
After you copy it and paste it in the same file, it's just like you wrote a new one you added a new one<br />
Don't paste it on one of the buildcolums<br />
That in file but add a new one<br /><br />
First I want you to change the ID of the buildcolumn into another ID that's not in the file, Change last two numbers of the ID into 99 for example<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214855051-43392065-a137-437d-815d-639eee62b4ca.png)<br /><br />
Any number that's not in the file.<br />
And change the Index number into anything that's not in the file too, I will change it into 49 as an example.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214855516-e2195471-4416-43a7-96e0-695fc8d38253.png)<br /><br />
Now let us get down into the buildrow texts, And I want you to add 1 into that 6.<br />
So it's 6 we are going to make it 7.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214855953-93c57e58-6892-4447-a543-579c93e646f1.png)<br /><br />
You can always use search if you can't see these texts, just search for a word in the program you open with it the xml file.<br />
After you do that I want you to add the LODSelector ID, you remember it?<br />
The ID we took from (Borgia) buildtable that I said to you to save it.<br />
Copy it and add it under the buildrow count like that.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214856722-aefb2212-9ace-4532-9631-90604c23f23d.png)<br /><br />
One last thing and we will finish, you see that Index in the LODSelector ID? Change it into the same number you wrote in the Buildcolumn Index.<br />
I wrote the buildcolumn Index as 49 so I am going to change that Index in the LODSelector into 49.<br />
Like that you are finished.<br />
Import the xml file back into the buildtable file.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214857633-3a9db4e2-cbaf-4e47-8397-a615f1167cc6.png)<br /><br />
Make sure that you put the all the (LODSelector Mesh Material Textureset Texturemap) files and repack your data and forge file.<br />
Here is your mod.<br /><br />
![image](https://user-images.githubusercontent.com/108436273/214858977-cf8fd857-55f8-4649-a2da-4cee425da6a0.png)<br /><br />
Best wishes
Aetiüs

 