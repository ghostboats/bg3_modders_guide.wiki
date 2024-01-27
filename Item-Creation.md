**Version Details:**
- `MAJOR=4  MINOR=4  REVISION=0  BUILD=444`

# Introduction
This guide is intended to help you create an item mod from start to finish alongside me. I will try to go slow but understand alot of core concepts needs to be found in the class mod guide, file insights, and getting started. Skipping those could lead to some confusion. Anyways, if you want to follow along, take a look at the mod in the repo that this guide revolves around, Death_sword.

# Goals
<details>
<summary><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#setup-for-modding%EF%B8%8F">Setup For Modding</a></summary>
<ul>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#mod-folder-setup">Mod Folder Setup</a></li>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#tutorial-chest-summoning">Tutorial Chest Summoning</a></li>
</ul>
</details>

<details>
<summary><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#modify-an-existing-item-to-make-a-new-item%EF%B8%8F">Modify An Existing Item To Make A New Item</a></summary>
<ul>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#mergedlsx_mergedlsx">merged.lsx/_merged.lsx</a></li>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#treasuretabletxt">TreasureTable.txt</a></li>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#objecttxt">Object.txt</a></li>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Item-Creation#armortxt">Armor.txt</a></li>
</ul>
</details>


# Setup For Modding[⬆️](#goals)
*<sub>If you haven't taken a look at [getting started](https://github.com/ghostboats/bg3_modders_guide/wiki/Getting-Started), I highly suggest you do so you have the same environment setup as I do.</sub>

Lets set up our initial folder for our mod. All of our mod files and folders will go in here. We will cover it when we get to it, but this folder will essentially be packed by our multitool to be used as our .pak file which we place in the mods folder for your game. We will only need a few folders and files to get a simple item mod running. The bulk of the files we will deal with are .lsx files which are basically xml files. As your mod gets more intricate, you will need to add more folders/files but the following should be all we need to get started editing an item. Note the indentation on entries to indicate the file tree structure, ie. Localization folder has the English folder in it and so forth.

## Mod folder setup
* Localization : Starting off, we can make a folder called Localization inside your mod folder, in my case my folder called Death_sword. This folder/subfolder will deal with your ingame text. For example, we will later edit the name and description of the item we make, so it appears as so on the character creation screen.
   * English : Should be the language of your ingame text. If you are reading this, I'm guessing yours should also be English.
      * Death_sword.loca : The actual file that has the text you will see in the game for your mod. It is not properly readable so when we do start to add any text, we will adding it to the xml file below. We dont need to make this file but once we convert out Death_sword.xml file below with the multitool, we will get out Death_sword.loca file (Capitalize the first letter when you make it in the multitool)
      * Death_sword.xml : The readable version of the localization file for our mod. We will use the multitool to convert this to the .loca file.
* Mods : This will let the multitool know the folder it is housed in is an unpacked mod. When you pack your mod, a new folder will appear here with your mod name and inside it, a meta.lsx. This is very important, and we may need to make some changes to it if your mod isn't working right away when we load up the game.
* Public : The bulk of the work we do will be in this folder and its subfolders.
   * Death_sword : This folder name should be the name of your mod. (Capitalize the first letter)
      * RootTemplates : This folder houses merged.lsx.
         * merged.lsx : This file has all our item templates. It helps give things like icons, scale, name, etc. If you plan on editing an existing item, this is a good place to start.
      *  Stats : Folder
         * Generated : Folder
            * Data : This folder houses alot, like spells, passives, boosts, etc. If we want to add an item, typically that means we will need to edit its corresponding .txt file (Want to edit a sword? Look in Weapon.txt. Gloves? Try Armor.txt. Etc Etc).
               * Object.txt : While this mod is meant for a sword, I also show a valuable mod that can help you with items mods. I will cover it below but for now just make the Object.txt.
               * Weapon.txt : Since we want to add a new sword to the game, we will need to add an entry for it in Weapon.txt
            * TreasureTable.txt : While not technically need, this determines where we can get our item from (a merchant for example, or in a certain crate, etc).


*<sub>If you are unsure about how to make the loca or lsx files, just open a text document and click save as. On the save as menu, change the "Save as type" option to "All types" and change the file name to your mod name. When you convert via the converter app, make sure you specify the file name and extension</sub> 


## Tutorial Chest Summoning
Before we start, I recommend you download the [Tutorial Chest Summoning](https://www.nexusmods.com/baldursgate3/mods/457) mod by [wesslen](https://www.nexusmods.com/baldursgate3/users/89809). It automatically gives a spell to all classes that allows them to summon a special chest in your inventory for 10 or so turns. This is useful because we can make it so any new items we are testing appear in the box when summoned, so you can test any items you make instantly by putting it in the box. In fact, this mod helped me get started with item creation so it could be a valuable resource even if you dont use it. But I will be using it and showing how to add items to it so you might as well.


# Modify An Existing Item To Make A New Item[⬆️](#goals)
I hope you downloaded the Tutorial Chest Summoning mod like I suggested above because the first thing we are going to do is learn how to place an item in there for use to use when we summon it (i refactored [pavlovgarmata's](https://www.nexusmods.com/baldursgate3/users/72660323) mod, [Dark Urge Demonic Blood Swords](https://www.nexusmods.com/baldursgate3/mods/3366?tab=description) to implement and learn how to do this). When it comes to item creation, odds are whatever you are thinking of making, probably exists in some capacity in the game. Your goal is to find that similar item and make another item using the similar item as as base/parent. I want to make a bag that will house all the items I want to get from my death sword mod, so lets take a look at an existing bag item in _merged.lsx (not the one we made, the one in the base games shared pack, RootTemplates/_merged.lsx) 


## merged.lsx/_merged.lsx
The base game's _merged.lsx is pretty massive, understandably so. It contains alot of information about all the items in the game and its variants. We know we want some sort of container to hold our death sword items, so our best bet would be some sort of chest or bag. This way we know we are already working with something that has the capabilities to have items stored in it. It can involve some searching and trial end error but we should look for a some sort of bag object. After you do this a few times you will have a better idea of what you are looking for. I know I want a bag. Scrounging through the _merged, i see this entry:




Last edit 1/27 3:05 am