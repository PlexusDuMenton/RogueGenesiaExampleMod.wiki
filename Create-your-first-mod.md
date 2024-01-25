This guide will help your create and setup your very first mod for Rogue: Genesia


# Prerequisites
### IDE 
Guides will be based on using **Visual Studio 2022** Community edition.
it is free and is [available here](https://visualstudio.microsoft.com/vs/community/)

### .NET standard 2.1
Modding required to use **.NET Standard 2.1.**


# Create you first mod
* ### Open your ModList
![Rogue_Genesia_mCQwJJoRjs](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/assets/10566365/c70706cb-c302-40f8-a809-37c67612268d)

* ### Click the "+" at the top of the list, it'll open the mod creation tool
![Rogue_Genesia_RtBhmUcNGu](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/assets/10566365/e7db94d1-afe5-4362-8d1d-cecaf2f0b573)

* ### Then you can fill-up your mod manifest information
![Rogue_Genesia_xXiyzlhaJW](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/assets/10566365/dd33c0cd-8aa1-43ac-978b-12ec04687fd8)
![Rogue_Genesia_IFCc6DNDFH](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/assets/10566365/74cc00ea-42d6-478d-9c39-23e2c891e9bf)

* ### Now you can click on "Create Mod Source" It'll automatically create a new Visual Studio project for creating mod
![Rogue_Genesia_ozdAzKHyI0](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/assets/10566365/6489c79a-0de8-4160-b84d-916211cecbd6)

* ### Create new content in your mod

You can follow the [Card Creation Guide](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/wiki/Create-a-modded-card) as a first step

* ### Once your mod is ready, You can click the "Build" button, and it'll automatically build your mod dll and put it in your mod folders
(Warning, the game may still have your previous .dll loaded, if that the case, make sure you restart the game)

* ### Finaly you can learn how to publish your mod to Steam Workshop: [Publishing your mod](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/wiki/Publishing-your-mod)

# Old Method

* First, you need to create a Visual Studio: [Project Setup in Visual Studio](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/wiki/Project-Setup-in-Visual-Studio)

* Then you need to add reference to the game dll to use the game API: [Adding Depency to use Game's functions](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/wiki/Adding-Depency-to-use-Game's-functions)

* Then you can learn how to create a mod: [Mod Creation](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/wiki/Mod-Creation)

* Once your mod is ready, you'll need to build the .dll to be by used the game: [Building your mod](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/wiki/Building-your-mod)

* Finaly you can learn how to publish your mod to Steam Workshop: [Publishing your mod](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/wiki/Publishing-your-mod)