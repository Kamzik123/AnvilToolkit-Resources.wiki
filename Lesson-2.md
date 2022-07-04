In this lesson we will discuss 4 Things.

- **Model Swap** 
- **Editing Any Text In The Game**
- **Modifying The Game UI**
- **Editing The Character's Animation** (_Later_)<br /><br />
**-We will use (Ezio Trilogy) in this lesson.**<br /><br />

## Model Swap
Today we are going to learn how to create a complete modification, using (Ezio Trilogy).<br />
What I want from you is absolute focus, let's start.<br />
First, we will use (ACR) as our first example to serve our explanation.<br />
(**Outfit 1: Ezio_Ottoman**) is the outfit that we will sacrifice today, (**Outfit 2: Janissary**) is the outfit that we will play today.<br /><br />
(**Outfit 2: Janissary**):

![Image 1](https://user-images.githubusercontent.com/108436273/177136911-28f60cc3-6c14-4797-bca0-3a299edb9bd8.png)<br /><br />
Open (**DataPC.forge**), remember in (Lesson 1) I said to you that you can find there all the main characters that you play.<br />
Open (**92_-__CC_U_Ezio_Janissary.data**), there you can find (**Outfit 2: Janissary**).<br />

Now I want you to download (**HxD**), here
[HxD.zip](https://github.com/Kamzik123/AnvilToolkit-Resources/files/9038089/HxD.zip)<br />
After you download it, open it and then put in it that file (You will find it in **92_-__CC_U_Ezio_Janissary.data**).<br /><br />
**0_-__CC_U_Ezio_Janissary.EntityBuilder**<br /><br />
Just drag it and put it in (**HxD**) and leave it like that for now.<br />
Now get back to (**92_-__CC_U_Ezio_Janissary.data**), I want from you now to copy every file but <br />(**0_-__CC_U_Ezio_Janissary.EntityBuilder**).<br />

I know that you do not understand the purpose of these actions, I will explain in the end now focus.<br />
Now get back to (**DataPC.forge**) and open (**89_-__CC_U_EzioAuditore_Ottoman.data**), there you can find <br />(**Outfit 1: Ezio_Ottoman**).<br />
Delete every file but (**0_-__CC_U_EzioAuditore_Ottoman.EntityBuilder**) then you paste there all the files that you copied.<br />
Open (**0_-__CC_U_EzioAuditore_Ottoman.EntityBuilder**) in (**HxD**).<br />
Now let's explain what we are doing.<br />
You deleted the files for (**Outfit 1: Ezio_Ottoman**) and copied (**Outfit 2: Janissary**) files, why?<br />
You copied them so the game can read them and you deleted (**Outfit 1: Ezio_Ottoman**) files because there is no need for them.<br />
Aber, there is an extra step to make the game read files.<br />
To make it read the files, follow me.<br /><br />
![Image 2](https://user-images.githubusercontent.com/108436273/177145345-2b3c6e7e-67bb-47b4-945b-bb4708eeb401.png)<br /><br />
What are you seeing here is (**0_-__CC_U_Ezio_Janissary.EntityBuilder**), I want you to copy what I am selecting in the picture.<br />
Select what after the first (6 Bytes), then copy what you selected into (**0_-__CC_U_EzioAuditore_Ottoman.EntityBuilder**).<br />
When you paste what you selected you paste it after the first (6 Bytes) in (**0_-__CC_U_EzioAuditore_Ottoman.EntityBuilder**).<br />
Now you told the game to read the files, Simple trick that doesn't need anything.<br />
You are dealing with something unreasonable, something that only reads but does not understand, so give it what it reads and it will respond.<br /><br />
Repack your files then open the game.<br />
Here is your mod, long live (Ottoman Empire).<br /><br />
![Image 3](https://user-images.githubusercontent.com/108436273/177146228-0dd36f22-9344-443d-ad62-2754f37dcc94.png)<br /><br />
This is the outfit that (Ezio) will wear in one of the story missions, and you made him wear it in the whole game.<br />
Let's give you another example using (ACB)
