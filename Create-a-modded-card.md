In this page we'll explore on how to add modded soulcard into the game
This require that you followed the [Create your first mod guide](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/wiki/Create-your-first-mod)
and have a visual project to be worked on.

# Types of card
Most of the progression in a run is done by obtaining Soul-Card, there is 4 type of soul-card in the game:

### 1. Stat Card
Stats card are card that simply modify one or multiple stats of the player without having other effect, 
they are the simplest to make

### 2. Custom Card
Custom card are card that can apply a variety of effect based on either trigger or custom conditions.
Depending on the effect you aim for, they can be very difficult to implement into the game

### 3. Weapon Modifiers
Weapon modifiers are similar to custom card, but their effect only apply to selected weapon (all weapon until 0.10 update)

### 4. Weapons
Weapons are a special case of Soul-Card that have both a soulcard component and a weapon component.


# Adding a empty card in the game
The first step to creating a card, is to tell the game that your card exist, it's name, icon, and the type of card it is

First, inside your mod folder, create a "Card" folder (you can name it however you like)
Inside you'll create a new text file named "MyCard.json" (extension is important)
_Card use a json format as it easy to read a edit for most people_

Here is the Json of a card:

```
	"SpriteLocation": "Card\\Texture\\MyCard.png",
	"Rarity": "Normal", 
	"Tags": ["Fire"],
	"WeaponTags": [],
	"MaxLevel": 2,
	"DropWeight": 0.3,
	"LevelUpWeight": 0.75,
	"Stats": [],
	"NameOverride": [
	{
	  "Key": "en",
	  "Value": "My first card"
	}
	],
	"DescriptionOverride": [
	{
	  "Key": "en",
	  "Value": "This is a my first Card"
	}
	],
	"DisableInRogMode": false,
	"DisableInSurvivorsMode": false,
	"CardHardRequirement": {},
	"CardRequirement": {},
	"ModSource": "My First Card Mod",
	"CardExclusion": [],
	"CardToRemove": [],
	"StatsToBans": [],
	"AvatarLimitationList": [],
	"CardAvatarLimitation": "None"
```
you can click [here](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/wiki/Create-a-modded-card#card-json-explanation) to check the explanation for each lines


Now, go to your mod code, and inside the "OnRegisterModdedContent()" function

Add these two line:
```CSharp
SoulCardCreationData soulCardCreationData = GetSoulCardCreationData("Card\\MyCard.json");
CardAPI.AddCustomStatCard("Stat_MyFirstCard", soulCardCreationData, true);
```

The first line will create a SoulCardCreationData object that contain all the data loaded from the json.

The second line will use the Modding API to tell the game to register your card, with an internal name of "Stat_MyFirstCard" and that it doesn't require any achievements.

Now you can go build your mods, and check in game that you card effectively exist


# Adding stats
To make your card modify the stats of your character, you have to edit the "stats" section of your card json

Here is an example:
```Json
"Stats": [
		{
			"Stats": "Damage",
			"Value": 10,
			"ModifierType": "Additional"
		},
		{
			"Stats": "MaxHealth",
			"Value": 1.1,
			"ModifierType": "Multiplier"
		},
		{
			"Stats": "AttackCoolDown",
			"Value": 0.75,
			"ModifierType": "Compound"
		},
		{
			"Stats": "AttackDelay",
			"Value": 0.75,
			"ModifierType": "Compound"
		},
	],
```
"Stats" is the internal name of a stats
"ModifierType" is how the stats modifier will apply
you can check the list of statsname and modifiers type [here](https://github.com/PlexusDuMenton/RogueGenesiaExampleMod/wiki/Create-a-modded-card#stats)
"Value" is the value of your modifiers

```Json
{
    "Stats": "Damage",
    "Value": 10,
    "ModifierType": "Additional"
},
```
Will increase the Base Damage of the player by 10 for each level of the card

```Json
{
    "Stats": "MaxHealth",
    "Value": 1.1,
    "ModifierType": "Multiplier"
},
```
Will Increase the Max Health of the player by 10% (additive) per level of the card

```Json
{
    "Stats": "AttackCoolDown",
    "Value": 0.75,
    "ModifierType": "Compound"
},
```
Will decrease the delay between attacks combo by 25% (or an increase of 33% to the player attack speed)
It is also advice to always modify both "AttackDelay" and "AttackCoolDown" at the same time as one is responsible for delay between a weapon consecutive attack, and the second is delay between combo of consecutives attacks.

# Adding Custom Cards
(Not done yet)

# Adding Weapon Modifier
(Not done yet)

# Adding Weapons
(Not done yet)

# Card Json Explanation
We will go through each of these line:

### SpriteLocation
This line tell the game where is the sprite of the card located, in our example, we'll put the sprite inside a "Texture" Folder inside our "Card" folder


### Rarity

Rarity of the card, 

List of supported rarity:

* "Curse"
* "Tainted"
* "Normal"
* "Uncommon"
* "Rare"
* "Epic"
* "Heroic"
* "Ascended"
* "Synergy"
* "Evolution"

### Tags & WeaponTags
Tags of the card, a card can have multiple tags.

A non-weapon card can not have weapon tags, and a weapon cannot have tags


List of Tags:

* "Moon" - Related to Defence
* "Sun" - Related to experience and Purification
* "Fire" - Related to damage and attack speed
* "Wind" - Related to dodge and movement speed
* "Hunt" - Related to critical damage
* "Wild" - Related to Health and health regen
* "Void" - Related to Pick-range and Weapon range
* "Dark" - Related to corruption
* "Metal" - Related to projectiles and other misc thing

List of WeaponTags:
* "Melee"
* "Distance"
* "Area"
* "Magic"
* "Physical"
* "MultipleProjectiles"
* "PiercingProjectiles"
* "ProjectileSpeed"
* "ProjectileLifetime"
* "ProjectileSize"
* "Critical"

### MaxLevel
Maximum level of a card, a card can still be over-leveled using shop-trick, corrupted core or a shrine event, so make sure your card won't break above it's maximum level

### DropWeight & LevelUpWeight
DropWeight: Drop weight of your card when you don't own it yet

LevelUpWeight: Drop weight of your card when you already own it and it's not maxed yet

you can check any card drop weight in the encyclopedia in game

A drop weight of 1 is considered common, and a drop weight of 0.01 is conseidred very very rare

### Stats
This is where you tell the game what stats your card is modifying

List of ModifierType:
* Additional - Modify the "Base" value of a stats, multiple level stack linearly (+1 > +2 > +3 > +4)
* Multiplier - Modify the "Multiplier" value of a stats, multiple level stack linearly (x2.0 > x3.0 > x4.0 > x5.0)
Prefer using "Compound" for value lower than 1, as it can caused negative value and lead to bugs otherwise.
* Compound - Modify the "Multiplier" value of a stats, multiple level stack multiplicatively (x2.0 > x4.0 > x8.0 > x16.0 or x0.5> x0.25 > x0.125) 


List of Stats:
* MaxHealth
* HealthRegen
* Defence
* DamageMitigation
* XPMultiplier
* PickUpDistance
* AdditionalProjectile
* ProjectilePiercing
* ProjectileLifeTime
* ProjectileSpeed
* ProjectileSize
* AreaSize
* KnockBack
* MoveSpeed
* AttackCoolDown
* AttackDelay
* Power
* CriticalChance
* CriticalDamage
* DashSpeed
* DashDuration
* DashDelay
* DashCoolDown
* DashCharge
* DashChargePerCoolDown
* GoldMultiplier        - Warning: The name is gonna be changed to "Gold" for 0.10
* SoulCoinMultiplier    - Warning: The name is gonna be changed to "SoulCoin" for 0.10
* MasteryGainMultiplier - Warning: The name is gonna be changed to "MasteryGain" for 0.10
* DefencePiercing
* DefenceShredding
* Corruption
* Purification
* SurvivorsTimerScale
* BonusAmmo
* AmmoCost
* ReloadSpeed
* Faith
* AnachronisticDuration
* CardDropChance_Tainted
* CardDropChance_Normal
* CardDropChance_Uncommon
* CardDropChance_Rare
* CardDropChance_Epic
* CardDropChance_Heroic
* CardDropChance_Ascended
* CardDropChance_Synergy
* CardDropChance_Evolution
* CardDropChance_Moon
* CardDropChance_Sun
* CardDropChance_Fire
* CardDropChance_Wind
* CardDropChance_Hunt
* CardDropChance_Wild
* CardDropChance_Void
* CardDropChance_Dark
* CardDropChance_Metal
* TalentChargeRate
* TalentChargeCost
* TalentChargeMaxCharge
* EnemyCount
* StageObjectiveRequirement

_this should also support modded stats names_




### NameOverride & DescriptionOverride
This is the place where you put your card Name and description

Stats card don't need description (as stats changement is automatically generated by the game)


The game support these language:

* "en" - English

* "de" - German

* "fr" - French

* "ko" - Korean

* "zh-Hans" - Simplified Chinese

* "ja" - Japanese

* "tr" - Turkish

* "pt-BR" - Brazilian portuguese

### DisableInRogMode & DisableInSurvivorsMode

set to true if you wish for a certain card to be disabled in either of these mode

This is useful if you have a card affecting Gold that would be useless in survivors mode

### CardHardRequirement & CardRequirement

This is where you set the requirements to obtain your card (Level, stats, other card, talents)

This will be explained later

### ModSource

Simply put the name of your mod there, this is to help players know the source of a soul-card

### CardExclusion & CardToRemove

CardExclusion - Name of card to ban when picking this card

can be used in card some card are mutually exclusive


CardToRemove - Name of card to remove from the player when picking this card

mainly used for weapon evolutions

### StatsToBans 
List the stats you wish to ban from the card pool

Any card with these stats will be banned upong picking this card

(this is a bit obsolete as card has a function to allow complexe bannish rules)

### AvatarLimitationList & CardAvatarLimitation
List the avatar that have a limitation for this card.


setting CardAvatarLimitation to:

"None" to ignore the list, 

"WhiteList" to only allow avatars in the list to obtain the card, 

"BlackList" to prevent avatars in the list from obtaining the card




