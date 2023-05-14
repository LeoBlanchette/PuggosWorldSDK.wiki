We have a few editor-friendly serializable objects that manage mod creation for you. 

There are a few Unturned-modding object types types, which you can create from the Create Menu. 

![Creating Mod Serializable Objects](https://github.com/LeoBlanchette/PuggosWorldSDK/blob/main/Documentation/Images/5-example.png?raw=true)

### Mod Settings

![Unturned Mod Settings Object](https://github.com/LeoBlanchette/PuggosWorldSDK/blob/main/Documentation/Images/6-Mod-Settings-Object.png?raw=true)

This is the "Mod" object that is responsible for handling your mod. **ExampleMod **will become **examplemod.masterbundle** in the export. [The masterbundle system that Unturned presently uses is explained in the documentation for modding in general.](https://unturned.info/Modding/GettingStarted/). 

The Generate Mod button will generate the mod assuming it is properly set up. Since you provided the path to the Unturned directory in previous steps, the mod will export to: **Unturned/Sandbox/Bundles**.

What is happening "under the hood" is that when you provide **.dat file objects** to the list shown in the above example, it will loop through these **.dat file objects** and export the necessary meta data that the game uses to the appropriate directory. It also takes care of the sensitive folder naming for you. 

### Generic Data File
This creates a .dat file object, the kind mentioned in the previous [Database Documentation](https://github.com/LeoBlanchette/PuggosWorldSDK/wiki/.dat-File-Database) preceding this doc.  

The data file must be named after the mod folder itself. 

### Mod Set

### Crafting Recipe

### Mod Global Settings