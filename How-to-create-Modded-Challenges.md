## This page is WIP

You can view the Modding API about challenge [here](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_mod_genesia_1_1_challenge_a_p_i.html)

# 1. Challenges

Challenges are modifications that apply certain modifiers to your run.
Challenges are made of a [ChallengeSO](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_s_o.html) that contain every information about the challenge so the game know how to modify the run.



## 1. [ChallengeSO](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_s_o.html) (Challenge Scriptable Object)
They contain a list of variable that tell the game multiple information about the challenge (like it's worth of soul-coin, the rank it should be contained it, the gamemode it apply to...)



[ChallengeSO](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_s_o.html) also contain a [ChallengeModifier](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/wiki/How-to-create-Modded-Challenges#2challengemodifier) class that contain a number of generic modifier to edit the game.


## 2.[ChallengeModifier](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_modifier.html)

This contain the information that tell the game how to modify the run.

Here is the list of all the generic modifiers that is supported by the game:

* StatsModifier
Used to modify the stats of the player
Only support simple modification similar to a Stats Card.


* BannishedArtifacts
List of all artifacts banished from the challenges
* BonusArtifacts
* List of starting artifacts.

### Int Modifiers
* ChallengeMaxAllowedWeapon

`Maximum number of weapon allowed`
`set at 0 to disable`

* ChallengeMaxAllowedWeaponLevel 

`Maximum weapon level allowed`
`set at 0 to disable`


### Bool Modifiers

* EliteOnly

`Make all normal stage become Elite-Stage`

* NoShop

`Prevent shops from appearing in stage selection`

* NoCardPickup

Disable Card pick-up from stage reward

* NoEvolution

`Ban all evolutions`

* NoArtifact

`Prevent artifact from appearing in shop and rewards`

* RandomCardPick

`Remove 2 option from card selection`

* HourGlass

`Enable effect from hourglass challenge`


### Float Modifiers

* ExperienceMultiplier

`Multiplier to experience gain`

* GlobalStatsMultiplier

`Multiplier to MaxHealth, HealthRegen, KnockBack, Power, Defence, DefencePiercing, ProjectileSize, PickUpDistance, DamageMitigation and AttackCoolDown.`

* StartingCorruption

`Bonus corruption at the start of the game.`

* WeaponDropChance

`Multiplier to weapon dropchance`

* HealthOnKill

`Heal when killing an enemy (flat hp)`

* CorruptionGrowth

`How many corruption is added at the end of a stage`

* CorruptionGrowthBoss

`How many corruption is added at the end of a zone`

* MonsterAbilityChance

`Chance for normal monster to obtain a modifier (they are not displayed)`
`Value over 1 allow chance for 2 modifier (and an additional one everytime you increase it`

* EliteAbilityChance

`Chance for elite monster to obtain additional modifier`
`Value over 1 allow chance for 2 modifier (and an additional one everytime you increase it`

* ChampionAbilityChance

`Chance for champion (elite that are linked to a stage objective) monster to obtain additional modifier`
`Value over 1 allow chance for 2 modifier (and an additional one everytime you increase it`

* BossAbilityChance

`Chance for elite boss to obtain a modifier`
`Value over 1 allow chance for 2 modifier (and an additional one everytime you increase it`


In addition, the [ChallengeModifier](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_challenge_modifier.html) contain a List of CustomModifier referenced by name that allow more complexe modification of the run

## 3. [CustomChallengeModifier](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_custom_challenge_modifier.html)

To create a custom challenge modifier, you want to create a new class that is a child of CustomChallengeModifier class.

This class possess a few function that you can override to link into the game:

* public void OnStartRun();
Called when the run is started.
* public void OnLoadRun();
Called when the run is loaded.
* public void OnQuitRun();
Called when player quit&save the run
* public void OnEndRun();
Called when the run is ended (either game-over or game-win)


* public [CustomChallengeDescription](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_data_1_1_custom_challenge_description.html) GetModifierDescription();
This one return an instance of "CustomChallengeDescription" that contain differente information used for the description of the challenge modifier

# 2. Create Basic Challenge

To create a basic challenge you first have to create a new ChallengeModifier class like this during the Content Registering Step:
```Csharp
ChallengeModifier challengeModifier = new ChallengeModifier();
```

You can then modify this instance's variable as much as your need
If you want to create stats modifier that is applied, you can do so:

```Csharp
// Make sure the StatsModifier class is not null:
challengeModifier.StatsModifier = new StatsModifier();

//Then you can add any new StatModifier to the ModifiersList of StatsModifier like this:
challengeModifier.StatsModifier.ModifiersList.Add(
    new StatModifier
    {
        Key = "HealthRegen",
        Value = new SingularModifier() { Value = 0.05f, ModifierType = ModifierType.Multiplier }
    }
);
```

You then create a list of all translation for the Challenge name

```Csharp
//We create a name for the challenge in english
var localizedName = new List<LocalizationData>
            {
                new LocalizationData { Key = "en", Value = "Example Modded Challenge" }
            };
```

We then Create the challenge and send it into the game.
There is 2 Variation of the function to register a new challenge, either `AddCustomChallenge()` and `AddCustomChallengeWithoutRefresh()`.
> _`AddCustomChallenge()` does the same as `AddCustomChallengeWithoutRefresh()` but it also refresh the list of difficulty and challenge so they are properly linked to the correct Difficulty._
> _If you are registering multiple challenges, I advice on using `AddCustomChallengeWithoutRefresh()` and then calling "GameData.RefreshDifficultyAndChallenges();" at the end of your challenge registering so they can properly appear in game._
> _(this part is bound to be improved in the future)_

```Csharp
//First is the Internal name, if multiple challenge use the same internal name, it'll cause conflict and the mod won't be loaded.
//Second is which GameModeID it is linked to (0 for Rog's Mode, 1 for Survivors mode, This also support modded gamemode id)
//Third is the Difficulty tier of the challenge (as int, but it easier if you cast EDifficulty to an int)
//Fourth is the Soul-coin multiplier of the challenge, which also affect the increased equipment quality.
//Fifth is the challenge modifier that we create earlier
//Last is wether the challenge is an Hardmode challenge or not
var moddedChallenge = ChallengeAPI.AddCustomChallengeWithoutRefresh("ExampleModdedChallenge", 0, (int)EDifficulty.D, 2, challengeModifier, false, localizedName);
```

Then we can change some detail to the moddedChallenge we have created like this:

```Csharp
moddedChallenge.AllowStacking = true;
moddedChallenge.CanLevelUp = true;
moddedChallenge.HardMode = false;
moddedChallenge.LevelIncreaseType = ChallengeSO.ChallengeLevelingType.StatAndRankIncrease;
```


# 3. Create Complexe Challenge

First you need to create the Custom Challenge Modifier and it's description.
For that you need to create a class child of CustomChallengeDescription and another one child of CustomChallengeModifier

```Csharp

public class ExampleModdedChallengeDescription : CustomChallengeDescription
{
    public override string GetLine()
    {
        return "This is a custom challenge modifier description"
    }
}


public class ExampleModdedChallengeModifier : CustomChallengeModifier
{
    public override CustomChallengeDescription GetModifierDescription()
    {
        //Make sure that your return a new instance of the class your created.
        return new ExampleModdedChallengeDescription();
    }

    public override void OnEndRun()
    {

    }
    public override void OnQuitRun()
    {

    }
    public override void OnLoadRun()
    {

    }
    public override void OnStartRun()
    {

    }
```

Inside each of the 4 functions, you can make function that listen to various events in the game.
For example, you can listen to `OnStageStart` or `OnFightUpdate` events like this example:

```Csharp

void OnStartOrLoadRun()
{
    GameEventManager.OnStageStart.AddListener(OnStageStart);
    GameEventManager.OnFightUpdate.AddListener(OnFightUpdate);
}

private void OnFightUpdate()
{
    //Called every frame during a fight
}

private void OnStageStart(LevelObject stage)
{
    //Called when the stage start
}

```

You can find the list of all event and their description in the [API page about event](https://plexusdumenton.github.io/RogueGenesiaModAPI/class_rogue_genesia_1_1_game_manager_1_1_game_event_manager.html#a214085902a1504fb8b00be586b3e3978)

Then you have to register the custom modifier to the game like this during the Content Registering Step:

```Csharp
ChallengeAPI.RegisterCustomChallengeModifier("InternalNameOfTheModifier", typeof(ExampleModdedChallengeModifier).GetConstructor(Type.EmptyTypes));
```

And during you create the ChallengeModifier like in the previous section, and remember to add the modifier to the list of customchallenge list like this:

```Csharp
ChallengeModifier challengeModifier = new ChallengeModifier();

//We add the internal name to the List of CustomChallengeModifier, You can add multiple custom challenge if you want
challengeModifier.CustomChallengeModifiersList.Add("InternalNameOfTheModifier");

challengeModifier.GlobalStatsMultiplier = 0.75f;

var localizedName = new List<LocalizationData>
    {
        new LocalizationData { Key = "en", Value = "Custom Modded Challenge" }
    };

// we use the "AddCustomChallengeWithoutRefresh()" instead of "AddCustomChallenge()" function as it greatly reduce the CPU usage 
var CustomModdedChallenge = ChallengeAPI.AddCustomChallengeWithoutRefresh("ExampleModdedCustomChallenge", 0, (int)EDifficulty.D, 2, challengeModifier, false, localizedName);

CustomModdedChallenge.AllowStacking = true;
CustomModdedChallenge.CanLevelUp = true;
CustomModdedChallenge.HardMode = false;
CustomModdedChallenge.LevelIncreaseType = ChallengeSO.ChallengeLevelingType.StatAndRankIncrease;
```

