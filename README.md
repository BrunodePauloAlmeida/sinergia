# Sinergia

**A top-down dungeon roguelite where every item combines with every other: shots, damage, status effects, icons and visual effects are composed automatically, and a verifier proves no combination breaks the game.**

Classic top-down dungeon games gave us rooms, keys and a sword. Modern roguelites added the thrill of stacking items until your shots split, home in, set enemies on fire and chain lightning between them. The magic is in combinations nobody wrote by hand. So are the bugs: shots that spawn shots forever, damage that overflows, two items that silently cancel each other, or a screen so full of particles the game drops to 5 frames per second.

Sinergia is built around that problem. Items are data, not code. A synergy engine composes them into one shot behaviour, one damage formula, one icon and one visual effect, and a verifier searches the combination space for anything that breaks.

## The hard problem

1. **Composable shot pipeline.** A shot passes through stages (fire, shape, motion, collision, on-hit, on-kill, on-expire). Each item adds typed modifiers to stages: flat values, additive "increased", multiplicative "more", overrides, and behaviours such as homing, bouncing, piercing, splitting, orbiting or turning into a beam. Conflicts (a beam that also bounces, a bomb shot that also splits) are resolved by explicit rules, not by pickup order.
2. **Damage and status effects.** Damage types, critical hits, enemy resistances, and status effects such as burn, poison, freeze, slow, charm and chain, with clear stacking rules. Every hit can show its damage breakdown, line by line.
3. **Triggers with a budget.** Effects that spawn effects (a hit that splits, a kill that explodes) run under a recursion and projectile budget, so no combination can run away.
4. **Generated icons and effects.** Each combination gets its own icon, composed from layers each item contributes (shape from the delivery, colour from the damage type, marks from the modifiers), and its own particle effect, composed the same way and kept inside a frame budget.
5. **The verifier.** Exhaustive checks of every pair and every trio of items, plus millions of random larger builds, against properties: finite damage, bounded projectiles and particles, pickup-order independence where declared, no item silently doing nothing, every combination visually distinct.
6. **The game.** Room-by-room dungeons in the classic top-down style, played in the browser, plus a "synergy lab" to pick items and see the shot, the icon, the effect and the damage per second against a training dummy.

## How it is checked

- A hand-computed reference table of damage cases that the engine must reproduce exactly.
- The verifier: zero violations across all pairs, all trios and the random builds.
- Deterministic replays: the same seed and inputs give the same run, frame by frame.
- Performance in Chrome: frame time with thousands of shots and particles on screen.

## Rules this project follows

- All items, art, icons and effects are original. No names, sprites or sounds from existing games.
- The workspace has no sound, so audio is left for later.

## Status

Starting point only. The plan is in [ROADMAP.md](ROADMAP.md), and the research behind it in [docs/research.md](docs/research.md).

## Built with

- TypeScript on Node 22 for the engine, so the same code runs in the browser game and in the verifier
- Canvas or WebGL in Chrome for the game and effects
- Node's built-in test runner

## Setup

```bash
npm test
```

Node 22.6 or newer runs the TypeScript directly; there are no dependencies yet.

## License

MIT, see [LICENSE](LICENSE).
