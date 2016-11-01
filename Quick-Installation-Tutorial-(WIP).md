# THIS PAGE IS CURRENTLY IN-PROGRESS. STAY TUNED.
__This tutorial will eventually be put into the source code itself (when it's finished.) Stay tuned for that too.__

I will update this with pictures later, but for right now here's how to install Source2013CE. (if you want to just play a mod and not develop for this branch... we'll talk to you later.)

Be forewarned though: At this stage of development, __ONLY THE `sp` BRANCH IS BEING WORKED ON, SO YOU CANNOT USE THE FEATURES INCLUDED THE `sp` BRANCH WITH THE `mp` BRANCH. THIS TUTORIAL WILL ONLY FOCUS ON THE `sp` BRANCH.__

Also I'm taking this stuff from [this wiki page](https://developer.valvesoftware.com/wiki/Source_SDK_2013), so these directions are for Windows users.

# REQUIREMENTS
* [The Source2013CE source code](https://github.com/SourceCommunityEditionTeam/SourceCommunityEdition): You're on its GitHub page right now. __We recommend you use the GitHub client to download this as we frequently push updates__ (how to download and use the GitHub client will be yours to figure out). Extract it to a safe place where you can easily access it and where you have room. __I recommend you set aside about 5GB for this.__
* [Visual Studio 2013 Community](https://go.microsoft.com/fwlink/?LinkId=517284): The official development tool of Source. __Do NOT use Visual Studio 2015; only 2013 will work.__ I'm not sure about older versions, but just to be safe use 2013. It's free! Be warned though: __Visual Studio is HUGE. Install it where you have about 10-15GB of room.__
* [Multibyte MFC Library for Visual Studio 2013](https://www.microsoft.com/en-gb/download/details.aspx?id=40770): I'm not sure why you need this, but I think it gives VS2013 some tools and info required for modding Source.
* [Microsoft Speech SDK 5.1](http://www.microsoft.com/en-us/download/confirmation.aspx?id=10121): Possibly for FacePoser, though it is somehow required for everything.
    * After you extract the SDK and run Microsoft Speech SDK 5.1.msi, copy the files to your source code folder. The path is the root folder followed by `\sp\src\utils\sapi51`.
    * __You need to make some edits to sphelper.h (it's inside the Speech SDK) before you continue:__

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

#SETTING UP PROJECTS
Go to your source code (which you _should_ have extracted by now and installed the speech SDK into). Go into the `sp` folder.

# THIS PAGE IS CURRENTLY IN-PROGRESS. STAY TUNED.