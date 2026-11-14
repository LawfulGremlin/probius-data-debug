# Live 2.57.0.98348 — Hotfix - 10/5/2026, amended by Probius

*from 2.57.0.98304*

> Blizzard's official notes with Probius additions. Green text marks changes found in the game data that the official notes do not mention. Green means additional, not a buff.
>
> Our next Heroes of the Storm patch is live! Read on for more information.
>
> NOTE: Orange text indicates a change between PTR and Live notes.
>
> Blizzard's original text colors are not available from the published page.

## Legend

- 🟢 **Probius addition — not in official notes**
- ⚠️ **Discrepancy — game data differs from the official notes**
- ❔ **Coverage uncertain — may be missing from the official notes**

22 additions · 0 discrepancies · 1 uncertain · 16 confirmed

## Hotfix - 10/5/2026

- Xal'atath Balance Updates  
  Abilities
- Shadow Mark (Q)
  - Void Orb speed slightly increased.
- Dark Heart Ritual (W)
  - 🟢 **Probius addition — not in official notes:** Dark Heart detonation radius reduced from 4 to 3. Unstable Core's flame pool uses the same radius, so it shrinks as well.
  - 🟢 **Probius addition — not in official notes:** The reveal applied by the Dark Heart Ritual's impact now also affects stealthed (Hidden) enemies in its radius. It now marks enemies as Detected and lasts 1.1 seconds, up from 0.125 seconds.
  - 🟢 **Probius addition — not in official notes:** Dark Heart's damage link search now only picks Visible targets.
- Void Step (E)
  - Targeting range reduced from 5 to 2.
  - Distance between teleport points reduced from 7 to 6.5.
  - Now prevented and interrupted by Immobilize.
  - ❔ **Coverage uncertain:** The triangular teleport pattern is smaller. The first teleport distance is reduced from 5.5 to 4.5, and the other two points move from (5.5, 3.5) to (4.5, 2.85).
  - 🟢 **Probius addition — not in official notes:** The first teleport now happens immediately. The delay before it is reduced from 0.0625 to 0 seconds.
  - 🟢 **Probius addition — not in official notes:** The area where Void Step reveals and searches for enemies is smaller. It shrinks to match the new teleport triangle, with its points moving from 5.5/3.5 to 4.5/2.85.
- Void Volley (D)
  - Base damage per missile reduced from 90 to 72.
  - Now generates 1 charge for every Basic Attack against enemy Heroes and every 2 Basic Attacks against non-Heroes.
  - 🟢 **Probius addition — not in official notes:** The final stage of all six Void Volley missiles' flight is now time-limited. Their fast flight (speed 50) lasts at most 0.75 seconds. It is followed by up to 0.5 seconds at the same speed with a near-unlimited turn rate, so the missiles can steer onto their target point. Previously the final stage had no time limit and the missiles turned more slowly. Damage and cooldown are unchanged in the data.
  - 🟢 **Probius addition — not in official notes:** Void Volley now deals 50% less damage to enemy Structures.
  - 🟢 **Probius addition — not in official notes:** Void Volley's cast range no longer includes Xal'atath's radius, and the targeting cursor is now also clamped to maximum range.
- Void Eruption (R)
  - Uncharged damage reduced by 20%.
  - Fully charged damage reduced by 5%.

- Talents
- Level 1
  - Anchored Core
    - Radius bonus reduced from 50% to 25%.
    - 🟢 **Probius addition — not in official notes:** Dark Heart damage bounces now only target enemies that are visible to Xal'atath's team.
- Level 4
  - Dark Barrier
    - Now only triggers when enemy Heroes are hit
- Level 7
  - Silence of the Lamb
    - Silence duration increased from 1 to 1.5 seconds.
    - 🟢 **Probius addition — not in official notes:** Tooltip does not match the game data: The tooltip says enemies are Silenced for 2 seconds; the data now gives the silence behavior a duration of 1.5 seconds (it was 1).
- Level 10
  - Void Convergence
    - 🟢 **Probius addition — not in official notes:** The Void Portal is now a Structure and is immune to friendly abilities.
    - 🟢 **Probius addition — not in official notes:** While channeling Void Convergence, Xal'atath can no longer move or use her other abilities, and cloaking is suppressed. The channel is interrupted by stuns, silences, dazes, roots and death.
  - Void Eruption
    - 🟢 **Probius addition — not in official notes:** The channel's aiming and facing update now runs every 0.0625 seconds instead of every 0.0125 seconds, so it updates less often.
    - 🟢 **Probius addition — not in official notes:** The Void Eruption missile, carrier and center units, and the Harbinger's Consumption orb units, can no longer be selected or targeted and are immune to friendly abilities.
    - 🟢 **Probius addition — not in official notes:** Fixed an overlap between the Orb's charge-size stages: the second and third stages no longer extend one game tick into the stage after them. The second stage now ends one tick earlier (tick 27 became tick 26), and so does the third (tick 37 became tick 36). The next stage begins at the same moment as before.
- Level 13
  - Dark Heart's Protection
    - Detonating the Dark Heart on a target affected by Shadow Mark now Silences all enemies hit. Previously silenced on cast.
  - Crushing Cascade
    - 🟢 **Probius addition — not in official notes:** The slow now uses its own behavior: 6.25% Movement Speed reduction per projectile hit for 1.5 seconds, stacking up to 8 times (50% maximum).
    - 🟢 **Probius addition — not in official notes:** Tooltip does not match the game data: The tooltip says 6% for 2 seconds, up to 50%. The data gives 6.25% per stack and a 1.5 second duration (maximum 8 x 6.25% = 50%).
- Level 20
  - Rift Invasion
    - Portals now have non-lethal Health decay, stopping at 4 Health.
  - Harbinger's Consumption
    - 🟢 **Probius addition — not in official notes:** The orbiting Void Orbs' contact damage is reduced by 20% / 15% / 10% / 5% at charge tiers 1 / 2 / 3 / 4.
    - 🟢 **Probius addition — not in official notes:** The orbs' explosion base damage by charge tier is reduced: 400 to 320, 500 to 425, 600 to 540 and 700 to 665.
    - 🟢 **Probius addition — not in official notes:** The orbit binding for the center missiles no longer skips units that are in Stasis.

- Xal'atath Bug Fixes
- General
  - Orbiting orbs now pause during Time Stop and resume afterward.
  - Fixed issues that prevented orbiting orbs from correctly following the missile or continuing to orbit after a release queued during Time Stop.
  - Fixed an issue where Xal'atath was appearing brighter than intended in the game.
- Void Volley (D)
  - Fixed an issue that caused impact visual effects to appear at the cursor location instead of where missiles hit.
  - Fixed an issue that prevented the charge indicator from immediately displaying 1 charge upon reaching the second milestone.
- Void Eruption (R)
  - Can now be queued to cast or release during Time Stop.
  - Casting during Time Stop immediately enters targeting, with charging beginning when Time Stop ends.
  - Releasing during Time Stop queues the release for when Time Stop ends. The Ability button becomes greyed out while a release is queued.
  - Issuing another Ability, movement, or attack order during Time Stop cancels the pending cast or queued release.
  - Casting Void Eruption again during Time Stop clears earlier queued orders.
  - Fixed issues that could allow an additional charge to begin while already charging or during Void Step.
  - Orb growth and the flight damage timer now pause while Xal’atath is affected by Time Stop.
- General Bug Fixes
  - Fixed an issue where certain Maskless skins were not appearing in the game.

## Additional changes found by Probius

### Whitemane

- 🟢 **Probius addition — not in official notes:** Desperate Plea (Q): Mana cost increase per stack of Desperation changed from 40 to 45.
- 🟢 **Probius addition — not in official notes:** Desperate Plea (Q): Tooltip does not match the game data: Tooltip says Desperation increases Desperate Plea's Mana cost by 40 (per stack); the data now uses 45.

## Technical appendix

### Coverage of the official notes

39 game-data claims compared with the official section: covered 16, uncertain 1, absent 22; 1 official bullet has no related claim.

### Source-level changes not interpreted

2 changes in 1 group could not be tied to a player-facing statement.

- Xal'atath (2)
  - Harbinger's Consumption: Harbinger's Consumption's orbiting Void Orbs now carry a new behavior that ties their orbital rotation to Void Eruption charging and to time stop (a time-stop effect on the caster). The orbs also gain a visual growth controller when they spawn. The data shows that the orbit rotation is removed and re-applied depending on these conditions, but not in which direction the old and new behavior differ in play, so the player-visible effect is not confirmed.
  - Void Volley: Four new Void Volley charge checks were added: fewer than 6 charges, exactly 4 charges (below 6) before the second Quest milestone, the same after it, and 8 charges before it. No ability, effect or behaviour in the data refers to them, so no change to how Void Volley plays can be stated.

### Collection and cosmetics

- Skin strings: 30 added; Maskless Peacekeeper Johanna, Maskless Gleaming Peacekeeper Johanna, Maskless Zealous Peacekeeper Johanna, Maskless Shadow Stalker Valla, Maskless Vibrant Shadow Stalker Valla, Maskless Alabaster Shadow Stalker Valla, Maskless Raynor 76, Maskless Enhanced Raynor 76, Maskless Elite Raynor 76
- crusaderowc20basedata.xml: 7 added; CSkin#CrusaderOWC20NoHelmetCommon
- crusaderowc20var3data.xml: 2 added; CRewardSkin#CrusaderOWC20Var3, CSkin#CrusaderOWC20Var3
- crusaderowc20var4data.xml: 4 added; CRewardSkin#CrusaderOWC20Var4, CSkin#CrusaderOWC20Var4
- crusaderowc20var5data.xml: 4 added; CRewardSkin#CrusaderOWC20Var5, CSkin#CrusaderOWC20Var5
- raynorowc20basedata.xml: 7 added; CSkin#RaynorOWC20NoMaskCommon
- raynorowc20var3data.xml: 2 added; CRewardSkin#RaynorOWC20Var3, CSkin#RaynorOWC20Var3
- raynorowc20var4data.xml: 4 added; CRewardSkin#RaynorOWC20Var4, CSkin#RaynorOWC20Var4
- raynorowc20var5data.xml: 4 added; CRewardSkin#RaynorOWC20Var5, CSkin#RaynorOWC20Var5
- demonhunterowc20basedata.xml: 7 added; CSkin#DemonHunterOWC20NoMaskCommon
- demonhunterowc20var3data.xml: 2 added; CRewardSkin#DemonHunterOWC20Var3, CSkin#DemonHunterOWC20Var3
- demonhunterowc20var4data.xml: 4 added; CRewardSkin#DemonHunterOWC20Var4, CSkin#DemonHunterOWC20Var4
- demonhunterowc20var5data.xml: 4 added; CRewardSkin#DemonHunterOWC20Var5, CSkin#DemonHunterOWC20Var5
- xalatathdata.xml: 1 added, 10 changed, 1 removed
- xalatathbasedata.xml: 4 changed
- xalatathvar1data.xml: 1 added, 2 changed; CSkin#XalatathVar1
- xalatathvar2data.xml: 1 added, 2 changed; CSkin#XalatathVar2
- xalatathvar3data.xml: 1 added, 2 changed; CSkin#XalatathVar3
- xalatathvar4data.xml: 1 added, 2 changed; CSkin#XalatathVar4
- xalatathvoidflamebasedata.xml: 1 changed
- xalatathvoidflamevar1data.xml: 1 changed
- xalatathvoidflamevar2data.xml: 1 changed
- xalatathvoidflamevar3data.xml: 1 changed
- xalatathvoidflamevar4data.xml: 1 changed
- xalatathvoideruptiondata.xml: 5 added, 7 changed
- xalatathvoidvolley2data.xml: 6 changed

### Assets

The asset index first appears in this build (200078 paths indexed).

- core.stormmod/base.stormassets: 1080 added, 0 changed, 0 removed (dds 775, lvl0 202, m3 100, db 1, m3h 1)
- core.stormmod/base.stormdata: 15 added, 0 changed, 0 removed (bin 6, ttf 5, otf 2, (none) 1, triggerlib 1)
- core.stormmod/enus.stormassets: 1 added, 0 changed, 0 removed (db 1)
- gameplaymods/lootbox.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- gameplaymods/progression20.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heroes.stormmod/base.stormassets: 109550 added, 0 changed, 0 removed (dds 39131, wav 25264, lvl0 23146, m3 18370, ogg 2879)
- heroes.stormmod/base.stormmaps: 107 added, 0 changed, 0 removed ((none) 85, dds 11, tga 5, ogg 3, wav 2)
- heroes.stormmod/enus.stormassets: 88881 added, 0 changed, 0 removed (ogg 58927, fxe 28022, wav 1894, dds 18, lvl0 16)
- heroesbrawlmods/arenamodemods: 21 added, 0 changed, 0 removed ((none) 21)
- heroesbrawlmods/brawlmapmods: 119 added, 0 changed, 0 removed (dds 58, (none) 50, m3 10, png 1)
- heroesbrawlmods/heroesbrawl.stormmod: 3 added, 0 changed, 0 removed ((none) 3)
- heroesbrawlmods/heroselectionmods: 3 added, 0 changed, 0 removed ((none) 3)
- heroesdata.stormmod/base.stormdata: 5 added, 0 changed, 0 removed ((none) 4, tga 1)
- heroesmapmods/battlegroundmapmods: 106 added, 0 changed, 0 removed ((none) 89, lst 8, dds 6, m3 1, ogg 1)
- heromods/alarak.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/alexstrasza.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/amazon.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/ana.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/anduin.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/auriel.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/chogall.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/chromie.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/deathwing.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/deckard.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/dehaka.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/dva.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/fenix.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/firebat.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/garrosh.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/genji.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/guldan.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/hanzo.stormmod: 3 added, 0 changed, 0 removed ((none) 3)
- heromods/herointeractions.stormmod: 2 added, 0 changed, 0 removed ((none) 2)
- heromods/hogger.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/imperius.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/junkrat.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/kelthuzad.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/lucio.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/maiev.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/malganis.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/malthael.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/medivh.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/meiow.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/mephisto.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/nexushunter.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/orphea.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/probius.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/samuro.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/stukov.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/thefirelords.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/tracer.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/valeera.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/varian.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/whitemane.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/xalatath.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/yrel.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/zarya.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- heromods/zuljin.stormmod: 4 added, 0 changed, 0 removed ((none) 4)
- testmods/autopve.stormmod: 3 added, 0 changed, 0 removed ((none) 3)
- testmods/tilesettesting.stormmod: 3 added, 0 changed, 0 removed ((none) 3)

### Coverage

1133 changed paths; claims: 39 player-facing, 0 from game data, 2 not interpreted, 86 excluded or duplicate.

- asset-index: 832 paths, 831 with claims
- hero-structured: 1 path, 1 with claims
- layout-ui: 1 path, 0 with claims
- metadata: 264 paths, 0 with claims
- other: 1 path, 0 with claims
- strings: 2 paths, 2 with claims
- tooltip-derived: 2 paths, 0 with claims
- unit-structured: 2 paths, 0 with claims
- xml-catalog: 28 paths, 27 with claims

Changed paths without claims, by reason:

- tooltip-derived duplicate of hero JSON (2)
  - heroes-talents/.tooltip\_markup.json
  - heroes-talents/.tooltip\_simple.json
- version-renamed unit data, compared by content (2)
  - heroes-talents/unitdata\_2.57.0.98304.json
  - heroes-talents/unitdata\_2.57.0.98348.json
- asset index (1)
  - heroes-mods/.files/\_build.txt
- include list (1)
  - heroes-mods/heroesdata.stormmod/base.stormdata/gamedata.xml
- layout or interface file, not interpreted (1)
  - heroes-mods/heromods/xalatath.stormmod/base.stormdata/ui/layout/xalatath.stormlayout
- not interpreted (1)
  - heroes-mods/heromods/xalatath.stormmod/gamedata.version

## Sources

- [Blizzard: Heroes of the Storm Live Patch Notes - September 28, 2026, Hotfix - 10/5/2026](https://news.blizzard.com/en-us/article/24303007/heroes-of-the-storm-live-patch-notes-september-28-2026) (observed 2026-10-29T14:08:59Z)
- [LawfulGremlin/probius-data-debug 2.57.0.98304...2.57.0.98348 (Live data changes)](https://github.com/LawfulGremlin/probius-data-debug/compare/v2.57.0.98304...v2.57.0.98348) (observed 2026-10-05T17:17:31Z)
