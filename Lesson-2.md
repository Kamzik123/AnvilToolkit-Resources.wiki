
![ImageStart](https://user-images.githubusercontent.com/108436273/179650361-a577e0fb-a8b6-4bff-b14d-d339ff0c9a29.png)
### Author: Aetiüs<br />
### Lesson 2 - Character swap, localization and UI editing<br /><br /><br />

In this lesson we will discuss 3 Things.

- **Model Swap** 
- **Editing Any Text In The Game**
- **Modifying The Game UI**<br /><br />
**-We will use (Ezio Trilogy) and (AC: Rogue) in this lesson.**<br /><br />

## Model Swap
Today we are going to learn how to create a complete modification, using (Ezio Trilogy) and (AC: Rogue).<br />
What I want from you is absolute focus, let's start.<br />
First, we will use (ACR) as our first example to serve our explanation.<br />
(**Outfit 1: Ezio_Ottoman**) is the outfit that we will sacrifice today, (**Outfit 2: Janissary**) is the outfit that we will play today.<br /><br />
(**Outfit 2: Janissary**):


![Image 1](https://user-images.githubusercontent.com/108436273/177136911-28f60cc3-6c14-4797-bca0-3a299edb9bd8.png)<br /><br />
Open (**DataPC.forge**), remember in (Lesson 1) I said to you that you can find there all the main characters that you play.<br />
Open (**92_-__CC_U_Ezio_Janissary.data**), there you can find (**Outfit 2: Janissary**).<br /><br />
![Image 1RE](https://user-images.githubusercontent.com/108436273/177264263-3a1d7c2b-a4ec-4231-877e-4b5537bfc1f3.png)<br /><br />

Now I want you to download (**HxD**), here
[HxD.zip](https://github.com/Kamzik123/AnvilToolkit-Resources/files/9038089/HxD.zip)<br />
After you download it, open it and then put in it this file (You will find it in **92_-__CC_U_Ezio_Janissary.data**):<br /><br />
**0_-__CC_U_Ezio_Janissary.EntityBuilder**<br /><br />
![Image 2RE](https://user-images.githubusercontent.com/108436273/177264967-51424816-1da2-4cda-bf60-34c7248949d4.png)<br /><br />

Just drag it and put it in (**HxD**) and leave it like that for now.<br />
Now get back to (**92_-__CC_U_Ezio_Janissary.data**), I want from you now to copy every file but <br />(**0_-__CC_U_Ezio_Janissary.EntityBuilder**).<br /><br />
![Image 3RE](https://user-images.githubusercontent.com/108436273/177265253-727c1919-d768-476b-b895-88b7b178a762.png)<br /><br />


I know that you do not understand the purpose of these actions, I will explain in the end now focus.<br />
Now get back to (**DataPC.forge**) and open (**89_-__CC_U_EzioAuditore_Ottoman.data**), there you can find <br />(**Outfit 1: Ezio_Ottoman**).<br /><br />
![Image 4RE](https://user-images.githubusercontent.com/108436273/177265382-7d7af507-ab5a-48f1-ad0d-ef1b092f3e24.png)<br /><br />
Delete every file but (**0_-__CC_U_EzioAuditore_Ottoman.EntityBuilder**) then you paste there all the files that you copied.<br />
Open (**0_-__CC_U_EzioAuditore_Ottoman.EntityBuilder**) in (**HxD**).<br />
Now, let's explain our actions.<br />
You deleted the files for (**Outfit 1: Ezio_Ottoman**) and you copied (**Outfit 2: Janissary**) files, why?<br />
You copied them so the game can read them and you deleted (**Outfit 1: Ezio_Ottoman**) files because there is no need for them.<br />
Aber, there is an extra step to make the game read files.<br />
To make it read the files, follow me.<br /><br />
![Image 2](https://user-images.githubusercontent.com/108436273/177145345-2b3c6e7e-67bb-47b4-945b-bb4708eeb401.png)<br /><br />
What are you seeing here is (**0_-__CC_U_Ezio_Janissary.EntityBuilder**), I want you to copy what I am selecting in the picture.<br />
Select everything after the first (6 Bytes), then copy what you selected into (**0_-__CC_U_EzioAuditore_Ottoman.EntityBuilder**).<br />
When you paste what you selected, you paste it after the first (6 Bytes) in (**0_-__CC_U_EzioAuditore_Ottoman.EntityBuilder**).<br />
Now you told the game to read the files, Simple trick that doesn't need anything.<br />
You are dealing with something unreasonable, something that only reads but does not understand, so give it what it reads and it will respond.<br /><br />
Repack your files and open the game.<br />
Here is your mod, long live (The Ottoman Empire).<br /><br />
![Image 3](https://user-images.githubusercontent.com/108436273/177146228-0dd36f22-9344-443d-ad62-2754f37dcc94.png)<br /><br />
This is the outfit that (Ezio) will wear in one of the story missions, and you made him wear it in the whole game.<br />
Let's give you another example using (ACB).<br /><br /><br />
(**Outfit 1: Ezio_Florentin**) is the outfit that we will sacrifice, (**Outfit 2: Giovanni's Suit With Ezio's Old Head**) is the outfit that we will play.<br /><br />
Open (**DataPC.forge**).<br />
Open (**96_-__Ezio_ACR_ChristinaMissions_AC2Visual_CMB03.data**), Remember (Christina Missions)?<br />
There you will find (**Giovanni's Suit**) with armor.<br /><br />
![Image 5RE](https://user-images.githubusercontent.com/108436273/177302170-007124ca-9ceb-4cd6-814c-8ff059783e25.png)<br /><br />

Do the same thing as I told you in the previous tutorial.<br />
Open (**102_-_CU_EzioFlorentin_Uplay_OverrideBuilder.data**), there you can find (**Outfit 1: Ezio_Florentin**).<br /><br />
![Image 6RE](https://user-images.githubusercontent.com/108436273/177302219-e5df8d45-35eb-4dbb-a70d-3ecd7002b1b2.png)<br /><br />

Do the same thing and after that, open your game.<br />
Don't forget to activate the outfit as you did your changes in (Ezio Florentin).<br />
Now let's add (Ezio's Head).<br />
Open (**86_-__Ezio_Rome.data**) and just search for (**Head**).<br /><br />
![Image 7RE](https://user-images.githubusercontent.com/108436273/177302594-2bf57e42-90a1-4694-8eae-287e52fc973a.png)<br /><br />


(**445_-_CR_U_ezio_Head_Old_DiffuseMap.TextureMap**)<br />
(**446_-_CR_U_ezio_Head_Old_NormalMap.TextureMap**)<br /><br />
Replace them with (**Ezio's Young Head**) files and that's it, (_You can find it also in CMB03 file_).<br />
If you want to change the cape, you can find the files in (**92_-__Ezio_ACR_ChristinaMissions_AC2Visual_CMB02.data**).<br /><br />
Just search for (**Cape**) and get the (**Texturemap**) files, it's (_The Medici Cape you want to edit_).<br />
Here is your mod.<br /><br />
![Image 4](https://user-images.githubusercontent.com/108436273/177176396-af3d34c6-c7b6-42fa-b3ec-329a3d801fc3.png)<br /><br />
Let's give you another example using (AC: Rogue).<br />
You can't play with (Arno's Outfit) in (PC), it's (exclusive for consoles).<br />
So?<br /> (**Outfit 1: Altair's Robes**) is the outfit that we will sacrifice, (**Outfit 2: Arno's Outfit**) is the outfit that we will play.<br /><br />
Open (**DataPC_extra_chr.forge**) and search for the word (Arno), it's (AC: Rogue) not (Ezio Trilogy) and that's why the files are different.<br /><br />
![Image 1RE2](https://user-images.githubusercontent.com/108436273/177310359-6801c8bf-faa8-474c-a0b1-b5d2d592d7c8.png)<br /><br />
![Image 2RE2](https://user-images.githubusercontent.com/108436273/177310386-0059b67a-0dc7-4b9f-9393-ab23d15c4e96.png)<br /><br />
Do the same thing, there is no difference here.<br />
After that, come back and search for the word (altair).<br /><br />
![Image 3RE2](https://user-images.githubusercontent.com/108436273/177310592-4c1c2359-a2af-4afa-ab88-76a767078f98.png)<br /><br />
And as you did previously with (ACB) and (ACR), do the same here.<br />
You can see there what do, no difference.<br /><br />
![Image 4RE2](https://user-images.githubusercontent.com/108436273/177310974-8d39743b-96c2-4653-bf13-2efd31af2756.png)<br /><br />
After completion, repack the files and open your game.<br />
Remember, you did your editing in (**Altair's Robes**).<br />
Don't forget to wear it in the game.<br />
Here is your mod.<br /><br />
![Image 5RE2](https://user-images.githubusercontent.com/108436273/177311503-caf517bc-1d3c-49e3-a910-f2385dd216a1.png)<br /><br />

### Note
Another thing, you see for newer (Assassin's Creed) games the id is from byte 02 to byte 09.

Next part, freund?<br />
## Editing Any Text In The Game
Ok, we are going to edit that text over there to (**Giovanni's Robes**).<br /><br />
![Image 5](https://user-images.githubusercontent.com/108436273/177189756-7bb5e24a-8e91-4d72-bd2d-ae3dc4e086c7.png)<br /><br />
I said to you before, you will find any text in (DataPC.forge).<br />
Now, open it.<br />
My game is in (German) so I will open (**50_-_LocalizationPackage_German.data**).<br />
For you, if your game in (English) then open (**41_-_LocalizationPackage_English.data**).<br /><br />
![Image 8RE](https://user-images.githubusercontent.com/108436273/177303010-f276b2ef-d571-492a-a259-852082155d38.png)<br /><br />

After you extract the file just search for the outfit's name and edit it to (**Giovanni's Robes**).<br />
Remember you will need to import (**0_-_LocalizationPackage_English.LocalizationPackage**) after you edit it.<br /><br />
![Image 9RE](https://user-images.githubusercontent.com/108436273/177303454-4ab54541-b7b8-4d2b-ba39-6228bd05fd75.png)<br /><br />

Let us go to the next part.<br />
## Modifying The Game UI
We want now to edit (**Picture Num 1**) to (**Picture Num 2**).<br /><br />
![Image 6](https://user-images.githubusercontent.com/108436273/177193690-491bd04c-2eb5-47b3-af55-96beea176c09.png)
![Image 7](https://user-images.githubusercontent.com/108436273/177194884-3509b96a-a37b-4961-917a-73e4557ec3ac.png)<br />

If you remember, I said to you that you will find most of the (UI) in (**DataPC_extra.forge**).<br />
Open it and search for (**1888_-_ACB_Inventory_Outfits_YoungFlorentinEzio_MapDesc.data**).<br />
Here, the picture you need [Image 7.zip](https://github.com/Kamzik123/AnvilToolkit-Resources/files/9041188/Image.7.zip)<br />
Do your editing then repack everything.<br /><br />
Now here is your full mod.<br /><br />
![Image 8](https://user-images.githubusercontent.com/108436273/177197923-4262034f-3151-44c6-a06f-0f19a7e64df3.png)
![Image 9](https://user-images.githubusercontent.com/108436273/177197936-5cdb7ef1-c0f7-4842-a7a9-a734dadefca1.png)<br />

I'll count on you to do better pictures.<br /><br />
Best Wishes<br />
Aetiüs



