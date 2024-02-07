NO LONGER UPDAING THIS SECTION, ITS ALOT OF EXTRA WORK TO DO WHILE MAKING MY MOD WHEN I KNOW NO ONE REALLY READS ANY PART OF THIS GUIDE ANYWAYS. IF YOU ACTUALLY CARE ABOUT IT, MESSAGE ME ON DISCORD [GHOSTBOATS2895](https://discordapp.com/users/639109932263669781)




On this page, im going to try to detail my thought process and edits I make as I try to make a full scale mod with several features. I will start with classes, then go to spells, then items, and so on. This isnt intended to for begineers. If you are just starting out please see my class creation guide first. I wont be covering alot of the basic things and will just skip obvious common steps. The best way to follow along would probably be to see my commits in my MerchantMod folder and what gets added and removed. Note that I made this mod ages ago so my initial commit is me using my super basic starter mod. It has pretty generic and normal stuff so its an okay place to start. Since I am doing this live understand I may do something that I revert later in the future since I found a better way or something else like that. I will try to keep commit message clear and concise.

# 1) Initial Commit 12:36 pm 1/23

-Made root folder which will house all my unpacked mods for this mod

--Just making one unpacked mod in here for now, Merchant.

---Existing mod i had with very simply things going on it. Not explaining anything up to this point on its creation, if you are confused see my Class Creation guide where I go over how I made the quickster class which is a very basic class mod.

-Only want to work on Character Creation (CC) screen at the moment, lets see what it looks like right now to start off right when we click the Merchant class

--![image](https://github.com/ghostboats/bg3_modders_guide/assets/106226990/d86a810d-b056-4bec-a8e0-a7cda4cdb28b)

# 2) Getting Ready 1:25 am 1/24

-Standardized formatting across files (tabs are two spaces, all xml tags formatted correctly.

-Added comments to separate sections between subclasses, removing old comments from when i made this before and removing multitool messages from when i unpacked/repacked my mod ages ago.

-Removed duplicate tag comment and uncommented merchant tag

-Removed duplicate subclass progressions entries

-Edit ability point distribution

-Update version information for all files

-add 64 to version info on meta

-Removed extra space made by multitool on lines ending with />

# 2) Generic Small Changes 1:35 am 1/25
-Generic small changes to fix up CC, very small

--Wanted to add spell slots on CC in this update but no luck (TODO FIXED in 4)!

# 3) Starting item creation 7:18 am 1/25
-Add in tut chest summon mod to start item creation learning

--Trim a bit of the fat of the mod, still more to trim TODO

# 4) Updated progressionsdescriptions.lsx 3:15 pm 1/28
-can finally see spell slots on chracte creation

-changes to death sword for item creation tutorial (unrelated to this guide just adding for clarity)

# 5) Icons start 11:19 pm 1/28
-started adding stuff for icons

--some of the base file were added in directly, some moved to temp

--still need to change alot, really i just moved files in and changed names to get ready to make my icon for my passive