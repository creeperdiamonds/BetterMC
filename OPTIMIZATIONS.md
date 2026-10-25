# BetterMC Optimizations

BetterMC builds on top of Folia's regionized multithreading and Paper/Moonrise's existing performance work. Every optimization listed here preserves 100% vanilla gameplay behavior — nothing is changed about how the game plays, only how efficiently the server runs it.

## What's already there (inherited from upstream)

Before any of our patches, Folia and Paper already provide:

- **Moonrise** — rewritten chunk system, starlight lighting engine, optimized block access, collision caching, entity tracker, and fast palette
- **Alternate Current** — efficient redstone evaluation (toggle via config)
- **Activation Range** — entities outside player range tick less frequently
- **Hopper state tracking** — Paper skips hopper work when inventories haven't changed
- **FastUtil collections** — throughout the codebase, replacing Java's defaults

We don't duplicate any of that. Our patches target the gaps left over.

## BetterMC-specific patches

### Skip idle block entity ticking

Furnaces, smokers, blast furnaces, and brewing stands tick every game tick even when they have nothing to do. We add an early return at the top of their tick methods:

- **Furnaces**: skip when not lit, nothing cooking, and no fuel or input items
- **Brewing stands**: skip when brew timer is zero, no fuel, and no ingredient

The moment a player adds items or fuel, the normal tick logic kicks back in. On servers with large farms full of idle furnaces, this removes thousands of wasted method calls per tick.

### Zero-movement entity short-circuit

When an entity's movement delta is exactly zero (not moving at all), we skip the entire collision detection pipeline. This happens more often than you'd think — many entities sit still most of the time. The check costs almost nothing and avoids all the downstream collision work.

### Explosion visibility allocation reduction

Explosions calculate how much each nearby entity can "see" the blast center by casting rays. The original code creates a new `Vec3` object for every single ray origin, even though the coordinates are right there as doubles. We added a primitive-parameter overload of the ray clipping method that passes `double x, y, z` directly, only creating the `Vec3` lazily when an actual block clip is needed. For a TNT explosion near several entities, this eliminates hundreds of unnecessary object allocations.

### Stream removal in player wake-up

`wakeUpAllPlayers()` used Java streams to filter sleeping players. Replaced with a direct indexed for-loop — same result, no stream overhead or intermediate list allocation.

### Pre-sized collision lists

The collision detection code in `Entity.collide()` creates several `ArrayList` instances with the default capacity of 10. In practice, most collision checks involve 0-4 entries. We pre-size these to 4, which avoids wasted memory from oversized backing arrays across millions of collision checks per tick.

### Entity tracker set iteration

When the entity tracker needs to remove players from its tracking set, it copied the entire `seenBy` set into a new `ArrayList` just to iterate safely. We replaced this with `toArray()`, which creates a plain array — cheaper than wrapping in an ArrayList object and avoids the constructor overhead.

### Stationary entity speed calculation

Every entity runs `computeSpeed()` every tick, which calls `position().subtract(lastPosition)` and creates a new `Vec3`. Most entities aren't moving on any given tick. We check if the position reference or coordinates are unchanged and return `Vec3.ZERO` directly, skipping the allocation entirely.

## Design principles

- **No behavior changes**: same mob spawning, same redstone, same damage, same everything. If you can tell the difference in gameplay, it's a bug.
- **No config knobs**: these are pure algorithmic improvements, not tradeoffs. They're always better.
- **Target the hot path**: we profile what actually runs per-tick at scale, not what looks slow in isolation.
- **Reduce allocations over everything**: on a server ticking hundreds of entities and block entities, GC pressure from short-lived objects is often the bottleneck. Most of our patches are about not creating objects we don't need.
