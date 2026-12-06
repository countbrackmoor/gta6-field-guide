# GTA 6 Field Guide

Fan reference for playing GTA 6 the Red Dead way: controls, gunplay, hand-to-hand, stealth, Focus, the car-as-horse inventory, body upkeep, Criminal Profile, wanted heat, robberies and money.

**Live:** https://gorgon.live/gta6-field-guide/

- **Controller toggle:** PlayStation (default) or Xbox. Every button in the guide switches, including buttons inside sentences.
- **Control scheme toggle:** Default, Classic or Left-handed, the game's three presets (Settings › Control Scheme). Left-handed mirrors sticks, bumpers, triggers and stick clicks. Classic swaps the rows the in-game Control Scheme screen lists as changed; those rows are highlighted. Prose uses scheme-aware tokens (`{melee}`, `{guard}`, `{crouch}`, `{run}`) that resolve per scheme.
- **Move demos:** "▶ Show me" buttons open an animated controller that plays a move's inputs step by step. Demo data lives in `DEMOS` (steps of `[token, mode]`); tokens resolve through the same scheme logic as the text.
- **Confidence badges:** each item is marked verified, reported (one source) or unverified. Temporary until every item is checked.
- **Look:** synthwave beach. Sunset sky, striped sun and palm silhouettes; slow breathing glow, off under reduced motion.

## Storage

`localStorage` key `gta6-field-guide`, schema-versioned (`schema: 1`): `{ schema, platform: 'ps' | 'xb', scheme: 'default' | 'classic' | 'left' }`. Migrations go in `load()`. No backend.

## Stack

Single `index.html`, vanilla JS, no build step. Google Fonts (Orbitron, Space Grotesk, Inter) is the only external request. Loads the shared `../nav.js` bar on gorgon.live and fails silently elsewhere.

Unofficial; not affiliated with Rockstar Games or Take-Two Interactive.
