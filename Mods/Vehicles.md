---
aliases:
  - SelfPropelledVehicles
depends_on:
  - "[[Core]]"
optionally_depends_on:
status: idea
created: 2026-11-14
---
## Summary
Shared foundation for every vehicle in the SelfPropelled family. It adds no finished vehicles of its own: it provides the systems that make something drivable, rideable or flyable, so each layer 2 mod only defines its vehicles and their specific behavior.

## Contents
### Vehicle base
- Base vehicle entity: spawning from an item, picking back up, saving and syncing state between server and clients
- Movement modes: ground, water, air and rail, each with its own physics (acceleration, braking, steering, drag, buoyancy, lift)
- Collision with blocks, entities and other vehicles

### Riding
- Seats: multiple seats per vehicle, driver vs passenger roles, entering and exiting
- Controls: shared keybinds (throttle, brake, steer, up/down, horn, lights), remappable once for all vehicle mods
- Camera: third-person vehicle camera with zoom, plus first-person seat view

### Running and upkeep
- Fuel and energy: an abstract "power source" with consumption and refueling, so a vehicle can run on fuel, electricity or something else
- Damage and durability, breaking down, repairing
- Storage: trunks and cargo space as vehicle inventories
- Keys and ownership: locking vehicles, sharing access

### Shared blocks, items and UI
- Vehicle workbench or assembly station
- Paint and color variants
- HUD: speed, fuel or energy, damage
- Vehicle sounds framework (engine, horn, collisions)

## Uses from parent
- [[Core]]: registration helpers, config system, networking utilities

## Provides to others
- Everything above, for every mod that depends on Vehicles (see backlinks)
- Seat and movement systems for the Sports + Vehicles mods (Motorsports, Bikes & Boards, Paddle & Sail, Snow Sports, Air Sports)
- Mount points: attachment slots on vehicles where other mods can add things (turrets from Weapons, flags from Flags, trailers and towing)
- Ride mechanics reusable outside vehicles, e.g. a possible Amusement Parks mod

## Optional integrations
- [[Flags]]: flags mountable on vehicles and ship masts through mount points
- [[Weapons]]: weapons mountable on vehicles through mount points (Vehicles + Weapons ideas: tanks, armed planes, warships)
- [[Clothing]]: protective gear such as helmets for riders

## Open questions
- Fuel: one shared fuel system here, or each mod defines its own fuels on top of the power source abstraction?
- Human-powered vehicles (Bikes & Boards): what replaces fuel, hunger/stamina or nothing?
- How realistic should physics be: arcade-style handling, or closer to simulation?
- Is the ride system generic enough for non-vehicles (roller coasters, carousels), or should that be separate?
- Keys and ownership: needed from the start, or later?
