# Quick Start: Adding Gacha Mechanics to Poker Trainer

If you want to start implementing *right now*, here's the smallest possible v1 — start with **hand mastery levels and a focus token economy**.

## Step 1: Hand Mastery Levels

Each of the 169 hand combos in the 13×13 grid gets a `mastery` field (1–5):

```typescript
interface HandState {
  mastery: number;        // 1-5
  lastCorrect: number;    // timestamp
  streak: number;         // consecutive correct answers
  totalAttempts: number;
  totalCorrect: number;
}
```

- Level 1: Just learned the hand
- Level 2: 60%+ accuracy
- Level 3: 75%+ accuracy
- Level 4: 85%+ accuracy
- Level 5: 95%+ accuracy (mastered)

## Step 2: Focus Token Economy

Add a regen resource that gates "deep quiz" mode:

```typescript
interface FocusState {
  current: number;        // Current tokens (0-10)
  max: number;           // Cap
  nextRegenAt: number;   // Timestamp for next token
  regenInterval: number; // 120000 (2 minutes)
}
```

- Grid review (free browsing) doesn't cost anything
- "Deep Quiz" mode costs 1 focus token — tests you on random hands with scoring
- Tokens regen every 2 minutes
- Cap of 10 means a natural session is ~20 minutes of deep practice

## Step 3: Visual Feedback on Mastery

In the grid, color-code hands by mastery level:

```
Level 1: Dim/gray — undiscovered
Level 2: Bronze border
Level 3: Silver border
Level 4: Gold border
Level 5: Glowing animated border (legendary)
```

Use the existing `--primary: #ddc39c` (gold) from the design system for level 4, and add an animation for level 5.

That's it. Three changes. Everything else (achievements, shop, combat, events) builds on this foundation.