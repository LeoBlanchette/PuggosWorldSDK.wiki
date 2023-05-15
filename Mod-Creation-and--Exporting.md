### For a fast example...

![Gee Bee, Unturned Mod](https://github.com/LeoBlanchette/PuggosWorldSDK/blob/main/Documentation/Images/10-Example-Mod.png?raw=true)

[This mod is based on the GeeBee racing plane...](https://en.wikipedia.org/wiki/Granville_Gee_Bee_Model_R_Super_Sportster)

In your Unity project that you set up in previous steps, you will find an example mod at:

```
Assets/PuggosWorldSDK/ExampleMod/
```
Simply double-click the Unity icon in that folder (that is a unity package) and it will automatically import for you. Study the structure of the mod, and it will be useful to understand what follows here.

## The Finer Details. 

We have a few editor-friendly serializable objects that manage mod creation for you. You can create these from the Create Menu. 

![Creating Mod Serializable Objects](https://github.com/LeoBlanchette/PuggosWorldSDK/blob/main/Documentation/Images/5-example.png?raw=true)

### Mod Settings

![Unturned Mod Settings Object](https://github.com/LeoBlanchette/PuggosWorldSDK/blob/main/Documentation/Images/6-Mod-Settings-Object.png?raw=true)

This is the "Mod" object that is responsible for handling your mod. **ExampleMod** will become **examplemod.masterbundle** in the export. [The masterbundle system that Unturned presently uses is explained in the documentation for modding in general.](https://unturned.info/Modding/GettingStarted/). 

The Generate Mod button will generate the mod assuming it is properly set up. Since you provided the path to the Unturned directory in previous steps, the mod will export to: **Unturned/Sandbox/Bundles**.

What is happening "under the hood" is that when you provide **.dat file objects** as show in the above example, it will loop through these **.dat file objects** and export the necessary meta data that the game uses to the appropriate directory. It also takes care of the sensitive folder naming for you. 

### Generic Data File

**_The following is important. Please take careful note here. _**

**This creates a .dat file object**, the kind mentioned in the previous [Database Documentation](https://github.com/LeoBlanchette/PuggosWorldSDK/wiki/.dat-File-Database) preceding this doc.  

The data file must be named after the item's folder itself. Study this screenshot:

![Mod Folder Structure](https://github.com/LeoBlanchette/PuggosWorldSDK/blob/main/Documentation/Images/7-Dat-File-Example-2.png)

This is an important file. Going after the convention of Unturned modding, the actual filename of the object here must be the same as the folder name it will reside in. Is is also good for organization and search-ability to do this as well. 

As a side note, the **UnturnedMods** directory that was created in the installation steps is the ONLY ONE you will create mods out of. I set it up this way to maintain the strict folder structure the Unturned needs, and it standardizes the process a bit. 

This system will not work outside of the **UnturnedMods** folder.

### Mod Set

![Mod Set](https://github.com/LeoBlanchette/PuggosWorldSDK/blob/main/Documentation/Images/8-Mod-Set-Example-1.png?raw=true)

These can live anywhere in your project. They are useful for exporting groups of mods, and automatically creating IDs between them. Side note: the ID system can be a little tricky because of ID clashes made by other modders. But this automates the process for you, which is useful for very large projects. 

### Crafting Recipe

![Crafting Recipes](https://github.com/LeoBlanchette/PuggosWorldSDK/blob/main/Documentation/Images/9-Crafting-Example-1.png?raw=true)

These can be created separately from the usual **.dat file objects**. These are special since they create blueprint entries in the resulting .dat files. You may hover over the fields in the editor to see more explanation of how to use them. 

At the bottom of every Generic Data File, (our **.dat file objects**) you will find a field that contains these crafting recipe objects. _You must connect these to their accompanying .dat files for them to work._

When the export is running, it loops through them. Note that you can have multiple blueprints connected to one .dat file, and it will loop through the blueprints incrementing them properly for the resulting meta data (actual Unturned .dat files). 

At the bottom of the **recipe objects** you can also add arbitrary entries, since (as mentioned in previous places) there are so many types of variables / types that Unturned consumes from the .dat files, its impractical to try to reproduce them all. We have only reproduced the ones that are most relevant to the PuggosWorldSDK system. 

### Mod Global Settings
You can safely ignore this. It contains the functionality for saving your Unturned install path. Technically it must remain a singleton. Since one is already provided, you do not have to make one. 

## Mod Creation and Exporting, In Greater Detail

These main serializable objects mentioned above link together to harmonize the elements of your mod. This gets extremely useful when creating complex crafting systems. 

Take note that the system works by linking these objects together. This is typical Unity workflow, but I mention it anyways. 

So your hierarchy for a functioning mod will look like this, **where children connect to parents**:

```
ModSet 
-- ModSettings 
---- DatFile 
-------- CraftingRecipe 
---- DatFile 
-------- CraftingRecipe 
-------- CraftingRecipe 
---- DatFile 
-- ModSettings 
---- DatFile 
---- DatFile 

...etc...
```

If you have not done so already, open the example found in your project:

```
Assets/PuggosWorldSDK/ExampleMod/
```
Simply double-click the Unity icon in that folder (that is a unity package) and it will automatically import for you. Study the structure of the mod, and it will be useful to understand what we have been speaking about.

## !!!IMPORTANT!!!
Misunderstanding the masterbundle system or using it incorrectly will make the mod faulty. _Mind the masterbundle system plz_. _(If you have problems in-game testing your mods, be sure to check the Unturned logs. These will often state the cause of the issue)._

If you already do Unturned mods, then assigning a folder as an assetbundle is not new to you. But let us stress it here. Your folder structure, as in the GeeBee mod, should be like this:

```
Assets/UnturnedMods/GeeBee
```

Please note again. _All Unturned mods must go in the UnturnedMods folder_. The mod folder (GeeBee, in this case) must be labeled after the masterbundle (geebee.masterbundle, in this case). Directly in that folder, for consistency, should be the ModSettings object that you will use for exporting the mod individually. 

[In the introductions ](https://github.com/LeoBlanchette/PuggosWorldSDK/wiki/Getting-Started) I mentioned the necessity of learning the general Unturned modding documentation. The  masterbundle system is a big part of this, so I will not explain it at length here. 

Please note, however, that the Mod Name in the mod settings object should be named after the masterbundle. 

So, **examplemod.masterbundle** requires the mod name to be **ExampleMod** (the camel-case letters do not matter here).

So to end this part of the documentation, try exporting the GeeBee mod by pushing the "Generate Mod" button. It should end up in the Unturned folder: 
```
\Unturned\Sandbox\Bundles
```

If you start Unturned from that Unturned install, you should be able to spawn in the vehicle by going into single player mode (cheats enabled) and typing: **/vehicle 8888**. That should spawn the GeeBee. Please note that the in-game operations are a subject out of this scope. But this is common stuff for Unturned. 

That will end this part of these docs. 

## [Next: Creating Crafting Recipies...](https://github.com/LeoBlanchette/PuggosWorldSDK/wiki/Creating-Crafting-Recipes)