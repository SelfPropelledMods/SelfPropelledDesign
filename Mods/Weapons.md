---
aliases:
  - SelfPropelledWeapons
depends_on:
  - "[[Core]]"
optionally_depends_on:
status: idea
created: 2026-11-14
---
## Summary
Shared foundation for every weapon in the SelfPropelled family. It adds no finished weapons of its own: it provides combat stats, melee and projectile mechanics, ammo and materials, so each layer 2 mod only defines its weapons and what makes them different.

## Contents
### Combat stats
- Shared stats for all weapons: damage, reach, attack speed, knockback, armor penetration, durability
- Damage types: slashing, piercing, blunt, explosive, fire
- Stats tooltip showing these on every weapon

### Melee
- Attack styles: slash, thrust, smash, with sweeps for wide swings
- One-handed vs two-handed weapons
- Blocking and parrying
- Charged attacks

### Projectiles
- Projectile base: flight, gravity, drag, hit detection, piercing through targets
- Recovering spent projectiles (arrows, bolts, thrown weapons)
- Shared by bows, thrown weapons, firearms and siege engines

### Ammo
- Ammo types and consumption
- Ammo containers such as quivers and pouches

### Materials
- Weapons made from different materials (vanilla and other mods' metals) through common tags like `c:ingots/steel`
- Material affects stats (damage, durability, weight)

### Shared blocks and UI
- Weapon crafting station
- Weapon racks for storing and displaying weapons

## Uses from parent
- [[Core]]: registration helpers, config system, networking utilities

## Provides to others
- Everything above, for every mod that depends on Weapons (see backlinks)
- Projectile base for Firearms, which builds its gun framework on top
- Damage types that protective clothing can resist
- Weapons that other families can reuse instead of adding their own (bows for archery, blades for fencing)

## Optional integrations
- [[Vehicles]]: weapons mounted on vehicles through Vehicles mount points (tanks, armed planes, warships); Siege engines on wheels
- [[Clothing]]: Protective Gear resisting specific damage types
- [[Sports]]: archery, fencing and sport shooting using these weapons
- [[Decoration]]: Medieval Décor weapon racks and displays

## Open questions
- Materials: a fixed list of known metals, or data-driven materials that work with any mod's metal? And here, or in Core so tools and armor can use it too?
- Combat: stay close to vanilla combat, or a fuller combat overhaul (parrying, stamina)?
- Damage types: how they work alongside vanilla damage and armor
- Weapon racks: here, or only in Decoration?
- Server config: letting servers disable groups like firearms or explosives, and explosion block damage
