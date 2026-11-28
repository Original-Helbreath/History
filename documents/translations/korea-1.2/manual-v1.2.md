# Helbreath Manual v1.2 (English translation)

> Source: `documents/shipped/korea-1.2/헬브레스 매뉴얼 v1.2.htm` (Korean client, Net Power magazine disc, Feb 2000).
> Version 1.2, 1999, Siementech. Korean original; translated 2026-11-27 by Claude.
> Translator notes are in square brackets. The HTML contains no image references.

Graphic MUD Helbreah [sic: "Helbreath"] V1.2
www.helbreath.com
Copyright © 1999 SIEMENTECH.CO.,LTD & 3D-COMNET.CO.,LTD

## 1. Changes in V1.2

- The calculations for spell success rate and hit rate have been separated. High-circle spells have a lower success rate, but once the cast succeeds they use the same hit rate as any other spell, so high-circle spells are now more useful. For details, see the "Attack and Defence" section of this document.
- The Alchemy, Mining and Staff Attack skills have been added. For details, see the "Skill Details" section of this document.
- If your weapon skill is at 100%, you can use critical attacks [필살기, literally "certain-kill technique"]. See the critical attack section of this document.
- Dungeon level 3 has been added. Characters of level 50 or below are recalled when they enter.
- A new monster, the "Lich", has been added. It is found only on dungeon level 3, and killing a Lich sometimes yields special items that cannot be bought in shops.
- Ring and necklace items have been added.
- Staves, items for spellcasters, have been added. A staff has attack power on par with a short sword, lets you cast spells while holding it, and depending on the type may reduce mana consumption.

## 2. How to Play

### 2-1. Managing Accounts and Characters

1. **Creating an account** – On the main menu, press the Create New Account button to open the account creation window, fill in the details correctly, then press the Create button to create a new account. The account will not be created if an account with the same name already exists or the details entered are not valid.
   *What is an account?* An account is the ID name you use, together with your password, to log in. It is completely separate from the name of the character you use in the game.
2. **Logging in (connecting to the game)** – Press the Login button on the main menu and enter your account name and password to move to the character selection screen.
3. **Changing your password** – Press the Change Password button on the main menu to open the password change window, enter your account name, your current password and the password you want to change to, then press the Change button. If anything entered is wrong, the password will not be changed.
4. **Selecting a character and connecting** – In the character selection window shown after login, select the character you want to play and you will enter the game with that character. Selecting an empty slot lets you create a new character.
5. **Creating a character** – Selecting an empty slot in the character selection window opens the character creation window. Set the character's name and stats there, then create the character. One account can hold up to 4 characters.
6. **Deleting a character** – In the character selection window, select the character you want to remove and press the Delete Character button. A deleted character cannot be restored, so be careful.

### 2-2. Basic Controls

7. **Moving** – Click the spot you want to move to with the left mouse button. To stop while moving, hold down the right mouse button for 1–2 seconds.
8. **Talking** – Type the message you want to say, then press Enter.
9. **Shouting to everyone** – Type "!" at the very start of the message. Shouting to everyone requires level 15 or higher and 5 SP.
10. **Setting a whisper** – Type "/to CharacterName" to set a whisper; messages you type after that go only to the whisper partner. To cancel, type "/to" once more.
11. **Guild message** – Type "@" at the very start of the message to send it only to members of your guild.
12. **Shouting to your side** – Type "~" at the very start of the message to send it only to your own side.
13. **Switching combat / peace mode** – Click the sword-shaped attack mode icon at the bottom of the screen, or press Tab, to toggle. When it shows red you are in combat mode, and you can attack in this state.
14. **Attacking** – When you point the mouse at a target and "Enemy" or "Threat" appears under its name, you can attack it. To attack a player, hold Ctrl and press the left mouse button. An attack made with Ctrl held is a forced attack, so it will also hit targets marked Neutral or Friendly. If your skill with the weapon you are using is 100%, you can use a critical attack by holding Alt.
15. **Attacking in place** – In combat mode, right-clicking a target makes you attack from where you stand without moving, if you have a long-range weapon such as a bow. With short-range weapons such as swords, you cannot attack in place when the target is out of range.
16. **Greeting** – In peace mode, hold Ctrl and press the left mouse button.
17. **Turning safe attack mode on/off** – Press Home on the keyboard to toggle. When the attack mode icon shows yellow it is active, and you will not damage Friendly (allied) or Neutral characters. However, your attack power drops to about 50%.
18. **Changing facing** – Place the cursor in the direction you want to face and press the right mouse button.
19. **Opening the character window** – Click the face-shaped icon at the bottom of the game screen, or press F5. The character window shows the character's name, allegiance, status, stats and so on. Press the window's Level-up setting button to change how stat increases are distributed when you level up.
20. **Opening the inventory window** – Click the bag-shaped icon at the bottom of the game screen, or press F6. You can see the items you are carrying.
21. **Opening the magic window** – Click the magic-circle icon at the bottom of the game screen, or press F7. The spells the character can use are listed by circle.
22. **Opening the skill window** – Click the hand-shaped icon at the bottom of the game screen, or press F8. The levels of the skills the character has learned are shown.
23. **Opening the chat window** – Click the lips-shaped icon at the bottom of the game screen, or press F9. You can view past chat messages.
24. **Opening the system window** – Click the diskette-shaped icon at the bottom of the game screen, or press F10. You can adjust game options, or quit the game and disconnect.
25. **Equipping and unequipping items** – Drag an item from the inventory window and drop it on the character status window to equip it; do the reverse to unequip it.
26. **Using items** – Double-click a usable item in the inventory window.
27. **Dropping items** – Select the item you want to discard in the inventory window, drag it and drop it outside the window [literally "outside the screen"].
28. **Giving items** – Drag an item and drop it on the person you want to give it to.
29. **Using magic** – Selecting a spell in the magic window starts casting; once casting finishes, choose a location to cast the spell. To cancel the spell after casting, press the right mouse button.
30. **Using skills** – Click a usable skill in the skill window. The method of use may differ depending on the skill.
31. **Checking whether a player is online** – Type "/fi CharacterName" to find out whether that character is connected to the current game server. If the character is in the game but connected to a different server, a message saying they are not connected is shown.
32. **Setting and viewing character profiles** – Type "/setpf ProfileText" to set your current character's profile. To view another player's profile, type "/pf CharacterName".

| Key | Effect |
|---|---|
| Tab | Switch combat / peace mode |
| Home | Toggle safe attack mode |
| Insert | Drink a red potion (restores HP) |
| Delete | Drink a blue potion (restores mana) |
| F4 | Cast the most recently used spell |
| F11 | Toggle translucency of the magic and chat windows |
| F1 | Toggle help window |
| F5 | Toggle character window |
| F6 | Toggle inventory window |
| F7 | Toggle magic window |
| F8 | Toggle skill window |
| F9 | Toggle chat window |
| F10 | Toggle system options menu window |
| Ctrl | Attack players; forced attack mode |
| Alt | Critical attack. Only works when a critical attack is available. |

## 3. Character Stats

Each character has 6 stats, and the value of each stat determines the character's nature. Each time a character gains a level, they can add 3 points to chosen stats. Each stat has a value between 10 and 200.

1. **STR (strength)** – The character's physical strength. Strength is linked to the maximum weight of items the character can carry, to stamina, and to the weight of items the character can equip. The stronger the character, the faster they use weapons, and bonus damage is added on top of the weapon's damage.
2. **VIT (vitality)** – The character's life force. Vitality determines the character's Hit Points, and the higher it is, the more HP is regenerated.
3. **DEX (dexterity)** – The character's agility. The higher the dexterity, the higher the character's weapon hit rate and defence rate.
4. **INT (intelligence)** – The character's intelligence. The higher the intelligence, the higher the grade of spells the character can learn.
5. **MAG (magic)** – The character's magical power. The higher it is, the more mana the character has and the more mana is regenerated. Higher magic also raises spell success rates and, for attack spells, adds bonus damage.
6. **CHR (charisma)** – The character's charisma. Charisma must reach a certain value before you can found a guild, and the higher it is, the more cheaply you can buy goods.

Each stat is also linked to the maximum proficiency of skills.

## 4. Skills

A character's skills rise the more they are used, within each skill's proficiency limit. However, the total of all skill proficiencies cannot exceed 700. The skills currently implemented are listed below. Skill proficiency ranges from 0 to 100%, and the higher it gets, the more effort it takes to raise. Some skills start at 20% and some at 0%; a skill at 0% will not rise no matter how much you use it. To raise a 0% skill, buy and use the "manual" [교본, skill book] for that skill, which lets you learn it up to 20%.

1. **Hand-to-hand combat** – Starts at 20%. The hit rate when attacking bare-handed without a weapon. Can be raised up to STR×2.
2. **Short sword attack** – Starts at 20%. The hit rate when using dagger-class weapons. Can be raised up to DEX×2.
3. **Long sword attack** – The hit rate when using long-sword-class weapons. Can be raised up to DEX×2.
4. **Fencing** – The hit rate when using fencing-sword-class weapons. Can be raised up to DEX×2.
5. **Axe attack** – The hit rate when using axe-class weapons. Can be raised up to DEX×2.
6. **Archery** – The hit rate when using bow-class weapons. Can be raised up to DEX×2.
7. **Shield handling** – The chance of blocking an enemy attack with a shield to reduce the damage. Can be raised up to DEX×2.
8. **Magic resistance** – The chance of evading a magic attack. Can be raised up to Level×2.
9. **Magic ability** – The success rate when casting spells. Can be raised up to MAG×2.
10. **Fishing** – Ability related to fishing. Can be raised up to DEX×2.
11. **Poison resistance** – The chance of overcoming poisoning. Can be raised up to VIT×2.
12. **Playing dead** – The chance of successfully playing dead. Can be raised up to INT×2.
13. **Alchemy** – The ability to make potions from ingredients. Can be raised up to Int×2.
14. **Mining** – The ability to extract ore. Can be raised up to Str×2.
15. **Staff attack** – The hit rate when attacking with a magic staff. Can be raised up to Mag×2.

## 5. Attack and Defence

### 5-1. Physical Attack Hit Rate Calculation

For attacks made bare-handed or with a weapon (dagger, long sword, fencing sword, axe, bow), the attacker's hit value is simply the proficiency of the skill for the weapon used (the hand-to-hand combat skill for bare-handed attacks). If Dex is over 50, a bonus hit value is applied by the following formula:

- Hit value when Dex is below 50 = weapon proficiency
- Hit value when Dex is 50 or above = weapon proficiency + (Dex – 50)

The defence value represents the ability to evade attacks. A character wearing no armour at all has the following defence value:

- Defence value = Dex×2

So the maximum base defence value without armour is 400. Equipping armour adds further defence value on top of the base. The final attack hit rate is set by weighing the attacker's hit value against the defender's defence value; if the final hit rate is 92% or more, it is counted as 92%. If the attacker is very hungry, or has fewer than 0 stamina points, each condition gives a 10% chance that the attack fails.

**Final attack hit rate = (attacker's hit value) / (defender's defence value) × 50**

Examples:

- Attacker hit value 100, defender defence value 100: final attack hit rate is 100 / 100 × 50 = 50%.
- Attacker hit value 50, defender defence value 50: final attack hit rate is 50 / 50 × 50 = 50%.
- Attacker hit value 20, defender defence value 30: final attack hit rate is 20 / 30 × 50 = 33%.

In other words, the final hit rate is decided by the relative proportion. A dice value between 1 and 100 is rolled, and if it is equal to or less than the final hit rate, the attack counts as a hit. If the final hit rate is 10% or less, it is counted as 10%. If a 100-sided die rolls a value equal to or less than the calculated hit rate, the attack succeeds and the target takes the damage of the attacking weapon.

### 5-2. Magic Attack Hit Rate Calculation

The spell success rate is the chance that casting a spell succeeds; the magic attack hit rate is the chance that the magic attack hits. The spell success rate is determined by magic ability and by the circle of the spell. The table below shows the spell success rate for each circle when magic ability is 100.

| Circle | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Success rate | 300 | 250 | 200 | 150 | 100 | 80 | 70 | 60 | 50 | 40 |

If the success rate is 100 or more, the cast succeeds 100% of the time. Once the cast succeeds, the magic hit rate is calculated to decide whether the spell hits. The magic hit value needed for this calculation equals the caster's magic ability skill, and if the caster's Mag stat is greater than 50, a bonus hit value of (Mag – 50) is added. The magic defence value represents the ability to evade magic attacks and is normally equal to the magic resistance skill. If the defender's Mag stat is greater than 50, (Mag – 50) is added to the magic defence value. The final magic attack hit rate is calculated by weighing the attacker's magic attack value against the defender's magic defence value.

**Final magic attack hit rate = (attacker's magic hit value) / (defender's magic defence value) × 50**

If the hit rate is 92% or more, it is counted as 92%. If the caster is very hungry, or has fewer than 0 stamina points, each condition gives a 10% chance that the cast fails. If the final magic attack hit rate is below 10%, it is counted as 10%.

Example:

If the caster has magic ability 100 and Mag 50 and casts a 4th-circle spell, the attacker's hit value is 150. If the defender has magic resistance 100 and Mag 60, the defence value is 100 + (60 – 50) = 110. Since hit value = spell success rate, the cast is guaranteed to succeed, and the final magic attack hit rate is 150 / 110 × 50 = 68%.
If a 100-sided die rolls a value between 1 and 68, the magic attack hits and the target takes that attack spell's damage.

[Translator note: the example equates the 150 hit value with the 4th-circle success rate from the table, although the preceding text says the hit value equals the magic ability skill plus any Mag bonus (which would be 100 here). Translated as written.]

## 6. Stat Bonuses

- **STR** – At strength 100, 20% of the base damage of attacks made with swords and axes is added as a bonus; at strength 200, a 40% bonus is added. The damage bonus is applied at this ratio, and the higher the strength stat, the faster weapons are used.
- **VIT** – Vitality is proportional to how quickly HP increases. Every set interval, 1Dvit [presumably a 1d(VIT) dice roll] HP is restored.
- **DEX** – As explained in "5. Attack hit and defence", bonus values are added to hit rate and defence rate.
- **INT** – The higher the intelligence, the more kinds of spells you can learn, and bonus values are added to the success rates of certain skills.
- **MAG** – At magic 100, 30% of a magic attack's base damage is added; at magic 200, 60% is added. The damage bonus is applied at this ratio.
- **CHR** – With charisma 20 or more and level 20 or more, you can found a guild.

## 7. Critical Attacks

If your skill with the weapon you are using is 100%, you can use a critical attack whenever your critical attack count is 1 or more. The count rises by 1 every 40 seconds and can build up to a maximum of (Level/10). Each weapon type has a different critical attack range, but the effect is always bonus damage equal to (Level)% of the weapon's normal damage.

| Weapon type | Maximum critical attack range |
|---|---|
| Bare hands, daggers | Adjacent only |
| Long swords, two-handed swords | Within 3 blocks |
| Fencing swords | Within 4 blocks |
| Axes | Within 2 blocks |
| Staves | No critical attack |

## 8. Skill Details

### 8-1. Alchemy

Alchemy can be raised up to Int×2 and is a useful skill for making all kinds of potions. To practise alchemy, first buy and use an Alchemy Manual to learn the basics of the skill. Next, buy an alchemy bowl and double-click it, drag alchemy ingredients from your bag and drop them on the alchemy bowl, then start making the potion; a potion matching that combination of ingredients will be made.

However, if the ingredient combination is wrong, or the potion requires a higher skill level, the attempt may fail. The ingredient combinations known so far for each potion are as follows.

| Potion | Ingredients | Skill required |
|---|---|---|
| Red potion | Slime jelly ×1, ant leg ×1, snake tongue ×1 | 20 |
| Blue potion | Slime jelly ×1, ant antenna ×1, snake skin ×1 | 20 |
| Green potion | Slime jelly ×1, giant scorpion pincer ×1, snake meat ×1 | 20 |
| Diluted poison potion | Slime jelly ×1, snake fang ×2, giant scorpion stinger ×1, orc tooth ×1 | 30 |
| Big red potion | Slime jelly ×3, ant leg ×1, snake tongue ×1, troll meat ×1 | 40 |
| Big blue potion | Slime jelly ×3, ant antenna ×1, snake skin ×1, cyclops meat ×1 | 40 |
| Big green potion | Slime jelly ×2, giant scorpion pincer ×1, snake meat ×2, snake skin ×1 | 40 |
| Invisibility potion | Slime jelly ×1, orc meat ×1, orc tooth ×1, skeleton bone ×1 | 50 |
| Hair colour change potion | Slime jelly ×1, lump of clay ×1, giant scorpion meat ×1, snake meat ×1 | 60 |
| Hair style change potion | Slime jelly ×1, stone golem fragment ×1, snake meat ×1, hellhound tongue ×1 | 70 |
| Skin colour change potion | Slime jelly ×1, lump of clay ×1, hellhound tail ×1, snake fang ×1 | 90 |

[Translator note: "lump of clay" is 진흙덩어리, literally "lump of mud"; in the English game this is likely the clay golem drop. "Ant antenna" is 개미더듬이. Item names are translated literally rather than matched to the English client's item list.]

### 8-2. Mining

Mining can be raised up to Str×2 and represents the success rate of mining. You can gain at least 20% in the skill by buying and using a Mining Manual, and after that the skill rises the more ore you mine. To mine, buy a Pick Axe (곡괭이) at the blacksmith and equip it, find a mining point in a place where mining is possible, such as a dungeon, then hold Ctrl and attack the ore pile; depending on your skill, ore is mined and drops at your feet.

With low skill it is very hard to mine rare ores. Mined ore can be sold at the blacksmith or a shop, and will be used as material for the weapon-making and armour-making skills to be added later.

*** This document is part of the official Helbreath manual.
