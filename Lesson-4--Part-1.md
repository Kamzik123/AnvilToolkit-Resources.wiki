![179650361-a577e0fb-a8b6-4bff-b14d-d339ff0c9a29](https://user-images.githubusercontent.com/108436273/182040023-554c8198-e900-4220-b712-895f85eed823.png)
### Author: Aetiüs<br />
### Lesson 4 Part 1 - Swapping Animations and Meshes<br /><br /><br />

In this lesson we will discuss 2 Things.

- **Changing The Animation of The Characters** 
- **Mesh Files**<br /><br />
**-We will use (**Ezio Trilogy**) in this lesson.**<br /><br />

## Changing The Animation of The Characters

We are going to use (**AC2**).<br />
Our goal is to make (Ezio's) movement the same as (Desmond's) movement and to make (Altair) rest a bit.<br />
you will find the required files that make what we mentioned possible in (**DataPC.forge**) then (**25_-_Game Fix.data**).<br />
We will start by the movement topic, I want from you to get<br /><br />

**10642_-_ezio_anim_set.AnimSet**<br />
**10641_-_uni_desmond_AC2_anim_set.AnimSet**<br /><br />


![Image 1](https://user-images.githubusercontent.com/108436273/182040985-935522ca-1fcb-4337-8fa1-5e70045586e9.png)
![Image 2](https://user-images.githubusercontent.com/108436273/182040987-e420e174-d801-4e11-91a9-56ffbdd77f35.png)<br /><br />
Open (**HxD**).<br />
Put in (**HxD**), **10642_-_ezio_anim_set.AnimSet**<br />
**10641_-_uni_desmond_AC2_anim_set.AnimSet.**<br />
Skip 00 and 01 and to copy the next 4 Bytes (ID) from (Ezio's) file and paste it in (Desmond's) file.<br />
Let's say that we just renamed (Desmond's) file as (**10642_-_ezio_anim_set.AnimSet**)<br />
It won't work, you need the (ID).<br /><br />
![Image 3](https://user-images.githubusercontent.com/108436273/182041164-25360dbd-0847-46d1-9135-5f0fe9aad864.png)<br /><br />
You save what you did and just rename the file.<br /><br />
Make (Desmond's) file name as (**10642_-_ezio_anim_set.AnimSet**).<br />
Repack and open your game and you will see the changes.<br /><br />
Now let's make (Altair) rest.<br />
Again, (**DataPC.forge**) then (**25_-_Game Fix.data**).<br />
We need<br /><br />

**10638_-_uni_altair_anim_set.AnimSet**<br />
**10620_-_Merchant_Blacksmith.AnimSet**<br /><br />
Do the same, no changes.<br />
Skip 00 and 01 then just copy the next 4 Bytes in (**10638_-_uni_altair_anim_set.AnimSet**)<br />
and paste them in (**10620_-_Merchant_Blacksmith.AnimSet**).<br />
Rename then repack.<br /><br />
Here is your mod.<br /><br />
![Image 4](https://user-images.githubusercontent.com/108436273/182041922-d4e9a3ca-e876-4ff5-b607-e8ef18e2dc8a.png)<br /><br />

**Summary**: **You fool the game until you get what you want.**<br />

Next part?<br />
## Mesh Files
![Image 5](https://user-images.githubusercontent.com/108436273/182073367-808a3ea3-9d87-4f8b-9324-0ac4af6e53c6.png)<br /><br />
That is the Mesh file for (Ezio's Chest).<br />
From the picture you can know what is the use of them, these files define the shape of what you want to enter, define the borders, and on these limits you set what you want.<br />


Now the game will not read these files by itself Do you know who reads them?<br />
Files named (Buildtable).<br />

Do you know who reads the (Buildtable) files?<br />
EntityBuilder files.<br />
one more time<br />
We have files that define shapes, who reads these files and helps the game to know them?<br />
Buildtable files, who reads (Buildtable) files?<br />
EntityBuilder files.<br />

Now I will teach you more ways to get smart about the game and fool it again.<br />
Beginning if you want to show (Mesh) files.<br />
Get your tool, click on the (Mesh) file and the tool, in turn, will create for you a (glb) file.<br />
Copy that file and put it in (Blender), import the file there.<br />
Now, let me teach how to delete a (Mesh) file.<br />
You can delete the (Mesh) file by just deleting it like any normal file.<br />
But this method does not work in all cases.<br />

So let me teach you a simple way.<br />
We will remove the mask of (Turkish Assassin Armor).<br />
You will find the files for this outfit in (DataPC.forge) then
(95_-__CC_U_EzioAuditoreUltimate_Yussuf.data).<br /><br />
![Image 6](https://user-images.githubusercontent.com/108436273/182075548-d3699c14-5c1e-4003-bb41-46ec7c884bba.png)<br /><br />

**26_-_CC_U_EzioAuditoreUltimate_Yussuf_Mask**<br />
**196_-_CC_U_Ezio_ULC_Ultimate_Mask_LOD0**<br /><br />

![Image 7](https://user-images.githubusercontent.com/108436273/182076000-1cabaf4d-d799-447c-bd13-b0b131337a65.png)<br /><br />
That is the mask, now.<br />
Open the (Mesh) file in (HxD).<br />
We want the (ID), so skip with me 00 and 01 and copy the next 4 Bytes.<br /><br />
![Image 8](https://user-images.githubusercontent.com/108436273/182076276-39761674-a47d-403a-930f-c8e359be2518.png)<br /><br />
Search for that (ID) in the (Buildtable file).<br /><br />
![Image 9](https://user-images.githubusercontent.com/108436273/182076396-2bc226c1-583e-43c0-be3b-929034adcf4e.png)<br /><br />
And, delete it from there by setting the bytes into (00).<br />
Save and repack everything.<br />
Here is your mod.<br /><br />
![Image 10](https://user-images.githubusercontent.com/108436273/182077747-8a66a2fc-85ab-4049-bdfa-6cc1c6b53a8d.png)<br /><br />

Now that you know how to delete them.<br />
Let me show you how to use them for your benefit Let me show you how to replace them.<br />

We're going to make Ezio's body look like this<br /><br />
![Image 11](https://user-images.githubusercontent.com/108436273/182080457-75d05a6c-954a-471f-8811-ae1c2b63e0bf.png)<br /><br />
Open (DataPC.forge) and (86_-__Ezio_Rome.data).<br />
Search for the word (Chest).<br /><br />
![Image 12](https://user-images.githubusercontent.com/108436273/182078834-4609a979-9c03-4824-ab16-ef8b439c729a.png)<br /><br />


**467_-_CR_U_Ezio_Chest_I_LOD0.Mesh**<br />
**449_-_CR_U_Ezio_Chest_A_LOD0.Mesh**<br /><br />

After that search for the word (Shoulder).<br />
Get for me (**230_-_EzioRome_Body3_Shoulders.BuildTable**) that is the (Buildtable) file.<br />
Open all them in (HxD), focus.<br />
Get for me the (ID) of the chest that you are currently wearing.<br />
I am currently wearing (**467_-_CR_U_Ezio_Chest_I_LOD0.Mesh**), I will get the (ID) for it.<br />
I will search for the (ID) in the (Buildtable) file.<br />
I will replace all (ID) I see for that chest in (Buildtable) file.<br />
So after you search, You get me the (ID) for that chest (**449_-_CR_U_Ezio_Chest_A_LOD0.Mesh**)<br />
And you replace there.<br />
Save and repack.<br />
Here is your mod.<br /><br />
![Image 13](https://user-images.githubusercontent.com/108436273/182081344-22cb3a96-7a4f-43eb-b13d-8e118870fa99.png)<br /><br />
One more thing, I will teach how to get that (E3 Crossbow).<br />
(**DataPC.forge**) then (**29_-_Game Bootstrap Settings.data**).<br />
We need two files, no more.<br /><br />
![Image 14](https://user-images.githubusercontent.com/108436273/182082271-79533fbb-c3a7-4b89-8040-c2fcfd802890.png)<br /><br />


**5906_-_R_Crossbow_LOD0.Mesh**    E3 Crossbow<br />
**5899_-_R_Crossbow_Ezio_B_LOD0.Mesh**      Currently Crossbow<br />
I want from you to copy those files outside then put them in (HxD).<br /><br />
You get for me the (ID) from (**5899_-_R_Crossbow_Ezio_B_LOD0.Mesh**).<br />
You paste it in (**5906_-_R_Crossbow_LOD0.Mesh**).<br />
You rename and repack.<br />
And game reads from ID, not names so what you need is the ID.<br /><br />
![Image 15](https://user-images.githubusercontent.com/108436273/182082830-4b3cd03e-46d2-4412-b572-da805498def9.png)<br /><br />
Here is your mod.<br /><br />
![Image 16](https://user-images.githubusercontent.com/108436273/182083600-c2dcebf5-8b09-4d39-885c-623aa7ddf931.png)<br /><br />
Best Wishes<br />
Aetiüs
