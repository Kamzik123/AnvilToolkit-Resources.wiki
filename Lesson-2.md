<img width="665" height="349" alt="Unt214itled" src="https://github.com/user-attachments/assets/8b97b625-9540-4a9c-9957-bf66779c3531" /><br />
### Author: Pharaoh<br />
### Revised by: BELIAR<br /><br />

## Lesson 2 - Font, Video & In-depth UI Editing<br /><br />

This lesson will over the following topics.

- **Font editing**<br />
- **Editing video files**<br />
- **UI editing (in-depth)**<br /><br />
Note: If you're reading this and you wish to translate the game, check **Lesson 1** to learn how to modify text files<br /><br />

## Font Editing<br />
**Assassin's Creed 2, will be used for this demonstration.**<br /><br />

**DataPC_extra.forge** usually contains the fonts for Anvil Engine games.<br /><br />
![Image](https://user-images.githubusercontent.com/108436273/179250741-13ad41b3-7f6f-4309-a3b4-901af9ffe15b.png)<br /><br />
Open up the forge file and you will see a group of files inside, the files in the picture below for example are the font files.<br />
You will see fonts for various languages **e.g. Russian or Asian font etc.**<br />
For my demonstration, I will use the Latin font.<br /><br />

![Image 2](https://user-images.githubusercontent.com/108436273/179254516-bce6eae1-680f-4556-a500-4066061ae2bd.png)<br />

The following files are for the Latin font:<br />
**6_-_AC2Aaux_ProBold_Latin_1_MapDesc.data**<br />
**8_-_AC2Aaux_ProMedium_Latin_1_MapDesc.data**<br />
**14_-_AC2Aaux_ProLight_Latin_1_MapDesc.data**<br /><br />

Once you open them, you will see this.<br /><br />
![Image 4](https://user-images.githubusercontent.com/108436273/179257527-491a0fe7-de19-461d-9c96-8292805174a3.png)<br /><br />
The game font is saved as an image.<br />
Make your edits, using what you have learned in lesson 1.<br />
Here is a rough example of what it can do.<br /><br />
![Image 5](https://user-images.githubusercontent.com/108436273/179263016-51bfb44c-7c44-49aa-befd-3d7c69bab9e8.png)<br /><br /><br />

## Editing video files
Remember Assassin's Creed 2's intro? [Video.zip](https://github.com/Kamzik123/AnvilToolkit-Resources/files/9122660/Video.zip)<br /><br />
If you wish to view it like I did:<br />
- Open the main directory then go to the "Videos" folder. From there you can make your modifications.<br />
Note: in some cases, to view video, you will need an appropriate tool e.g. **Rad Game Tools**.<br /><br />

## In-depth UI modifications
Ok, so I can't teach you everything regarding the UI, as there are too many variables and such.<br />
But I can give you the rundown which will hopefully help you to get a better grasp on what to do in general.<br />
Let's start by adjusting the prices of goods in the any of the games.<br />
**We will be using Assassin's Creed IV: Black Flag for this demonstration**<br />

### Price Adjustment
You should find most of the relevant files within **51_-_Game Bootstrap Settings.data** inside the **DataPC.forge**.<br />
Now in this instance we will adjust the price of the mortar ammo as a test.<br />
Search for the word "**Mortar**".<br />
Do you see this file? (shown in the image below)<br /><br />

**2261_-_ACGA_Ammo_Mortar.InventoryItemSettings**<br /><br />

![Image 6](https://user-images.githubusercontent.com/108436273/179278985-21e6066d-f884-432e-95c8-b69b437cc255.png)<br /><br />
Export it into an xml and edit the price via Notepad++.<br />
The price is currently 50, but I am going to make it 1000.<br />
After making your edit, import the xml as usual. (**Don't forget to repack**)<br />
Now you'll be paying a whole lot more for those shots. Don't waste then hehe.<br /><br />

Here's the result.<br />
![Image 7](https://user-images.githubusercontent.com/108436273/179281664-6c5ab89d-3823-434c-843f-fb9b46156206.png)<br /><br />
Other items and such won't be too different from this example I gave you.<br />

### Edit Game Images/Logos
Another test to make sure you've gotten the hang of this, let's change the game's logo.<br />
I will use **Assassin's Creed: Brotherhood** for this example.<br />
I am going to change the logo shown in the image.<br /><br />
![Image 8](https://user-images.githubusercontent.com/108436273/179286436-2d3e3f8e-d6e4-4a0c-a358-a9896eddeb0a.png)<br /><br />
To do so I will need to open **DataPC_extra.forge** and search for the word **Logo**.<br />
See the file called **2635_-_Logo_Assassins.data**? That file is what I will need to edit.<br /><br />

![Image 9](https://user-images.githubusercontent.com/108436273/179287199-4a5982d9-2fcd-4210-9a71-0b7625e42347.png)<br /><br />

![Image 10](https://user-images.githubusercontent.com/108436273/179288025-ab57da81-3b36-4412-83f3-aebbdde767ec.png)<br />

I will now make it blue, using an image editing tool like Photoshop or Paint.net<br /><br />
Here is the result.<br />
![Image 11](https://user-images.githubusercontent.com/108436273/179289179-34f2a98d-289d-4470-b5f1-7835a7324249.png)<br /><br />

Hopefully by now you will have no problem editing the UI.<br />
Of course not all games or UI files are exactly the same, however the fundamentals should still apply.<br />
Adapt and learn as you go!<br /><br />

Best Wishes<br />
Pharaoh