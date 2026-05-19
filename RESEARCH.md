# Gacha Design Patterns — Research & Analysis

**Source:** [Number Gacha](https://isabisabel.com/gacha/) by Isabel
**Date:** May 19, 2026
**Context:** Applying distilled gacha mechanics to the poker range trainer (`phillyc/poker_trainer`) and other gamification apps (`phillyc/rpg-game`, future projects)

---

## Table of Contents

1. [What Makes Number Gacha Work](#1-what-makes-number-gacha-work)
2. [Core Mechanic Deconstruction](#2-core-mechanic-deconstruction)
3. [Currency System Analysis](#3-currency-system-analysis)
4. [Progressive Feature Unlocking](#4-progressive-feature-unlocking)
5. [The Satisfying Roll (Animation Design)](#5-the-satisfying-roll-animation-design)
6. [Locked Numbers & Key Economy](#6-locked-numbers--key-economy)
7. [Permanent Upgrades (Charms)](#7-permanent-upgrades-charms)
8. [Battle/Combat System](#8-battlecombat-system)
9. [Events & Time Pressure](#9-events--time-pressure)
10. [Gacha-to-Poker Trainer Crosswalk](#10-gacha-to-poker-trainer-crosswalk)
11. [Gacha-to-Other-Apps Crosswalk](#11-gacha-to-other-apps-crosswalk)
12. [Implementation Recommendations](#12-implementation-recommendations)

---

## 1. What Makes Number Gacha Work

Number Gacha succeeds by distilling the gacha genre to its absolute essence, then layering depth on top with surgical precision. The core loop is **stupidly simple** — tap a button, get a number — but it hooks you through:

**1. Compressed feedback loops.** Every tap costs a scarce resource (♦ diamonds) that regenerates slowly. This creates natural play sessions: you burn through your diamonds, wait for more, come back. The loop is short enough to feel compulsive but gated enough to prevent burnout.

**2. Visible progress toward a concrete goal.** You know exactly where you stand: numbers 1–100, each slot shows whether you've collected it. The completionist drive is enormous. It's not "level up" — it's "fill every slot."

**3. Layered surprise.** A roll isn't just "do you have this number yet?" — each number has levels (rolled it multiple times = higher tier), and numbers above 30 trigger a "pack" animation where the number visually fills in one tick at a time. The reveal is stretched out, adding suspense.

**4. Multiple currencies with different feels.**
- **♦ Diamonds** — regenerating, feels like "free" but limited. The constraint that makes you put the game down.
- **♠ Spades** — earned by playing, feels like real progression. You spend these to unlock content.
- **♣ Clubs** — achievement currency, rare and special. Trophy money.
- **♥ Hearts** — combat resource. Risk/reward.

Each currency operates on a different axis = more interesting decisions.

**5. Progressive complexity.** At first it's just Roll. Then at 3 numbers you unlock the Pack Shop. At 10 numbers, Achievements. At 15, Charms. At 25, Combat. The game expands in scope as you invest, so you never feel overwhelmed upfront — but there's always a new system just around the corner.

**6. The "just one more" roll effect.** The regeneration timer on diamonds creates FOMO. You know that if you come back in an hour, you'll have more diamonds. The game literally tells you "next in 57s." It's engineered to make you leave the tab open.

---

## 2. Core Mechanic Deconstruction

### The Roll (Gacha Pull)

```
Roll → animates number buildup (tick tick tick) → reveals final number
     → if new: flash/celebration
     → if dupe: increment level, award spades
     → deduct 1 ♦ diamond (or 10 for ten-pull)
     → check if any triggers (events, achievements, unlocks)
```

**Key design decisions:**
- Numbers 1–30 roll instantly (lower tier, common)
- Numbers 31–100 get the slow "pack opening" buildup (rare feeling)
- The buildup follows an ease-out curve: starts fast, slows near the end → maximum anticipation
- Audio tick on each step (satisfying without being annoying)

### The Pack Shop

```
Shop displays card packs → pick one → animation flips it → numbers pour out
```

- Packs cost spades, not diamonds (separate economy)
- Different packs have different rarities/costs
- The "bounce-in" animation when a pack appears is deliberately physical
- Failed packs (dupes only) still feel valuable because they level up your numbers

### The Ten-Pull

- Costs 10 diamonds at once
- Shows all 10 results simultaneously with staggered reveal
- Unlockable via charm shop (not free)
- Creates a "whale" option that feels powerful

### Number Leveling System

Each number 1–100 has a level that increases when you roll a duplicate. The level determines:
- Visual treatment in the grid (rarity glow)
- Power in combat
- Spade reward when leveled up

The level curve is designed so early levels are easy, later levels are punishing — classic RPG progression.

---

## 3. Currency System Analysis

| Currency | Earned How | Spent On | Recharge | Feel |
|----------|-----------|----------|----------|------|
| **♦ Diamonds** | Time (1/min, cap 10) | Rolling gacha | Auto-regenerates | "Free but limited" — session gating |
| **♠ Spades** | Rolling dupes, achievements, combat | Packs, shop unlocks, upgrades | Earned by playing | "Real progress" — sense of wealth |
| **♣ Clubs** | Achievements only | Charm shop, special purchases | Rare | "Trophy currency" — special feeling |
| **♥ Hearts** | Start of day, shop | Combat attempts | Limited daily | "Risk currency" — each use matters |
| **🔑 Keys** | Spade shop, events | Unlocking locked numbers | Scarcity-driven | "Unlock currency" — obstacle removal |

### The Genius of the Diamond Economy

Diamonds are the masterstroke. They're free (regenerate), but limited (cap of 10, 1 per minute). This means:

- **Every session has a natural ending.** You burn your 10 diamonds, now you wait.
- **But you can always do more.** Spades, clubs, combat don't need diamonds. If you're hooked, you pivot to a different activity.
- **The timer creates return loops.** "I'll come back in 10 minutes when I have 10 diamonds again."

This is directly applicable to poker training: **instead of forcing the user to practice, let a resource gate the "premium" training mode while free practice is always available.**

---

## 4. Progressive Feature Unlocking

The game gates features behind milestones rather than purchasable unlocks. This is critical for retention because it creates a **constant sense of "what's next?"**

| Milestone | Unlock | Effect |
|-----------|--------|--------|
| 0 numbers | Rolling | Core loop |
| 3 numbers | Pack Shop | New way to get numbers (spade economy) |
| 10 numbers | Achievements | Goals + club currency |
| 15 numbers | Charm Shop | Permanent power-ups (club spend) |
| 25 numbers | Combat | Battle system (team building) |
| 30 numbers | Sportsbook | Betting/entries (spade sink) |

**Key insight:** Each unlock is a new *system*, not just a feature. A new system changes how you play. The game goes from "collector" to "shopper" to "achiever" to "battler" as you progress. This is character arc design applied to a game.

**For poker training:** Instead of one mode, unlock new training modes as the user masters simpler ones. Each mode changes *how* they think about the game.

---

## 5. The Satisfying Roll (Animation Design)

The roll animation is worth studying in depth.

```
─┬─ Tick tick tick... (50ms intervals, 5 * Ft seconds total)
 │   Each tick makes a sound
 │   Number counter spins up to final value
 │
 └─ Reveal (completion)
     ┌─ New number: BIG flash, pop-in animation
     └─ Duplicate: Subtle pulse, spade counter +X
```

**Technical details (from source):**

```javascript
// Easing curve for number buildup
const duration = 5 * timeMultiplier;     // Base 5 seconds
const endDuration = 300 * timeMultiplier; // 300ms final reveal

let cumulative = 0;
for (let step = 1; step <= maxSteps; step++) {
  const progress = step / maxSteps;
  const stepDuration = startDuration +
    (endDuration - startDuration) * Math.pow(progress, 8);
    // ^^ Exponential ease-out: fast start, agonizingly slow finish
  cumulative += stepDuration;
  // Also has ~50% chance of an extra beat before final reveal
}
```

The **ease-out timing** is the secret. The roll starts fast (tick tick tick) then slows down just before the reveal. This creates:

1. Initial excitement (fast ticks)
2. Rising anticipation (slowing ticks)
3. Peak tension (pause before reveal)
4. Satisfaction (the pop)

**For poker training:** When revealing a hand or showing results, use similar timing. Don't just flash the answer — reveal it with anticipation.

---

## 6. Locked Numbers & Key Economy

When you collect enough numbers, some numbers become "locked." They appear in the grid with a padlock. To unlock them, you need a key.

**Genius of this mechanism:**
- Creates artificial scarcity in a 100-number collecting game
- Prevents late-game from becoming trivial
- Keys are earned from specific sources (events, spade shop)
- Forces choice: "Which locked number do I unlock?"

**How it maps to poker training:** A hand type that the user keeps getting wrong could become "locked" — requiring extra study (or a "key" earned by doing other drills) to unlock. This reframes failure as progression: you're not failing, you're accumulating locks that need clearing.

---

## 7. Permanent Upgrades (Charms)

The Charm Shop sells permanent upgrades purchased with clubs. These are **never-resetting power-ups** that change how the game feels.

| Charm | Effect | Category |
|-------|--------|----------|
| Speed Up | 2x, 3x, 4x roll animation speed | Speed-up |
| Diamond Upgrade | +3, +5 diamond cap | Diamond-upgrade |
| Rarity Highlight | Shows rarity colors in grid | Rarity-highlight |
| Max Hearts | +3, +5 heart cap | Max-hearts |
| Ten-Pull | Unlock 10-roll button | Ten-pull |
| Heart Refill | Instant heart refill | Hearts |

**Design insight:** Charms change *feel* not just *power*. Speed-up makes the game feel faster (immediate gratification). Rarity highlight makes the grid prettier (aesthetic upgrade). These are vanity+utility hybrids.

**For poker training:** "Charms" could be training aids — hint text, auto-skip known hands, color-coded difficulty, faster advance settings. Each is a permanent upgrade that *changes how the training feels*, not just how much XP you earn.

---

## 8. Battle/Combat System

The combat system transforms the game from collection to team-building. Your numbers become a squad.

**Combat mechanics:**
- Select 3 numbers as your "team"
- Each number has a power value based on its level/rarity
- Fight waves of enemies with increasing difficulty
- Hearts are the combat resource (limited per day)
- Win = spades + progress; Lose = lose a heart

**What it adds:**
- A reason to care about number levels beyond collection
- Strategic decision-making (team composition)
- Risk/reward (spend a heart to attempt a hard fight?)
- A different game mode for when rolling gets stale

**For poker training:** Combat maps beautifully to "sit at a table" or "enter a tournament." Your range knowledge is your character's power. The better your ranges, the better your "team." Different positions (EP, MP, BTN) are your party members.

---

## 9. Events & Time Pressure

Events appear randomly (~every 4 rolls after 50+ numbers collected) and last 15 minutes. During an event:

- A specific number type is boosted in appearance rate
- Roll cost mechanics may change
- Creates urgency: "Roll now while the event is active!"

**For poker training:** Timed challenges — "Next 5 minutes: 2x XP for Button position drills" or "Flash event: 15 seconds to estimate this range." Creates artificial urgency that breaks routine.

---

## 10. Gacha-to-Poker Trainer Crosswalk

Mapping Number Gacha mechanics directly to `phillyc/poker_trainer`:

### Core Loop: Roll → Collection → Progression

| Number Gacha | Poker Trainer Equivalent |
|---|---|
| Roll for numbers 1–100 | Quiz on hand ranges (169 hand combos) |
| ♦ Diamonds (regen currency) | "Focus tokens" — regen 1 per 2 min, cap 5. Use for "deep focus" quizzes |
| ♠ Spades (earned currency) | "Chips" — earned from quiz accuracy. Spend on power-ups, new content |
| Number level (dupe progression) | Hand mastery level — each hand combo levels up as you get it right |
| Pack Shop | Deck Shop — buy "packs" of random hand quizzes themed by position |
| Charms | Training Upgrades — hint text, auto-skip mastered hands, speed settings |
| Achievements (♣ clubs) | Achievements that award special currency for cosmetic upgrades |
| Battle/Combat | "Sit at a Table" — face AI opponents, your hand knowledge is your weapon |
| Locked Numbers | "Tilted hands" — hands you keep getting wrong get locked, need a focus session |
| Events | Flash drills — limited-time double-XP for specific positions |
| Ten-Pull | "Tournament mode" — commit multiple focus tokens for a gauntlet of questions |

### The Range Grid as the Number Grid

The poker trainer's 13×13 hand grid maps perfectly to Number Gacha's 1–100 grid. Each cell represents a hand (AA, AKs, KQs, etc.) and has:

- **Collection status** — Have you studied this hand?
- **Mastery level** — How well do you know it? (Levels 1–5)
- **Last practiced** — Recency indicator
- **Lock status** — Needs focused review
- **Rarity** — How often this hand comes up in real play

### Proposed Currency System

```
🎯 Focus — regens 1 per 2 min, cap 10. Spend on "deep quiz" sessions.
           Free practice (grid review) doesn't cost focus.
🃏 Chips — earned from correct answers, streaks, achievements.
           Spend on: deck packs, visual themes, permanent upgrades.
🏆 Trophy — achievement-only currency. Rare. Spend on: special themes, bragging rights.
💎 Grit — daily limit. Use for "challenge mode" — high-stakes quizzes with bigger rewards.
```

---

## 11. Gacha-to-Other-Apps Crosswalk

### RPG Game (`phillyc/rpg-game`) — Health Anxiety Games

| Gacha Mechanic | Health Anxiety App Equivalent |
|---|---|
| Satisfying roll animation | Calming breathing exercise — each inhale is a "tick" leading to a relaxing reveal |
| Diamond regen timer | "Calm tokens" — 1 per hour, cap 5. Use for guided sessions. Encourages daily check-ins |
| Progressive unlocks | Unlock new coping exercises by completing simpler ones — never overwhelm |
| Locked numbers | "Triggers" — identify and work through anxiety triggers, unlock peace |
| Number collection | Mood/state collection — each day you log, you "collect" that state |
| Pack shop (surprise) | Randomized calming exercise — spin for a random grounding technique |
| Charms (permanent upgrades) | Coping skill upgrades — once learned, permanently available |
| Achievements | Milestones — "7 days logged," "First panic managed" |
| Combat (team building) | Building your coping toolkit — assemble techniques for different situations |

### Future Gamification Apps

The universal template:

1. **A regenerating primary resource** gates premium activity. Creates natural sessions and return loops.
2. **An earned secondary resource** rewards play. Creates a sense of wealth and progress.
3. **Feature gates** at milestones. Every new system feels like an expansion, not a grind.
4. **Satisfying reveals** with ease-out timing. The anticipation is the fun.
5. **Multiple currencies** on different axes. More currencies = more interesting decisions per session.
6. **Permanent upgrades** that change feel, not just numbers. Invested players get a different experience.
7. **An unexpected second mode** (combat) that recontextualizes everything you've collected.

---

## 12. Implementation Recommendations

### Priority Order for Poker Trainer

**Phase 1 — The Hook (2-3 days)**
1. Hand mastery levels (each of 169 combos has a level 1-5)
2. Focus token economy (regen timer, cap, spend on deep quizzes)
3. Basic animations on correct/incorrect (ease-out reveal)

**Phase 2 — The Engagement Loop (1 week)**
4. Chip economy (earned from play, spent on cosmetic upgrades)
5. Achievement system (milestones + trophy currency)
6. Progressive feature unlocks (new modes at 10/25/50 mastered hands)

**Phase 3 — The Depth (1-2 weeks)**
7. "Sit at a Table" combat mode (team-based quizzes against AI)
8. Locked/tilted hands (hands you struggle with get flagged)
9. Permanent training upgrades (charms — hint text, auto-skip, speed)
10. Flash events (timed double-XP events)

### Image Potential: The Game Loop Flow

```
┌──────────────────────────────────────────────────┐
│                 POKER TRAINER                      │
│                                                    │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐     │
│  │ GRID      │    │ DEEP     │    │ TABLE    │     │
│  │ REVIEW    │───→│ QUIZ     │───→│ (COMBAT) │     │
│  │ (free)    │    │ (costs   │    │ (costs   │     │
│  │           │    │  Focus)  │    │  Grit)   │     │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘     │
│       │               │               │           │
│       ▼               ▼               ▼           │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐     │
│  │ Earn     │    │ Level    │    │ Earn     │     │
│  │ Chips    │    │ Up Hands │    │ Trophies │     │
│  └──────────┘    └──────────┘    └──────────┘     │
│                                                    │
│  ┌──────────────────────────────────────────────┐  │
│  │  SHOP: Spend Chips on Packs / Charms / Skins  │  │
│  └──────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

### Key Principles (Non-Negotiable)

1. **Free practice must always be available.** The gated content should feel like *premium* mode, not *only* mode.
2. **Every action must give feedback.** Correct = sound + animation + chip reward. Incorrect = shake + explanation. Silence is death in game design.
3. **Regen rates must feel generous at first, tight later.** Early game: fast regen to hook. Late game: strategic use required.
4. **Unlocks should be milestones, not purchases.** "Master 10 hands to unlock Table Mode" feels earned. "Pay 500 chips to unlock" feels like a grind.
5. **Animations should be skippable.** After the 100th roll, the player should be able to skip. First few times: let it play. Always: tap to skip.

---

## Appendix A: Key Source Snippets from Number Gacha

### Roll Timing with Ease-Out

```javascript
// From the bundled source — the animation timing curve
const startDuration = 5 * Ft;      // Base tick interval
const endDuration = 300 * Ft;      // Final slow reveal
// power(progress, 8) creates extreme ease-out
// ticks start fast, then agonizingly slow near the reveal
```

### Diamond Regeneration

```javascript
// 1 diamond every ~60 seconds (or)
const or = 60000; // 60 seconds in ms
// Timer shown to player: "next in 57s"
// When timer hits 0: diamond += 1 (capped at maxDiamonds)
```

### Progressive Feature Unlock Checks

```javascript
// Feature gates based on roll count
rolls.length >= 3   → Pack Shop unlocked
rolls.length >= 10  → Achievements unlocked
rolls.length >= 15  → Charm Shop unlocked
rolls.length >= 25  → Combat unlocked
```

### Satisfying Pack Opening

```javascript
// Pack card bounces in, then opens to reveal numbers
// ".bounce-in" CSS class applied for 750ms
// Numbers spill out one by one with staggered timing
```

---

## Appendix B: Related Reading

- [Existing GAMIFICATION_PLAN.md in poker_trainer](./docs/GAMIFICATION_PLAN.md) — already covers XP, levels, streaks, daily challenges, leaderboards, themes
- [Number Gacha](https://isabisabel.com/gacha/) — play it to understand the feel
- [Poker Trainer Design System](./DESIGN.md) — the dark/gold aesthetic that will carry gacha elements
