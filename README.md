<div align="center">

# ⚙️ JainaCore Playerbots: Enhanced Companion Mod for Windows

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://thanhhai2402.github.io/jainacore-playerbots-mod/)

[![platform](https://img.shields.io/badge/platform-win_10%2F11-84cc16?style=social&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/channel-active-2ea44f?style=social&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/powershell--7-5%2B-a3e635?style=social&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/pulls-5.1k-65a30d?style=social&labelColor=0d1117)]()

</div>

---

JainaCore's world was always meant to be shared, and this mod answers that call by bringing the Playerbots engine into JainaCore — letting your alts log in as companions, wanderers, and raid-ready allies who quest and fight beside you. Whether you're filling a dungeon roster or simply watching the world breathe with life, these bots behave like players, not puppets, and the settings are open for you to tune their every tendency. Built by modders for modders, the whole integration stays accessible and openly adjustable, so you can shape the experience to your server's rhythm. Dive in, tweak boldly, and let the world feel crowded again.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

⚔️ **JainaCore Playerbots Mod** — every adventuring party deserves a few familiar faces. This mod flips the script on solo play, letting your own alts and a cast of wandering personalities fill your ranks with living, breathing (well, mostly) allies.

- **Alt Characters, Reborn:** Log your other characters in as bots and adventure alongside them. Party up, level together, and finally put that neglected roster to work.
- **World Wanderers:** Random bots roam the realms, chase quests, and carry themselves like actual players — bringing the bustle of a populated server to your own corner of the world.
- **Raids & Battlegrounds Ready:** Push your bot companions through the bulk of raids and battleground content, with the coordination you'd expect from a seasoned group.
- **Tunable Personalities:** A deep configuration layer lets you sculpt how bots think, fight, and follow — from cautious support to fearless frontline.
- **Built to Scale:** Rock-solid performance holds steady even when the field is crowded with thousands of bot actors at once.

### ⚙️ Jaina Sovereignty Enhancements

- **Multithread:** Mutex locks guarding shared queues and caches, eliminating race conditions and heap corruption under heavy load.
- ** & Positioning:** DPS bots tuck in behind and avoid frontal cleaves and breath attacks with dedicated placement logic.
- **Body-Pull & Leash Protection:** Risk checks and leash awareness keep your bots from dragging accidental proximity aggro through tight dungeon corridors.
- **:** Sticky targeting with lifetime and distance tuning ends jittery flickering, while fleeing foes and spellcasters get priority attention.
- **Line-of-Sight Healing Triage:** Dynamic path probing with out-of-sight penalties and self-preservation instincts, all while preserving the signature priority weighting.
- ** Strategy:** Autonomous pull routines with backward-compatible aliases let open fights on their own terms.
- **Shortcuts & Role Recruitment:** Direct `.bot` and `.playerbot` commands support `role recruit` for, Healer, and DPS, plus `raid` presets for 5-man, 10-man, and 25-man compositions.

Features include:

- The ability to bring your alt characters in as bots, letting players quest, party, and grow alongside their own roster
- Wandering bots that traverse the world, complete objectives, and mimic the rhythm of a living realm
- Bots capable of running most raids and battlegrounds
- Extensive configuration to shape every facet of bot behavior
- Sturdy performance, even with thousands of bots active at once

## Installation

Alright, adventurer — time to breathe life into your world. Getting the JainaCore Playerbots Mod up and running is a straightforward ritual, but like any good summoning circle, the order matters. Follow these steps and your realm will be bustling with autonomous heroes in no time.

**First, gather your prerequisites.** You'll need a working JainaCore server installation, already compiled and confirmed to boot cleanly on its own. If your core isn't standing on solid ground yet, pause here and get that foundation settled — the playerbots ride on top of it, not beside it. Have your server's source tree and configuration files within easy reach, and make sure you know where your database lives.

**Second, bring the mod into the fold.** Place the playerbots module inside your core's module directory, matching the expected folder structure so the build system recognizes it as a sibling of the core modules. This is the moment where the mod becomes part of the machine rather than a stranger knocking at the door.

**Third, wire up the database.** The mod needs its own tables and schema to track bot identities, gear, and behavior state. Apply the accompanying database updates to your world database before first launch — skipping this leaves your bots with nowhere to remember who they are, and they'll stumble around like amnesiac ghosts.

**Fourth, tune your configuration.** Open the mod's configuration file and read it like a quest log. Set how many random bots should wander your world, whether alt-character login is enabled, and how aggressively bots pursue raids and battlegrounds. Start modest — a handful of bots is plenty for a first test — and scale upward once you've confirmed everything hums along smoothly.

**Fifth, recompile and relaunch.** Rebuild your server with the module included, then start it up. Watch the console during boot: a healthy installation announces the playerbot system loading without complaint. Once you're in-game, use the `.bot` and `.playerbot` commands to summon your first companion — try recruiting a or healer by role, and watch them fall into formation.

**A note on performance and patience.** The mod is built to handle enormous populations, but your hardware sets the ceiling. If you notice stutter with a large bot count, dial back the random bot population and give your machine room to breathe. Every world is different; tune until it feels right.

That's it — your realm now has a population that thinks, fights, and quests alongside you. Welcome to the party.

## Compatibility

JainaCore Playerbots Mod is built to slot into the JainaCore ecosystem without a fuss — drop it in and the world starts breathing with activity. The mod is designed around JainaCore's core architecture, so it plays nicely with the server framework, database layer, and client protocol that JainaCore ships with.

**Framework Alignment** — JainaCore Playerbots Mod tracks JainaCore's progression. If you're running a recent JainaCore build, you're in good shape. Older framework revisions may need a nudge, so keep your core reasonably current before bringing the bots online.

**Module Harmony** — Most JainaCore modules coexist peacefully with the bot layer. Bots respect custom content, altered loot tables, and tweaked world data, though highly invasive module overhauls can confuse their pathing or decision-making. When in doubt, test on a staging world first — the bots are forgiving, but they aren't mind readers.

**Cross-Play With Other Mods** — The bot layer stays out of the way of cosmetic and quality-of-life additions, and it tolerates gameplay tweaks as long as they don't rewrite core combat or movement logic wholesale. Advanced modifier-style addons that alter server-side rules should be reviewed for overlap with bot behavior hooks.

**Version Pinning** — For the smoothest experience, pair the mod with the JainaCore revision it was built against. Mismatched versions can produce quirky bot behavior — idle wanderers, confused pull logic, or recruits who forget their roles. The team tests against current JainaCore releases, so staying near the head of the line keeps things lively.

**Multi-Bot Scaling** — Thousand-bot worlds are the dream, and the mod is engineered for it. Compatibility with your hardware matters more than compatibility with other mods at that scale — give the server room to breathe and the bots will reward you with a living, breathing world.

**A Note on Custom Servers** — Heavily customized JainaCore deployments may need small adjustments to bot configuration to match altered world parameters. The settings are flexible by design, so tune them to your realm's personality rather than fighting the defaults.

If something feels off after pairing the mod with your setup, roll back to a clean JainaCore build, confirm the bots behave, then reintroduce your other additions one at a time. That simple ritual catches nearly every conflict before it becomes a headache.

## Credits

The JainaCore Playerbots Mod is what happens when one modder's late-night obsession with "what if the world felt alive again" grows legs, learns to path around corners, and starts pulling mobs at a reasonable pace. This project exists because of the shoulders it stands on — and because a handful of stubborn souls refused to accept an empty Azeroth.

**The Architect of the Core.** First and foremost, the JainaCore engine itself — the foundation this mod plugs into. Without that framework, the playerbots would be very polite, very unemployed citizens standing in the starting zone. Every hook, every command surface, every opportunity to bring the world to life traces back to that core work.

**The Bot Keepers & Tinkerers.** For the researchers who spent untold evenings reverse-engineering bot behavior — the ones who figured out that DPS should stand *behind* the, that fleeing casters deserve a priority slot, and that a bot chasing a leash too far is just a very expensive corpse. Your notes, your flailing, and your eventual "aha" moments all live here now.

**The Testers of Unreasonable Patience.** For the players who ran five-mans with bots that occasionally forgot where the healer was, reported it kindly, and re-ran the dungeon anyway. Every stuck bot, every weird pull, every "why is the in the wall" report made the next version smarter. You are the reason the leash logic exists.

**The Dungeon Delvers.** To everyone who pushed parties into raids and battlegrounds just to see if the bots could hold formation — and then kept pushing when they didn't. Your enthusiasm turned a curiosity into a fixture.

**The Config Tinkerers & Command Line Cartographers.** For those who mapped every `.bot` and `.playerbot` incantation, tested role recruitment by hand, and wrote up findings for the next traveler. Your field notes are the reason newcomers can type one line and get a functioning party.

**The Silent Contributors.** To everyone who opened an issue, flagged a crash, clarified a log, or just told a friend about the mod — the small gestures that keep a project warm. You are seen, even when the commits don't list you.

**And to You, the Player.** The one reading this after a long day, hoping the world still feels like a place where things happen. Alphabetically, you come first. Thank you for giving the bots somewhere to wander.

*— Assembled with gratitude by the JainaCore team. May your always face the dragon, and may your healer always have line of sight.*

## License

JainaCore Playerbots Mod is released under the GNU General Public License, version 2 — the same spirited, share-alike covenant that has powered countless community projects before it. In plain terms: this mod is yours to wield, study, reshape, and pass along, provided the same openness travels with every copy and every derivative you send into the world. If you tinker with the code — rebalance a bot's targeting logic, refine the, add your own flavor — mark your changes clearly and keep the source available to anyone who receives your build. Charge for the physical act of handing over a copy if you like; what you may not do is bottle this work up behind closed doors or claim exclusive ownership over it.

The full legal text of the license governs, and it travels with the project — read it before you redistribute. Nothing here is offered with a warranty of any kind; the mod is provided as-is, and the risk of running it rests with you. That said, the spirit of this license is generosity: build on JainaCore Playerbots Mod, improve it, share it back, and let the community's bots grow smarter together. Credit the original project when you fork or extend it — it's the decent thing, and it keeps the lineage clear.