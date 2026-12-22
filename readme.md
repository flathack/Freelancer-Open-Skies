# Freelancer: Open Skies

**A Godot port of the Freelancer (2003) engine — in development, coming soon.**

Open Skies rebuilds the engine behind Microsoft's and Digital Anvil's space classic in [Godot 4](https://godotengine.org/) and C#, so Freelancer can be played on a modern, open engine. It reads the data files of your own Freelancer installation directly: systems, ships, models, textures, sounds and missions all come from the original game.

<!-- port-status:start -->
## Port progress

`0% ███████████████████░░░░░░ 100%`

**74%** · 23 of 31 roadmap packages accepted

### Recent development

- 2026-12-22 · Source provenance audit, full Git history check and live retail parity matrix
- 2026-12-22 · Flight frame-time optimizations (0 frames > 50 ms on RTX 5070 Ti)
- 2026-12-22 · Single-player milestone verification: campaign, base interiors, bar/GCS jobs, combat, trade lanes and audio

Latest accepted packages · Source provenance and comparison with the original; Audio, dialogue and UI readability; Full campaign playthrough and resume

### Roadmap by milestone

Expand a milestone to see each package and its checked acceptance criteria. A package is accepted when its Forgejo issue is closed and the roadmap marks it complete.

<details>
<summary>M1 · Foundations — 1/5 accepted</summary>

| Package | Status | Criteria met |
| --- | --- | ---: |
| R01 · Reproducible setup and CI | Open | 2/4 |
| R02 · Startup, input and shutdown | Open | 2/4 |
| R03 · Ship state and save/load | Accepted | 4/4 |
| R04 · Collision data and flight collisions | Open | 1/4 |
| R05 · Flight controls and maneuver priorities | Open | 0/4 |

</details>

<details>
<summary>M2 · Travel — 8/8 accepted</summary>

| Package | Status | Criteria met |
| --- | --- | ---: |
| R06 · Autopilot and obstacle avoidance | Accepted | 4/4 |
| R07 · Station docking, base interiors and launch | Accepted | 4/4 |
| R08 · Planetary docking rings | Accepted | 4/4 |
| R09 · Trade lane travel | Accepted | 4/4 |
| R10 · Star system loading and transitions | Accepted | 4/4 |
| R11 · Jump gates and clearance | Accepted | 4/4 |
| R12 · Jump holes | Accepted | 4/4 |
| R13 · System map, navigation and contacts | Accepted | 4/4 |

</details>

<details>
<summary>M3 · Sandbox — 7/8 accepted</summary>

| Package | Status | Criteria met |
| --- | --- | ---: |
| R14 · NPC traffic, encounters and flight AI | Open | 0/4 |
| R15 · Flight formations | Accepted | 4/4 |
| R16 · Combat, weapons and destruction | Accepted | 4/4 |
| R17 · Factions, reputation, policing and salvage | Accepted | 4/4 |
| R18 · Base rooms, characters and cutscenes | Accepted | 4/4 |
| R19 · Trading, cargo and economy | Accepted | 4/4 |
| R20 · Equipment, repairs and ship purchases | Accepted | 4/4 |
| R24 · Original models and animation formats | Accepted | 4/4 |

</details>

<details>
<summary>M4 · Missions — 2/2 accepted</summary>

| Package | Status | Criteria met |
| --- | --- | ---: |
| R21 · Mission scripting, objectives and persistence | Accepted | 4/4 |
| R22 · Random jobs and mission completion | Accepted | 4/4 |

</details>

<details>
<summary>M5 · Campaign — 2/2 accepted</summary>

| Package | Status | Criteria met |
| --- | --- | ---: |
| R23 · Original save-game import | Accepted | 4/4 |
| R27 · Full campaign playthrough and resume | Accepted | 4/4 |

</details>

<details>
<summary>M6 · Single-player validation — 2/4 accepted</summary>

| Package | Status | Criteria met |
| --- | --- | ---: |
| R25 · Skies, planets, nebulae and effects | Open | 0/4 |
| R26 · Audio, dialogue and UI readability | Accepted | 4/4 |
| R28 · Single-player stability and platform exports | Open | 0/4 |
| R31 · Source provenance and comparison with the original | Accepted | 4/4 |

</details>

<details>
<summary>M7 · Multiplayer — 1/2 accepted</summary>

| Package | Status | Criteria met |
| --- | --- | ---: |
| R29 · Multiplayer server and persistent characters | Accepted | 4/4 |
| R30 · Multiplayer gameplay and network validation | Open | 4/4 |

</details>
<!-- port-status:end -->
