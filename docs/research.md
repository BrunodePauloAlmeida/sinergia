# Research

Checked on 27 November 2026, before the first session, because the workspace desktop has no internet. The games below are references for how systems work, not sources of content.

## Additive and multiplicative modifiers

- In Path of Exile, "increased" and "reduced" modifiers are additive with each other, and "more" and "less" modifiers are multiplicative.
- The usual order of application is flat stats first, then additive percentages summed into one factor, then each multiplicative factor applied in turn. Example: 200% increased and 100% more gives 1000 × (1 + 2.0) × (1 + 1.0) = 6000.
- Two "20% more" modifiers give 1.2 × 1.2 = 1.44, not 1.4.

Sources: Path of Exile Wiki, "Increase"; Maxroll, "Damage Scaling" (PoE 2); Path of Exile forums.

## Item synergies in roguelites

- The Binding of Isaac's items change the player's attributes, add or change shot ("tear") effects, and more. Rebirth had 341 items and Repentance brought the total to 719.
- With that many items, players report that it is hard to know every combination, and some items cripple others. Developers adding new characters keep explicit lists of which item effects work with them and which don't.
- A developer discussion suggests building synergies from configurable stages (projectile type, travel, firing) rather than hand-written pairs, since hand-writing every pair is a massive amount of work.

Sources: Binding of Isaac: Rebirth Wiki (wiki.gg), "Items"; Steam community discussions; Unity forum, "Binding of Isaac type synergies".

## Composition and recursion limits

- In Noita, modifiers apply to the next spell and stop when they reach an actual spell, so several modifiers stack onto one projectile.
- Spells that call other spells are limited by a recursion level; the limit is 2 in the base game.
- Spells that copy other spells also have iteration limits (for example, 4 for Divide By 2).

Sources: Noita Wiki, "Guide: Wand Mechanics", "Expert Guide: Calling and Recursion", "Divide By 2".

## What this means for Sinergia

- Damage uses explicit layers: flat, increased (summed), more (multiplied), then resistances, and every hit can print them.
- Effects that create effects carry a depth and a budget, checked by the verifier.
- Pairs are never written by hand; they come out of stage rules, and the verifier is how we know they are right.
