# Changelog — GTA 6 Field Guide

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.4.0] — 2026-12-06

### Added
- **Show toggle** (Everything / Verified only) beside Control scheme. Verified only hides unverified rows and notes, shows "N unverified items hidden" on affected cards, and drops the now-redundant tags. Default is Everything.
- **Comic panels** in six move demos: German suplex, Lift Slam, Scoop Slam / Rock Bottom, flying triangle choke, single-leg takedown and choke from behind. Solid figures, one panel per input step plus a result panel, with motion arcs, impact bursts and KO marks. The current panel lights up with the controller; click a panel to jump to it.

### Changed
- The page shows two tags only: Verified and Unverified. "Reported" (one source) displays as Unverified; the data still keeps reported and untested apart.
- `localStorage` schema 2 adds `conf: 'all' | 'verified'`; schema 1 saves migrate to `'all'`.
- Demos end on a result step where the move has panels (the legend reads "Result").

## [1.3.0] — 2026-12-06

### Added
- **Move demos:** a "▶ Show me" button on each grapple move and on the stealth choke opens an animated controller that plays the inputs step by step (hold, press, press twice, mash, stick direction), with the step list highlighted alongside.
- Demos follow both toggles: PlayStation or Xbox layout and button labels, and Default, Classic or Left-handed bindings.
- Play / pause, previous / next step, arrow keys and Escape; focus stays in the dialog and returns to the button on close. Under reduced motion it opens paused for manual stepping.
- The arm-break demo carries the same "reported" warning as the guide.

## [1.2.0] — 2026-12-06

### Added
- **Gunplay**, **Hand-to-hand** and **Stealth** sections (split out of Core controls).
- Hand-to-hand: block / dodge-and-counter, lock-on, grab, running attacks and running grab; a Grapple moves card covering choke vs. throw, contextual throws, Jason's take the back, German suplex, Lift Slam and Scoop Slam / Rock Bottom, Lucia's flying triangle and front choke, single-leg takedown / hip toss, and the arm break (still reported).
- Stealth: crouch, grab-from-behind choke (both characters), pistol whip, picking up (hold) and looting (tap) bodies.
- Rest on foot (hold Circle / B; hold L3 / LS on Classic).
- Wasted vs. Busted card: what you lose and where you respawn.
- Scheme-aware prose tokens (`{melee}`, `{guard}`, `{crouch}`, `{run}`), so buttons inside sentences follow the Control Scheme toggle.

### Changed
- Results from the in-game check sheet applied: blind-fire and wall penetration, long gun slung, trunk holds 5 outfits and 3 hats, drop weapon, animal prompts (dogs and cats only), register vs. back room, no phone deposits, settings names, Focus while driving (also shows nearby events).
- Classic and Left-handed checked against the in-game Control Scheme screens (two transcriptions): Classic adds Rest; scheme notes now list Classic's swim and vehicle-melee changes, and that Left-handed also swaps stick clicks and vehicle triggers.
- Vehicle menu: hold D-pad Left, per the Control Scheme screen (reported).
- Getaway impound note reworded to match the Wasted / Busted rules.

### Removed
- Standing takedown on Circle (tested: wrong; Circle crouches).
- "Tap Triangle again to prop the door open" (tested: wrong; double-tap leaves the engine running, already listed).
- The right-stick vehicle menu claim, replaced by the D-pad Left listing.

## [1.1.0] — 2026-12-04

### Changed
- Seven items checked against post-launch guides and marked verified (badges removed):
  - Focus: 4 permanent levels; 10 meditation spots giving 18 meditations.
  - Criminal Profile: only witnessed or reported crimes count (was "sources conflict").
  - Wrestling moves: grapple + left-stick direction + melee button; German suplex and Attitude Adjustment are Jason's, the flying triangle choke is Lucia's; Rock Bottom comes from a Scoop Slam on a healthy opponent; Lift Slam uses a nearby surface.
  - Yasmani pays the most for jewelry and his rates rise with more jobs.
  - Partner fencing: the Fence Goods order pays slightly less (was "partner picks a worse fence").
  - Jewelry / diamond store take: $10,000–$25,000 depending on the store (was $15,000–$20,000 from one creator).
  - Cash: $20,000 pocket limit per character; stores take cash only up to $1,000.

### Removed
- The note on whether Jason and Lucia can break up (story spoiler).

## [1.0.0] — 2026-12-03

### Added
- Ten sections from the Notion cheatsheet: core controls (on foot, D-pad, aiming, melee incl. pistol whip), Focus, gear and weapon wheel, body and routine, people and partner, driving and auto-drive, wanted and Criminal Profile, robberies, money, settings.
- Robbery target comparison: convenience store, jewelry / diamond store, payday loans and small banks, large-bank vaults.
- Controller toggle (PlayStation default / Xbox) and Control scheme toggle (Default / Classic / Left-handed), both labelled. Choices persist in `localStorage` (`gta6-field-guide`, schema 1).
- Left-handed mirrors sticks, bumpers and triggers. Classic applies the row-level changes guides document (Run, Jump, Crouch, Melee; melee Punch / Block / Dodge; car Headlights) and highlights them; a note explains that other rows show Default buttons.
- Verified / reported / unverified badges on every item, plus a legend.
- Synthwave beach look: sunset sky, striped sun, ocean glints and palm silhouettes in inline SVG; breathing glow on the title, sun halo, toggles, section rules and cards; all motion off under `prefers-reduced-motion`.
- Sticky control bar with section links; sits under the shared gorgon.live nav bar when it loads.
- README and this changelog.
