# Prerequisites
### IDE 
Guides will be based on using **Visual Studio 2022** Community edition.
it is free and is [available here](https://visualstudio.microsoft.com/vs/community/)

### .NET standard 2.0
Modding required to use **.NET Standard 2.0.**

***

# Creating a Project

Open Visual Studio, and create a new project
![devenv_iEi5b9dHgx](https://user-images.githubusercontent.com/10566365/231630107-edf384d8-ffd8-4608-be9a-10af69d9e7dc.png)

Then you make sure you are only viewing C# templates and select Class library
![devenv_ZjbtBa2B1u](https://user-images.githubusercontent.com/10566365/231630196-d17f388d-c8b0-4827-99fb-e2dfdd1a81d8.png)

Set your project Name and location
![devenv_EVnN9n8x1J](https://user-images.githubusercontent.com/10566365/231633522-8d68ed09-baa5-4229-9321-dda58d3186a9.png)

Set your project FrameWork to .Net Standard 2.0

![image](https://user-images.githubusercontent.com/10566365/231643392-fb1864da-a58e-497b-bf50-8384a378633f.png)
***

# Creating Your mod

### Adding dependency
For referencing the game and using the Game API, you'll need to reference the game DLL.
For that, go to your solution explorer, Right click on "Dependencies" and select "Add Project Reference..."
![image](https://user-images.githubusercontent.com/10566365/231635979-6a06fa1c-15ea-4636-a680-5cffc016c8fa.png)

It'll open a small windows, where you can select "Browse"

![image](https://user-images.githubusercontent.com/10566365/231636115-4e253ba6-dbac-4432-bf79-c43be0eb313b.png)

At this step you want to go to the game installation folder (likely C`:\Program Files (x86)\Steam\steamapps\common\Rogue Genesia\`
then goes to `Modded\Rogue Genesia_Data\Managed`to see the dll you need to reference

![image](https://user-images.githubusercontent.com/10566365/231637101-7fbb2d05-4d56-43a4-9bb3-cc75f000629c.png)

There You'll need to reference:
ModGenesia.dll - used for API call and most of modding tools
RogueGenesia.dll - Contain all the game class, very important if you want to extend the game content
UnityEngine.dll
UnityEngine.CoreModule.dll
_You may need to add more dependency depending on the modding you want to do._

Then you simply click OK

![image](https://user-images.githubusercontent.com/10566365/231637495-b9c5c535-ea36-4522-852d-202c6475e47d.png)
Make sure you have the dependencies in your solution explorer

![image](https://user-images.githubusercontent.com/10566365/231637702-f7135678-2996-4c2e-a0a4-14fb137a9ce5.png)

### Mod Creation

Next step is to create your mod Class
Rename the default class created by Visual studio

![image](https://user-images.githubusercontent.com/10566365/231635709-78c38a01-e01f-41cf-9116-065d3b607df4.png)

make it inherit `RogueGenesiaMod` (you'll need to add `using ModGenesia;` as the class is from the ModGenesia namespace)

![image](https://user-images.githubusercontent.com/10566365/231638798-c7fdc6b6-3ffe-40e5-9af9-41d5e3148a5a.png)

This is the base of your mod, you can add a few function that are called at different moment of the mod loading

`public override void OnModLoaded(ModData modData)`
This is the first function called, this is when the game has loaded the mod into memory, it also send `ModData` class which contain a few information about your mods (like the dependencies, or the file location in the user disk)

`public override void OnRegisterModdedContent()`
This is when you'll usualy add new content into the game using ModGenesia API, this Step is called after all `OnModLoaded` got called.

`public override void OnAllContentLoaded()`
This is called when all Content from the game is register, this is the step where modders can freely interact with vanilla or others modded content with having risk of other mods content not being loaded

`public override void OnModUnloaded()`
This is called when the mod is unloaded, make sure all your event hooking or reference to your mods are cleaned up to avoid memory leak

![image](https://user-images.githubusercontent.com/10566365/231639877-a7175428-88ec-4889-b1f4-1827b1da8362.png)


### Mod File settup

Next Step is to create the mods file that will be uploaded to Steam.

For that go to your game mods folder (game installation folder > `Modded\Mods` ,create the `Mods` folder if it doesn't exist))
And create a new folder with the name of your mods

![image](https://user-images.githubusercontent.com/10566365/231640383-011f3996-cb0d-4ace-ac7e-f13d7b8ab4a2.png)

Inside, you'll create a new text file you'll name `ModCreationExample.rgmod` (make sure the extension is .rgmod otherwise the mod won't be loaded by the game) that will serve as a manifest for your mod.

inside you will copy/paste this :

`
{
   "DisplayedName":[
      {
         "Key":"en",
         "Value":"YOU ENTER HERE YOUR MOD NAME IN ENGLISH"
      }
   ],
   "DisplayedDescription":[
      {
         "Key":"en",
         "Value":"YOU ENTER HERE YOUR MOD DESCRIPTION IN ENGLISH"
      }
   ],
   "Version":"0.1",
   "Name":"YOUR_MOD_NAME",
   "Author":"YOUR_NAME",
   "WorkshopID":"",
   "HardDependencies":[
      
   ],
   "SoftDependencies":[
      
   ],
   "Tags":[
      "THIS_IS_AN_EXAMPLE_TAG",
      "THIS_IS_ANOTHER_EXAMPLE_TAG"
   ],
}
`

Make sure you correctly fill the mod `DisplayedName`, `DisplayedDescription`, `Name` and `Author`.
At this points `WorkshopID` should be empty.
_Game use this to know the state of the mod regarding Steam WorkShop_
_an empty WorkshopID mean the mod only exist in local and will offer you the option to upload the mod to steam as the author_
_Having the WorkshopID filled, will tell the game the mod already exist on the workshop, and the game will check if you are the creator to give you the uploading right._

This is optional but you can also add `ModIcon.png` and `ModPreview.png` images that will be display in game when selecting your mod.

At this point you can launch the game and check in the Mod List if you can see your own mod

![image](https://user-images.githubusercontent.com/10566365/231641851-84618469-833e-4f22-b287-aa77b2269e3e.png)


***

# Building your mod

### Building your mod in Visual Studio
To build your mods (create a .dll), you have to RightClick on your solution and click on build

![image](https://user-images.githubusercontent.com/10566365/231643174-084dae02-ed9e-4f30-a0d5-7a5dcfa2e376.png)

Then you'll see a message like this at the bottom telling you the build was sucessful (or why it wasn't)

![image](https://user-images.githubusercontent.com/10566365/231643568-289cdb77-bd43-481c-86a0-a90aef0d21ad.png)

Now you have to go to your dll location ( `Q:\RogueGenesiaMods\ModCreationExample\ModCreationExample\bin\Debug\netstandard2.0\` in my example)

You will find a lot of files, you can delete most of them, only keep the dll made during the build 

![image](https://user-images.githubusercontent.com/10566365/231643755-8f2026f6-080e-402d-8650-85ae44fa0032.png)
![image](https://user-images.githubusercontent.com/10566365/231649832-2cb1f1d7-0bb6-4671-8b8c-f1f24a91b673.png)

You then move the dll from this folder to your mod folder 

![image](https://user-images.githubusercontent.com/10566365/231650245-1e33f7f0-0dcc-4672-9b70-4305389f3b84.png)

Your mod should no be properly loaded by the game, if you make changes, simply replace the .dll

***

# Publishing your mod

Once your mod is ready to be published, and you have all the file located in your mod folder.
Launch the game, go to your modlist, Select your mod and click on the "Upload Mod" button

![image](https://user-images.githubusercontent.com/10566365/231650472-c5220053-a7e7-4765-a453-38b7d73cbf8c.png)

There you'll have a small windows where you can set your mod name, description and patch-note before uploading it to Steam

![image](https://user-images.githubusercontent.com/10566365/231650560-7b1f0722-8385-4362-9a4d-67c7660b7519.png)

Click Upload, and after a short while, the mod should be on SteamWork.
Then you simply have to do to your mod and set it's visibility to **public** for everyone to start using your mod!



