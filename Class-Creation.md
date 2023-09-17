# Introduction
Oddly enough, creating a class might be the best thing you can do to first dive into mod creation for baulders gate 3. Im still learning, but it was a helpful way to dive in for a complete novice like me. I will only be covering what I say in the goals since this is to help people get started with class creation. BG3 has a wealth of options when it comes to modding and Larian did a great job making everything fairly modular, in my eyes at least. It would be very valuable to see what you can do by visiting the [file insights page](https://github.com/ghostboats/bg3_modders_guide/wiki/File-Insights) as I will only scratch the surface here.
# Goals (In order, sort of)
* Cover basic topics for character creation
* Create the most basic yet playable class possible
* Selectors
  *add different relevent selectors stuff here
* Create two subclasses
* More coming, lemme catch up with the above first

# The basics
*<sub>If you havent taken a look at [getting started](https://github.com/ghostboats/bg3_modders_guide/wiki/Getting-Started), I highly suggest you do so you have the same environment setup as I do. If you would rather not, at least note that the mod I am creating in this example is called Quickster, for your reference.</sub>

Lets take a look at that Quickster folder we made in [getting started](https://github.com/ghostboats/bg3_modders_guide/wiki/Getting-Started). All of our mod files and folders will go in here. We will cover it when we get to it, but this folder will essentially be packed by our multitool to be used as our mod. As far as im aware, we will only need a few folders to get our mod up and running so lets get started. Lets go folder by folder, and in order if we can since many of the folders we make will have subfolders. As your mod gets more intricate, you will need to add more folders/files but the following should be all we need to get started making a class.
* Localization : Starting off, we can make a folder called Localization inside your mod folder, in my case my folder called Quickster. This folder/subfolder will deal with your ingame text. For example, we will later include our class name and description so it appears as so on the character creation screen.
   * English : Should be the language of your ingame text. If you are reading this, im guessing yours should also be English.
      *Quickster.loca : The actual file that has the text. It is not properly readable so when we do start to add any text, we will be converting this to an xml file which we will cover later. For now, I will just make a loca file with my mod name, Quickster.loca.(Capitalize the first letter)
* Mods : Not fully sure what else this will house aside from meta.lsx. Maybe it is not required 
* Public : The bulk of the work we do will be in this folder and its subfolders.
   * Quickster : This folder name should be the name of your mod. (Capitalize the first letter)
      * ClassDescriptions : Will house your ClassDescriptions.lsx
         * ClassDescription.lsx : Where we will add the base information about our new class
      *  Progressions : Will house your class progression information files
         * Progressions.lsx : Where you will create your progression table for your class

*<sub>If you are unsure about how to make the loca or lsx files, just open a text document and click save as. On the save as menu, change the "Save as type" option to "All types" and change the file name to your mod name</sub> 


# Creating a basic class
Creating a class or a mod in general typically involves creating some sort of .lsx file which corresponds to a .lsx (technically it corresponds to another file type i think but lets just say .lsx for simplicity) in one of the .pak files that already exists in the base game. For example, if we were to unpack Shared.pak, we would find a whole bunch of file, one of them being ClassDescriptions.lsx. The ClassDescriptions.lsx we made above will need to match the ClassDescription.lsx, in terms of format(not content). Basically, if something exists in the base game that we want to mimic, we need to create the corresponding file and entry for it. Enough background, lets do it.


*<sub>You can either open files individually or just open the whole mod folder. If you wanted to match me so its easier to follow along, I did the latter and opened up my mod folder, Quickster
### ClassDescription.lsx
Lets get started with ClassDescription.lsx since its the best jumping off point imo. We will start by opening up our mod folder in visual studio