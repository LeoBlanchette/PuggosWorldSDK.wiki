![Setting up crafting recipies. ](https://github.com/LeoBlanchette/PuggosWorldSDK/blob/main/Documentation/Images/11-crafting.png?raw=true)

For a fast example, please see this folder in the Unity project:

```
Assets\PuggosWorldSDK\ExampleMod
```
Double-clicking the toolbox mod will bring the crafting example into the project. 

It is a simple game-oriented idea that a blow torch, a hammer, and a few random pieces of metal should empower you to make a  toolbox that is worth far more in capability than the sum of its parts. 

If you look at the screenshot below, and study the Unity package of the toolbox, you can see how the scriptable objects are linked together to attach the crafting recipe to the objects main data file. 

### Why this is more useful than you may think...

This has a few benefits:

1. You no longer have to manually edit this sensitive hierarchical data by hand. 
2. You can visually attach human readable names to the list, as is natural, rather than use IDs directly. 
3. If your items names or IDs change anywhere in the files, it will automatically update everywhere else. 
4. You can now make more complex item blueprints due to constraints being lifted, and automation working in your favor. 

To cook the chicken, I had to build the stove. But to power the stove, I had to make a power plant. 
Similarly, I wanted to create complex maps, but I needed a way to manage all that complexity, since large projects become cumbersome at an exponential rate as new objects / items / everything is introduced. So after building this project, we can now properly cook our metaphorical chicken. 

Here is a simple example: I created an ultralight aircraft with 8 color variations. And with those 8 color variations there were construction parts that the user has to make. Now I'd be dealing with 28 sub-mods. Some of those items have blueprints, adding this burden of manual editing:

```
GUID 8f94720fc6f74e48ba6cf38c25f8a34c
Type Barricade
Rarity Legendary
ID 8927
Size_X 2
Size_Y 4
Size_Z .5
Useable Barricade
Build Vehicle
Range 8
Radius 2.5
Offset 2

Blueprints 1
Blueprint_0_Type Barricade
Blueprint_0_Tool 8929
Blueprint_0_Level 3
Blueprint_0_Skill Craft
Blueprint_0_Supplies 6
Blueprint_0_Supply_0_ID 8915
Blueprint_0_Supply_0_Amount 1
Blueprint_0_Supply_1_ID 8907
Blueprint_0_Supply_1_Amount 1
Blueprint_0_Supply_2_ID 8920
Blueprint_0_Supply_2_Amount 3
Blueprint_0_Supply_3_ID 8917
Blueprint_0_Supply_3_Amount 1
Blueprint_0_Supply_4_ID 8918
Blueprint_0_Supply_4_Amount 1
Blueprint_0_Supply_5_ID 69
Blueprint_0_Supply_5_Amount 4
Blueprint_0_Outputs 1
Blueprint_0_Output_0_ID 8927
Blueprint_0_Output_0_Amount 1
Explosion 8899
Blueprint_0_Build 27
```
As you can see, the blueprints can be very sensitive as one wrong integer or mistyped line can cause problems that may invalidate the mod, or create other issues. But with most of the task given to the computer, I can just focus on literal objects and assign amounts to them. So there is much less room for error, and the time saved allows me to focus on creating models and doing "the fun stuff".

So instead of editing a text file similar to above, I can do this instead:

![Unturned Recipe Example](https://github.com/LeoBlanchette/PuggosWorldSDK/blob/main/Documentation/Images/12-Recipe-Example.png?raw=true)

This should be enough explanation (with the working example) to get you started in using this system in recipe making. You may see the closing remarks if you wish, but you should be good to go. 

## [Next: Final Notes ](https://github.com/LeoBlanchette/PuggosWorldSDK/wiki/Final-Notes)

 