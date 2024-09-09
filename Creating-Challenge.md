## This page is WIP


# 1. Challenges

Challenges are modifications that apply certain modifiers to your run.
Challenges are made of a [ChallengeSO](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_s_o.html) that contain every information about the challenge so the game know how to modify the run.



# 1. ChallengeSO (Challenge Scriptable Object)
[ChallengeSO](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_s_o.html) contain a list of variable that tell the game multiple information about the challenge (like it's worth of soul-coin, the rank it should be contained it, the gamemode it apply to...)



[ChallengeSO](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_s_o.html) also contain a [ChallengeModifier](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_modifier.html) class that contain a number of generic modifier to edit the game.

In addition, the [ChallengeSO](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_s_o.html) contain a List of CustomModifier that allow more complexe modification of the run




# 2. Basic Challenges

Basics challenges, are challenge that simply tweak some premade game modifier.


# 3. Custom Challenges

Custom challenge use Custom modifier to apply more complexe modification to the run.
You first need to create end register your custom challenge modifier.

