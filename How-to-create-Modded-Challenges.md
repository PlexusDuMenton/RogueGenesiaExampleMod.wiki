## This page is WIP

You can view the Modding API about challenge [here](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_mod_genesia_1_1_challenge_a_p_i.html)

# 1. Challenges

Challenges are modifications that apply certain modifiers to your run.
Challenges are made of a [ChallengeSO](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_s_o.html) that contain every information about the challenge so the game know how to modify the run.



## 1. [ChallengeSO](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_s_o.html)(Challenge Scriptable Object)
They contain a list of variable that tell the game multiple information about the challenge (like it's worth of soul-coin, the rank it should be contained it, the gamemode it apply to...)



[ChallengeSO](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_s_o.html) also contain a [ChallengeModifier](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/wiki/How-to-create-Modded-Challenges#2challengemodifier) class that contain a number of generic modifier to edit the game.



## 2.[ChallengeModifier](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_modifier.html)

In addition, the [ChallengeModifier](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_modifier.html) contain a List of CustomModifier referenced by name that allow more complexe modification of the run


## 3. [CustomChallengeModifier](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_custom_challenge_modifier.html)





# 2. Create Basic Challenge


# 3. Create Complexe Challenge

