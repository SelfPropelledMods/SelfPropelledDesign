---
aliases:
  - SelfPropelledSports
depends_on:
  - "[[Core]]"
optionally_depends_on:
status: idea
created: 2026-11-14
---
## Summary
Shared foundation for every sport in the SelfPropelled family. It adds no finished sports of its own: it provides the equipment physics, playing areas, matches, scoring and timing, so each layer 2 mod only defines its sports, equipment and rules.

## Contents
### Equipment
- Ball and object physics: bouncing, rolling, spin, friction, flying through the air; used for balls, pucks, shuttlecocks and similar
- Kicking, throwing and catching objects
- Held equipment base for rackets, bats, sticks and clubs: swing, charged power, hit direction

### Playing areas
- Marking tool for painting field and court lines
- Defining a playing area: boundaries, in/out detection, zones (goal area, penalty box, lanes)
- Goals, nets, hoops and targets that detect scoring

### Matches
- Match framework: teams, start and end, periods or rounds, sides switching
- Rules hooks for each sport to plug into: scoring, fouls, restarts
- Referee tools: whistle, cards, manual score correction

### Scoring and timing
- Scoreboard blocks that show match state
- Timers, stopwatches, timing gates and lap counting
- Results and records: best times, match history

### Teams
- Team assignment and team colors
- Spectator stands and seating

## Uses from parent
- [[Core]]: registration helpers, config system, networking utilities

## Provides to others
- Everything above, for every mod that depends on Sports (see backlinks)
- Timing, laps and results for the Sports + Vehicles mods (Motorsports races, Snow Sports and Air Sports runs, Paddle & Sail regattas)
- Team colors for other families to pick up (jerseys, team flags)

## Optional integrations
- [[Clothing]]: Sportswear kits colored by team
- [[Flags]]: team and stadium flags
- [[Decoration]]: Trophies & Displays for medals and trophies, stands and stadium decor
- [[Weapons]]: one set of bows and blades shared with archery and fencing, instead of separate sports versions

## Open questions
- Rules: fully automatic (offside, fouls, line calls) or mostly manual with a referee player?
- Singleplayer: AI players and opponents, or multiplayer only?
- Ball physics vs network latency: how responsive can kicking and hitting feel on servers?
- Stadiums and venues: generated structures, buildable from parts, or both?
- Fitness: does it fit Sports, or belong with a future health/stamina system?
- Timing gates and laps: here, or in Core since Vehicles mods might want them without Sports?
