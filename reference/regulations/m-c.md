# Regulation M-C (archive)

**Regulation: M-C** · 9 September 2026 – 2 December 2026 (UTC dates; 8 Sep
7:00pm PDT – 1 Dec 5:59pm PST) · superseded by M-D.

Archived when M-C ended. Kept so team files stamped `Regulation: M-C` stay
interpretable — a team's per-pick reasoning was true under *these* rules, not
today's. Do not treat anything here as current.

## What was active

- **Mega Evolution only.** All M-A/M-B Megas remained legal, plus 6 added for
  M-C: the 3 "Z Megas" (Mega Absol Z, Mega Lucario Z, Mega Garchomp Z — a
  naming convention for alternate Mega formes, not a separate mechanic) and
  Mega Baxcalibur, Mega Golisopod, Mega Salamence.
- 24 new species, including Rillaboom, Baxcalibur, Salamence, Golisopod,
  Cinderace, Inteleon.
- Item pool added Rocky Helmet, Air Balloon, Terrain Extender and all four
  terrain Seeds. **Choice Band, Choice Specs, Assault Vest, Weakness Policy,
  Mirror Herb, Toxic Orb, Flame Orb and Adrenaline Orb were NOT legal in M-C**
  (all eight arrived with M-D).
- **Battle Bond was not legal**; Battle Bond Greninja, Latias/Latios, Heatran,
  the Regis and the Swords of Justice were not on the M-C roster.
- Pre-M-D move/ability data: Rock Slide 90% accuracy / 30% flinch; Toxic
  Boost was a 1.5x boost; Flash Fire's boost did not survive Mega Evolution;
  Dondozo still had Yawn and Fissure.
- Terastallization present in game files but **not** active. Dynamax and
  Z-Moves **not** active.
- Pikalytics slug was `gen9championsvgc2026regmc`.

## Full changelog carried over from `regulation.md`

| Date | Change | Source |
|---|---|---|
| 2026-09-09 | User correction of a repo inference (not new external information): "Z Mega" is a naming convention for an alternate Mega forme of a species that already had one — mechanically identical to a regular Mega, the same relationship as Mega Charizard X vs Y — not a distinct mechanic as the initial M-C rollover entry had assumed from the name alone. Removed the "Z Mega Evolution" row from Unverified mechanics (one-Mega-per-battle limit and dual-Mega-Stone registration both already apply to it, same as any Mega) and rewrote the Active mechanics prose to state this plainly. | User clarification this session |
| 2026-09-09 | Rolled over M-B → M-C: promoted the former "Incoming regulation" section into Active mechanics/regulation, updated all five machine-readable stamps (`Regulation`, starts, ends, `Last verified`, `Pikalytics slug`), replaced the M-A-vintage "Incoming regulation" section with a "Next regulation" section (nothing announced), added a new item-pool row to Unverified mechanics marked **[unresolved]** rather than [consensus] per `vgc-format.md`'s single-source rule, and recorded the first live M-C usage snapshot (Rillaboom #1 36.64%). M-B archived to `reference/regulations/m-b.md`. Vendored roster/learnset/item data was not yet refreshed at this point — `dex mon`/`dex legal` initially reported M-C-only species and items as absent or unknown | pokemon.com M-C launch page, victoryroad.pro/champions-regulations/, live read of pikalytics.com/ai/pokedex (slug + usage), this session |
| 2026-09-09 | Item pool verification complete: moved the new item row from Unverified mechanics to Active mechanics. Confirmed all seven items (Rocky Helmet, Air Balloon, Terrain Extender, Electric/Grassy/Misty/Psychic Seed) as legal via `dex legal --item` against the M-C-re-vendored pool. Vendored data is now pinned to M-C. Cleared the Unverified mechanics table. | `node tools/dex/cli.js legal --item` verification this session |
| 2026-12-02 | M-C ended and was superseded by M-D. This file finalized as the closed archive for M-C; `reference/regulation.md` rewritten wholesale for M-D per the `vgc-regulation-transition` skill. Note: `Last verified` stayed at 2026-09-09 for M-C's whole life — no intra-regulation re-verification was logged. | pokemon.com M-D launch page, Bulbapedia Regulation Set M-D, Bulbagarden M-D news post, this session |
