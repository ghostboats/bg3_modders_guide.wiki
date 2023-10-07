# **File Insights**
**This page is under constant revision due to such an extensive file and attribute list, expect delays. Make requests**
Here you can information about different nodes, attributes, etc of files and the different options for them.
# Jump To
1) [General Knowledge](https://github.com/ghostboats/bg3_modders_guide/wiki/File-Insights#general-knowledge%EF%B8%8F)
2) [Meta.lsx](https://github.com/ghostboats/bg3_modders_guide/wiki/File-Insights#metalsx%EF%B8%8F)
3) [ClassDescriptions.lsx](https://github.com/ghostboats/bg3_modders_guide/wiki/File-Insights#classdescriptionslsx%EF%B8%8F)
4) [Progressions.lsx](https://github.com/ghostboats/bg3_modders_guide/wiki/File-Insights#progressionslsx%EF%B8%8F)

# General Knowledge[⬆️](#jump-to)

# Meta.lsx[⬆️](#jump-to)
Use : Metadata for your mod. All .paks need a meta.lsx file
### attribute id's


# ClassDescriptions.lsx[⬆️](#jump-to)
Use : Base classes information. When creating a new class, this is most likely where to start.
### attribute id's
* **BaseHp** : The base health of the class. Your characters class seems to be this plus 1 though FYI?
  > Any integer
* **CharacterCreationPose** : Self explanatory, typically use a default one unless you plan to make a new pose.
  > UUID
* **Description** : Description seen when your class is selected on creation
  > Handle
* **Name** : Name of your class
  > Handle

# Progressions.lsx[⬆️](#jump-to)
Use : Determines what sort of things (passives, spells, etc) your class gets at certain progressions ie. levels
### attribute id's
* **Level** : 
  > Any integer
* **Name** : 
  > String of your class name
* **PassivesAdded** : 
  > String of the passive name
* **ProgressionType** : 
  > Any integer
* **Selectors** : 
  > AddSpells()
  > SelectSkills()
  > SelectSpells()(TODO check)
  > SelectPassives()
  > SelectAbilityBonus()
* **TableUUID** : 
  > UUID
* **UUID** : 
  > UUID