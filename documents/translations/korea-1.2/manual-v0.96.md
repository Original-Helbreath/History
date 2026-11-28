# Graphical MUD Helbreath Ver 0.96 Manual (English translation)

> Source: `documents/shipped/korea-1.2/헬브레스매뉴얼.doc` (Korean client, Net Power magazine disc, Feb 2000).
> Helbreath Ver 0.96 manual, 1999, by Siementech. Korean original.
> Translated 2026-11-27 by Claude. Translator notes are in square brackets.
> [The original's section numbering is partial: only "3." and "4-1" to "4-3" appear in the text; they are kept as given. "Graphical MUD" (그래픽 머드) is the Korean industry term of the time for a graphical online RPG.]

## Contents

- Storyline
- Introduction to Helbreath
- How to Connect, and Character Stats
- Game Controls
- Example of Play
- The Helbreath World
- Character Affiliation and Status
- Criminal Status and PK Penalties
- Combat
- Skills
- Items
- Magic
- Other Matters

## Storyline

In ages past, the continent of Helbreath was ruled by two absolute gods, Eldiniel and Aresien (given as "A resien" in the original [sic]). Below, they dealt with humankind through the temple of Erisommire on Mount Asgarde in the west of the continent; above, they governed the world of the twelve gods. In the "Age of the Descent of the Gods", when gods and humans dealt with one another directly, human culture flourished on the back of Divine Power, and the land was more fertile and bountiful than it had ever been.

**Helbreath Calendar year 2192: the "Prime Event"**

It is said that the conflict between the absolute gods Eldiniel and Aresien threw the world of the gods into great chaos. This "Prime Event" in the end severed all contact between humans and gods, and as time passed, the tales of the Age of the Descent of the Gods were buried in legend.

Equilibrium: the heart of the Helbreath continent, a peaceful region that had long enjoyed the protection and blessing of the gods. But once Divine Power was cut off, nature was no longer kind to humankind. Beasts grew savage and attacked people, and the once-fertile land dried up and turned to desert. People's hearts, too, were torn by strife and anguish; they were born and died crying out. In the end this led to a longing for the gods, and Equilibrium split into two sects, one worshipping Eldiniel and the other Aresien. They founded two separate city-states, Elvine and Aresden, and the land was divided.

Meanwhile, with the fall of the gods, the absolute evil Abaddon, who had been sealed by the gods in Abaddon, the Land of Ruin in the east of the continent, slowly began to regain his power, and the forces of evil grew ever stronger. Monsters of a form that could not be called human, which had once existed only in the darkness of hell, now raid the villages time and again. The sages say that the source of these creatures is Abaddon, the Land of Ruin. Since ancient times it has been known as a forbidden land. Many warriors went there and never returned; rumours about it are many and varied, but nothing has yet been confirmed. The power of evil is growing, while humans struggle on, locked in conflict with one another for power. Troubled times call for a hero: a hero with the strength to unite the city-states as one, to halt the spread of evil and destroy it...

Now... will you not become that hero?

## 3. Introduction to Helbreath

### Overview

We are pleased to introduce Helbreath, a graphical MUD of a new kind. Helbreath is the name of the continent on which the game takes place. As a player you will take part in the effort to end the religious war being fought in the Equilibrium region of the Helbreath continent.

Equilibrium is divided between the city-state of Elvine, which serves the absolute god Eldiniel, and the city-state of Aresden, which serves the absolute god Aresien. At first you play as a free traveller who belongs to neither city. In time, however, you will become a citizen of one of the two cities, defending it against invasion by the unbelievers and protecting its townsfolk from monster raids. May your faith and courage, your strength and your magic bring you victory in battle against your enemies.

### Features

Helbreath uses high-quality presentation rarely seen in earlier graphical MUDs: vivid 16-bit colour, smooth scrolling of the view, natural character movement and action, spectacular magic lighting effects, and thrilling sound effects. Together these maximise the sense of reality players feel in the game.

Earlier Korean graphical MUDs either cut down on character animations and facing directions in order to let players express individuality, or, for the sake of graphical effects, built systems in which individual expression was almost impossible. Helbreath delivers all of these elements: spectacular graphics and individual expression between players at the same time. In Helbreath you can create characters from a basic 6,144 combinations of hairstyle, hair colour, skin colour, gender and underwear colour. On top of this, a character's appearance changes with the clothes, weapons and shields worn during play, so you will meet millions of differently-looking characters in the game.

For character growth, Helbreath uses a combined level-and-skill system. A pure level system can be unreasonable, since a character's abilities jump suddenly on experience alone; a pure skill system can make characters hard to compare. Helbreath takes only the strengths of each. Players earn experience through their activities, and when they reach the required amount they gain a level. On each level-up you may raise the stats of your choice among the six stats, and each stat is linked to the maximum value of certain skills. The more a player uses a skill, the higher it rises, with its maximum limited by the related stat. In addition, the total of all skills cannot exceed a set limit.

## How to Connect, and Character Stats

### 4-1. Creating an Account

Download the client from the download section of the home page, www.helbreath.com (http://www.helbreath.com), or from the public file libraries of Chollian or Netsgo, install it and run the game. First-time players must first create an account. To do so, press the New Account button on the opening menu screen, fill in all the fields, then press the Create button at the bottom. If any field is left empty, if the password is shorter than 8 characters, if the password and the confirmation password do not match, or if the year of your date of birth is not 4 digits, the Create button is disabled and the account will not be created. If every value is entered correctly and no account with the same name already exists, the account is created.

### 4-2. Login

After creating an account, choose the Login menu and enter your account name and password. If the details are correct you will move to the character selection screen. If the password does not match you cannot connect. To change your password, use Change Password on the main menu.

### 4-3. Selecting, Creating and Deleting Characters, and Entering the Game

On the character screen the account owner can manage up to 4 characters. To make a new character, select an empty slot and press the Create New Character button. To delete a character, select it and press the Delete Character button. To enter the game with an existing character, select it and press the Play button, or double-click the character.

When creating a character, first choose its name and appearance. Then you must allocate its stats, which are described below.

- **Str - Strength:** The character's physical strength. Str is linked to the weight of items the player can carry, and a character can equip items weighing up to its Str. That is, a character with Str 20 can wear weapons, armour and shields of weight 20 or less. The higher your Str, the more bonus damage you get on top of the weapon's damage: with Str 100, a bonus of 20% of the weapon's damage is added. Unarmed blows also hit harder. Higher Str also makes swords and axes attack faster, and adds bonus damage to arrows (a stronger character can draw the bowstring further). Stamina is also affected by Str (Stamina = Str*2 + Level*2).
- **Vit - Vitality:** The character's life force. Vit determines the character's HP (Hit Points) (HP = Vit*2 + Level*2) and raises the range of HP recovered at regular intervals (HP rises by 1D(Vit/3) at each interval).
- **Dex - Dexterity:** The character's agility. Dex is related to the character's base defence rate. With no protective gear at all, a character's defence rate is 10 + (Dex/5). Dex is also linked to the limits of weapon skills: the maximum for skills such as Short Sword, Long Sword, Archery, Fencing, Axe and Shield is Dex*2. Skills are covered in more detail in the next chapter.
- **Int - Intelligence:** The character's intelligence. There may be Int requirements when a character learns magic or a new skill.
- **Mag - Magic:** The character's magical power, related to its magical abilities. Maximum mana is Mag*2 + Level*2, and the range of mana recovered is 1D(Mag) [original: "1Dmag"]. Skills such as Magic Resistance and Magic have a maximum of Mag*2.
- **Chr - Charisma:** The character's charisma. The higher your charisma, the more cheaply you can buy items. Above a certain value you can found a guild and become its Guildmaster, and you are treated better in other social activities.

Each time the player gains a level, 3 points may be distributed among the stats of their choice from the six stats.

## Game Controls

Once in the game, the player plays using the following commands.

### Basic Movement Commands

These cover the player's basic actions.

- **Move:** Left-click where you want to go and the player will move there.
- **Stop:** To stop while moving, hold down the right mouse button until you stop.
- **Run:** Move while holding Shift to run. A character needs SP (Stamina Points; "staminar Point" in the original [sic]) to run.
- **Switch combat/peace mode:** Press Tab to toggle, or click the sword icon at the bottom centre of the screen.
- **Attack (approach):** In combat mode, left-click the target you want to attack. If the target is out of range, you will move toward it.
- **Attack (in place):** When using a ranged weapon such as a bow, right-clicking is more convenient.
- **Telling friend from foe:** Hover the mouse cursor over a target to see its relationship to you. A target shown as Enemy is fair game. Take care with targets shown as Neutral or Friendly: attacking and killing them counts as PK.
- **Greet:** In peace mode, left-click the character you want to greet.
- **Forced attack:** To attack anyone regardless of whether they are friend or foe, hold Ctrl and click.
- **Change facing:** Right-click in the direction you want to face.

### Interface Commands

These cover the interface windows.

- **Open character window:** Press F5 or click the face icon at the bottom of the screen. Shows the character's level, experience, affiliation, stats, position coordinates and equipped items. You can also change your settings with the Level-Up Setting button at the bottom of the window.
- **Open inventory window:** Press F6 or click the bag icon at the bottom of the screen. Shows the items the character is carrying.
- **Equip an item:** Drag an item from the inventory window onto the character window, or drop it onto the face icon at the bottom of the screen. Items that cannot be equipped will not be.
- **Unequip an item:** Select and drag an equipped item from the character window and drop it onto the inventory window or the bag icon at the bottom of the screen.
- **Drop an item:** Drag the item and drop it outside the windows onto the screen [original: "화면의 외부", literally "outside the screen"]. For items with a quantity, such as Gold or arrows, you specify how many to drop.
- **Give an item:** Drag the item and drop it onto the character you want to give it to. If that character cannot accept the item, it falls at their feet.
- **Open magic window:** Press F7 or click the star icon at the bottom of the screen. The names of the spells in your available magic circles are shown. Select the circle you want, then click the spell's name; if you have enough mana, casting begins.
- **Use magic:** When casting is complete, left-click the target of the spell. If the spell succeeds, its effect will appear.
- **Cancel magic:** To cancel a spell after casting is complete, right-click.
- **Cast last spell:** Press F4 to cast the spell you used most recently.
- **Open skill window:** Press F8 or click the hand icon at the bottom of the screen. Shows the character's current skill levels; select a skill highlighted in blue to use it.
- **Open history window:** Press F9 or click the lips icon at the bottom of the screen. Shows past chat messages.
- **Window transparency:** To stop frequently used windows such as the magic or history window from blocking the view, press F11 to toggle window translucency.
- **Open system options window:** Press F10 or click the diskette icon at the bottom of the screen. Lets you change system settings.
- **Close a window:** Right-click the window.

### System Option Commands

These cover the functions inside the system options window.

- **Detail level:** Detail Level adjusts graphics quality. If the game runs slowly on your system, set this option to Low for faster performance, at the cost of lower screen quality.
- **Sound and music on/off:** Choose whether to use sound effects and background music.
- **Sound and music volume:** Set the volume of sound and music.
- **Music device:** Choose which of the installed MIDI devices to use. If your sound card's own MIDI is poor, you can use DirectMusic's software MIDI synthesiser (the Microsoft Synthesizer), a feature of DirectX 6.1, for better music. This uses more CPU, however, and may slow the game down.
- **Log Out:** To end the game and return to the main screen, press Log Out to disconnect and return to the opening menu.
- **Continue:** When you have finished changing settings and want to carry on playing, press Continue.

### NPC Commands

These cover the commands used when dealing with NPCs.

- **Buy items:** Click an NPC and then the "Trade" button. If the NPC sells items, a list of items is shown; select the item you want and confirm to buy it.
- **Sell items:** Drag the item you want to sell, drop it onto the NPC and click the "Sell" button. The item's sale price and remaining lifespan are shown; confirm to sell. Giving an item to an NPC that does not buy items has no effect.
- **Repair items:** Drag the item you want repaired, drop it onto the NPC and click the "Repair" button. The repair cost is shown; confirm to have it repaired. Giving an item to an NPC that cannot repair items has no effect.
- **Deposit items:** Drag the item and drop it onto the warehouse keeper to deposit it. Up to 120 items can be deposited.
- **Retrieve items:** To get a deposited item back, click the warehouse keeper and then the "Trade" button. A list of your deposited items appears; select the item you want back.
- **Use items:** Usable items are used by double-clicking them. If the item needs a target, click the target with the mouse cursor.
- **Talk:** Click an NPC and press the "Talk" button. Through conversation a character can receive quests or obtain information.

### Chat Commands

- **Enter and send a chat message:** Type the message and press Enter. Ordinary chat messages reach only the users within your visible screen.
- **Whisper on/off:** Type `/to ID`; if that user is online, whisper mode is set so that only the two of you can hear. To turn whisper mode off, type `/to`.
- **Check whether a user is online:** Type `/fi ID` to find out whether that user is connected.
- **View a user's profile:** Type `/pf ID` to see a short profile of that user.
- **Set your profile:** To set your current character's profile, type `/setpf 'profile text'`.
- **Shout to all:** To shout so that every user can hear, put `!` at the very start of the message. Shouts are shown in red and appear at the top left of the screen if the history window is not open. Each shout costs 5 SP; with no SP the message is treated as ordinary chat.
- **Shout to your side:** To shout so that only your side hears, put `~` at the very start of the message. These shouts are shown in blue and appear at the top left of the screen if the history window is not open. Each shout costs 5 SP; with no SP the message is treated as ordinary chat.
- **Guild shout:** To shout so that only members of your guild hear, put `@` at the very start of the message. Guild shouts are shown in green and appear at the top left of the screen if the history window is not open. Each shout costs 5 SP; with no SP the message is treated as ordinary chat.
- **Count all users online:** Type `/who`.
- **Give another player a good rating:** Type `/rep+ ID` to give that player a good rating. These ratings are used by the operators as a basis for judgement.
- **Give another player a bad rating:** `/rep- ID`

## Example of Play

Before the more detailed explanations, here is a short example of play.

When you first enter the game, you should first set your level-up settings. The level-up setting decides in advance which stats you want raised when you gain a level. Allocate all 3 assigned points and press the Ok button. You can change the level-up setting at any time.

Follow the road up from the first map and you reach a fork. Going up to the left leads to a portal to the city-state of Aresden; going up to the right leads to a portal to the city-state of Elvine. Players choose the town they want to start in and go there.

Once in town, the player can equip the dagger already in their possession and hunt monsters to gain experience and Gold. Slimes, Giant Ants and Orcs are suitable monsters for beginners to hunt. The more you use the dagger and land hits, the more your Short Sword skill gradually rises, and with it your blade's hit rate. With money earned from hunting, players can buy clothes and potions at the shop, and weapons, armour and shields at the blacksmith. Weapons and armour have weight limits, so at first many of them cannot be used. Raising Str when you level up lets you use heavier weapons and armour. If you want to raise weapon-related skills, raise Dex when you level up.

If the character grows and its Int and Mag become high, it can visit the wizard in the Wizard Tower to learn magic. To learn each spell you must meet its Int and Gold requirements.

Once learned, a spell can be used as long as you have enough mana. Note that the higher the circle, the lower the spell's success rate and hit rate. The Magic skill rises with each successful spell and can be raised up to Mag*2. If you want to grow your character as a mage, raise Int and Mag when you level up.

Once a character reaches level 5 or higher, it can choose one of the two towns and become a citizen of that town. Without citizenship, a character cannot grow beyond level 15. To become a citizen, apply for citizenship at the City Hall. If your level is too low or you are in a criminal state, you cannot obtain citizenship. Once you have citizenship, your character belongs to that town and is hostile to players belonging to the other town. Citizen characters can fight players of the other town legitimately. Killing a neutral traveller character with no town affiliation counts as PK and incurs a penalty, but fighting between players of different towns is recognised as legitimate combat. Winning a fight against a player of the other town earns experience in proportion to the fallen player's level.

When the character grows to level 20 and charisma 20 or higher, it can found its own guild at the Guild Hall, become Guildmaster, recruit its own guild members and run the organisation.

Beyond that, enjoying the many events and adventures that occur, your character arms itself with sword and magic and grows, today as ever, for the sake of peace on the Helbreath continent.

## The Helbreath World

In the beta version, Helbreath consists of three main maps. In the centre is Middleland ("Middle Land" in the original), through which the Abaddon River flows; to the north lies the city-state of Elvine and to the south the city-state of Aresden.

Elvine and Aresden each have the following public buildings, whose functions are as follows.

- **Town Portal:** The Town Portal is the fixed teleport gate through which those using the Recall spell, and newly arriving travellers from outside, enter the town.
- **City Hall:** The City Hall runs the city's affairs. Visit it to obtain citizenship or to collect a reward.
- **Cathedral:** The interior is not yet implemented in the beta version.
- **Guild Hall:** Visit the Guild Hall to found or disband a guild, or to buy a guild membership application form or a guild withdrawal form.
- **Barrack:** The interior is not yet implemented in the beta version.
- **Shop:** Sells general goods; various potions, clothing, footwear and so on can be bought and sold here.
- **Blacksmith:** The Blacksmith is where weapons and armour can be bought and sold.
- **Wizard Tower:** Visit the Wizard Tower to learn magic. To learn magic you need sufficient Int and Gold.
- **Warehouse:** Visit the Warehouse to deposit or retrieve items.
- **Inn:** The interior is not yet implemented in the beta version.
- **Pub:** The interior is not yet implemented in the beta version.
- **Prison:** The interior is not yet implemented in the beta version.
- **Entrance to the MiddleLand:** The entrance to Middleland. Through it the player can go to Middleland, and can also cross Middleland to reach the other town.

## Character Affiliation and Status

- **Traveler (unaffiliated):** A newly created character is an unaffiliated traveller who belongs to no town. In this state you are neutral toward the people of both towns, and attacking and killing any player at all counts as PK and incurs a penalty. In other words, as an unaffiliated traveller you must never attack players; hunt only monsters. In this state you cannot grow beyond level 15.
- **Civilian:** A traveller of level 5 or higher becomes a citizen of a city by applying for citizenship at its City Hall. The level limit is lifted and you can take part in the city's economic activities. In this state you are neutral toward travellers and hostile toward players of the other town. Killing a traveller or a citizen of your own city counts as PK and incurs a penalty, but killing a player shown as Enemy when you hover the cursor over them, such as a player of the other town or a criminal, is legitimate combat and earns experience and a reward.
- **Guildsman:** A player with citizenship becomes a guild member when given permission by a Guildmaster. Guild members, too, may legitimately fight players of the other town.
- **Guildmaster:** A citizen of level 20 and charisma 20 or higher who founds a guild at the Guild Hall becomes its Guildmaster and can recruit guild members. Guildmasters, too, may legitimately fight players of the other town.

\* Other ranks are not implemented in the beta version.

## Criminal Status and PK Penalties

A character's criminal status starts at Innocent, the blameless state, and drops to Criminal, Murderer and Slaughterer according to the number of PKs committed. If a character kills a player not shown as Enemy, it receives a PK penalty and at the same time drops to criminal status or worse. The worse your criminal status, the heavier the disadvantages when you die, such as losing more items and experience.

**PK penalty:** Disadvantages such as reduced stats or a large loss of experience. Because of balancing adjustments in the beta version, the details have not yet been finalised.

## Combat

The player can toggle between combat and peace mode with the Tab key or by clicking the sword icon. In combat mode, moving the cursor over a target shows its relationship to you.

| Relationship | Description |
|---|---|
| Neutral | If you are an unaffiliated traveller, all other characters are shown as Neutral. If you have citizenship, other travellers are Neutral. Never attack and kill them; killing one earns you a PK penalty. |
| Friendly (same side) | If you have citizenship, players of the same city are shown as Friendly. Again, never attack and kill them; killing one earns you a PK penalty. |
| Enemy | A target shown as Enemy is one you may attack freely. This includes ordinary monsters, players of the other town, criminals and so on. |
| Your guild member | A member of the guild you belong to. Naturally you must not attack them. |
| Your Guildmaster | The Guildmaster of the guild you belong to. You must not attack them. |
| Other guild member | A member of a different guild in the same town. You must not attack them. |

Clicking a target shown as Enemy starts a fight. Methods of combat include unarmed fighting, short sword attacks, long sword attacks, fencing attacks, axe attacks, bow attacks and magic attacks. An attack is effective when you know the method of combat, that is, the skill. Their characteristics are as follows.

- **Unarmed combat:** Attacking with bare hands, using the Hand Attack skill. Because the hands are bare, blows are fast but damage is low. Damage rises with Str. Attacks also make no noise.
- **Short sword attack:** Attacking with daggers. Compared with long swords, attacks are faster and the hit rate against medium and small monsters, including players, is high. Damage, however, is not very high.
- **Long sword attack:** Attacking with long swords and two-handed swords. Compared with daggers, attacks are slower and the hit rate against medium and small monsters is slightly lower, but it is a powerful attack that can deal a lot of damage at once. A successful long sword attack needs high Str and Dex, plus skill improved through repeated use of the weapon.
- **Fencing attack:** An attack method between daggers and long/two-handed swords: attacking with a fencing sword, which does more damage than a dagger and is faster than a long sword.
- **Axe attack:** Axe-type weapons are not yet implemented in the beta version.
- **Bow attack:** If you have learned Archery you can make bow attacks; you must have arrows to shoot. Shooting is fairly fast compared with other weapons, and although damage is not high, it has the advantage of attacking from a distance.
- **Magic attack:** Attacking with magic. To use magic you must first learn it, and you must have enough mana to cast it. Mana limits make it hard to cast spells in quick succession, but magic is powerful enough to incapacitate other players.

### Attack Hit Rate

In combat, your proficiency in the skill tied to the attack method is your hit rate. That is, unarmed attacks use the Hand Attack skill, daggers use the Short Sword skill, and bow attacks use the Archery skill. The final hit rate is calculated from your hit rate and the opponent's defence rate, and a dice roll decides whether you hit. A character's base defence rate against physical attacks (unarmed, bow, sword, axe) is Dex, and armour adds to the defence rate.

For magic attacks, the Magic Circle Rating of the attack spell used is both its success rate and its hit rate, and the target's Magic Resistance skill is its defence rate.

**Final attack hit rate**

| Defence rate \ Hit rate | 0% | 50% | 100% |
|---|---|---|---|
| 0% | 0% | 50% | 100% |
| 50% | 0% | 38% | 75% |
| 100% | 0% | 25% | 50% |

[Table layout reconstructed from flattened text: hit rate across the top, defence rate down the side.]

## Skills

A newly created character knows only three skills: Magic Resistance, Magic, and Short Sword. All other skills are at 0%, and while a skill is at 0% it will not rise however much you use it. So, to learn a skill you do not know, the player can gain a basic level in it by reading a document that describes how to perform it. For example, to learn the Long Sword skill, buy a Long Sword Manual at the blacksmith and double-click it; the skill level changes from 0% to 20%, and from then on you can use long swords and two-handed swords effectively.

The more you use a skill, the higher it rises. For weapons, each hit you land, and for magic, each successful spell, raises the skill count; when it reaches a set amount, the skill goes up. However, each skill has a maximum tied to a stat, and it will not rise beyond the limit that stat sets.

| Skill | Description |
|---|---|
| Mining | Extracts the various minerals needed to make items such as weapons and shields. You need a pickaxe to mine. Double-click the pickaxe, then click a mine wall, and you obtain minerals according to your skill level. Maximum is Str * 2. (Not implemented in the beta version.) |
| Fishing | If you have a fishing rod, you can catch fish by fishing. Maximum is Dex * 2. |
| Farming | Buy seeds at the shop and sow them on farmland; after a while you get a harvest according to your Farming skill. Maximum is Int * 2. (Not implemented in the beta version.) |
| Magic Resistance | Defence against magic attacks. The higher your Magic Resistance, the better your chance of avoiding magic attacks. Maximum is Mag * 2. |
| Magic | The ability to cast magic. The higher your Magic skill, the higher your spells' success rate and hit rate, and the higher your mana. Also, with Mag 100, a bonus of 30% of the spell's damage is added. Maximum is Mag * 2. |
| Hand Attack | The skill of attacking without a weapon. Maximum is Str * 2. Damage rises as Str increases. |
| Archery | The skill of handling a bow, related to arrows' hit rate. Maximum is Dex * 2. A bow's attack power is also related to Str. |
| Short Sword | The skill of using daggers. Maximum is Dex*2. |
| Long Sword | The skill of handling long swords and two-handed swords. Maximum is Dex*2. |
| Fencing | The skill of handling fencing swords. Maximum is Dex*2. |
| Axe | The skill of handling maces and axes. Maximum is Dex*2. (Not implemented in the beta version.) |
| Shield | The skill of using a shield. Maximum is Dex*2. Simply carrying a shield raises your base defence, and when a shield use succeeds, the damage from an attack that hits you is reduced. |
| Alchemy | Lets you make various reagents yourself. Making a reagent requires ingredients. Maximum is Int * 2. (Not implemented in the beta version.) |
| Weapon Manufacturing | The skill of making weapons yourself. The higher the skill, the better the durability and performance of the weapons made. Maximum is Str * 2. (Not implemented in the beta version.) |
| Cooking | The skill of making simple food. The higher the skill, the better the food tastes and the better its effect when eaten. Maximum is Int * 2. (Not implemented in the beta version.) |
| First Aid | With First Aid you can restore your health even without healing potions or other items, though recovery takes time. Maximum is Dex * 2. (Not implemented in the beta version.) |
| Stealing | The skill of stealing items from other players. Maximum is Dex * 2. (Not implemented in the beta version.) |
| Musicianship | The skill of singing; it requires a bow [unclear: 활이 필요하다 - 활 means "bow"; possibly a typo for an instrument]. The higher the skill, the more pleasant the song, raising the listeners' stamina. A song sung with low skill, however, may lower the listeners' stamina. Maximum is Int * 2. (Not implemented in the beta version.) |
| Item Appraisal | The skill of obtaining information about items. Maximum is Int * 2. (Not implemented in the beta version.) |
| Pretend Corpse | The skill of playing dead. At a high level it can fool a pursuing monster. Maximum is Int * 2. |
| Detect Nearby Objects | Lets you sense players or mobs in areas you cannot see. The higher the skill, the wider the area sensed. Maximum is Int * 2. (Not implemented in the beta version.) |
| Item Search | Marks items on the ground that are too small to see easily. Maximum is Int * 2. (Not implemented in the beta version.) |
| Armour Manufacturing | Lets you make armour and shields yourself. Maximum is Str * 2. (Not implemented in the beta version.) |

More skills may be added.

## Items

These are the items that appear in the Helbreath beta version. Equippable items can be equipped only if their weight does not exceed your Str.

[SM = small and medium monsters; L = large monsters. Damage is given as dice, e.g. 1D4.]

| Item name | Effect | Notes |
|---|---|---|
| Red Potion (붉은색 시약) | Restores 2D12 + 5 HP. | Available at the shop. 10 Gold |
| Blue Potion (푸른색 시약) | Restores 2D12 + 5 MP. | Available at the shop. 10 Gold |
| Green Potion (녹색 시약) | Restores 2D12 + 5 SP. | Available at the shop. 10 Gold |
| Baguette | Stores up 1D6 + 2 HP, added to the HP recovered at the next interval. | Bought at the shop or created by magic. 5 Gold |
| Meat | Stores up 1D12 HP, added to the HP recovered at the next interval. | Bought at the shop or created by magic. 5 Gold |
| Map | Double-click it outside a building to show your position on the map. | Bought at the shop. 5 Gold |
| Fishing Rod | Double-click the rod, then click the water's edge or a fish, to fish. | Bought at the shop. 100 Gold |
| Fishing Manual | Used when first learning the Fishing skill. Of no further use once learned. | Bought at the shop. 100 Gold |
| Pretend Corpse Manual | Buy and use it to learn the Pretend Corpse skill. Double-clicking it raises the skill level from 0% to 20%, making the skill usable. Of no further use once learned. | Available at the Blacksmith. 100 Gold |
| Archery Manual | Buy and use it to be able to use bows. Double-clicking it raises the Archery skill level from 0% to 20%, making the skill usable. | Available at the Blacksmith. 100 Gold |
| Shield Manual | Buy and use it to be able to use shields. Double-clicking it raises the Shield skill level from 0% to 20%, making the skill usable. | Available at the Blacksmith. 100 Gold |
| Long Sword Manual | Buy and use it to be able to use long swords and two-handed swords. Double-clicking it raises the skill level from 0% to 20%, making the skill usable. | Available at the Blacksmith. 100 Gold |
| Fencing Manual | Buy and use it to be able to use fencing swords. Double-clicking it raises the skill level from 0% to 20%, making the skill usable. | Available at the Blacksmith. 100 Gold |
| Vest (W) (조끼) | Comes in 8 colours; women only. Raises defence rate by 2%. | Bought at the shop. 20 Gold |
| Shirt (W) | Comes in 8 colours; women only. Raises defence rate by 2%. | Bought at the shop. 10 Gold |
| Trousers (W) (바지) | Comes in 8 colours; women only. Raises defence rate by 2%. | Bought at the shop. 10 Gold |
| Overgarment (M) (겉옷) | Comes in 8 colours; men only. Raises defence rate by 2%. | Bought at the shop. 20 Gold |
| Shirt (M) | Comes in 8 colours; men only. Raises defence rate by 2%. | Bought at the shop. 10 Gold |
| Trousers (M) (바지) | Comes in 8 colours; men only. Raises defence rate by 2%. | Bought at the shop. 10 Gold |
| Padded Armor (W)/(M) | Armour; buy the type for your gender. Raises defence rate by 5%. | Bought at the Blacksmith. 80 Gold |
| Hide Armor (W)/(M) | Armour; buy the type for your gender. Raises defence rate by 8%. | Bought at the Blacksmith. 100 Gold |
| Leather Armor (W)/(M) | Armour; buy the type for your gender. Raises defence rate by 10%. | Bought at the Blacksmith. 140 Gold |
| Studded Armor (W)/(M) | Armour; buy the type for your gender. Raises defence rate by 15%. | Bought at the Blacksmith. 180 Gold |
| Scale Mail (W)/(M) | Armour; buy the type for your gender. Raises defence rate by 20%. | Bought at the Blacksmith. 250 Gold |
| Brigandine Armor (W)/(M) (브리겐딘 아머) | Armour; buy the type for your gender. Raises defence rate by 25%. | Bought at the Blacksmith. 380 Gold |
| Chain Mail (W)/(M) | Armour; buy the type for your gender. Raises defence rate by 30%. | Bought at the Blacksmith. 450 Gold |
| Boots | Unisex. Comes in 8 colours. Raises defence rate by 2%. | Bought at the shop. 10 Gold |
| Dagger | A Short Sword weapon. Attack 1D4 against small and medium monsters (SM), 1D3 against large monsters (L). Attack speed: 2 | Bought at the Blacksmith. 25 Gold. Hit rate -10% against large monsters. |
| Short Sword | A Short Sword weapon. SM: 1D6, L: 1D4. Attack speed: 4 | Bought at the Blacksmith. 50 Gold. Hit rate -5% against large monsters. |
| Main Gauche (망고슈) | A Short Sword weapon. SM: 1D6, L: 1D4. Attack speed: 4 | Bought at the Blacksmith. 50 Gold. Hit rate -2% against large monsters. |
| Gradius (그라디우스) | A Short Sword weapon. SM: 1D6, L: 1D6. Attack speed: 4 | Bought at the Blacksmith. 90 Gold. Hit rate -2% against large monsters. |
| Long Sword | A Long Sword weapon. SM: 1D8, L: 1D10. Attack speed: 6 | Bought at the Blacksmith. 150 Gold. Hit rate -1% against small and medium monsters. |
| Sabre (세이버) | A Long Sword weapon. SM: 1D8, L: 1D8. Attack speed: 5 | Bought at the Blacksmith. 150 Gold. Hit rate -1% against small and medium monsters. |
| Scimitar (시미타) | A Long Sword weapon. SM: 1D8, L: 1D12. Attack speed: 6 | Bought at the Blacksmith. 200 Gold. Hit rate -1% against small and medium monsters, +3% against large monsters. |
| Falchion (팔치온) | A Long Sword weapon. SM: 1D8, L: 2D6. Attack speed: 6 | Bought at the Blacksmith. 250 Gold. Hit rate -1% against small and medium monsters, +3% against large monsters. |
| Esterk (에스터크) | A Fencing weapon. SM: 1D7, L: 1D10. Attack speed: 5 | Bought at the Blacksmith. 200 Gold |
| Rapier | A Fencing weapon. SM: 1D7, L: 1D7. Attack speed: 4 | Bought at the Blacksmith. 300 Gold |
| Broad Sword | A Long Sword weapon. SM: 1D10, L: 2D6. Attack speed: 6 | Bought at the Blacksmith. 250 Gold. Hit rate -3% against small and medium monsters, +2% against large monsters. |
| Bastard Sword | A Long Sword weapon. SM: 2D5, L: 2D7. Attack speed: 6 | Bought at the Blacksmith. 300 Gold. Hit rate -4% against small and medium monsters, +3% against large monsters. |
| Claymore | A Long Sword weapon. SM: 2D6, L: 2D8. Attack speed: 7 | Bought at the Blacksmith. 400 Gold. Hit rate -5% against small and medium monsters, +4% against large monsters. |
| Great Sword | A Long Sword weapon. SM: 2D8, L: 2D10. Attack speed: 8 | Bought at the Blacksmith. 500 Gold. Hit rate -8% against small and medium monsters, +5% against large monsters. |
| Flameberge (플램버그) | A Long Sword weapon. SM: 2D10, L: 2D12. Attack speed: 10 | Bought at the Blacksmith. 700 Gold. Hit rate -15% against small and medium monsters, +10% against large monsters. |
| Dragon Slayer | A Long Sword weapon. No information known. | No information known. |
| Excalibur | A Long Sword weapon. No information known. | No information known. |
| Short Bow | An Archery weapon. Requires arrows. Damage depends on the type of arrow, and high Str adds bonus damage. Attack speed: 3 | Bought at the Blacksmith. 100 Gold. Hit rate +5% against small and medium monsters. |
| Long Bow | An Archery weapon. Requires arrows. Damage depends on the type of arrow, and high Str adds bonus damage. Attack speed: 4 | Bought at the Blacksmith. 100 Gold. Hit rate +5% against large monsters. |
| Arrow | Consumed when using a bow. Attack 1D4. | Bought at the Blacksmith. 100 Gold. Hit rate +5% against large monsters. [Notes appear copied from the Long Bow row in the original.] |
| Poison Arrow | Consumed when using a bow. Attack 1D4. Poisons the target it hits. | No information known. |
| Wood Shield | A Shield-skill weapon [sic: the original calls shields "weapons"]. Even without the Shield skill, equipping it raises defence rate by 8%. When you are attacked and a shield use succeeds, the damage is reduced. | Bought at the Blacksmith. 50 Gold |
| Leather Shield | A Shield-skill weapon. Even without the Shield skill, equipping it raises defence rate by 10%. When you are attacked and a shield use succeeds, the damage is reduced. | Bought at the Blacksmith. 100 Gold |
| Targe Shield (타지 실드) | A Shield-skill weapon. Even without the Shield skill, equipping it raises defence rate by 13%. When you are attacked and a shield use succeeds, the damage is reduced. | Bought at the Blacksmith. 150 Gold |
| Scutum Shield (스쿠텀 실드) | A Shield-skill weapon. Even without the Shield skill, equipping it raises defence rate by 16%. When you are attacked and a shield use succeeds, the damage is reduced. | Bought at the Blacksmith. 200 Gold |
| Bronze Shield | A Shield-skill weapon. Even without the Shield skill, equipping it raises defence rate by 18%. When you are attacked and a shield use succeeds, the damage is reduced. | Bought at the Blacksmith. 250 Gold |
| Iron Shield | A Shield-skill weapon. Even without the Shield skill, equipping it raises defence rate by 22%. When you are attacked and a shield use succeeds, the damage is reduced. | Bought at the Blacksmith. 300 Gold |
| Large Shield | A Shield-skill weapon. Even without the Shield skill, equipping it raises defence rate by 26%. When you are attacked and a shield use succeeds, the damage is reduced. | Bought at the Blacksmith. 500 Gold |
| Knight Shield | A Shield-skill weapon. Even without the Shield skill, equipping it raises defence rate by 30%. When you are attacked and a shield use succeeds, the damage is reduced. | Bought at the Blacksmith. 700 Gold |
| Tower Shield | A Shield-skill weapon. Even without the Shield skill, equipping it raises defence rate by 35%. When you are attacked and a shield use succeeds, the damage is reduced. | Bought at the Blacksmith. 1000 Gold |

## Magic

To use magic you must first learn it, and you must have enough mana when casting. The higher the magic circle, the lower the success rate and hit rate. The spells implemented in the beta version are as follows.

[Spell names are in English in the original.]

### Magic Circle 1

| Spell name | Requirements to learn | Mana cost | Effect |
|---|---|---|---|
| Magic Missile | Int 18, Gold 100 | 8 | Deals 1D8 damage to the chosen target. |
| Heal | Int 20, Gold 150 | 15 | Restores 2D6 + 10 HP. |
| Create Food | Int 18, Gold 120 | 18 | Creates food. |
| ? | ? | ? | ? |

### Magic Circle 2

| Spell name | Requirements to learn | Mana cost | Effect |
|---|---|---|---|
| Energy Bolt | Int 24, Gold 300 | 15 | Deals 2D4+1 damage on a direct hit, plus 2D4+1 damage to targets within radius 2. |
| Staminar Drain [sic] | Int 22, Gold 200 | 14 | 4D6 + 10 on a direct hit; reduces the SP of players within radius 3 of the chosen spot by 2D6 + 5. |
| Recall | Int 20, Gold 100 | 15 | Returns you to the town you belong to. You must target yourself; it has no effect if you have no affiliation. |
| Magic Shield | Int 26, Gold 300 | 20 | The chosen target blocks all physical attacks for 1 minute. It does not block bow or magic attacks. |
| ? | ? | ? | |

### Magic Circle 3

| Spell name | Requirements to learn | Mana cost | Effect |
|---|---|---|---|
| Fire Ball | Int 26, Gold 600 | 27 | 2D6+2 on a direct hit, plus 2D6+2 damage to targets within radius 2. |
| Great Heal | Int 28, Gold 600 | 24 | Adds 4D10+20 HP to the target. |
| Staminar Recovery [sic] | Int 20, Gold 500 | 20 | 4D8+8 on a direct hit; raises the SP of targets within radius 3 by 2D6+5. |
| Protection From N.M | Int 20, Gold 300 | 22 | Blocks all arrow attacks for 1 minute. |
| Hold Person | Int 26, Gold 600 | 24 | Prevents the target hit from moving for 30 seconds. It wears off if the target is attacked. |
| Possession | Int 26, Gold 500 | 25 | Brings you an item lying some distance away. |
| Poison | Int 29, Gold 800 | 28 | Poisons the target. A poisoned target gradually loses HP. Has no effect on monsters. |

### Magic Circle 4

| Spell name | Requirements to learn | Mana cost | Effect |
|---|---|---|---|
| Fire Strike | Int 34, Gold 1000 | 36 | Deals 2D8+3 on a direct hit and 2D8+3 damage to targets within radius 2. |
| Summon Creature | Int 38, Gold 1000 | 30 | Click the character who will be its master, and a summoned creature appears. |
| Invisibility | Int 30, Gold 800 | 22 | The chosen target is invisible for 1 minute. It wears off if the target attacks or casts a spell. |
| Protection From Magic | Int 32, Gold 1000 | 30 | Blocks all magic attacks for 1 minute. It cannot block Fire Field, since that is fire, not magic. |
| Detect Invisibility | Int 30, Gold 700 | 23 | Makes all invisible characters near the chosen spot visible. |
| Paralyze | Int 36, Gold 1200 | 30 | Paralyses the chosen target for 30 seconds. Paralysis ends only when the time runs out; being attacked does not end it. |
| Cure | Int 35, Gold 1000 | 32 | Cures a poisoned target. |
| Lightning Arrow | Int 38, Gold 1200 | 32 | Deals 4D6+5 damage on a direct hit. |

### Magic Circle 5

| Spell name | Requirements to learn | Mana cost | Effect |
|---|---|---|---|
| Fire Wall | Int 46, Gold 1400 | 45 | Creates a wall of fire. |
| Fire Field | Int 48, Gold 1600 | 48 | Creates fire over a 3*3 area. |
| ? | ? | ? | ? |

[The original has five "?" cells in this last row for four columns.]

Spells of the 5th circle and above are not yet implemented. [sic: Circle 5 spells are listed above; probably meant above the 5th circle.]

## Other Matters

If you have any questions or suggestions during the game, please post them on the bulletin board on our home page.

www.helbreath.com (http://www.helbreath.com)
