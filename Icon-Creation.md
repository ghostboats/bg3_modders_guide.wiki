# Introduction
This guide is intended to help you create and work with different types of icons in the game. Alot of this was learned from [Loz's guide that he posted on discord](https://discord.com/channels/98922182746329088/1161812332721209354) and imo is a much more concise and quick way to learn about icons then here so I suggest you check it out. He also include not only file templates to use for this but background pngs thats match standard ones in the game that will help with your icon creation journey. Anyways, if you want to follow along, take a look at the mod in the repo that this guide revolves around, PaladinOfTheCosmicOrder, initially made for class modification but I think its a cool idea so I will possibly use it for other guides moving forward. 

# Goals
<details>
<summary><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Class-Modification#setup-for-modding%EF%B8%8F">Setup For Modding</a></summary>
<ul>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#mod-folder-setup">Mod Folder Setup</a></li>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#flesh-out-paladinofthecosmicorder-for-icon-addition">Flesh out PaladinOfTheCosmicOrder for icon addition</a></li>
</ul>
</details>

<details>
<summary><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#add-a-tooltip-icon%EF%B8%8F">Add a tooltip icon</a></summary>
<ul>
    <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#spell-icons">Spell Icons</a></li>
    <li>
        <a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#item-icons">Item Icons</a>
    </li>
</ul>
</details>

<details>
<summary><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#add-a-controller-icon%EF%B8%8F">Add a controller icon</a></summary>
<ul>
    <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#skill-icons">Skill Icons</a></li>
    <li>
        <a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#item-icons">Item Icons</a>
    </li>
</ul>
</details>

<details>
<summary><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#add-a-hotbar-icon%EF%B8%8F">Add a hotbar icon</a></summary>
<ul>
    <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#icon-atlas">Icon Atlas</a></li>
    <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#icon-atlas-map">Icon Atlas Map</a></li>
    <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#_mergedlsx">_merged.lsx</a></li>
</ul>
</details>

# Setup For Modding[⬆️](#goals)
*<sub>If you haven't taken a look at [getting started](https://github.com/ghostboats/bg3_modders_guide/wiki/Getting-Started), I highly suggest you do so you have the same environment setup as I do.</sub>

Lets set up our initial folder for our mod. Im going to breeze through this section as I have covered standard folder structure multiple times now for other guides and more importantly, we need to setup a bit more here initially to have stuff to add icons to if that makes sense. I will be creating a generic class mod with probably some spells/passives so I have something to apply my icons to. Note the indentation on entries to indicate the file tree structure, ie. Localization folder has the English folder in it and so forth.

## Mod folder setup
* Localization : Starting off, we can make a folder called Localization inside your mod folder, in my case my folder called PaladinOfTheCosmicOrder. This folder/subfolder will deal with your ingame text. For example, we will later edit the name and description of the item we make, so it appears as so on the character creation screen.
   * English : Should be the language of your ingame text. If you are reading this, I'm guessing yours should also be English.
      * PaladinOfTheCosmicOrder.loca : The actual file that has the text you will see in the game for your mod. It is not properly readable so when we do start to add any text, we will adding it to the xml file below. We dont need to make this file but once we convert out PaladinOfTheCosmicOrder.xml file below with the multitool, we will get out PaladinOfTheCosmicOrder.loca file
      * PaladinOfTheCosmicOrder.xml : The readable version of the localization file for our mod. We will use the multitool to convert this to the .loca file.
* Mods : This will let the multitool know the folder it is housed in is an unpacked mod. When you pack your mod, a new folder will appear here with your mod name and inside it, a meta.lsx. This is very important, and we may need to make some changes to it if your mod isn't working right away when we load up the game.
* Public : The bulk of the work we do will be in this folder and its subfolders.
   * PaladinOfTheCosmicOrder : This folder name should be the name of your mod. (Capitalize the first letter)
      * ClassDescriptions : Will house your ClassDescriptions.lsx
         * ClassDescriptions.lsx : The class we are making to test our icons and junk will be added in here
      * Progressions : Will house your class progression information files
         * Progressions.lsx : Gotta have a level 1 progression, ya know the drill
      * Assets :
         * Textures : 
            * Icons :
               * Icons_PaladinOfTheCosmicOrder.dds :
      * GUI :
         * Icons_Skills.lsx :
      * Content :
         * UI :
            * [PAK]_UI :
               * _merged.lsx (i think merged.lsx works as well?) : 
   * Game :
      * GUI :
         * Assets :
            * Tooltips :
               * Icons :
               * ItemIcons :
            * ControllerUIIcons : 
               * skills_png : 
               * items_png :

*<sub>If you are unsure about how to make the xml or lsx files, just open a text document and click save as. On the save as menu, change the "Save as type" option to "All types" and change the file name to your mod name. When you convert via the converter app, make sure you specify the file name and extension</sub>

## Flesh out PaladinOfTheCosmicOrder for icon addition
In order to add icons, we need to have things that could have icons attached to them! Lets quickly add in some base spells,passives, etc so we can add icons to them. Its more of a setup step so going to go through this quickly. Understanding the stuff outside of icon related matters isn't important here.

Coming 3/19

# Add a tooltip icon[⬆️](#goals)

## Spell Icons

## Item Icons

# Add a controller icon[⬆️](#goals)

## Skill Icons

## Item Icons

# Add a hotbar icon[⬆️](#goals)

## Icon Atlas

## Icon Atlas Map

## _merged.lsx

*Completed by 3/18


Seems like a shameless plug but ive simplified the atlas creation process in my vs code extension which really helps make the icon process at bit easier. If you download it [here](https://www.nexusmods.com/baldursgate3/mods/6574/) from nexus or searching it in views->extensions->bg3, you will be able to convert pngs to dds and vice versa, resize pngs/dds images to correct sizes required for the game, as well as autogenerate your atlas with your icons on them and its corresponding atlas map for it.