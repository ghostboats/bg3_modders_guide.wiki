*Since class creation is quite comprehensive, ive added a separate section here for class modifications. Modifying most other things like spells and items I will probably leave bundled together on the same pages.

# Introduction
When we create a class, most of what we do is new. A new parent classdescription entry, a new subclass entry for the new class, and new progressiontable,etc. In many cases we may just want to modify things that exist in the game already, like say give a class a new spell or maybe even a new subclass. This often requires us to reference UUID's, handles, etc to their corresponding part in the base game files. I've seen alot of people add subclasses for paladins so let's take a look at the paladin class and learn how we can modify it and add our own subclass. If you want to follow along, take a look at the mod in the repo that this guide revolves around, PaladinOfTheCosmicOrder.

# Goals
<details>
<summary><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Class-Modification#setup-for-modding%EF%B8%8F">Setup For Modding</a></summary>
<ul>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Class-Modification#mod-folder-setup">Mod Folder Setup</a></li>
      <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Class-Modification#holder">Holder</a></li>
</ul>
</details>

<details>
<summary><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Class-Modification#make-a-new-subclass-for-an-existing-class%EF%B8%8F">Make a new subclass for an existing class</a></summary>
<ul>
    <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Class-Modification#classdescriptionslsx">ClassDescriptions.lsx</a></li>
    <li>
        <a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Class-Modification#progressionslsx">Progressions.lsx</a>
        <ul>
            <li><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Class-Modification#progressiondescriptionslsx">ProgressionDescriptions.lsx</a></li>
        </ul>
    </li>
</ul>
</details>

# Setup For Modding[⬆️](#goals)
*<sub>If you haven't taken a look at [getting started](https://github.com/ghostboats/bg3_modders_guide/wiki/Getting-Started), I highly suggest you do so you have the same environment setup as I do.</sub>

Lets set up our initial folder for our mod. All of our mod files and folders will go in here. We will cover it when we get to it, but this folder will essentially be packed by our multitool to be used as our .pak file which we place in the mods folder for your game. We will only need a few folders and files to get a simple item mod running. The bulk of the files we will deal with are .lsx files which are basically xml files. As your mod gets more intricate, you will need to add more folders/files but the following should be all we need to get started editing an item. Note the indentation on entries to indicate the file tree structure, ie. Localization folder has the English folder in it and so forth.

## Mod folder setup
* Localization : Starting off, we can make a folder called Localization inside your mod folder, in my case my folder called PaladinOfTheCosmicOrder. This folder/subfolder will deal with your ingame text. For example, we will later edit the name and description of the item we make, so it appears as so on the character creation screen.
   * English : Should be the language of your ingame text. If you are reading this, I'm guessing yours should also be English.
      * PaladinOfTheCosmicOrder.loca : The actual file that has the text you will see in the game for your mod. It is not properly readable so when we do start to add any text, we will adding it to the xml file below. We dont need to make this file but once we convert out Death_sword.xml file below with the multitool, we will get out PaladinOfTheCosmicOrder.loca file
      * PaladinOfTheCosmicOrder.xml : The readable version of the localization file for our mod. We will use the multitool to convert this to the .loca file.
* Mods : This will let the multitool know the folder it is housed in is an unpacked mod. When you pack your mod, a new folder will appear here with your mod name and inside it, a meta.lsx. This is very important, and we may need to make some changes to it if your mod isn't working right away when we load up the game.
* Public : The bulk of the work we do will be in this folder and its subfolders.
   * PaladinOfTheCosmicOrder : This folder name should be the name of your mod. (Capitalize the first letter)
      * ClassDescriptions : Will house your ClassDescriptions.lsx
         * ClassDescription.lsx : Where we will add the base information about our new sub class (note i didnt say edit the Paladin base class at all here.)
      *  Progressions : Will house your class progression information files
         * Progressions.lsx : Where you will create your progression table for your subclass as well as modify the paladin class progression table to add your subclass on progression


*<sub>If you are unsure about how to make the xml or lsx files, just open a text document and click save as. On the save as menu, change the "Save as type" option to "All types" and change the file name to your mod name. When you convert via the converter app, make sure you specify the file name and extension</sub>

# Make a new subclass for an existing class[⬆️](#goals)


## ClassDescription.lsx


## Progressions.lsx
