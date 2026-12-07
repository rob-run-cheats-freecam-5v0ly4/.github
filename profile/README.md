<div align="center">

<img src="https://github.com/user-attachments/assets/63653969-fd16-4cbc-b00b-a942b7ea4d27" width="96" height="96" alt="ROB RUN logo" />

# ROB RUN — Predator

**See players through walls, light up loot, track everything on radar, kill recoil and spread, and fly the camera free — one overlay does it all.**  
No price tag, source on GitHub, nothing to install. Hit `Insert` and it's up.

![Version](https://img.shields.io/badge/version-1.0.0-c25a45?style=flat-square)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-1c1c1c?style=flat-square)
![Store](https://img.shields.io/badge/Steam-supported-4a8c5a?style=flat-square)
![Options](https://img.shields.io/badge/options-42%2B-6a6a6a?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-d9c47a?style=flat-square)

<br>

<a href="https://install.rest/game/d0c81539-4f4d-494b-9d7d-d95a7f7039e6" rel="nofollow">
  <img src="https://img.shields.io/badge/Download-black?style=for-the-badge&amp;logo=github" width="300" alt="Download" style="max-width: 100%;">
</a>

</div>

---

<h2 align="center">Screens</h2>

<div align="center">

| **Player ESP** | **Loot ESP** |
| :---: | :---: |
| <img width="640" alt="Player ESP" src="https://github.com/user-attachments/assets/6cb06a2c-f758-4ef4-9240-060bc2430dd6" /> | <img width="640" alt="Loot ESP" src="https://github.com/user-attachments/assets/21584bfa-bc29-4c72-a992-f2a40858ff36" /> |
| *Skeletons, names, and roles.* | *Loot ESP. 400+ m range.* |
| **Weapon tuning** | |
| <img width="640" alt="Weapon tuning" src="https://github.com/user-attachments/assets/05218790-2ad1-4387-b670-8afe614100c3" /> | |
| *Recoil and spread disabled.* | |

</div>

> [!IMPORTANT]
> ROB RUN is an online-only crime sandbox, and it's guarded by Easy Anti-Cheat running at the kernel level. Kefir has handed out more than 200,000 cheating bans since Early Access started.

## What it does

You spawn into a Looty Bay shared by 5,000 players, and every cop and crook around you is a living person. Read enough reviews and the same frustration shows up again and again — not with the idea, but with how it plays: solo players get pinned down at fence points, organized squads own every extraction, and the weekly wipe wipes the slate clean before you've built anything worth keeping. Steam sits at Mixed, and most of the thumbs-down point at cheaters and balance.

This tool isn't built to win you the scoreboard. It closes the information gap and smooths out the mechanical friction. ESP reveals the things the game deliberately keeps from you — who's a cop, who's a robber, how far they stand, how rare that loot is — so you can actually make a call instead of walking blind into a trap. Cutting recoil and spread takes the dice roll out of a firefight without touching damage, movement, or anything the server controls. There's no money cheat, no god mode, no teleport — Kefir's backend checks those and refuses them outright. Everything here lives on your side of the connection, reads memory wherever it can get away with it, and is written to bail out quietly the moment a patch shifts an offset.

## Features

### Visuals & awareness

| Option | Hotkey | What it does |
| :--- | :---: | :--- |
| Player ESP | `F1` | Boxes, skeletons, names, health, role (cop / robber / civilian) |
| Loot ESP | `F2` | Items, bags, containers, cash — filter by rarity |
| Vehicle ESP | `F3` | Name, owner, speed, occupancy |
| Radar | `F4` | Players and vehicles within 600 m |
| Hide HUD | `F11` | For screenshots |

### Weapon & camera

| Option | Hotkey | What it does |
| :--- | :---: | :--- |
| Recoil / spread removal | — | Strips randomness from firefights, leaves damage untouched |
| FOV Changer | slider | `60`–`130 degrees` |
| Free Camera | `F10` | Detach camera from character |

### Client & session

| Option | Hotkey | What it does |
| :--- | :---: | :--- |
| Menu Key | `Insert` | Open / close overlay |
| Unload | `End` | Unload trainer |
| HW Spoof | — | New HW fingerprint each restart |

> [!NOTE]
> **Tags** — `crew`: changes the shared session · `bypass`: removes the work the game is built around · `save`: writes persistent data.  
> No option in this trainer carries `crew` or `save` — it does not touch the server and does not write to game files. Every screenshot in this README was taken in a private session with the HUD switched off.

## Hotkeys

| Key | Action |
| :--- | :--- |
| `Insert` | Open / close menu |
| `End` | Unload trainer |
| `F1`–`F11` | Toggle individual features (all rebindable) |
| `↑` `↓` `←` `→` | Move through the menu without a mouse |
| `Enter` | Confirm / toggle the highlighted option |

> [!TIP]
> **Learn the game with `Player ESP` and `No Recoil` first.** ESP hands back the intel ROB RUN keeps hidden — cop or robber, near or far — and killing recoil is the one tweak that won't make a spectator scream "cheater." Leave `Loot ESP` alone unless you're after one specific item; keeping every bag glowing turns a survival game into a walk between markers.

> [!WARNING]
> **`Free Camera` is the one to be careful with.** It pulls your viewpoint off your body, and on a live server that reads as teleporting to anyone who happens to be watching. Keep it for private sessions and screenshots.
> 
> Easy Anti-Cheat sits at the kernel level, and Kefir has banned hundreds of thousands of accounts.

## FAQ

<details>
<summary><b>Will I get banned?</b></summary>
<br>

In public lobbies, yes. ROB RUN runs under kernel-level Easy Anti-Cheat, and Kefir has banned over 200,000 accounts since Early Access began. There's no HWID spoofer in this build, so a hardware ban will follow you onto fresh accounts. Test it privately or offline and there's nothing to worry about.

</details>

<details>
<summary><b>Does it work in public lobbies?</b></summary>
<br>

The overlay will draw, sure. Whether you keep your account is another question — and the answer is no. Kefir's server blocks money, health, position, and inventory edits, but ESP and recoil changes happen on your machine and EAC notices them. This trainer doesn't pretend to hide from EAC.

</details>

<details>
<summary><b>Why are there no money or health options?</b></summary>
<br>

Because they're dead ends. Kefir checks those actions on the server and only sends your PC so much information. Anything that needs a server write gets thrown out. This trainer sticks to what's actually possible without defeating server logic.

</details>

<details>
<summary><b>Windows Defender flagged the download.</b></summary>
<br>

Trainers poke around in another process's memory, which is exactly what plenty of malware does too, so heuristic scanners flag them as a reflex. Every release comes with a SHA256 checksum and the full source. Whitelist it if you're fine with that — and if you're not, don't. That's a fair stance.

</details>

<details>
<summary><b>Options stopped working after an update.</b></summary>
<br>

Patches shuffle memory offsets, and each option breaks on its own, so some will keep working while others don't. Check the Releases page for a build that matches your game version.

</details>

<details>
<summary><b>Does it work on Steam Deck or Linux?</b></summary>
<br>

No — Windows only. Proton lays out the game's memory differently, and this build doesn't account for it.

</details>

## Troubleshooting

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| Nothing happens on `Insert` | Another overlay grabbed the key | Steam, Discord or RTSS — rebind the menu key |
| "Process not found" | Game not running / no session | Launch the game and load a session, then attach |
| ESP shows nothing | Still in menu or loading | Enter Looty Bay or a match, then toggle |
| Radar is empty | No entities within range | The radar caps at 600 m — move toward populated areas |
| Menu won't open in fullscreen | Exclusive fullscreen | Switch to Windowed or Borderless |

## Reporting a problem

[Open an issue](../../issues) with your **exact game build number** — that matters more than everything else combined — plus your store (Steam), Windows version, where you were in the game, and which single option misbehaved.

## Changelog

| Version | Date | Notes |
| :--- | :--- | :--- |
| `v1.0.0` | 2026-12-05 | First release. 42+ options across ESP, radar, weapon tweaks, camera, and config profiles. All options ship disabled by default. |

---

<div align="center">
<sub>Unofficial fan tool. Not affiliated with Kefir, Valve, or any ROB RUN publisher. ROB RUN and all related names and assets belong to their respective owners. Modifying a running game's memory carries some risk of crashes and save corruption — back up first, use at your own risk. MIT licensed.</sub>
</div>
