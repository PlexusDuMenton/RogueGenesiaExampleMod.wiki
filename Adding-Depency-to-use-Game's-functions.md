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