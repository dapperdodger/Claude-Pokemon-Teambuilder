# Current Regulation — Pokémon Champions VGC

<!-- MACHINE-READABLE BLOCK — parsed by .claude/hooks/regulation-phase.js and
     tools/dex (team validation). Keep all five stamps, one per line, exactly
     this wording; dates ISO. `Regulation` is the id team files must match.
     `Pikalytics slug` is the CURRENT format slug for live usage lookups — it
     is NOT derivable from the regulation id (M-B ranked was
     "battledataregmbs3", M-A was "gen9championsvgc2026regma", M-C was
     "gen9championsvgc2026regmc", M-D is "gen9championsvgc2026regmd" — M-B
     broke the pattern, so it cannot be assumed to hold), and a previous regulation's slug keeps serving complete,
     correctly-labelled data forever. Re-check it live and update it here at
     every rollover, and whenever the season number increments.

     DATE CONVENTION — `Regulation starts`/`Regulation ends` record the UTC
     DATE of the official start/end instant, not a local-timezone date. The
     real cutover happens at a specific PDT/PST instant that does not line up
     with a UTC midnight: M-C's start ("Tuesday 8 September 2026, 7:00pm
     PDT") lands at 02:00 UTC on the 9th, and its end ("Tuesday 1 December
     2026, 5:59pm PST") lands at 01:59 UTC on the 2nd — both stamped as the
     UTC date the instant falls on (2026-09-09 / 2026-12-02), not the North
     American calendar date the announcement uses. `formats.regulationHasEnded`
     and the phase hook's ENDED branch both compare using >= against
     `Regulation ends`, deliberately: the regulation is treated as over for
     its ENTIRE stamped end date, not just the day after it, because that
     date is already (UTC) past the actual cutover instant. Every future
     stamp MUST follow this same UTC-date convention or that >= comparison
     will be off by a day. -->

**Regulation: M-D**
**Regulation starts: 2026-12-02**
**Regulation ends: 2027-03-03**
**Last verified: 2026-12-02**
**Pikalytics slug: gen9championsvgc2026regmd**

This file covers **only the current cycle** and is replaced wholesale at each
transition — see the `vgc-regulation-transition` skill. Rules that hold across
regulations (Stat Points system, platform context, roster-vs-legality
discipline, what the local data covers) live in
`reference/champions-format.md`. Past cycles are archived under
`reference/regulations/`.

Regulations turn over every one to three months. A transition is a scheduled
event with a defined workflow, not an emergency.

## Contents

- [Active regulation](#active-regulation)
- [Active mechanics](#active-mechanics)
- [Balance changes](#balance-changes)
- [Unverified mechanics](#unverified-mechanics--do-not-build-around-these-yet)
- [Next regulation](#next-regulation)
- [Usage snapshot](#usage-snapshot)
- [Live usage data — the format slug](#live-usage-data--the-format-slug)
- [Sources](#sources)
- [Changelog](#changelog)

## Active regulation

- **Regulation Set M-D**, active from **Tuesday 1 December 2026, 6:00pm
  PST** (02:00 UTC 2 December — hence the 2026-12-02 stamp) through
  **Tuesday 2 March 2027, 5:59pm PST** (01:59 UTC 3 March — hence
  2027-03-03). 91 days. Ranked Season M-9.
- Official ruleset for most VGC events in that window, including the **2027
  Europe International Championships** (February).
- Prior regulation was **M-C** (9 September 2026 – 2 December 2026) — see
  `reference/regulations/m-c.md`.

## Active mechanics

- **Mega Evolution is the only active competitive mechanic**, one Mega per
  battle. Everything eligible in M-A through M-C stays eligible ("Pokémon
  eligible for Ranked Battles in previous regulation sets remain eligible" —
  pokemon.com).
- **4 new Mega Evolutions** (abilities checked with `dex mon`, matching the
  Bulbagarden announcement):
  - **Mega Heatran** — Fire/Steel, **Water Compaction** (base Heatran: Flash Fire)
  - **Mega Tatsugiri** — Water/Dragon, **Special Order** (new signature:
    +1 SpA on entry; base: Commander)
  - **Mega Latias** / **Mega Latios** — Dragon/Psychic, Levitate
- **24 new Pokémon**, 13 of them "Special Pokémon" (Champions' term for
  one-of-a-kind Pokémon — mostly Legendaries):
  - Regular (11): Grumpig, Flygon, Zangoose, Seviper, Kecleon, Porygon-Z,
    Cryogonal, Grafaiai, Flamigo, Dondozo, Tatsugiri (all three forms)
  - Special (13): Regirock, Regice, Registeel, Latias, Latios, Heatran,
    Regigigas, Cobalion, Terrakion, Virizion, Regieleki, Regidrago, and
    **Greninja with Battle Bond** (see Unverified mechanics)
  - Heatran is reported as the first Legendary allowed in Ranked Battles.
  - Porygon-Z: on the Bulbagarden list and in the re-vendored NCP roster, but
    missing from Bulbapedia's eligible-Pokémon list as read 2026-12-02. Two of
    three sources include it; treated as legal, Bulbapedia's omission looks
    like an editing gap.
- **8 new held items:** Choice Band, Choice Specs, Assault Vest, Weakness
  Policy, Mirror Herb, Toxic Orb, Flame Orb, Adrenaline Orb — plus the Mega
  Stones Heatranite, Tatsugirinite, Latiasite, Latiosite. All verified legal
  via `dex legal --item` against the M-D re-vendor on 2026-12-02.
  **This changes M-A–M-C-era advice:** Choice items and Assault Vest were
  genuinely unavailable until now; anything in this repo saying so is
  describing a past regulation.
- **Terastallization exists in the game files but is NOT active.** Dynamax
  and Z-Moves are not active.
- **No restricted/banned list changes found** on any source checked — recorded
  as "none found as of this check", not "none exists".

## Balance changes

Announced with M-D (Bulbagarden news post; implemented upstream in Pokémon
Showdown's "Champions: Implement December 2026 balance changes", #12475).

- **Rock Slide:** accuracy 90% → 95%, flinch chance 30% → 20%.
- **Screech, Steel Wing, Metal Sound, Frost Breath:** accuracy → 100%.
- **Psych Up** added to 17 more Pokémon (incl. Alakazam, Rotom, Annihilape).
  **Play Rough** to all Eeveelutions. **Roost** to Beedrill and Hydreigon,
  **Slack Off** to Emboar, **Wonder Room** to Umbreon, **Tailwind** to Emolga.
- **Dondozo loses Yawn and Fissure** (confirmed `illegal` via `dex learnset`).
- **Flash Fire:** the Fire boost now survives Mega Evolution (Mega Houndoom,
  Mega Heatran, Mega Chandelure). Note `tools/damage-calc` does not expose the
  new `isFlashFireChamps` side flag yet — calcs relying on a carried boost
  must be checked by hand.
- **Stalwart** (Archaludon, Mega Skarmory) now also ignores Substitute.
- **Toxic Boost** (Zangoose's signature) now doubles physical move power
  while poisoned, up from 1.5x.

## Unverified mechanics — do not build around these yet

| Mechanic | Open question | What it blocks |
|---|---|---|
| Battle Bond Greninja | Bulbapedia's M-D ranked eligibility list and the Bulbagarden post both list "Greninja (Battle Bond)" as a Special Pokémon — able to Mega Evolve, with the Gen 9 one-time Atk/SpA/Spe boost on KO — and the re-vendored data has `Battle Bond` as `championsLegal: true`. But `reference/vgc-format.md` records Battle Bond as banned **by the VGC Tournament Handbook itself**, in every regulation. The ranked sources don't speak to tournaments. **Ranked: legal per two sources. Tournaments: unresolved** until a handbook revision or official tournament rules page for M-D is checked. | Any tournament (Bo3) team using Battle Bond Greninja. Ladder use is fine. |

**An empty or short table means nothing else is open, not that M-D is fully
understood.** Add a row the moment something new surfaces.

## Next regulation

Nothing about the regulation after M-D has been announced as of this check.

## Usage snapshot

**None yet.** As of 2026-12-02 the M-D slug returns Pikalytics' alphabetical
filler (Abomasnow, Absol, Aegislash… all `N/A%`) — no real data. Week one
will be thin and volatile even once it appears; see the `vgc-meta-lookup`
skill's "early in a regulation" section. The final M-C ladder read (Sneasler
30.30%, Rillaboom 30.17%, Incineroar 27.14%, Garchomp 23.42%) describes
the *previous* field, without Choice items, Assault Vest or the 24 new
Pokémon. Treat it as a starting guess only.

**Expected rollover-day hook warnings (checked by hand 2026-12-02):**
- `vendor-staleness` reports Pikalytics' bare default `/ai/pokedex` still
  declares M-C. Pikalytics lags the rollover; pokemon.com, Bulbapedia and
  Bulbagarden all confirm M-D is live. The M-D stamp is correct. Re-check
  once Pikalytics flips its default.
- `reference/format-knowledge.md` is still stamped M-C. `speed-tiers --write`
  correctly refuses the M-D filler page, so it cannot be regenerated until
  real M-D usage exists. Run it again once data appears.

## Live usage data — the format slug

Current slug: **`gen9championsvgc2026regmd`** (also in the stamp block
above). URL pattern: `https://www.pikalytics.com/pokedex/{slug}/{Pokemon}`.
Read off Pikalytics' own format picker on 2026-12-02, where it is labelled
"Pokemon Champions VGC 2026 Regulation Set M-D Showdown" — the same naming
shape as M-C. Pikalytics also now offers `championstournamentsregmc` as a
closed M-C tournament format; the rolling `championstournaments` window will
straddle the M-C → M-D boundary for ~2 weeks.

**The slug is not derivable and a stale one does not fail loudly.** Naming
has taken two different shapes across four regulations: M-A
`gen9championsvgc2026regma`, M-B ranked `battledataregmbs3`, M-C
`gen9championsvgc2026regmc`, M-D `gen9championsvgc2026regmd`. Read it off
`https://www.pikalytics.com/pokedex` live every time. An old regulation's slug
keeps serving complete, normal-looking data.

**So always verify the returned page's own format label names the regulation
you are actually in** before using any number off it.

## Sources

- https://www.pokemon.com/us/news/regulation-set-m-d-is-now-live-in-pokemon-champions
- https://bulbapedia.bulbagarden.net/wiki/Regulation_Set_M-D
- https://bulbagarden.net/threads/pokemon-champions-regulation-set-m-d-details-24-new-pokemon-4-mega-evolutions-and-8-held-items.312119/
- https://www.pikalytics.com/pokedex (format picker; slug read live this session)
- https://github.com/smogon/pokemon-showdown commit d5a4a8f (#12475, balance changes)

## Changelog

| Date | Change | Source |
|---|---|---|
| 2026-12-02 | Rolled over M-C → M-D. Updated all five stamps; recorded 4 new Megas, 24 new Pokémon (13 Special), 8 new held items, and the balance changes; opened an Unverified row for Battle Bond Greninja's tournament legality; recorded the Porygon-Z source disagreement. Vendored roster and learnsets re-vendored to M-D in the same session, and the new items and Megas checked with `dex legal`/`dex mon`. M-C archived to `reference/regulations/m-c.md`. | pokemon.com M-D page, Bulbapedia Regulation Set M-D, Bulbagarden M-D post, live Pikalytics picker, this session |

Earlier changelog history for this file is preserved in
`reference/regulations/m-c.md` (M-C's life) and `reference/regulations/m-b.md`
(M-B's).
