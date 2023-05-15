## So, let's get our work environment set up.

![The Journey Ahead](https://raw.githubusercontent.com/LeoBlanchette/PuggosWorldSDK/main/Documentation/sdk.png)

## Get the current Unity version that the Unturned client is using...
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


## Installing PuggosWorldSDK

There are two ways to do this:

1. the Terminal (suggested)
2. the Zip File (more involved)

### Install using git / the terminal...

If you are familiar with git, simply run this command in the **Assets/** directory of Unity:
```
git clone https://github.com/LeoBlanchette/PuggosWorldSDK.git
```

### Using the zip file...


If you wish to use the zip method, simply go to the repo here (https://github.com/LeoBlanchette/PuggosWorldSDK) and download the zip, according to the screenshot:

![Get the zip file for puggosworldsdk.](https://raw.githubusercontent.com/LeoBlanchette/PuggosWorldSDK/main/Documentation/Images/2-get-the-puggosworldsdk-zip.png)

After you've extracted the folder to your assets directory, your project folder hierarchy should look like this:

```
- Assets
-- Editor
-- PuggosWorldSDK
-- Etc..
```

**Do not** let the folder keep the "-main" suffix [PuggosWorldSDK-main] that github adds to it. Delete the "-main" so that the folder is simply PuggosWorldSDK.

If you've done everything correctly, the project should be set up without errors. 

## Completing the Installation

Now, at the top of Unity you will find a PuggosWorld menu. 

Go to **PuggosWorld ->** Setup...

1. Run option Set Unturned Root Directory 
2. Run Create Modding Directory
3. [Optional] Import Unturned Example Content
4. [Optional] Create Item Database

The 4th option, the item Database, is optional. Due to it being a labor-intensive operation for Unity, I've included it pre-installed in this repository. However you may have to run it occasionally if the game is updated and new content is added.  I will mention more about this in the Basic Concepts section.

Now you have a complete installation. Please proceed to the Basic Concepts section for some brief introductions to the SDK.

## [Next: Basic Concepts](https://github.com/LeoBlanchette/PuggosWorldSDK/wiki/Basic-Concepts)