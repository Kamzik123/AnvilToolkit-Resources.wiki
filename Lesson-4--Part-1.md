![179650361-a577e0fb-a8b6-4bff-b14d-d339ff0c9a29](https://user-images.githubusercontent.com/108436273/182040023-554c8198-e900-4220-b712-895f85eed823.png)
### Author: Aetiüs<br />
### Lesson 4 Part 1 - <br /><br /><br />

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
I want from you to skip 00 and 01 and to copy the next 4 Bytes (ID) from (Ezio's) file and paste it in (Desmond's) file.<br />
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