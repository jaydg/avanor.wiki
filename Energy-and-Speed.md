How often a creature acts. Content declares it as **`speed`**, the first
argument of `:Basic()`, and it is a **rate**: 100 is a person's pace, 50
is half of it, 200 is twice. It is the same figure the status line prints
as `Sp:`.

Internally the scheduler works in the opposite direction. `ttmb` is a
**duration** — how many time units one action costs — so **higher is
slower**, and a creature with `ttmb` 700 acts more often than one with
1500. `XCreature::SpeedToTurnTime()` is the single place the two meet.

`:Basic()` still takes one more number that looks like speed and is not:
`attack_energy` is rolled, stored, saved to your character file, and
never read by anything. See [Attack time](#attack-time-is-still-unbuilt).

---

## The one number that matters: ttmb

`ttmb` lives on `XObject` (`engine/xobject.h:163`) — "basis of time to
move" — with `ttm`, the countdown to this object's next turn.

For a creature it is set once, at construction, by inverting the declared
speed:

```cpp
// creature/anycr.cpp:89
ttmb = XCreature::SpeedToTurnTime(cr->speed.Throw());
ttm  = ttmb;

// creature/creature.h
return speed > 0 ? 100000 / speed : 1000;
```

For the hero it is set from the race table, through a named setter:

```lua
-- world/hero.lua
SetSpeed(hero, race.speed)
```

All seven races are `"0d0+100"` — the pace everything else is measured
against.

---

## How the scheduler spends it

`XScheduler` (`engine/xscheduler.h`) is a ring of `XSCHEDULER_STEPS_AHEAD`
= 100 buckets, each one `XSCHEDULER_TIME_SLICE` = 100 time units wide.

`Place()` works out how far ahead an object belongs and moves it there,
charging it for the trip:

```cpp
shift = sp->ttm / XSCHEDULER_TIME_SLICE + 1;   // buckets to skip
sp->ttm -= shift * XSCHEDULER_TIME_SLICE;      // pay for them
```

`Get()` walks the ring. An object whose `ttm` has gone **negative** is
returned — it acts. An object still in credit is re-placed further ahead.
After acting, `XCreature::Run()` buys the next turn:

```cpp
// creature/creature.cpp:474
if (ttm <= 0) {
    ttm += GetSpeed();
}
```

So the cadence of a creature is `ttmb / 100` buckets. At `ttmb` 1000 that
is ten buckets between turns; at 700, seven; at 1500, fifteen.

**In game time**, `XTime::RunTime()` is called once per bucket the ring
advances past and adds 17 seconds (`game/xtime.cpp:117`). One bucket ≈ 17
s, so an ordinary action at `ttmb` 1000 takes about **170 seconds** of
game time, and a day is roughly 500 actions.

The ring is 100 buckets, so a single placement can skip at most 99 of
them; anything slower than 9900 units is carried forward in stages rather
than scheduled in one go. Nothing in the world is near that — but
`XLocation` sets `ttmb` to 1000000, and that is how it gets away with it.

---

## GetSpeed(): what changes it in play

`Run()` does not add `ttmb`, it adds `GetSpeed()`
(`creature/creature.cpp:798`), and that is where every dynamic effect on
speed lives. It starts from `ttmb` and multiplies.

Because `ttmb` is a duration, a multiplier **above** 1 is a penalty.

### Hunger

```cpp
if (nutrio < base_nutrio * 8 && nutrio > base_nutrio * 4) {
    speed = (int)(speed * 0.92);
} else if (nutrio < base_nutrio * 2) {
    speed = (int)(speed * 1.2);
} else if (nutrio > base_nutrio * 12) {
    speed = (int)(speed * 1.1);
}
```

Laid against the hunger words on the status line
(`creature/creature.cpp:703-726`):

| `nutrio` | Status line shows | Speed |
|---|---|---|
| > 18× | `overfed!` | ×1.1 — slower |
| > 14× | `bloated` | ×1.1 — slower |
| > 12× | `satiated` | ×1.1 — slower |
| > 10×, ≤ 12× | `satiated` | unchanged |
| > 8×, ≤ 10× | *(nothing)* | unchanged |
| > 6×, < 8× | `hungry` | **×0.92 — faster** |
| > 4×, ≤ 6× | `very hungry` | **×0.92 — faster** |
| ≥ 2×, ≤ 4× | `weak` | unchanged |
| > 1×, < 2× | `weak` | ×1.2 — slower |
| ≤ 1× | `dying!` | ×1.2 — slower |

Two things fall out of this that are worth knowing before touching it.
**Being hungry makes you about 8% faster** — the lean-and-quick idea, and
it applies to `very hungry` as well, which is the tier that interrupts
your actions. And the boundaries do not match the words: `satiated` spans
10×–14×, but only its upper half is slowed, so the same word on screen
means two different speeds.

### Burden

```cpp
int str = stats->Get(XStats::STR);

if (carried_weight >= str * 120 && carried_weight < str * 200) {
    speed = (int)(speed * 1.1);
} else if (carried_weight >= str * 200 && carried_weight < str * 280) {
    speed = (int)(speed * 1.3);
} else if (carried_weight >= str * 280) {
    speed = (int)(speed * 2);
}
```

The thresholds are the carry-state boundaries from
`XCreature::CarryValue()` (`creature/creature.cpp:2030`): ×1.1 at
`BURDENED`, ×1.3 at `STRAINED`, ×2 at `OVERBURDEN` or worse.

One discrepancy: `CarryValue()` computes its limits from
`stats->Get(STR) + added_stats.Get(STR)`, and this does not add
`added_stats`. A strength buff raises what you may carry without raising
the weight at which you start slowing down.

### Modifiers

`Slower` is the content-facing knob, and it is the only one that touches
`ttmb` itself rather than the multiplier:

```cpp
// magic/modifiers.cpp:274, :295
owner->ttmb += row->slower;   // on set
owner->ttmb -= row->slower;   // on remove
```

Two modifiers use it (`world/modifiers.lua`): `boost_speed` at
`Slower = -300` and `slowness` at `Slower = 300`. On an ordinary creature
that is 1000 → 700 and 1000 → 1300 — a 43% gain and a 23% loss in actions
per unit time.

---

## What the player sees

The status line prints speed as a **rate**, inverted from the internal
duration (`creature/creature.cpp:687`):

```cpp
100000 / GetSpeed(),      // the "Sp:" figure
```

`ttmb` 1000 shows `Sp:100`. Overburdened, it shows `Sp:50`. So the number
on screen behaves the way a player expects — bigger is faster — while the
number in the code is the opposite. This is the single most reliable
source of confusion in this system, including in the previous version of
this document.

---
## Attack time is still unbuilt

`MonsterBuilder::Basic()` takes

```
:Basic(speed, attack_energy, size, weight)
```

and the constructor turns the second into a plain int
(`creature/anycr.cpp`), which is serialized and **never read**. 47 of the
104 creatures give it a value different from their speed, so a separate
attack speed was clearly meant.

`XCreature::MeleeAttack()` separately computes a per-blow time cost from
the weapon's use time — `GetUseTime()` is `1000 - level * 30`, so an
attack costs exactly one move at no skill and 3% less per skill point —
and then throws that away too. Every action in the game is charged the
same flat `ttm += GetSpeed()`.

See [#14](../../issues/14), which needs the same
machinery.

---

## What content actually uses

104 creature definitions. Speeds, as content now writes them:

| `speed` | `ttmb` | Creatures | Relative to the hero |
|---|---|---|---|
| 143 | 700 | 1 | 43% more actions |
| 125 | 800 | 2 | 25% more |
| 111 | 900 | 7 | 11% more |
| ~100 | ~1000 | 67 | the same |
| 96 | ~1040 | 12 | 4% fewer |
| 86 | ~1170 | 4 | 15% fewer |
| 76 | ~1320 | 5 | 25% fewer |
| 67 | 1500 | 1 | 33% fewer |
| 56 | ~1800 | 4 | 44% fewer |
| 46 | ~2200 | 1 | 55% fewer |

The ends: **Roderick** is the quickest thing in the world; the **grey
ooze** is the slowest, at rather under half a person's pace, with the
**gelatinous cube** and the three crawlers just above it.

Most creatures still declare their speed as dice — the gelatinous cube
is `1d10+50` — so individuals of a kind differ by a few per cent, and a
kind whose range straddles 100 (the centipedes, `1d30+80`) has some
members quicker than the hero and some slower.

## Non-creatures on the same clock

`ttm`/`ttmb` are `XObject` fields, so anything scheduled uses them:

| Object | `ttmb` | What the tick does |
|---|---|---|
| `XLocation` | 1000000, or whatever `CreateTimerEvent()` sets | runs the location's Lua event (`game/location.cpp:888`) |
| `XCorpse` | 1000 | one step of decay (`item/xcorpse.cpp:72`) |
| `XGenerator` | its `run_time` | one repopulation pass (`engine/xgen.h:42`) |

`XLocation::CreateTimerEvent(event, ttm)` is the Lua-facing way to ask for
a periodic callback, and it sets both fields from its argument.

---

## What is left

Movement speed is done: the dead `base_speed` and the never-authored
`move_energy` are gone, content declares one honest `speed`, and the
conversion was applied so that **no creature became faster than it was**
- 26 slowed to the pace they had always claimed, the rest held at the
hero's.

What remains:

1. **The clamp.** 67 creatures declared themselves faster than the hero
   and were held at 100 rather than being let loose. For most that was
   rounding (`1d10+95` is a hundred), but eight meant it: the giant bee
   and wasp (250), Gekta (205), the death beetle (170), the huge bat,
   werewolf, lemure and killer beetle (150). Un-clamping those is a
   deliberate difficulty change, one creature at a time.
2. **Per-action costs**, so that `attack_energy` means something; see
   [Attack time](../../issues/14).
3. **Experience does not know about time.** `GetCreatureStrength()` is
   `thit * tdmg * GetMaxHP()`, with no term for how often a creature
   acts. A gelatinous cube is now markedly easier and pays exactly what
   it always did.

---

## Where it lives

| What | Where |
|---|---|
| `ttm` / `ttmb` | `engine/xobject.h:163` |
| the ring, slice and step constants | `engine/xscheduler.h:33-34` |
| placement and dispatch | `engine/xscheduler.cpp:38-138` |
| the turn charge | `creature/creature.cpp:474` |
| hunger and burden multipliers | `creature/creature.cpp:798` |
| the `Sp:` display | `creature/creature.cpp:687` |
| speed rolled and inverted | `creature/anycr.cpp:89` |
| `:Basic()` | `creature/anycr.cpp:376` |
| `SpeedToTurnTime` / `SetSpeed` | `creature/creature.h`, `lua/api_actor.cpp` |
| `Slower` | `magic/modifiers.cpp:274`, `magic/modifiers.h:91` |
| game clock | `game/xtime.cpp:116` |
| race speeds | `world/hero.lua` |
