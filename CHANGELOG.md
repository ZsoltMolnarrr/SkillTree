# 1.7.0+1.20.1

Reworked unreliable chance-based skills into consistent ones (community suggestion):
- Presence of Mind, Arctic Reflex, Divine Favor: always trigger, 20 sec cooldown
- Second Wind: always triggers, 10 sec cooldown
- Opportunist, Tactical Maneuver: always trigger, 15 sec cooldown
- Conviction: always triggers, 10 sec cooldown (no more chaining with multiple rolls)
- Eruption: taking damage builds stacks, erupting at 3 stacks; 50% more damage, 8 sec cooldown
- Scorching Flames: always applies, 3% per stack up to 8 stacks, 5 sec duration (0.5 sec cooldown)
- Winter's Chill: always applies, up to 3 stacks
- Incanters' Cadence: always triggers, 5 sec duration
- Echoing Blast: hits reduce Arcane Explosion's remaining cooldown by 10%
- Conjured Arrow: hits reduce Magic Arrow's remaining cooldown by 1 sec
- Nettle Sprouts: always applies poison
- Preparation: proc chance increased to 50% (from 25%)
- Cold Snap: proc chance increased to 20% (from 10%)
- Flame Trap: Fire Vulnerability now matches Scorching Flames (3% per stack, up to 8 stacks)

Thanks to Afterlyte for the comprehensive list of balancing suggestions!

# 1.6.2+1.20.1

- Fix random crash at launch on Forge (race with Pufferfish's Skills during mod construction)

# 1.6.1+1.20.1

> ### ⚠️ Read this before updating
>
> This release is a **major technical overhaul and is not backwards compatible.**
>
> - **Requires the matching Spell Engine release.** This version will not run on Spell Engine
>   **0.9.x**, and mods built against 0.9.x will not work alongside it.
> - **Update the whole set together.** Spell Engine and every RPG Series mod must be on
>   matching versions. Mixing in an older add-on will break at startup or misbehave in play.
> - **Spell books must be re-obtained.** Spell books from an older world no longer carry valid
>   spell data. Re-craft them, or re-bind their spells at the Spell Binding Table.
>
> **Back up your world before updating.**

- Minecraft 1.20.1 port (Fabric + Forge 47)
- Requires Pufferfish's Skills `0.16.7+1.20`
- RangedWeaponAPI is now optional: the bow/crossbow specialisation nodes fall back to attack damage when it is absent
- Bow/Crossbow specialisation nodes key off `#skill_tree_rpgs:bow` / `#skill_tree_rpgs:crossbow`
  (1.20.1 has no `minecraft:*_enchantable` item tags)
- Dropped effect modifiers with no 1.20.1 attribute: jump strength (Nature's Grasp, Arcane Speed),
  max absorption (the three Ward effects — the absorption itself is unchanged), entity scale
  (Enrage, Juggernaut, Elemental Colossus)

# 1.6.1

- Hydra Brood now conjures an additional Fire Hydra head, instead of an entire additional group

# 1.6.0

- Adopt Spell Engine 1.10 changes
- NeoForge version no longer depends on Forgified Fabric API
- Fully translated content, now supporting 20 languages
- Phase-Shift effect now applies purple-semi translucent tint color to the player

# 1.5.3

- Renamed "Evocation Radiance" to "Arcane Radiance"
- Improved Charge now frees you from movement impairing effects instead of reducing cooldown
- Improved Spirit Wolf now grants +10% maximum health instead of extra duration
- Replaced "Spell Riposte" with "Presence of Mind", now a passive triggered by Blink or Evocation
- Improved Blink now increases teleport distance instead of reducing cooldown
- Replaced the "Presence of Mind" Blink modifier with "Slipstream" (reduces Blink cooldown)
- Reworked Chain Detonation: now detonates on up to 4 targets, with larger radius and improved visuals
- Fissile Magic and Arcane Radiance now roll their chance once per cast, instead of once per enemy hit
- Fixed Crippling Missiles never stacking beyond 1

# 1.5.2

- Update Juggernaut effect bonuses
- Spell modifier root nodes are now mutually exclusive
- Reworked Flame Slash cooldown modifier
- Reworked Rain of Arrows cooldown modifier
- Swap archer tier 1 passive placements
- Fixed Presence of Mind not working #20
- Fixed Arctic Reflex passive
- Fixed Pain Suppression missing icon #21
- Fixed Cheat Death

# 1.5.1

- Fixed invalid `parent` reference in the Stone Spike effect model (exporter artifact)

# 1.5.0

SPELL EXPANSION! - Introducing:

- 48 new major (flavor) skill modifiers - targeting newly added spells
- 48 new minor skill modifiers - targeting existing and new spells

Other changes:

- Small tweaks to some arcane nodes
- Presence of Mind now makes your weapon glow while primed
- Phase Shift now also grants immunity to harmful effects
- Replaced "Justice Served" mace node with "Challenging Blow" (50% chance to taunt targets hit by Smash)
- Fixed bow and crossbow passives triggering on arrows fired from any source; they now only trigger for arrows fired from the matching weapon type
- Update rogue passive icon
- Fix some issues with skill tree node descriptions

# 1.4.4

- Reworked "Conviction" passive now has internal cooldown

# 1.4.3

- Fixed spell nodes becoming non-functional after player death
- Fixed Improved Healing node also affecting the damage of Holy Shock #11

# 1.4.2

- Rework paladin passive "Conviction" to apply for Divine Protection

# 1.4.1

- Fixed Sword specialization not providing attribute bonus

# 1.4.0 - Weapon Skills rework

DISCLAIMER: Reworked skill ID, and node IDs!

- Added new skill tree tab to host independent weapon skills:
  - ID: `skill_tree_rpgs:weapon_skills`
  - 16 new skills
  - 1 static skill, and 1 choice out of 2, per weapon type
  - default point cap of 6
- Reworked skill tree tab ID:
  - `skill_tree_rpgs:skill_tree_rpgs` -> `skill_tree_rpgs:class_skills`
- New skill ID formulas
  - Spell modifiers: `class_tier_{tier}_spell_{choice}_modifier_{modifier}` - for example `archer_tier_3_spell_1_modifier_2`
  - Passive spells: `class_tier_{tier}_passive_{choice}` - for example `archer_tier_3_passive_1`
  - Also applies to skill tree node IDs
- Add conditional attributes feature
- Fixed missing cooldowns on some warrior passives
- Reworked warrior "Trample" skill, replaced by "Second Wind"

# 1.3.0

DISCLAIMER: All spell books and spell scrolls will be reset, due to major API changes. Some (looted) weapons with custom spell containers become non-functional, and need to be re-obtained. Apologies for the inconvenience.

- Update to use Spell Engine 1.9.0

# 1.2.3

- Fix triggers of Killing Spree
- Reduce volume of Arctic Reflex sound effect 

# 1.2.2

- Disable spell specific weakness
- Added Phase Shift cooldown

# 1.2.1

- Swap Sidestep and Leeching Strike positions in Rogue skill tree
- Increased radius of Trample 

# 1.2.0

- Skill Tree now loads if some of the class mods are missing 

# 1.1.1

- Add missing sound effects
- Update some passive spell particle effects 

# 1.1.0

- Vastly increased XP curve, maximal skill points increased to 11
- Fix skills not working after death
- Rework some of the existing skills
  - Rogue: Rupture renamed to Fracture, applies armor reduction instead damage taken increase
  - Warrior: Vitality now provides stacking Evasion Chance
- Add new passive skills for all classes
  - Arcane Wizard - Arcane Trap - Trap on roll
  - Arcane Wizard - Phase Shift - Brief invulnerability on roll
  - Arcane Wizard - Spell Riposte - Bolt on hit
  - Arcane Wizard - Arcane Ward - Shield on cast
  - Fire Wizard - Flame Trap - Roll leaves a trap that deals damage and applies Fire Vulnerability
  - Fire Wizard - Blazing Speed - Roll 50% chance grants temporary movement speed
  - Fire Wizard - Eruption - Taking damage 50% chance triggers an explosive AoE
  - Fire Wizard - Flame Shield - Fire spell casts may grant Fire Ward that absorbs damage and retaliates  - Frost Wizard - Frost Trap - Slow trap on roll
  - Frost Wizard - Frost Trap - Roll leaves a Frost Trap (5s) freezing first enemy (Freeze 6s, up to 4 stacks, 1.5m)
  - Frost Wizard - Arctic Reflex - Roll 25% chance grants 5s window for one instant Frost spell (10s cd)
  - Frost Wizard - Cold Snap - Taking damage 10% chance resets Frost spell cooldowns (30s cd)
  - Frost Wizard - Frost Shield - Frost spells 25% chance grant Frost Ward (absorbs damage, slows attackers, 8s ward, 16s cd)
  - Warrior - Intercept - Chance reset Charge on roll
  - Warrior - Trample - AoE damage while rolling
  - Warrior - Enrage - Buff on taking damage
  - Warrior - Shockwave - Stun near low HP hit
  - Archer - Momentum - Extra Rhythm on roll
  - Archer - Tactical Maneuver - Faster roll recharge chance
  - Archer - Supercharge - Empower next shot
  - Archer - Deflection - Parry buff on low HP hit
  - Priest - Fade - Roll makes nearby mobs drop aggro
  - Priest - Divine Favor - Big heal grants a brief damage absorb shield
  - Priest - Pain Suppression - Damage taken reduction for low HP targets
  - Priest - Celestial Orbs - Spell crits grant damaging orbs
  - Paladin - Crusader Strike - Roll empowers next melee to apply damage taken debuff
  - Paladin - Conviction - Consecutive hits build stacking damage buff
  - Paladin - Divine Hammer - Melee attacks launch a ricocheting hammer dealing spell damage (5s cooldown)
  - Paladin - Ardent Defender - Dropping below 30% HP (or fatal hit) grants temporary max health boost and heal (60s cooldown)
  - Rogue - Leeching Strike - Roll chance grants next melee life steal
  - Rogue - Sidestep - Roll grants stacking evasion; stacks removed on taking damage
  - Rogue - Cheat Death - Fatal blow prevented; brief invulnerability (cooldown)
  - Rogue - Preparation - Evade chance to reset all cooldowns
- New skill tree background :)
- Project now also has a fancy logo :)

# 1.0.3

- Fix technical implementation of skill node tooltip texts, Huge thanks to Pufferfish #1
- Fix background image fitment, Huge thanks to Pufferfish
- Update xp curve

# 1.0.2

- Fix xp curve

# 1.0.1

- Reduce trigger chance of Fissile Magic to 20%
- Reduce damage of Seal of Righteousness
- Update visuals of Seal of Righteousness

# 1.0.0

Initial release

# 