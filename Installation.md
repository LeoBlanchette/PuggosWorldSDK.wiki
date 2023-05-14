## So, let's get our work environment set up.

![The Journey Ahead](https://raw.githubusercontent.com/LeoBlanchette/PuggosWorldSDK/main/Documentation/sdk.png)

## Get the Current Unity Version That the Unturned Client is Using
Before installing the SDK, you require these two things at minumum:

1. The version of Unity that Unturned is currently using.
2. The official project package that is available in the game files.

To find the current version of Unity Unturned is using (assuming you are on Windows), go to the .exe file in the root directory of the game, and right click it. Choose the properties tab. 

![How to get the Unity 3d version that Unturned is currently using.](https://raw.githubusercontent.com/LeoBlanchette/PuggosWorldSDK/main/Documentation/Images/1-how-to-find-the-proper-unity-version-for-unturned.png)

*NOTE: It is suggested that you copy the game into it's own modding folder, to avoid interfering with the one in the Steam directory. 
I use this folder structure on my computer's Desktop:

```
- UnturnedModding
-- Unturned
-- Unity Project
-- Content Development
```

This is sufficient enough for most needs. However if you are developing for server environments, it would be different.

If you are not yet aware on how to import the project package, quickly check out this page: https://unturned.info/Modding/GettingStarted/

**Once you have imported Unturned's official project package**, you are ready to bring in the PuggosWorldSDK.


