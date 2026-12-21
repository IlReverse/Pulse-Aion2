![Pulse for AION 2 – Live DPS, boss fights and loot](images/pulse.svg)

<p align="center">
  <a href="https://github.com/IlReverse/Pulse-Aion2/releases/latest/download/PulseAion2-win-x64-Setup.exe"><img alt="Download Pulse for Windows x64" src="https://img.shields.io/badge/Windows_x64-Download_installer-51e2c2?style=for-the-badge&amp;labelColor=20344b"></a>
  <a href="https://github.com/IlReverse/Pulse-Aion2/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/IlReverse/Pulse-Aion2?style=for-the-badge&amp;label=Release&amp;color=76baff&amp;labelColor=20344b"></a>
</p>

# Pulse for AION 2 — DPS Meter, Combat Overlay & Loot Tracker

[Visit the Pulse website](https://ilreverse.github.io/Pulse-Aion2/) · [What’s new in 0.1.62](https://ilreverse.github.io/Pulse-Aion2/whats-new.html) · Windows x64 · English & German

**How did your last pull go?** Pulse shows your party’s DPS and the boss’s remaining HP while you play AION 2. After the fight, review the timeline, expand each player’s skill breakdown, and compare runs.

[Installation](#installation) · [Luck](#luck) · [Combat report](#combat-report) · [Compare runs](#compare-runs) · [Dungeons](#dungeons) · [All releases](https://github.com/IlReverse/Pulse-Aion2/releases)

## Combat report

At **0:43**, party DPS drops almost to zero and the boss’s HP curve flattens. A diamond marks a player death shortly afterward. Click a name in the chart legend to show or hide that player’s damage.

![Transcendent Bakarma fight showing boss HP, DPS over time and stats for five party members](images/report.png)

*These screenshots show Pulse with fictional characters and sample data.*

## Compare runs

**Character → Activity → Dungeon → Run**

Choose Draupnir on Hard and click **Duration** to find your fastest run. Open it to see each boss and every pull.

![Six Draupnir runs with difficulty, duration, group DPS, personal DPS, pulls and kills](images/runs.png)

Run duration includes breaks between pulls. Pulse uses only time in combat to calculate DPS.

## Dungeons

Choose an Expedition, Sanctuary, or Transcendence stage to see the required gear score. Open a boss to compare your Accuracy and Critical Hit ratings with available targets.

![Expeditions sorted by required gear score, from Krao Cave to Citadel of the Fallen Daeva](images/dungeons.png)

### Between runs

| Feature | What you can track |
| --- | --- |
| **Boss loot** | See icons for gold items and items identified as tradable, plus an estimated Kinah value when market prices are available. |
| **Luck** | Compare gathering results and crafting combos, including manastones, with expected rates. |
| **Checklist** | Check Odyle Energy, remaining runs, and daily and weekly tasks across your characters. |
| **Events** | See what’s coming up and how much time you have left. |

## Luck

**[Try the interactive Luck demo →](https://ilreverse.github.io/Pulse-Aion2/#luck)**

Pulse scores gathering, crafting and boss loot separately for each character. **50 / 99** means your results match expectations. The score describes past results and cannot predict your next drop.

| Example activity | Observed | Expected | Score |
| --- | ---: | ---: | --- |
| Gathering · blue or better | 5 in 100 | 3.18 | 🟢 74 · Lucky |
| Manastone crafting · combo activations | 4 in 20 | 4 | ⚪ 50 · Average |
| Boss loot · one material at 3.6% | 1 in 10 openings | 0.36 | 🟢 71 · Lucky |

- **Gathering** compares blue and gold finds against a combined 3.18% reference rate.
- **Crafting** uses each recipe’s combo chance. An activated combo counts even if the upgrade fails. Successful high-grade gear upgrades earn extra credit.
- **Boss loot** weighs rare drops by their odds, including bound gear. A triple opening counts three times. Unknown opening counts are excluded from the overall score. Market value is separate.

## Installation

1. Install [Npcap](https://npcap.com/#download) for live capture.
2. Download and run the [Pulse installer for Windows x64](https://github.com/IlReverse/Pulse-Aion2/releases/latest/download/PulseAion2-win-x64-Setup.exe). You only need the setup file.
3. Launch Pulse and AION 2. Check **Home** for the connection status. You can switch between English and German in **Settings**.

> The installer is unsigned, so Windows SmartScreen may display a warning.

<details>
<summary><strong>How do updates work?</strong></summary>

Pulse checks for updates at startup, after each completed run, and every four hours. When an update is available, Pulse installs it and restarts automatically. You can also check manually under **Settings → Updates**.

</details>

<details>
<summary><strong>Where is my data stored?</strong></summary>

Pulse analyzes game traffic locally and saves settings, character profiles, and combat history on your PC. It contacts external services for online features such as market prices and updates. You can also send profiles, gear and skills to Stammtisch Hub after confirming the selection in Settings.

</details>

Pulse is an independent community project. Please follow your game provider’s rules.
