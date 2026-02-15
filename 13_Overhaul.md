# PoV Overhauled Aspects
*Ok, this is going to be a super long and extensive list, and I will likely not be able to include every single detail here. My focus will be the most important changes, and the overall mindset around them. So when ill be talking about the ranged weapons rework for example, do not expect me to just list the changes on every single ranged weapon. - They will be grouped instead. Some additional details:*

* PoV overhauls many different vanilla and legends mechanics. Including: Ranged weapons, Injury system, Fire damage and resistance, Skill Books, Monster Craftables, Armor Attachments, Enemy Party composition, Beasts and their effects, Skills, Perks, Traits, Armor System, Rain, Player Backgrounds, Settlement Situation Tooltips, Tweaks for other mods, like SSU, Fotn, Rotu, and MC.
* To maintain the best compatibility possible, many of the "Overhaul" parts of PoV will not apply when playing with some other specific mods. Currently, these mods are: Fotn (Fury of the Northmen)

## Injury System
<img width="56" height="56" alt="pov_pain_status_effect" src="https://github.com/user-attachments/assets/72cfea69-b7fb-46d5-9fd4-cf4d6a308087" />
<img width="56" height="56" alt="pov_orcber" src="https://github.com/user-attachments/assets/ad030582-ae36-4eca-ac14-34b347746522" />
<img width="56" height="56" alt="pov_skeleton" src="https://github.com/user-attachments/assets/18d0e99a-8624-466e-9ac7-de681ef7a520" />

* When any entity is injured in battle, it will also get a set effect on top of its injury
* Purpose of this system is to add some predictability and tactical depth to dealing injuries, but also makes taking them a more severe situation!
* This effect is the same for most entities, with some exceptions.
* All the following effects are stackable, and last for 2 turns
   * Most Entities will gain the **Severe Pain** effect, which does the following:
     * -10% Damage
     * -1 AP
     * -10% Initiative
     * Effect can be removed by the adrenaline skill, and cannot reapply to an entity with an active adrenaline effect.
   * Zombie, Undead, or Undead Mutant/Vatt'gherns will get the **Destabilised** effect instead, which does the following:
     * +12% Damage Taken
     * -12% Melee and Ranged Skill
     * -20% Initiative
   * Powerful Orcs, or orc Mutants, get a buff instead, called **Raging Pain**! 
     * +8% Damage
     * +8% Melee Skill
     * +15% Resolve
     * -20% Initiative

## Fire Damage System
<img width="56" height="56" alt="pov_burning_effect" src="https://github.com/user-attachments/assets/ffc6fa76-cbb7-49aa-b653-e7341a67b5a2" />

* Not precisely a rework, but more of an expansion to this system, PoV adds many new ways to deal and take fire damage
   * New ways to deal/take fire damage include: New weapons, new skills
* Considering this, many enemies are made to be stronger or weaker vs fire damage
* Enemies resistant to fire:
   * Ancient Dead (70%)
   * Basilisks (35%)
   * Lindwurms (40%)
   * Ifrits (85%)
   * Serpents (50%)
   * Bog Unholds (20%)
* Enemies weak to fire:
   * Direwolves (25%)
   * Wardogs, Warhounds, Warwolves (25%)
   * Hyenas (20%)
   * All undead, barring ancient dead (Around 30%)
   * Unholds (40%)
   * Schrats (200%)
   * Spiders (30%)
   * Flesh Golems (30%)
   * Undead Mutants (20%)
   * Rot Mutants (30%)
   * Schrat Mutants (300%)
* Also, if it is raining, all entities get 30% Fire Resistance

## Skill Books Rework
<img width="56" height="56" alt="pov_reader" src="https://github.com/user-attachments/assets/16525856-9f8d-454f-b572-a428b535efb9" />

* In general, I liked the new skill books addition, but it did feel "shallow" to use. So I did add some depth to the book reading mechanics!
   * People will now need to "know how to read", to benefit from skillbooks
   * Depending on different backgrounds, perks and traits, the readable books limit can be either 1,2,3 or infinite!
   * Limit of books that one can read is now 1, which can be increased by some backgrounds, traits and effects
      * Most are listed below. But notably, the Scholar perk allows infinite reading
      * Otherwise, Highest limit one can reach is 3 (1 default, +1 Educated background, +1 Bright trait)
   * Specifically, the following backgrounds can read, and have +1 to their read limit:
      * Noble, Anatomist, Historian, Alchemist, Healer, Inventor, Noble Commander, Merchant Commander, Philosopher, Surgeon, Trader, Mason, Monk, Oathtaker.
      * Having the Bright trait, also grants access to reading, with +1 to the reading limit
   * There are also some backgrounds and traits that prevent someone from reading, or even learning to read. These are:
      * Wildman, Dumb Trait, Brain Damage injury
   * In all other cases, people can **learn to read**. For this to happen, they need to either have and select the "Student" Perk, or use the "reading notes" item, obtainable from a specific encounter, where an educated fellow wants to teach someone to read
     * When a bro starts "learning to read" they get a special effect, that lasts for 5 days. That effect:
       * Reduces xp gain by 20%
       * Reduces max fatigue by 10%
       * Lasts for 5 Days
     * After this effect is gone, the brother gets the "Knows to read" trait, which allows them to read a book (duh), and grants a bonus +3% xp gain.
     * Some backgrounds and traits make the "learning to read" effect much easier and faster process, by negating all the debuffs, and reducing its duration to just 2 days. These are:
       * Apprentince, Peddler, Squire, Talented Trait
   * Finally, all books have new art, and their colors differ depending on book type to tell them apart
   * Their cost was also increased

## Beasts Rework
* Most beasts were tweaked to offer more of a challenge to the player. Special attention was given to the beasts that were considered "weaker" by the player base. Some other entries (not beasts) will also be included here. Some important notes: 
   * Some of these changes are simple stat tweaks. Some others (most) include new passive effects
   * These changes are on top of everything else that pov does, like the enemy mutation system
   * Most of these changes do not take place when playing on Beginner combat difficulty
   * Not all tweaks are equal: some are much stronger buffs than others, depending on enemy type
   * In battle, the color of these effects in the tooltip is dark orange/brown, so you can tell them apart

### Ghouls (Nachos)
<img width="56" height="56" alt="pov_ghoul" src="https://github.com/user-attachments/assets/d12b221b-1b65-4aa5-8d18-2cf523860800" />

* Stat changes:
   * +12.5% Hp
   * +12.5% Melee Skill
   * +5% Damage
   * +7.5% Initiative
   * These bonuses are Doubled after day 75
* New Effect: **Corpse Rush**
   * Entity gets stronger, as more allies or enemies die in the field (as more corpses are present)
   * Calculates the % of dead entities in battle (eg: 10% Dead) and then adds this as a bonus:
      * + dead% Melee Skill (would be +10% here)
      * + dead% *2 Melee Defense (would be +20% here)
      * + dead% *1.25 Initiative (would be +12.5% here)
   * On top of that, if more than 50% of entities are dead:
      * Gain +5 flat Melee Skill, Defense and Initiative
   * This effect strengthens an entity as a battle drags on. It is recommend it to slay them early, make them rout, and generally use AOE.
   * Beware especially of the increased initiative and defense, as it can make them act faster and get to a corpse to eat

### Alps
<img width="56" height="56" alt="pov_alp" src="https://github.com/user-attachments/assets/200991a2-748d-4229-a317-c09a062dfab5" />

* Stat changes:
   * +10% Hp
   * +5% Melee Defense
   * These bonuses are Doubled after day 75

### Direwolves
<img width="56" height="56" alt="pov_direwolf" src="https://github.com/user-attachments/assets/c61643bb-c30d-4cd1-b931-57628f6f3d9a" />

* Stat changes:
   * +10% Hp
   * +10% Melee Skill
   * +5% Damage
   * +7.5% Melee Defense
   * +7.5% Initiative
   * These bonuses are Doubled after day 75

### Hyenas
<img width="56" height="56" alt="pov_hyena" src="https://github.com/user-attachments/assets/c784e223-e66a-4391-81a0-d94cb5099778" />

* Stat changes:
   * +1 AP
* New Effect: **Pack Mentality**
   * Entity gets stronger, as more of their allies are present in the field
   * When they are left with a few allies though, they lose these bonuses
     * Get +1 Melee skill and Initiative, for every ally that is alive
     * Also gain +1.5 Resolve, for every ally that is alive
     * Bonus caps to +25 Melee Skill and Initiative, and +37 to Resolve
   * Entity also gains +2 to surrounding bonus, increased to +4 when the effect caps to 25
   * On the other hand, if there are less than 5 allies alive, entity loses 5 Melee skill and 10 Bravery and Initiative instead
   * Mindset here is to thin out the pack quickly, to reduce the bonuses. Functions in the opposite way to corpse rush, where battles with hyenas start out more dangerous, but get better over time

### Ifrits
<img width="56" height="56" alt="pov_ifrit" src="https://github.com/user-attachments/assets/e1b5d466-1cb4-4e78-84f7-502951cfb882" />

* Changes:
   * Their ranged attack causes "Shellshocked" on hit

### Hollenhund
<img width="63" height="46" alt="bust_demon_hound_head_dead" src="https://github.com/user-attachments/assets/c12a119b-63d3-468e-ac88-018d9d7bf2e1" />

* Stat changes:
   * +35% Hp
   * +25% Melee Skill
   * +5% Damage
   * +20% Melee Defense
   * +7.5% Initiative
   * After day 75:
     * +50% Hp
     * +40% Melee Skill
     * +10% Damage
     * +35% Melee Defense
     * +15% Initiative

### Serpents
<img width="56" height="56" alt="pov_serpent" src="https://github.com/user-attachments/assets/f3d9a187-acd7-4d22-90cb-7b0801f7550a" />

* New Effect: **Serpentine Agility**
   * Gain bonuses based on initiative, and when duelling
   * Gain melee and ranged defense equal to 10% of current initiative (like a mini-dodge)
   * Also, gain +14 Flat Melee Defense and +7 Ranged Defense when engaged with only one enemy
     * On the other hand, lose 4 defense for every enemy surrounding the entity (2+ enemies)
   * All in all, the idea here is to make serpents very defensive, especially when they surround a single opponent (which can happen if they pull someone in), but make them weak to surrounding themselves

### Flesh Golems
<img width="56" height="56" alt="pov_flesh_golem" src="https://github.com/user-attachments/assets/28149ee5-8d96-4832-a38d-faf0ad85eda5" />

* In general the intention is to make them a tanky, hard hitting enemy, with the capability of causing an aoe debuff.
* At the same time, they are also made slower, weaker on the defense, weak to fire, and in general clumsy
* All in all, consider them reworked into a dps-check enemy
* Finally, these enemies can also appear on roaming parties now, from day 15 onwards
* Stat changes (Minor Flesh Golems):
   * +35% Hp
   * +8 Melee Skill
   * +3 Threat
   * -10% Damage Received
   * -5 Melee Defense
   * -8 Ranged Defense
   * -10 Initiative
* Stat changes (Greater Flesh Golems):
   * +10% Hp
   * +4 Melee Skill
   * +6 Threat
   * -10% Damage Received
   * -6 Melee Defense
   * -12 Ranged Defense
   * -15 Initiative
* New Effect: **Unbearable Stench**
   * Emit an AOE debuff/poison aura, that automatically applies to most enemies
     * Undead, and the following mutants: Alp, Undead, Necromancy, Ghoul are all resistant to this effect
   * Effect lasts for 1 turn, with the following effects:
     * Deals 5 Damage
     * -15% Initiative
     * -10% Damage
     * -10% Melee Skill
     * -20% Resolve
     * -2 Vision
   * It is constantly applied on enemies, as long as they are in 1 tile range from the one who has the unbearable stench. This effect does not stack.
   * Its counted as poison, regarding skills that interact with poisons

### Unholds
<img width="56" height="56" alt="pov_troll" src="https://github.com/user-attachments/assets/a2bb3bb8-aff1-43ef-88d5-5b50abca69e5" />

* New Effect: **Waning Fury**
   * An effect that primarily increases max HP, and damage done when at high HP, but as HP gets lower, it reduces damage done
   * It is meant to punish focusing down one unhold at a time, and instead reward spreading damage, to reduce their own damage potential
   * Its effects are:
     * +10% Max Hp
     * +12% Damage Done
     * For every 2% Hp lost, lose 1% Damage (-25% Damage on 50% Hp, -50% on 1%)
       * This means, that unholds deal their normal (unbuffed) damage, at 75% Hp
       * Over 75% Hp they deal more damage, and below that they deal less
* New Effect (For bog/swamp Unholds only: **Unbearable Stench**)
    * To differentiate bog unholds more from the other kinds, they are given 2 key differences:
      * They have fire resistance instead of weakness
      * They gain the unbearable stench aoe effect. See the flesh golems above to learn what this does

### Undead, Zombies, Mummies
<img width="56" height="56" alt="pov_skeleton" src="https://github.com/user-attachments/assets/65ea51ef-493e-4c06-a330-11660f931e4c" />
<img width="56" height="56" alt="pov_zombie" src="https://github.com/user-attachments/assets/2eaca234-ebe9-40a2-89c4-ce7d0283f522" />

* New Effect: **Potent Reanimation**
   * This effect is different than the others, in the sense that its not always applied, but it has a chance to apply instead.
   * That chance is difficulty-based:
     * Beginner: 0%
     * Veteran: 7%
     * Expert: 10%
     * Legendary: 15%
      (for skeletons and mummies, all chances other than beginner get +3%)
   * The effect itself does the following:
     * +18% Hp
     * -12% Damage Taken
     * -30% Fire Resistance
   * There is a chance for the application of this effect to backfire, causing a debuff instead, called "Calcium Deficiency"
     * Chance is 2 - 3%
     * The effect does the following:
       * -30% Hp
       * +10% Damage Taken

### Donkeys
<img width="56" height="56" alt="pov_donkey" src="https://github.com/user-attachments/assets/8bdf3d29-6f4c-42e9-aa4c-f763fd978d0d" />

* Donkeys were reworked to have more of a presence in combat
* Now they themselves will fight too in caravan fights, though they will do so mostly defensively, if cornered
* That said, their kick can be quite strong, and catch one off guard
* Note that stats below are additions, some might seem high, but keep in mind that many donkey stats were very low/in the negative
* General Changes:
  * Can be: Stunned, Rooted, poisoned, bleed
  * Affected by night penalties
  * +20% Damage vs armor
  * High movement cost (they are tied to carts, so they can only move 1 tile/turn)
  * (On legendary difficulty:)
    * Gain the Muscularity and Steadfast perks
* Stat changes (before day 75):
  * +40 Hp
  * +50 Melee Skill
  * +5% Damage
  * +20 Melee Defense
  * +20 Initiative
  * +7 Ap
* Stat changes (after day 75):
  * +80 Hp
  * +75 Melee Skill
  * +10% Damage
  * +30 Melee Defense
  * +40 Initiative
  * +9 Ap
* Stat bonus (Legendary Difficulty):
  * +20 Hp
  * +10 Melee Skill
  * +5% Damage
  * +10 Melee Defense
  * +10 Initiative
  * +1 Ap
* New Skill: **Donkey Kick**
   * Does damage based on current Hp and Initiative
   * Effective vs Armor

## Armor System Rework
<img width="56" height="56" alt="pov_armor_global" src="https://github.com/user-attachments/assets/e9e3dcfe-e6b0-4111-831b-b6f7b6a6475e" />

 * All armor will now grant a resistance against direct damage (the AP part of skills)
     * That resistance depends on current armor. So as it gets reduced, resistance is lowered
     * That resistance grows quickly, but it grants diminishing returns as armor gets higher
     * On 500 armor, this bonus is capped to +35% resistance
     * There are seperate resistances depending on body parts (body/head). Head resistance has a cap of 30% instead
     * The diminishing returns are not necessarily a drawback, as when having higher armor, losing some of it will result in less resistance loss
       * (Rough example - Random Numbers: from 500 to 400 armor -5% resistance. from 200 to 100 -12%)
     * This damage resistance also applies to all attacks completely ignoring armor (like puncture, or skills that have through perks and effects reached 100% armor ignore), unless these attacks are magical in nature, or it just makes sense for them to ignore armor
   * There is also a new drawback to stacking armor though...
     * As a character takes armor damage, aside from having the bonus resistances reduced, they also get a linearly scaling penalty (as having the armor being bent, broken etc slowly makes it more of a hinderance than an asset)
     * That penalty Reduces the wearers Melee and Ranged defense, and also increases their fatigue Cost
     * Its severity depends on how much % of total armor (Head + Body) is lost. Low loss = low penalty
     * When current armor is over 85% of its total durability, then there is no penalty
     * After that, penalty starts from a minimum of 5% and can grow up to the following:
     * Max penalty varies between 15% and 35%.
     * These numbers depend on maximum combined armor, with the minimim penalty on 250 armor, and the maximum one at 1000.
     * Keep in mind, that its rare to get so low armor (and still be alive) that you will actually reach these numbers. But it still is a substantial penalty!
     * Anyone with less than 250 armor will not be affected by that penalty at all (helping lightly armored bros - and to make up for the reduced resistance)
       * This penalty system is more of a heavy armor enemy nerf, rather than nerfing the player, in the sense that it allows more interactivity and tactical options. Now targeting enemy armor will have immediate effects on their stats, which opens up these enemies more for a powerful finishing attack.
   * These changes are explained on the campaign and in battle by a new effect that will appear on any bro that does not have 0 armor
   * A few important things to note:
     * These effects apply to BOTH the player AND the enemies.
     * Players get slightly less bonuses AND penalties from what is described above (to make up for the player being smart, and using this system better, but also add some nice counterplay)
     * The appearance of these tooltips is optional (in case one does not want to see them). They can be toggled in PoV mod options. Disabling them DOES NOT DISABLE the effects, only their tooltips.
     * This effect also has an adaptive name and icon, showcasing the condition of the effect and its armor (stuff like "good","breaking","ruined" etc.)
   * Regarding compatibility with other mods
     * All these changes will not apply if you are Running PoV + Fotn (fotn has its own balance)
     * As for SSU, you are recommended to enable SSU Tweaks in PoV Mod options, as this now also removes SSU's armor encumburance effect, allowing PoV's version to take over

* Below are some tables, giving examples of different body part armor values, and the resistance they grant to an enemy, or the player
* Keep in mind that numbers presented are all approximate

* Body Armor

| Armor Value | %Red. Enemy | %Red. Player |
| :---: | :---: | :---: |
| `50` | 6% | 5% |
| `100` | 12% | 10% |
| `150` | 16% | 13% |
| `250` | 23% | 19% |
| `375` | 30% | 24% |
| `500` | 35% | 28% |

* Head Armor

| Armor Value | %Red. Enemy | %Red. Player |
| :---: | :---: | :---: |
| `50` | 5.5% | 4.5% |
| `100` | 10% | 8% |
| `150` | 14% | 10% |
| `250` | 20% | 16% |
| `375` | 25% | 20% |
| `500` | 30% | 24% |

## Rain System Overhaul
<img width="56" height="56" alt="pov_rain_effect" src="https://github.com/user-attachments/assets/529744ed-9d3e-41d7-81d8-b5ed0fd77456" />

* The idea here was to make raining more than an aesthetic thing, opening up some tactical opportunities, and also limiting some others. Considering that pov adds many ways to do fire damage, rain hinders them, punishing over-reliance on these damage sources.
* On the other hand, the limiting of fire damage and ranged combat can also be used in the player's favor...
   * Whenever you start a battle and its raining, most entities will get the rainfall effect
     * This effects reduces vision (-1), ranged skill (-15%), and increases fatigue costs (+15%)
     * Some entities (beasts, some undead, and some mutants) are resistant to this effect, and will not get it
   * When its raining, ALL entities get 30% flame resistance (regardless of their resistance to rain. This part always applies)
   * Some player and enemy Mutations (alp, direwolf) grant resistance to rain
   * Wildmen are also immune to rain
   * Also, heavy cloaks and the crusader cloak grant resistance to rain
   * Finally, the pluviophile trait not only grants resistance to rain, but also bonuses when fighting in it

## Settlement Situation Tooltips

Pov now has its own version, which is optional and toggleable in pov mod settings. Here are the reasons for that:
* One of the two settlement situations tooltips mods (the updated one) is incompatible with PoV and some of its recent changes (new PoV settlement situations)
* The other (to my understanding) is outdated
* I wanted to do my own version, where I also include some more details, like how they affect settlement economy and the like

If one still wants to use the other mods, or just doesn't want this at all, they can disable it in PoV options - no restart required. These tooltips were done for Vanilla, Legends and PoV settlement situations. I will keep an eye out for interaction with other mods, and I will include hooks for them if needed (currently checked SSU, Fotn, Rotu, all clear on that front)

Here are some example screenshots below:

<img width="313" height="331" alt="Screenshot_172220" src="https://github.com/user-attachments/assets/77ee0033-f1d7-4efb-b282-7aab01088339" />
<img width="313" height="387" alt="Screenshot_17111" src="https://github.com/user-attachments/assets/58992c27-bde7-41be-8c2b-43966c34d1b4" />

## Backgrounds Rework

* I wanted to give some love to all backgrounds in PoV, so now, all backgrounds will get some sort of a passive effect, visible in their tooltip after you hire them. 
* There are 87 backgrounds edited in total. Keep in mind that many of them have changes that are related to reading. These ones are listed further up in the files, so they wont be repeated here
* The changes:
   -   **Swordmaster:** +5 min/max sword damage
   -   **Thief:** -15% target attraction, +10 Melee Defense, +10 RangedDefense (while hidden)
   -   **Vagabond:** -5% fatigue effect
   -   **Wildman:** +10% damage (unarmed), +5% all skills/defenses/initiative/bravery/stamina when fighting in forests
   -   **Anatomist:** +5% total damage vs mutants
   -   **Barbarian:** +7% Melee/Ranged Skill, -5% Melee/Ranged Defense
   -   **Bastard:** +8% damage vs nobles
   -   **Beast Hunter:** +6% damage vs beasts
   -   **Bowyer:** +3 min/max bow damage
   -   **Brawler:** +15% total damage (unarmed), +5% total damage
   -   **Butcher:** -30% daily food consumption
   -   **Caravan Hand:** Reduces armor penalties by 10%
   -   **Cripple:** -30% target attraction
   -   **Crucified:** +8% damage vs Gilder's forces
   -   **Crusader:** +10% damage vs undead
   -   **Cultist:** +5% Melee/Ranged Skill, -20% morale effect
   -   **Daytaler:** +5% Stamina
   -   **Eunuch:** +10% injury threshold
   -   **Farmhand:** +6% damage with polearms
   -   **Fisherman:** -10% fatigue cost (throwing skills)
   -   **Flagellant:** -7% total damage taken
   -   **Gambler:** +2% head hit chance, +4% luck, +1 chance to hit
   -   **Gladiator:** -5% total damage taken
   -   **Gravedigger:** +3 Threat 
   -   **Graverobber:** +3 Threat 
   -   **Hedge Knight:** +5 Threat, special 25% damage modifier block
   -   **Hunter:** +6% ranged damage vs beasts
   -   **King's Guard:** +7% total damage
   -   **Legend Blacksmith:** +4 min/max hammer damage
   -   **Legend Bladedancer:** +4 min/max sword damage, -12% fatigue cost
   -   **Legend Conscript:** +8% damage vs nomads
   -   **Legend Dervish:** -4% damage taken, +3% Resolve
   -   **Legend Druid:** +10% to all skills, defenses, initiative, bravery, stamina
   -   **Legend Herbalist:** +10 min/max sickle damage
   -   **Legend Husk:** +7% Melee/Ranged Skill, -25% morale effect
   -   **Legend Ironmonger:** -10% fatigue cost
   -   **Legend Magister:** +10% Resolve, -25% morale effect
   -   **Legend Master Archer:** +6% ranged damage, -10% fatigue cost
   -   **Legend Muladi:** +8% ranged skill vs beasts
   -   **Legend Noble 2H:** +5% 2H weapon damage
   -   **Legend Noble Commander:** Damage bonus scaling with Resolve
   -   **Legend Noble Ranged:** -10% fatigue cost
   -   **Legend Noble Shield:** +4 Melee Defense, +4 Ranged Defense (with shield)
   -   **Legend Ranger:** +5% armor-ignoring ranged damage
   -   **Legend Shieldmaiden:** +4 Melee Defense, +4 Ranged Defense (with shield)
   -   **Legend Witch (Seer):** +10% XP gain
   -   **Legend Witch Commander (Seer) :** +10% XP gain
   -   **Lindwurm Slayer:** +25% total damage vs beasts
   -   **Lumberjack:** +6% axe damage
   -   **Manhunter:** +4 Threat
   -   **Messenger:** -20% movement fatigue cost
   -   **Militia:** +6% spear damage
   -   **Miller:** +6% Hitpoints
   -   **Miner:** +15% damage vs ifrits & rock unholds
   -   **Minstrel:** +20% target attraction, +4% luck
   -   **Monk Turned Flagellant:** -5% total damage taken
   -   **Nomad:** +6% all skills, defenses, initiative, bravery, stamina
   -   **Orc Slayer:** +14% damage vs greenskins
   -   **Pacified Flagellant:** -2% total damage taken
   -   **Pimp:** +10% damage vs women
   -   **Poacher:** -10% fatigue cost
   -   **Raider:** +8% damage vs nobles
   -   **Ratcatcher:** +3 min/max thrown weapon damage
   -   **Refugee:** -30% target attraction
   -   **Retired Soldier:** -8% armor damage taken
   -   **Sellsword:** Resolve bonus based on paid wage
   -   **Servant:** +4% Resolve, +5% damage taken
   -   **Shepherd:** +3% head hit chance
   -   **Oathtaker:** Each 5 days, get a random minor oath (similar to normal oath effects, but weaker, and mostly without penalties)

## Enemy Parties
* Aside from the New PoV enemies, some other entities were added around in some of the parties you will find on the map, to offer additional variety and challenge.
* Only such additions will be listed here, not the new PoV enemies. These listings can be found in the New Enemies page.
   * Southern Necromancers:
     * Added a few Lost Treasure Hunters
   * Noble Parties and Noble Caravans:
     * Added a few melee and ranged Mercenaries
   * Trading Caravans
     * Added a few mercenaries, at mid-late game

## Skills, Perks, Traits

### Skills

* **Throw Balls** (Goblin Bolas)
   * + Ignores shield bonus

* **Prayer of Life**
   * AP cost reduced to 5
   * Heal = 20% of user's resolve
   * Undead damage = 15% of user's resolve

* **Prayer of Faith**
   * AP cost reduced to 5
   * Fatigue cost reduced to 25

* **Heartseeker**
   * +5% Damage
   * +10% Armor Penetration
   * Slightly larger fatigue cost for polearms

* **Field Triage**
   * Heal a unit for 2Hp + 1% of their Max Hp, for every 1 Medicine Used. Heals up to 20 Hp + 10% MaxHp per use.

* **Donkey Kick**
   * Damage vs Armor -> 125%

* **Fire Mortar**
   * +15 - 30 Damage (35-70 Total)
   * Armor damage = 140% (50 - 100)
   * Armor ignore +5% (for 25% total) (0 - 17)

* **Hand to Hand**
   * Renamed to "Punch!"

* **Improvised Strike**
   * Increased Damage
   * Highly increased damage vs armor

* **Throw Holy Water** (Holy water item rework)
   * Inflicts 10 - 20 + 10% of Max Hp Damage
   * Target also loses 15% of its combat stats for the duration
   * (Item also does not need alchemist retinue to refill anymore)

### Perks
* Many perks now offer more camp and world interactivity, by increasing various camp skills like gathering or hunting, world move speed, or barter. These perks modified, namely, are:
   * Bags and belts, Alcohol Brewing, Camp Cook, Herbcraft, Bandage Mastery, Meal Preparation, Medical Ingredients, Medical Packages, Minnesanger, Ore Hunter, Musician, Poacher, Summon Falcon, Woodworking, Pathfinder

* **Born with a Shield**
   * Grants 10% Damage Resistance when equipped with a shield
   * Increased to 20% if in shieldwall, or 25% if fortified

* **Thrust Master**
   * +5 Minimum damage with javelins or thrown spears

* **Pugilist**
   * Kick skill has 5 - 10 Base Damage, with 80% Effectiveness vs armor
   * Its damage increases by 10% of the wearer's body armor, up to a total of 65 - 70 Damage, on 600 Armor (cap)

* **Shield Bash**
   * Knock Back skill:
     * Damage increased to 10 - 25 + 20% of the shield's condition
     * Effectiveness vs armor raised to 90%
   * Buckler Bash skill:
     * Damage increased to 10 - 15 + 20% of the shield's condition
     * Effectiveness vs armor raised to 115%

* **Shield Expert**
   * Attacking shield skills gain +20% Damage

### Traits

* **Lucky**
   * +2% Chance to hit head

* **Sureshot** 
   * Halved ranged defense penalty (from -10 to -5)

* **Dumb**
   * -15% Damage taken to the head. It's useless anyways

## Weapons

### Misc

* **Goedendags**
   * Gain the Cudgel skill, with +5 to its fatigue cost
   * The military goedendag loses 5% damage vs armor (to differentiate from 2h flanged mace)

* **Two handed Flanged Mace**
   * Gain +5% damage vs armor (to differentiate from military goedendag)

* **Swordstaff** 
   * Gain the "Heartseeker" skill
   * Gain the "Great Lunge" skill

### Knives Rework
* A slight retouch was done to the dagger weapons, mainly to make higher tier daggers a more valid choice, between them and the qatal
   * All knives (excluding qatal) saw an increase to damage (~+5), and value
   * They also saw much increased armor penetration (up to 45%)
   * The qatal is still the stronger version dps wise, but now the rondel dagger is much more of a competition
   * The shiv was left untouched
   * The legendary obsidian dagger was similarly buffed.
   * The redback dagger was also substantially buffed, and is by far the best performing dagger, even amongst most named ones

### Ranged Weapons
* There was a full ranged weapons rework, and as such, it has its own category/entry further down below

## Monster/Enemy Craftables & Trophies
* Overall, I wanted to substantially buff all the items related to crafting items from enemy loot, like monster trophies, schrat shields and such. 
* Trophies that you can get from ambitions were also substantially buffed, to make these ambitions much more worthwhile to seek out and complete.
* In general, this is in combination with my armor attachments rework. Overall purpose is to make the craftable items much better in comparison, to make them worth seeking out, and rewarding to finally find/craft, and use.
* This time, for more clarity, instead of posting stat changing, I will post screenshots of the final values of these items.
   * Some more items were also tweaked, outside of monster craftables.

### Trophies / Accessories

* **Undead Trophy**
<img width="312" height="226" alt="Screenshot_293" src="https://github.com/user-attachments/assets/1eeab07d-85c3-4f9f-9c9a-eb40c4c38fcc" />

* **Slayer's Necklace**
   * This is the necklace that the orc slayer event recruit comes with. Decided to add some effect to it, instead of keeping it as a blank item
<img width="306" height="81" alt="Screenshot_294" src="https://github.com/user-attachments/assets/39cccc09-dc62-4724-a9e7-aa5aa37c1c24" />

* **Orc Trophy**
<img width="310" height="123" alt="Screenshot_295" src="https://github.com/user-attachments/assets/d3620673-147f-493f-bf48-989f9d08cab3" />

* **Goblin Trophy**
<img width="308" height="170" alt="Screenshot_300" src="https://github.com/user-attachments/assets/216d5a4a-54bf-4f28-a1dc-4d1c27e50a59" />

* **Hexen Coven Leader Trophy Necklace**
<img width="310" height="208" alt="Screenshot_296" src="https://github.com/user-attachments/assets/3fd57dc5-9ffd-4345-baa9-4362fef592cd" />

* **Hexen Trophy Necklace**
<img width="313" height="143" alt="Screenshot_299" src="https://github.com/user-attachments/assets/e6a0d73d-d02d-444c-b1d9-40698b357864" />

* **Demon Alp Trophy Necklace**
<img width="313" height="131" alt="Screenshot_297" src="https://github.com/user-attachments/assets/a6099e73-4512-4f87-a97b-62a65f6332d8" />

* **Alp Trophy Necklace**
<img width="309" height="127" alt="Screenshot_302" src="https://github.com/user-attachments/assets/c3640f34-2801-48d2-ae7f-5b20258aebb9" />

* **Demonic Banshee Trophy**
<img width="311" height="146" alt="Screenshot_298" src="https://github.com/user-attachments/assets/0bc7ea06-d9bc-45e6-b7e4-c4dcdea6190e" />

* **Nachzehrer Trophy Necklace**
<img width="310" height="123" alt="Screenshot_301" src="https://github.com/user-attachments/assets/038abcf4-9937-4c23-9e48-3d4d4f8b39fb" />

### Misc Accessories

* **Young Anslem's Skull**
<img width="309" height="121" alt="Screenshot_292" src="https://github.com/user-attachments/assets/0f198e41-622a-48ad-98b8-e9c8331f7bee" />

* **Young Anslem's Skull and Jawbone**
<img width="309" height="164" alt="Screenshot_291" src="https://github.com/user-attachments/assets/85d9f9c6-4a5c-41dc-b663-bae761fdfc8c" />

### Armor Attachments (Tier VI, V)

* **Lindwurm Scale Cloak**
<img width="314" height="195" alt="Screenshot_303" src="https://github.com/user-attachments/assets/9f8d9638-2a17-43ec-bf37-2404f33f2149" />

* **Stollwurm Scale Cloak**
<img width="309" height="201" alt="Screenshot_312" src="https://github.com/user-attachments/assets/b88cdc69-070e-47fc-b8cf-027f1be589ef" />

* **Light Padding Replacement**
<img width="310" height="126" alt="Screenshot_304" src="https://github.com/user-attachments/assets/f31460ca-f7f9-4e95-89e6-a00fa3510fc0" />

* **Hyena Fur Mantle**
<img width="313" height="127" alt="Screenshot_305" src="https://github.com/user-attachments/assets/adbd2a8f-7e95-40ef-bf03-678a1525e2d1" />

* **Direwolf Pelt Mantle**
<img width="309" height="171" alt="Screenshot_307" src="https://github.com/user-attachments/assets/87b57049-42a3-4ab7-8a21-dc1e28c1cee6" />

* **White Direwolf Pelt Mantle**
<img width="304" height="170" alt="Screenshot_309" src="https://github.com/user-attachments/assets/ce0e5887-2b84-4fdd-bfae-19327f158c9a" />

* **Bone Plating**
<img width="310" height="176" alt="Screenshot_308" src="https://github.com/user-attachments/assets/1f3d23b5-3a9e-4bd0-b2c1-8eb3e738cae4" />

* **Unhold Fur Cloak**
<img width="309" height="157" alt="Screenshot_320" src="https://github.com/user-attachments/assets/0d531fcb-609b-4e0f-8bd9-bd329ee1531c" />

* **Additional Fur Padding**
<img width="311" height="198" alt="Screenshot_310" src="https://github.com/user-attachments/assets/7736a41b-e721-4141-8002-e42ed9de5215" />

* **Horn Plate**
<img width="311" height="261" alt="Screenshot_306" src="https://github.com/user-attachments/assets/1a1c56e5-5e50-4302-b586-103ef0bc7eec" />

* **Serpent Skin Mantle**
<img width="310" height="178" alt="Screenshot_311" src="https://github.com/user-attachments/assets/f0db1231-8969-494b-b878-81114f204e93" />

* **Redback Silt Cloak**
<img width="313" height="266" alt="Screenshot_313" src="https://github.com/user-attachments/assets/3524c5f0-f96f-40c9-a76f-ac4a66887925" />

### Craftable Shields
* Craftable monster shields were all also substantially buffed, to make them the superior option compared to most other shields, even some named ones (excluding high rolls of course).

* **Lindwurm Scale Shield**
<img width="310" height="174" alt="Screenshot_315" src="https://github.com/user-attachments/assets/188f6419-e5b1-4157-ab24-04ad5a70a0d4" />

* **Schrat Shield**
<img width="309" height="245" alt="Screenshot_316" src="https://github.com/user-attachments/assets/d8ad524f-d860-4af5-8377-886b59d63bf8" />

* **Greenwood Schrat Shield**
<img width="310" height="239" alt="Screenshot_317" src="https://github.com/user-attachments/assets/c55946a2-9194-4ca9-bd24-a31b9d572668" />

* **Kraken Shield**
<img width="312" height="178" alt="Screenshot_318" src="https://github.com/user-attachments/assets/8a5501bf-2028-4d64-9735-33539d9c65bf" />

## Armor Attachments Rework
* As previously said, most tier V armor attachments were substantially reworked. On top of the aforementioned reasons (giving the highlight to the craftable stuff), there are also a few more reasons:
   * Many armor attachments were simple too powerful, or too cheap. Builds oftentimes were pretty much shoehorned into picking specific attachments, like BF bros getting any pauldron for the 40% armor ignoring damage reducion
   * Some others, like one granting 5% head hit chance, were simply far too cheap. Often times costing less than 200 gold, one could buy them right at the start of the game
   * In some cases, attachments were buffed on the other hand, mainly to be better alternative choices

### Pauldrons
* My main issue with pauldrons is that there were essentially 6 different items, from which 5 items were doing practically the same thing, with the only difference being +- 5 armor, or 1 weight.
   * Pauldrons were overall nerfed as a result, but they were also differentiated, serving slightly different roles depending on a brother's build.
   * They were also slightly "tiered", in the sense that there are some inferior, but cheaper choices, and some superior but more expensive ones.

* **Metal Pauldrons**
<img width="310" height="129" alt="Screenshot_321" src="https://github.com/user-attachments/assets/3ad9cbd7-af89-4467-92da-fd2c0e4e4514" />

* **Swan Pauldrons**
<img width="310" height="181" alt="Screenshot_322" src="https://github.com/user-attachments/assets/91bafb9a-9c03-4437-9b9a-3f1a0ed9ed99" />

* **Light Pauldrons**
<img width="307" height="152" alt="Screenshot_323" src="https://github.com/user-attachments/assets/ec547062-8403-48a7-8e41-ffde37da05ae" />

* **Stag Pauldrons**
<img width="311" height="156" alt="Screenshot_324" src="https://github.com/user-attachments/assets/8368e372-267a-4e46-b95c-00786a6118de" />

* **Heavy Pauldrons**
<img width="310" height="155" alt="Screenshot_339" src="https://github.com/user-attachments/assets/a9203ed8-61b7-462c-9485-585be0177b55" />

* **Iron Pauldrons**
<img width="309" height="157" alt="Screenshot_325" src="https://github.com/user-attachments/assets/d31eb39a-ddea-4d78-99a1-aecacc7bc6c8" />

### Gladiator Gear
* In general, they were buffed, so they are more unique, and worth seeking out in the arenas of the south

* **Padded Armor Pieces**
<img width="310" height="173" alt="Screenshot_326" src="https://github.com/user-attachments/assets/4a9b8696-e96d-4d8d-912a-518b5c8e5119" />

* **Metal Armor Pieces**
<img width="315" height="179" alt="Screenshot_327" src="https://github.com/user-attachments/assets/237d0c17-8682-45c2-af0c-4e02f9d58f45" />

### Other Attachments

* **Metal Plates and Rivets**
<img width="310" height="170" alt="Screenshot_328" src="https://github.com/user-attachments/assets/6418a917-bd5c-46e3-8192-2282f26e07ad" />

* **Mail Patch**
<img width="312" height="159" alt="Screenshot_329" src="https://github.com/user-attachments/assets/d9387ebd-ba39-415f-9a82-9250cfd6ff9f" />

* **Leather Shoulderguards**
<img width="311" height="133" alt="Screenshot_330" src="https://github.com/user-attachments/assets/e659681b-f681-47a0-b8dd-679a4baea63f" />

* **Leather Neckguard**
<img width="313" height="154" alt="Screenshot_331" src="https://github.com/user-attachments/assets/2f8cda5b-378d-4c53-93a1-59a79d5b0120" />

* **Metal Joint Covers**
<img width="309" height="197" alt="Screenshot_332" src="https://github.com/user-attachments/assets/88396420-d4c3-4a58-972f-4a0dff696047" />

* **Heraldic Shoulderplates**
<img width="309" height="137" alt="Screenshot_333" src="https://github.com/user-attachments/assets/ea008ad6-6e2c-4936-8616-de65f499c51c" />

* **Double Mail**
<img width="309" height="170" alt="Screenshot_334" src="https://github.com/user-attachments/assets/53b8df12-f6e7-44f8-abfd-7b10e24a9fa7" />

* **Spiked Coif**
<img width="312" height="221" alt="Screenshot_335" src="https://github.com/user-attachments/assets/0538d9eb-3a7d-46e7-9604-76a5f81f490b" />

* **Amulet Coif**
<img width="311" height="178" alt="Screenshot_336" src="https://github.com/user-attachments/assets/c0ebb039-76a9-4528-b0f9-23418674f670" />

* **Skull Chain**
<img width="308" height="217" alt="Screenshot_337" src="https://github.com/user-attachments/assets/5207312b-c1fe-443d-9b80-234b0c512994" />

* **Sacred Shield**
<img width="314" height="135" alt="Screenshot_338" src="https://github.com/user-attachments/assets/379d63f4-3f70-48be-8528-4a5614832800" />

## Ranged Weapons Rework
* Let me just say that this would be SUPER LONG if I wrote in detail, so ill try to keep this part compact. 
   * Here is my general design around it: Make some usually disregarded weapon choices more viable, tone down the latest ranged weapon superiority with recent legends updates, and also provide some new spicy stuff. Here comes:

### Throwing Weapons
   * Especially viable for hybrid builds, and offer utility that other ranged options might not. *no noteworthy debuffs*
      * Most thrown weapons allow for melee attacks, usually a weak variant of the weapon's type. So Throwing axes would get *"Weak Chop"*. The damage of these skills can be improved with the throwing mastery perks (+15%)
      * Also reworked the goblin bolas, to make them an actually viable choice among the others, now they require less ap to use, and have slightly more ammunition. Also, there was a named version of them made
      * Thrust master perk increases the base damage of javelins and throwing spears by +5
      * Throwing axes get the "Ranged Split Shield" skill, if the user has the "Shield Breaker" perk. The skill functions like the throw spear skill, targeting enemy shields. Enemies also get this skill if they have the same perks

### Bows
* High volume of fire and good range, but medium damage and armor penetration, and low armor effectiveness. *Slight debuffs overall*
     * Their damage, armor penetration and armor effectiveness was slightly lowered across the board, with the higher tier weapons getting slightly less nerfs (so now higher tier weapons are even more worth getting, and dangerous to fight against). Some bows were treated differently:
     * The wonky bow was nerfed a lot, its practically useless now
     * The masterwork bow on the other hand, was buffed to the point that its now on par, or even better than named bows, getting increased damage, armor pen and range, instead of being debuffed like other bows 
     * The composite bow was also changed, it is now the most efficient option for damaging armor, and decently strong, resting between the hunting and war bow in strength
     * The weak goblin bow has 1 less range now

### Handguns
* Big Aoe potential, good damage and armor effectiveness, poor armor penetration *Very slight adjustments*
   * Slightly increased damage against armor, but also slightly reduced the weapons durability
   * The *"improvised strike"* skill made more viable to use, and is improved with the crossbow/firearm mastery perk (+10 - 15 dmg)

### Crossbows**
* Primary armor penetration option. High accuracy. *Only slight nerfs*
   * Now all crossbows have 6 range (the weaker ones had 5 before)
   * Their damage remains the same, but their armor effectiveness was very slightly lowered. 
   * Instead of all crossbows having flat 50% armor penetration, now the weaker ones have 40, going up to 50 with the stronger ones
   * The goblin crossbow specifically was changed differently to differentiate it more from the heavy crossbow, and is now weaker in armor penetration, but much stronger in armor effectiveness (95%)
   * Named Crossbows will now do more damage with the "improvised strike" skill

### Slings
* Hard and cumbersome to use, requiring great skill, but can be destructive *these were debuffed the most, but new goodies were added for them!*
   * Slings were essentially treated in 2 categories, the one handed and the staff sling variants.
   * One handed slings:
     * -5% chance to hit, and -5 max damage
     * Slight reduction in armor effectiveness and penetration (-5 to -10%)
   * Staff slings:
     * -10% chance to hit, and -5 min and max damage
     * Greatly reduced armor penetration (-25%) and effectiveness (around -10%)
     * -1 Range

* These changes might sound like "too much" but slings were pretty dominant lately, and I believe they overshadowed some other weapon choices (and enemies) On the other hand, I gave players a new toy for slings: **Sling Ammunition** (description here, details on the items page above)

* Sling ammunition can be used with slings, consuming ammo upon use. But, if this ammo runs out, people can still use slings with normal stones!
* There are 4 new sling ammunition options, 3 can be found in fletchers, and 1 is craftable, here are their names and what they do:
   * **Limestone Pebbles**
     * Light and shaped rocks, they allow higher effective range, higher velocity (+ armor pen) and slightly less fatigue to use, but at the cost of damage and dmg vs armor
   * **Basalt Stones**
     * Heavy, hard rocks, meant to maximise damage but at a steep cost. They Increase damage and dmg vs armor, but at the cost of range, and fatigue required to use!
   * **Pumice Stones**
     * Super light and porous, they are not that damaging, but they are meant to be fired at a high volume. They provide increased range,less ap and less fatigue to use. They also make an intense sound while flying at high speed, offering the capability of scaring those of weak heart (weak morale check on hit). On the other hand, they have much less damage and dmg vs armor
   * **Ifrit Rocks**
     * Hard rocks, but not as heavy as basalt, capable of breaking into pieces upon contact, breaking down to sand that can distract enemies. They also offer additional damage, and effectiveness against armor. Their drawback is that they must be crafted by shimmering stones (from ifrits), and they are few in number (8). They also cost slightly more fatigue to use, but with no ranged penalty