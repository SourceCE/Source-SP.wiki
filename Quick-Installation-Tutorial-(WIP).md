# THIS PAGE IS CURRENTLY IN-PROGRESS. STAY TUNED.
__This tutorial will eventually be put into the source code itself (when it's finished.) Stay tuned for that too.__

I will update this with pictures later, but for right now here's how to install Source2013CE. (if you want to just play a mod and not develop for this branch... we'll talk to you later.)

Be forewarned though: At this stage of development, __ONLY THE `sp` BRANCH IS BEING WORKED ON, SO YOU CANNOT USE THE FEATURES INCLUDED THE `sp` BRANCH WITH THE `mp` BRANCH. THIS TUTORIAL WILL ONLY FOCUS ON THE `sp` BRANCH.__

Also I'm taking this stuff from [this wiki page](https://developer.valvesoftware.com/wiki/Source_SDK_2013), so these directions are for Windows users.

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
    * After you extract the SDK and run Microsoft Speech SDK 5.1.msi, copy the files to your source code folder. The path is the root folder followed by `\sp\src\utils\sapi51`. ![](http://i.imgur.com/5VcqB79.png)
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

#SETTING UP THE GAME FOLDER
Go to your source code (which you _should_ have extracted by now and installed the speech SDK into). Go into the `sp` folder.
![](http://i.imgur.com/48pz2BN.png)

You will be presented with two folders. We will go into both of them, but for now let's go into the `game` folder.
![](http://i.imgur.com/N7zEtlz.png)

Here is the basic info for your mod. To use Source2013CE, copy the `sdk2013ce` folder into your Steam's `sourcemods` folder, usually located at `C:\Program Files (x86)\Steam\SteamApps\sourcemods`. Mine is different because my D: partition has more space.
![Oh... and go download Gordon Freakman](http://i.imgur.com/dLiz5J3.png)
__NOTE:__ Wazanator's general tutorial on Source SDK 2013 said to copy the `hl2` folder from your `steamapps\common` folder. This isn't necessary and also we have files edited in the `sdk2013ce` related to the branch so you should probably copy the `sdk2013ce`.

#SETTING UP THE CODE
Now go back to your source and pull back up the `sp` folder, but _this_ time go into the `src` folder.
![](http://i.imgur.com/fngQQj1.png)

Run `createsource2013ce.bat` to create the Visual Studio solution. This allows you to edit the code in Visual Studio.
![](http://i.imgur.com/5cQOS59.png)

# THIS PAGE IS CURRENTLY IN-PROGRESS. STAY TUNED.