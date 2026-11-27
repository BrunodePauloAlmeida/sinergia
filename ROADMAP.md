# Roadmap

## Where this is going

Pick up any items in any order and get a shot that makes sense, a damage number you can explain, an icon and an effect that look like the combination, and a game that never breaks. This will take many sessions; one session should move one or two phases forward.

## Constraints

- All content is original: items, names, art, icons and effects.
- The engine is DOM-free TypeScript, so it runs in the browser and in Node for the verifier and tests.
- No sound on the workspace desktop.

## Phases

### 1. Effect model and damage
- [ ] Shot pipeline with stages: fire, shape, motion, collision, on-hit, on-kill, on-expire
- [ ] Typed modifiers: flat, increased, more, override, behaviour
- [ ] Damage types, critical hits, resistances, and a line-by-line damage breakdown
- [ ] Hand-computed reference table of damage cases

### 2. Behaviours and conflicts
- [ ] Homing, bouncing, piercing, splitting, orbiting, beams, explosions
- [ ] Explicit conflict rules, independent of pickup order
- [ ] Status effects with stacking rules: burn, poison, freeze, slow, charm, chain

### 3. Triggers and budgets
- [ ] On-hit and on-kill effects that spawn effects, with a depth limit
- [ ] Projectile and particle budgets per frame

### 4. The verifier
- [ ] Properties: finite damage, bounded shots and particles, order independence where declared, no silent no-op items
- [ ] Exhaustive pairs and trios; random larger builds
- [ ] Mutation tests: break a rule, the verifier must catch it

### 5. Icons and effects
- [ ] Icon composition from item layers, as SVG
- [ ] Particle effect composition, within a frame budget
- [ ] Distinctness check between combination icons

### 6. Synergy lab
- [ ] Pick items, see the shot, icon, effect and damage per second against a dummy

### 7. The game
- [ ] Deterministic fixed-step engine with input recording
- [ ] Room-by-room dungeons in the classic top-down style, enemies, a boss
- [ ] Item rooms and a run of several floors

## Done means

- At least 150 items, all defined as data.
- The verifier finds zero violations across all pairs (11,175 for 150 items), all trios (551,300) and 10 million random builds of up to 8 items.
- The engine reproduces every case in the damage reference table exactly.
- Every pair of items gives a distinct icon under a set difference threshold.
- The same seed and inputs replay to an identical state.
- The game holds 60 fps in Chrome with 2,000 shots and their particles on screen.

## Open decisions

- Language: the engine in TypeScript (same code in browser and verifier), or a Python verifier over a shared rule format.
- Which conflicts are intended (a beam that cannot bounce) and which are bugs.
- Whether pickup order may ever matter, and where.

## Later

- Co-op on one screen
- Sound, generated in the browser
