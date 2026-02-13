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