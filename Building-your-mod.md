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