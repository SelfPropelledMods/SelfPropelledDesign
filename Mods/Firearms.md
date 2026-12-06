---
aliases:
  - SelfPropelledFirearms
depends_on:
  - "[[Weapons]]"
optionally_depends_on:
status: idea
created: 2026-12-06
---
## Summary
Shared gun framework for every firearm in the SelfPropelled family. It adds no finished guns of its own: on top of the Weapons projectile and ammo systems it provides firing, reloading, recoil, calibers and attachments, so each layer 3 mod only defines its guns.

## Contents
### Firing
- Fire modes: single shot, semi-auto, burst, full auto, with fire rate per gun
- Accuracy: spread, bullet drop, effect of moving, crouching and aiming
- Aiming down sights and crosshairs
- Bullets as fast projectiles using the Weapons projectile base

### Reloading
- Reload types: detachable magazines, internal magazines, cylinders, single shells, muzzle-loading
- Reload timing, partial reloads, tactical vs empty reloads
- Possible jamming and malfunctions

### Recoil
- Camera kick and recovery
- Recoil reduced by stance and attachments

### Calibers
- Caliber system linking guns to the ammo they accept
- Several guns, even from different mods, can share one caliber
- Ammo crafting: cartridges, shells, powder and shot, possibly an ammo press

### Attachments
- Attachment slots per gun: optics, muzzle, grip, magazine, stock
- Scopes and sights, suppressors, grips, extended magazines
- Attaching and removing at a gunsmithing station

### Feedback
- Muzzle flash, shell ejection, hit markers
- Gun sounds that carry over distance, suppressed vs unsuppressed

## Uses from parent
- [[Weapons]]: projectile base, ammo handling, combat stats, damage types (piercing, explosive), materials, crafting station, weapon racks, stats tooltip

## Provides to others
- Everything above, for every mod that depends on Firearms (see backlinks)
- Shared calibers, so ammo works across all gun mods
- Firing system for vehicle-mounted guns (turrets on tanks, planes, ships)

## Optional integrations
- [[Vehicles]]: mounted machine guns and cannons through Vehicles mount points
- [[Clothing]]: bulletproof vests and helmets from Protective Gear resisting piercing damage
- [[Sports]]: sport shooting in Precision Sports using these guns

## Open questions
- Bullets: true projectiles, or hitscan (instant hit) for performance and smoother multiplayer?
- Realism: real-world calibers, or simplified ammo tiers (pistol, rifle, shotgun, heavy)?
- Black Powder: does the framework handle muzzle-loading and single shots well enough, or does it need its own reload logic?
- Animations: first-person gun animations are a big effort; build our own or use an animation library?
- Mobs: can mobs use guns, and should modded mobs drop ammo?
- Server config: disable firearms entirely, or limit them (no full auto, no attachments)
