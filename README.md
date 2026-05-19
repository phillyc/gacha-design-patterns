# Gacha Design Patterns 🎰♠️

**Research on applying gacha game mechanics to poker training and gamification apps.**

Inspired by [Number Gacha](https://isabisabel.com/gacha/), a brilliantly distilled gacha game by Isabel. This repo captures what makes it work and how to apply those patterns to:

- [`phillyc/poker_trainer`](https://github.com/phillyc/poker_trainer) — Poker range training with hand mastery levels, currency economies, and progressive unlocks
- [`phillyc/rpg-game`](https://github.com/phillyc/rpg-game) — Health anxiety games with calming mechanics
- Future gamification projects

## The Core Insight

Number Gacha proves that a gacha game stripped to its essence — roll a number, collect it, level it up — can be deeply satisfying without animations, story, or graphics. The secret is **layered progression systems, multiple currencies that feel different, and progressive feature unlocks that keep the game expanding**.

Every mechanic maps cleanly to poker training. A 13×13 hand grid is essentially the same as a 1–100 number grid. Each hand needs to be "collected" (studied), "leveled up" (mastered), and eventually "battled with" (used in table play).

## Contents

- [Full Research Doc](RESEARCH.md) — deep analysis of every mechanic
- Existing [GAMIFICATION_PLAN.md](https://github.com/phillyc/poker_trainer/blob/main/docs/GAMIFICATION_PLAN.md) in the poker trainer repo

## Key Takeaways

| Gacha Mechanic | Poker Trainer Equivalent |
|---|---|
| Roll for numbers 1–100 | Quiz on 169 hand combos |
| ♦ Diamonds (regen currency) | Focus tokens (regen, gate deep practice) |
| ♠ Spades (earned currency) | Chips (earned from accuracy) |
| Number levels | Hand mastery levels |
| Pack Shop | Deck Shop (themed hand packs) |
| Charms | Training upgrades (hints, speed, auto-skip) |
| Battle/Combat | Sit at a Table (AI opponent mode) |
| Locked Numbers | Tilted hands (need focused review) |
| Events | Flash drills (limited time bonuses) |
