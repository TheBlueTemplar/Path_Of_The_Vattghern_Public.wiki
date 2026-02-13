# Events & Encounters
*PoV adds around 50 events across all different kinds. As you can understand, thats quite taxing to document here. So instead, only the most important events gameplay-wise will be included here. Those that players would usually ask about (so to answer questions like "when does x event to get y recruit appear")*

## Special Events
*Special events are an event category that automatically play out when the right conditions are meant. PoV mainly uses them for doing "story events" - an event chain that controls the flow of a playthrough with PoV, and gives the player "quests" and direction*

### Story Event 01
<img width="210" height="210" alt="pov_killed_mutant" src="https://github.com/user-attachments/assets/bdc42693-f4aa-4755-a54c-a80622de38ee" />

* **Triggers:**
   * Kill your first mutant in a Campaign
* **The Event:**
   * Directs the player to obtain a mutagen item.
* **Effect:**
   * Unlocks corpse and mutagen drops
   * Unlocks mutagens sale in Alchemists and Black Markets
   * Unlocks a few events and encounters relevant to mutagens and crafting materials for the Trial of the Grasses

### Story Event 02
<img width="210" height="210" alt="pov_got_mutagen" src="https://github.com/user-attachments/assets/b658b525-a396-4eb2-b36e-cac26ffd81c3" />

* **Triggers:**
   * Have a mutagen item in your inventory
* **The Event:**
   * Directs the player to craft the Trial of the Grasses, and use it to make a Vatt'ghern
* **Effect:**
   * Unlocks the Trial of the Grasses recipe
   * Unlocks the Ambition to get a vatt'ghern

### Story Event 03
<img width="210" height="210" alt="pov_vattghern_potion" src="https://github.com/user-attachments/assets/b0cb79ef-7827-4cdd-8096-7bfbe4e36c28" />

* **Triggers:**
   * Successfully Create a Vattghern
* **The Event:**
   * Directs the player to strengthen their Vatt'ghern, and prepare for what is to come
* **Effect:**
   * Unlocks the "Craft Vatt'ghern Sword" ambition (when the vatt'ghern reaches lvl 10)
   * Unlocks Vatt'ghern Contracts

### Story Event 04
<img width="210" height="210" alt="pov_vattghern_sunset" src="https://github.com/user-attachments/assets/0fbbacbb-ae58-4e75-8ce3-32f027ce619f" />

* **Triggers:**
   * Have a Vatt'ghern of at lease level 12, and with 2 or more mutations
* **The Event:**
   * Directs the player to go and complete a Vatt'ghern Contract
* **Effect:**
   * Unlocks an Ambition to complete a Vatt'ghern Contract (WIP - Not yet implemented)

## Events

### Misanthropist becomes a Psychopath!
<img width="210" height="210" alt="pov_psychopath_event" src="https://github.com/user-attachments/assets/f6b92f20-d880-4609-8b7b-c7181fb9deb4" />

* **Conditions:**
   * Have a person with the Misanthropist Trait, and over 77 Human kills
   * Super high chance to happen if conditions are met
* **Effect:**
   * That person loses the Misanthropist Trait and gains the Psychopath Trait instead
     * That is essentially an upgrade, as the Psychopath trait grants vast bonuses when fighting humans, but slight penalty if fighting anything else

### Too Many Corpses!
<img width="210" height="210" alt="pov_corpse_cart_full" src="https://github.com/user-attachments/assets/e1bddfc6-6041-4034-a630-3bfd8779f406" />

* **Conditions:**
   * Have over 12 Corpse Items
   * Have 4 Brothers or more
   * Event chance increases, for each corpse item you have
* **The Event:**
*Event starts with the men complaining that you have too many corpses, and the stench is unbearable. All brothers get a 30% chance to lost 0.5 Mood. You get the following choices:*
  * Keep Them
    * Keep the Corpses
    * Each brother has 60% chance to lose 1.0 mood
  * Dispose Them
    * Lose all your corpse items
    * Each brother has 70% chance to gain 0.5 mood
  * Dispose Some
    * You lose a third of your corpse items (chosen at random)
    * Each brother has 25% chance to gain 0.5 mood
  * (If you have a Taxidermist, Alchemist, or Gravedigger) Let a Specialist handle this 
    * Keep the Corpses
    * Stench becomes manageable, each brother has 30% chance to gain 0.5 mood
    * The specialist brother gains 1.0 mood, happy for "saving the day"

## Encounters

### Look for Ingredients
<img width="210" height="210" alt="pov_anatomist_over_tools" src="https://github.com/user-attachments/assets/c484d2ba-0be7-4e67-aab4-4594c89daf3b" />

* **Location:** `Town`
* **Cooldown:** `45`
* **Conditions:**
   * Have available stash space
   * Have 4 Brothers or more
   * Settlement must have a taxidermist or alchemist
   * Must have completed PoV story event 01, OR play a Vatt'ghern origin
* **The Event:**
*You visit an alchemist, looking for ingredients to make the Trial of the Grasses. But the alchemist wants to experiment on one of your bros in exchange. Options are:*
  * Decline
    * (event ends)
  * Unhold Heart
  * Third Eye
  * Sulfurous Rocks
  * Poison Gland
  * Adrenaline Gland
  * Nachzehrer Brain
    * if you select any of the above, you will get the relevant item, and a random brother will suffer the following:
      * -2.0 Mood (was experimented on)
      * Severe HP Damage
      * Gets a random piercing type Injury

### Alchemist Wants Mutagen
<img width="210" height="210" alt="event_184" src="https://github.com/user-attachments/assets/6b1484be-1884-4b0c-abd8-d809727e3520" />

* **Location:** `Town`
* **Cooldown:** `40`
* **Conditions:**
   * Must be Daytime
   * Have at least 1 mutagen in your inventory
* **The Event:**
*During a visit, an alchemist has great interest in buying one of your mutagens. He will offer money that are around 8 times of the mutagens original value (4000 crowns for a direwolf mutagen for example) Options are:*
  * Decline
    * (event ends)
  * Accept
    * Get the money, lose the mutagen
  * (If you have a: Peddler, Merchant Commander, or Vatt'ghern with Hexe mutation)
    * Regardless of what you chose above, a character with one of the above properties will barge in and try to haggle for you
      * If the character is a Peddler, or one with the Hexe mutation: The alchemist will offer to buy the item with a 33% Better price (so it would be 5200 for the example above)
      * If the character is a merchant commander: The alchemist will offer to buy the item with a 66% Better price (so it would be 6400 for the example above)
     * You can now decline for a second time, in which case the event will end.

### Old Seer Wants to Join
<img width="210" height="210" alt="pov_seer" src="https://github.com/user-attachments/assets/82425d62-bb4f-44ce-a299-75629b2f4228" />

* **Location:** `Camp`
* **Cooldown:** `50`
* **Conditions:**
   * Must have a Vatt'ghern
   * Must have space in your company for a new recruit
   * Current day must be >= 30
   * Must NOT be at the south or north ends on the map (top or bottom 20%)
   * Must NOT have a seer already
* **The Event:**
*While camping, a seer visits and requests to join your company. Options are:*
  * Decline
    * (event ends)
  * Accept
    * Congrats! You get a seer! (Its a PoV-adapted version, check Backgrounds article)

### Teach Someone to Read
<img width="210" height="210" alt="pov_reader" src="https://github.com/user-attachments/assets/bf23032e-f139-46d0-a4d3-95d0c509fbb3" />

* **Location:** `Camp`
* **Cooldown:** `12`
* **Conditions:**
   * Must someone who can Read in your company
   * Must also have someone who cannot read, but can learn to do so
   * Have available stash space
* **The Event:**
*While camping, an educated brother asks you to help teach someone how to read, they could benefit from it. Options are:*
  * Decline
    * (event ends)
  * Accept
    * You get a "Reading Notes" item, which can be used at a brother to make them study (so they can learn to read)
    * "Teacher" gets +0.5 Mood, for getting to educate someone a bit