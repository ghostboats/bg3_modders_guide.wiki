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
<summary><a href="https://github.com/ghostboats/bg3_modders_guide/wiki/Icon-Creation#get-an-icon-to-use%EF%B8%8F">Get an icon to use</a></summary>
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
In order to add icons, we need to have things that could have icons attached to them! Let's quickly add in some base spells, passives, etc so we can add icons to them. Its more of a setup step so going to go through this quickly. Understanding the stuff outside of icon related matters isn't important here. Essentially, what I did to get things ready for icon addition is take the level 1 passive and spell the oath of ancients subclass gets and changed the names and handles to better fit my subclass. I didnt actually change what the spells and passives do, I dont care about that here like I said. Icons only.

### Progressions.lsx
Here is my newly updated progressions entry node for my subclass. Note the added passives and spell as well as the new name.
PaladinOfTheCosmicOrder\Public\PaladinOfTheCosmicOrder\Progressions\Progressions.lsx
```
...
<node id="Progression">
  <attribute id="Level" type="uint8" value="1"/>
  <attribute id="Name" type="LSString" value="PaladinOfTheCosmicOrder"/>
  <attribute id="PassivesAdded" type="LSString" value="Oath_Cosmics_Tenents;Cosmics_The_Scale_Of_Everything"/>
  <attribute id="ProgressionType" type="uint8" value="1"/>
  <attribute id="Selectors" type="LSString" value="AddSpells(0895375b-2f7a-48dd-8318-619ddfc0f8db,,,,AlwaysPrepared)"/>
  <attribute id="TableUUID" type="guid" value="d7f05d6e-a3df-4a68-8438-db3edca3f7bf"/>
  <attribute id="UUID" type="guid" value="69ed8e46-6896-45f9-a2e8-abda4dc0350c"/>
</node>
...
```

### Passive.txt
I added the Oath_Ancients_Tenents passive like I said and simply changed the handles and entry name. I also added my passive that I want to actually change, Cosmics_The_Scale_Of_Everything.
PaladinOfTheCosmicOrder\Public\PaladinOfTheCosmicOrder\Stats\Generated\Data\Passive.txt
```
new entry "Oath_Cosmics_Tenents"
type "PassiveData"
data "DisplayName" "h3165b913b2044509b6371cf19e9a3ae32g22"
data "Description" "ha70437670a164c4c9c9442af60639723155e"
data "ExtraDescription" "h875a4e75g1623g490agbe57g1f7c561b4989;2"
data "Icon" "Action_DivineIntervention_Weapon"
data "Properties" "Highlighted"

new entry "Cosmics_The_Scale_Of_Everything"
type "PassiveData"
data "DisplayName" "h9c2f5a247fc54f87b8fde47c5ea8af5b60f8"
data "Description" "h5eec7660ad2c45b5bf4045b168cd90f7c360"
data "ExtraDescription" "h875a4e75g1623g490agbe57g1f7c561b4989;2"
data "Icon" "Action_DivineIntervention_Weapon"
data "Properties" "Highlighted"
```

### SpellLists.lsx
Like for my Passive.txt, I grabbed the related spell the ancients subclass gets and changed the comment, the spell name, and the uuid.
PaladinOfTheCosmicOrder\Public\PaladinOfTheCosmicOrder\Lists\SpellLists.lsx
```
<?xml version="1.0" encoding="UTF-8"?>
<save>
    <version major="4" minor="3" revision="0" build="300"/>
    <region id="SpellLists">
        <node id="root">
            <children>
                <node id="SpellList">
                    <attribute id="Comment" type="LSString" value="Paladin Cosmics Spells level 1"/>
                    <attribute id="Spells" type="LSString" value="Shout_UpholdBalance"/>
                    <attribute id="UUID" type="guid" value="0895375b-2f7a-48dd-8318-619ddfc0f8db"/>
                </node>
            </children>
        </node>
    </region>
</save>
```

### Spell_Shout.txt
And finally let's make the spell that we just put in the spell list. I use the spell that oath of ancients has at level 1, Healing Radiance, and change the entry anme and handles for my use case for my cosmic subclass.
PaladinOfTheCosmicOrder\Public\PaladinOfTheCosmicOrder\Stats\Generated\Data\Spell_Shout.txt
```
new entry "Shout_UpholdBalance"
type "SpellData"
data "SpellType" "Shout"
data "SpellProperties" "RegainHitPoints(ClassLevel(Paladin)+Cause.CharismaModifier+ProficiencyBonus);ApplyStatus(SELF,HEALING_RADIANCE,100,1)"
data "AreaRadius" "3"
data "TargetConditions" "not Enemy() and not Dead() and not Tagged('UNDEAD') and not Tagged('CONSTRUCT') and Character() "
data "Icon" "Action_Paladin_HealingRadiance"
data "DisplayName" "h350ba5243dbb4b3aabfcd6ad0acc1645a523"
data "Description" "hfef1fb8574c34137945a9a0e1891b3938bee"
data "DescriptionParams" "RegainHitPoints(ClassLevel(Paladin)+Cause.CharismaModifier+ProficiencyBonus);"
data "TooltipDamageList" "RegainHitPoints(ClassLevel(Paladin)+Cause.CharismaModifier+ProficiencyBonus)"
data "TooltipStatusApply" "ApplyStatus(HEALING_RADIANCE,100,1)"
data "TooltipPermanentWarnings" "662e013d-e5cb-4669-9a4b-771636b24aa2"
data "CastSound" "Action_Cast_Paladin_HealingRadiance"
data "TargetSound" "Action_Impact_Paladin_HealingRadiance"
data "CastTextEvent" "Cast"
data "UseCosts" "BonusActionPoint:1;ChannelOath:1"
data "SpellAnimation" "83fb0115-57dd-4cce-ac40-87182b2865e2,,;,,;eb4f3d5f-6815-4ad5-a5af-870942af0863,,;ba5068a2-ed31-4b9a-87cc-be28edb9ad25,,;42014429-21fb-412d-bba6-0f8216f5e502,,;,,;43fa5e31-ad7e-47a9-9ca2-f6d40ba8e1cf,,;,,;,,"
data "VerbalIntent" "Healing"
data "SpellStyleGroup" "Class"
data "HitAnimationType" "MagicalNonDamage"
data "PrepareEffect" "f719faf1-83e7-4407-a2f2-0880e26f9ca5"
data "CastEffect" "a851aded-d542-482c-81ea-aa807d8b630f"
data "TargetEffect" "1dcca477-79be-4e15-bb70-8680a6dc49e5"
```

*Dont forget to link your uuids and handles folks!

I did these 4 files really fast but if you followed my other guides it shouldn't be too confusing. I don't want to cover it anyways since this guide focuses on icons, not spells or passives to a class. If you want to see that, go view the class guide I have uploaded. Anyways, we now passives/spells that we can attach an icon to. At the moment since I copied everything from oath of ancients and just changed handles, uuids, and names, we still have the oath of ancients icons for those things. Let's finally get started with altering icons.


# Get an icon to use[⬆️](#goals)
We have the groundwork for our icon but we haven't actually made an icon to use yet. If you are so artistically inclined, you can always make your own. Plenty of good free editing software to use for it, ranging in simplicity from MS paint to gimp. I suck at art so I'm going to make an icon using Dall-e. Let's quickly use it to generate an icon related to my subclass. Obviously, it will look a bit different from base game stuff if you do it this way but I'm trying to show you how to add icons to stuff, not show you how to make good high-quality icons 😝. Lets work with the passive icon first, Cosmics_The_Scale_Of_Everything. (Oath_Cosmics_Tenents I added because all the paladin subclasses have an oath tenets passive, I figured I should keep it consistent a bit. They all share the same icon so I won't be changing this one). I may expand on this later to show more options to make a icon which is why I have this header here in case I add sub headers to explain.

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