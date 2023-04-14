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