__This tutorial will eventually be put into the source code itself (when it's finished.) Stay tuned for that too.__

Here's how to install Source2013CE. (if you want to just play a mod and not develop for this branch... we'll talk to you later.)

Be forewarned though: At this stage of development, __ONLY THE `sp` BRANCH IS BEING WORKED ON, SO YOU CANNOT USE THE FEATURES INCLUDED THE `sp` BRANCH WITH THE `mp` BRANCH. THIS TUTORIAL WILL ONLY FOCUS ON THE `sp` BRANCH.__

Once the 'mp' branch gets updated, if you want to make a multiplayer mod, just replace all instances of 'sp' in this tutorial with 'mp'.

Also I'm using [this wiki page](https://developer.valvesoftware.com/wiki/Source_SDK_2013) for a lot of this content, so these directions are only for Windows users.

# REQUIREMENTS
* [The Source2013CE source code](https://github.com/SourceCommunityEditionTeam/SourceCommunityEdition): You're on its GitHub page right now. Just remove everything after `/SourceCommunityEdition` in the URL and you will be able to download it. Just click the green `Clone or download` button.
    * __We recommend you use the GitHub client to download this as we frequently push updates__ (how to download and use the GitHub client will be yours to figure out). 
    
     ![](http://i.imgur.com/uQ6Mw71.png)
    * Extract it to a safe place where you can easily access it and where you have room. __I recommend you set aside about 5GB for this.__ This source code is moderately big.
* [Visual Studio 2013 Community](https://go.microsoft.com/fwlink/?LinkId=517284): The official development tool of Source.
    * The link is a direct download to the online installer. Make sure you have an internet connection.
    * __Do NOT use Visual Studio 2015; only 2013 will work.__ I'm not sure about older versions, but just to be safe use 2013. 
    * It's free! Though, if you want to use this for advanced work or in a corporation (somehow), you need to upgrade to a paid version.
    * __Visual Studio is HUGE. Install it where you have about 10-15GB of room.__
* [Multibyte MFC Library for Visual Studio 2013](https://www.microsoft.com/en-gb/download/details.aspx?id=40770): I'm not sure why you need this, but I think it gives VS2013 some tools and info required for modding Source.
    * The link takes you to a download page. Just click the red `Download` button to download.
     ![](http://i.imgur.com/3V0YiL5.png)
* [Microsoft Speech SDK 5.1](http://www.microsoft.com/en-us/download/confirmation.aspx?id=10121): Possibly for FacePoser, though it is somehow required for everything.
    * After you extract the SDK and run `Microsoft Speech SDK 5.1.msi`, copy the files to your source code folder. The path is `<path-to-root>\sp\src\utils\sapi51`. ![](http://i.imgur.com/5VcqB79.png)
    * __You need to make some edits to sphelper.h before you continue:__

     You can find it by looking in the `Include` folder.
     ![](http://i.imgur.com/Js2Wikw.png)

     Line 769

     `const size_t ulLenVendorPreferred = wcslen(pszVendorPreferred); // no size_t`

     Line 1418

     `static long CoMemCopyWFEX(const WAVEFORMATEX * pSrc, WAVEFORMATEX ** ppCoMemWFEX) // missing long`

     Line 2368

     `const WCHAR * PropertyStringValue() const`

     `{`

         `// Search for the first NULL and return pointer to the char past it.`

         `SPDBG_ASSERT(eEventId == SPEI_PROPERTY_STRING_CHANGE);`

         `const WCHAR * psz = (const WCHAR *)lParam; // moved this from for init`

         `for (; *psz; psz++) {}`

         `return psz + 1;`

     `}`

     Line 2560

     `SPPHONEID* pphoneId = (SPPHONEID*)((WCHAR *)dsPhoneId); // improper casting`

     Line 2634

     `pphoneId += wcslen((const wchar_t *)pphoneId) + 1; // improper casting`

#SETTING UP THE SDK BASE (THE BASE GAME FILES NEEDED TO PLAY)
If you have never played a singleplayer Source 2013 mod before, follow these instructions. If you have, you don't need to follow this because you have already set this up.

Open up Steam. Click on the `Library` tab and select `Tools (#)`

![](http://i.imgur.com/nwGEpgb.png)

Scroll down until you see `Source SDK 2013 Base Singleplayer`. Double-click to install.

![](http://i.imgur.com/Ix27qca.png)

Once you're done downloading it, right-click it and select `Properties.`

![](http://i.imgur.com/AS1ql88.png)

Click on the `Betas` tab and change the top dropdown to `upcoming`. More files will start downloading. This is normal.

![](http://i.imgur.com/RYWD1Yp.png)

#SETTING UP THE MOD FOLDER
Go to your source code (which you _should_ have extracted by now and installed the speech SDK into). Go into the `sp` folder.
![](http://i.imgur.com/48pz2BN.png)

You will be presented with two folders. We will go into both of them, but for now let's go into the `game` folder.

![](http://i.imgur.com/N7zEtlz.png)

Here is the basic info for your mod. To use Source2013CE, copy the `sdk2013ce` folder into your Steam's `sourcemods` folder, usually located at `C:\Program Files (x86)\Steam\SteamApps\sourcemods`. Mine is different because my D: partition has more space.
![Oh... and go download Gordon Freakman](http://i.imgur.com/dLiz5J3.png)
__NOTE:__ Wazanator's general tutorial on Source SDK 2013 said to copy the `hl2` folder from your `steamapps\common\Half Life 2` folder. This isn't necessary as the SDK Base has these files already. Also, we have specific files in the `sdk2013ce` folder related to the branch's features that would be overwritten if you copy the `hl2` folder, so you should probably just copy the `sdk2013ce` folder over.

#SETTING UP THE CODE
Now go back to your source and pull back up the `sp` folder, but _this_ time go into the `src` folder.
![](http://i.imgur.com/fngQQj1.png)

Run `createsource2013ce.bat` to create the Visual Studio solution. This allows you to edit the code in Visual Studio.
![](http://i.imgur.com/5cQOS59.png)

If you only have VS2013 installed, go ahead and double-click the new solution that was just created. 

If you have multiple versions of VS installed (like me), open VS2013, go to `File>Open...>Solution` and open the solution that way.

![](http://i.imgur.com/4ZWSWdY.png)

You may get errors saying some projects is out-of-date. Just click OK to update the projects.

`insert image here`

We need to make some changes in order to compile the code correctly. On the menu bar, click on `Build>Configuration Manager`. A dialogue box will open. Find a dropdown with `Debug` selected and change it to `Release`. Click `OK`.

![](http://i.imgur.com/07E002F.png)

Now go back to the `Build` menu on the menu bar and select `Build Solution.` from it. This is a good time to get a cup of coffee, because you're going to be here for a while.

![](http://i.imgur.com/zTlfASx.png)

Once you're done, you need to find client.dll and server.dll. You can find those in the following places:
* client.dll: `<path-to-git>\sp\src\game\client\Release_sdk2013ce`
* server.dll: `<path-to-git>\sp\src\game\server\Release_sdk2013ce`

Copy these files to `<path-to-sourcemods>\sdk2013ce\bin`. These are the files your game needs in order to play your mod.

![](http://i.imgur.com/9vIR2Bv.png)

#STARTING THE GAME

Restart Steam if you haven't already.

Go to your game library and find `Source CE` in your game list. Click on it to select it, then click `Play` to start it.

![](http://i.imgur.com/hW2bBpm.png)

Once your game is up and running, it should look something like this:

![I don't know why there's a missing texture either. It'll probably get fixed.](http://i.imgur.com/DK1IIYg.jpg)

If you see this, click on `New Game` and select `sdk_vehicles`. If it loads, congrats! You have just installed Source SDK 2013 CE properly.

![](http://i.imgur.com/NZXjHSz.jpg)

I hope this tutorial helped you. If you have any questions, send them through Discord. Farewell, and good luck on your travels!

# THIS PAGE IS CURRENTLY IN-PROGRESS. STAY TUNED.