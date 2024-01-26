**Version Details:**
- `MAJOR=4  MINOR=4  REVISION=0  BUILD=444`

# Introduction
This guide is intended to help you create an item mod from start to finish alongside me. I will try to go slow but understand alot of core concepts needs to be found in the class mod guide, file insights, and getting started. Skipping those could lead to some confusion. Anyways, if you want to follow along, take a look at the mod in the repo for this git, Death_sword (TODO).

# Goals
<details>
<summary><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#setup-for-modding%EF%B8%8F">Setup for modding</a></summary>
<ul>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#folder-setup">Folder Setup</a></li>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#tutorial-chest-summoning">Tutorial Chest Summoning</a></li>
</ul>
</details>

<details>
<summary><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#modify-an-existing-item%EF%B8%8F">Modify an existing item</a></summary>
<ul>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#mergedlsx">merged.lsx</a></li>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#treasuretabletxt">TreasureTable.txt</a></li>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#objecttxt">Object.txt</a></li>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#armortxt">Armor.txt</a></li>
</ul>
</details>


# Setup for modding[⬆️](#goals)
*<sub>If you haven't taken a look at [getting started](https://github.com/ghostboats/bg3_modders_guide/wiki/Getting-Started), I highly suggest you do so you have the same environment setup as I do. If you would rather not, at least note that the mod I am creating in this example is called Death_sword, for your reference.</sub>

Let's take a look at the parent/root folder we made for our mod in [getting started](https://github.com/ghostboats/bg3_modders_guide/wiki/Getting-Started). In my case, Death_sword. All of our mod files and folders will go in here. We will cover it when we get to it, but this folder will essentially be packed by our multitool to be used as our .pak file which we place in the mods folder for your game. We will only need a few folders and files to get a simple item mod running. The bulk of the files we will deal with are .lsx files which are basically xml files. As your mod gets more intricate, you will need to add more folders/files but the following should be all we need to get started editing an item. Note the indentation on entries to indicate the file tree structure, ie. Localization folder has the English folder in it and so forth.
* Localization : Starting off, we can make a folder called Localization inside your mod folder, in my case my folder called Death_sword. This folder/subfolder will deal with your ingame text. For example, we will later include our class name and description, so it appears as so on the character creation screen.
   * English : Should be the language of your ingame text. If you are reading this, I'm guessing yours should also be English.
      * Death_sword.loca : The actual file that has the text you will see in the game for your mod. It is not properly readable so when we do start to add any text, we will adding it to the xml file below. We dont need to make this file but once we convert out Death_sword.xml file below with the multitool, we will get out Death_sword.loca file (Capitalize the first letter when you make it in the multitool)
      * Quickster.xml : The readable version of the localization file for our mod. We will use the multitool to convert this to the .loca file.
* Mods : This will let the multitool know the folder it is housed in is an unpacked mod. When you pack your mod, a new folder will appear here with your mod name and inside it, a meta.lsx. This is very important, and we may need to make some changes to it if your mod isn't working right away when we load up the game.
* Public : The bulk of the work we do will be in this folder and its subfolders.
   * Death_sword : This folder name should be the name of your mod. (Capitalize the first letter)
      * 
         * 
      *  
         * 


*<sub>If you are unsure about how to make the loca or lsx files, just open a text document and click save as. On the save as menu, change the "Save as type" option to "All types" and change the file name to your mod name. When you convert via the multitool, make sure you specify the file name and extension</sub> 



https://www.nexusmods.com/baldursgate3/mods/457