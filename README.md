# Fleet

**1–4 Player Local Co-Op Space Arena Roguelike**

[![Latest Release](https://img.shields.io/github/v/release/Rofii/Fleet?label=Download&color=1f6feb)](https://github.com/Rofii/Fleet/releases/latest)
![Players](https://img.shields.io/badge/Players-1--4%20Local%20Co--Op-ff4d57)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64-00b8d9)
![Engine](https://img.shields.io/badge/Engine-Godot%204.7-478cbf)

Fleet is a fast-paced twin-stick space survival roguelike built for solo pilots or 2–4 player couch co-op on a single shared screen. Draft tiered ship upgrades between waves, revive fallen wingmen inside proximity rings, conquer a 5-boss escalation tour as the arena dynamically expands, and level up persistent pilot profiles.

---

## Download & Play (Windows)

Standalone Windows builds are hosted in the public **[Fleet-Releases](https://github.com/Rofii/Fleet/releases/latest)** repository:

1. Download **`Fleet-v0.4.1-windows-x64.zip`** from the [Latest Release](https://github.com/Rofii/Fleet/releases/latest).
2. Extract the archive to any folder.
3. Run **`Fleet v0.4.1.exe`**.

---

## Key Features

- **1–4 Player Local Co-Op (Shared Arena):** Play solo or with up to 4 players simultaneously using 1 keyboard/mouse plus up to 4 controllers. Devices are strictly isolated to their own slots (`P1`–`P4`) with zero friendly fire.
- **Mid-Run Drop-In & Proximity Revives:** Teammates can join mid-run via a quick profile-pick pause overlay. Dropping to `0` HP enters a downed state—living teammates standing inside the **2-second revive ring** bring you back into the fight. A run only ends if the entire squad goes down simultaneously.
- **Game Modes & Difficulties:**
  - **Standard Mode:** Start on Wave 1 at Team Level 1 and build your ship from scratch.
  - **Light Speed Mode:** Jump straight into Wave 5 at Team Level 5 with **4 back-to-back pre-wave upgrade drafts** before the first boss arrives.
  - **Difficulties:** **Easy** (`0.85×` score, gentler scaling), **Normal** (`1.00×` score), and **Hard** (`1.25×` score, aggressive swarms, earlier elites).
- **5-Boss Tour & Dynamic Arena Expansion:** Face a co-op-scaled boss every 5 waves—**Dreadnought** (W5) → **Carrier** (W10) → **Artillery** (W15) → **Singularity** (W20) → **Interceptor** (W25)—followed by a no-repeat endless shuffle on Wave 30+. Starting on the 2nd boss clear, the battlefield expands symmetrically by `+15%` per boss clear (up to `1.60×`).
- **Flight Deck Terminal UI & Adaptive Audio:** Cohesive chamfered dark-glass UI across every menu, lobby bay, upgrade draft, and overlay (`Chakra Petch` + `JetBrains Mono` typography, hardware keycap chips, and procedural player-colored low-health HUD glows)—paired with an adaptive 10-track soundtrack (plus a Legacy 2-track toggle in Settings).
- **Multi-Monitor Arena Spanning:** Stretch the battlefield seamlessly across adjacent monitors from **Settings → Graphics** while keeping menus, popups, and HUD banners anchored cleanly (with a **HUD Layout** toggle between `Primary Display` and `Full Span`).

---

## Upgrades & Rarities

Every time the squad levels up, each joined pilot independently drafts from **3 randomized upgrade cards** across three rarity tiers:

| Rarity | Badge Color | Base Roll Odds | Max Calibration Odds *(Rank 4)* | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **Common** | Blue | `60%` | `52%` | Standard stat boosts & core mods |
| **Rare** | Green | `30%` | `36%` | Stronger rolls + unlocks **5 Rare+ build-defining mods** |
| **Legendary** | Gold | `10%` | `12%` | Peak potency + bonus effects on Crit, Cryo, and Tether |

> **Solo Draft Filtering:** The 4 **Co-Op Squad Mods** are automatically excluded in solo runs so solo players never see unusable choices.

### Stat Boosts (9 Upgrades — Solo & Co-Op)

| Upgrade | Min Rarity | Common *(Blue)* | Rare *(Green)* | Legendary *(Gold)* |
| :--- | :---: | :--- | :--- | :--- |
| **Thruster Boost** | Common | `+10%` Move Speed | `+18%` Move Speed | `+30%` Move Speed |
| **Overclocked Trigger** | Common | `+12%` Fire Rate | `+22%` Fire Rate | `+35%` Fire Rate |
| **Reinforced Hull** | Common | `+20` Max HP & Heal | `+35` Max HP & Heal | `+60` Max HP & Heal |
| **Quick Capacitors** | Common | `-12%` Dash Cooldown | `-22%` Dash Cooldown | `-35%` Dash Cooldown |
| **Heavy Payloads** | Common | `+15%` Bullet Damage | `+28%` Bullet Damage | `+45%` Bullet Damage |
| **Concussive Rounds** | Common | `+30%` Shot Knockback | `+50%` Shot Knockback | `+80%` Shot Knockback |
| **Tractor Beam** | Common | `+30%` XP Magnet Radius | `+55%` XP Magnet Radius | `+90%` XP Magnet Radius |
| **Targeting Array** | Common | `+8%` Crit Chance | `+15%` Crit Chance | `+25%` Crit Chance & `+30%` Crit DMG |
| **Overdrive Core** | Common | `+25%` DMG, `-10%` Max HP | `+45%` DMG, `-15%` Max HP | `+70%` DMG, `-20%` Max HP |

### Combat & Weapon Behavior Mods (9 Upgrades — Solo & Co-Op)

| Upgrade | Min Rarity | Common *(Blue)* | Rare *(Green)* | Legendary *(Gold)* |
| :--- | :---: | :--- | :--- | :--- |
| **Dash Shockwave** | Common | Dash blasts enemies (`+15` DMG) | Dash blasts enemies (`+30` DMG) | Dash blasts enemies (`+55` DMG) |
| **Hull Siphon** | Common | Restore `4` HP every 10 kills | Restore `8` HP every 10 kills | Restore `14` HP every 10 kills |
| **Piercing Rounds** | Common | Shots pierce `+1` enemy | Shots pierce `+2` enemies | Shots pierce `+3` enemies |
| **Ricochet Rounds** | Common | Shots bounce off walls (`+1`) | Shots bounce off walls (`+2`) | Shots bounce off walls (`+3`) |
| **Cryo Core** | Common | `15%` Slow (`1.5s`) | `25%` Slow (`2s`) | `40%` Slow (`2.5s`) + Brittle (`+15%` DMG) |
| **Split Barrel** | **Rare+** | — | `+1` Extra Projectile *(Spread Shot)* | `+2` Extra Projectiles *(Spread Shot)* |
| **Phase Shield** | **Rare+** | — | Block 1 hit every `12s` *(stacks faster)* | Block 1 hit every `7s` *(stacks faster)* |
| **Volatile Rounds** | **Rare+** | — | Enemies explode on death (`15%` Max HP) | Enemies explode on death (`30%` Max HP) |
| **Arc Coil** | **Rare+** | — | Every `5th` shot chains to `2` foes | Every `3rd` shot chains to `4` foes |

### Co-Op Squad Mods (4 Upgrades — 2–4 Player Runs Only)

| Upgrade | Min Rarity | Common *(Blue)* | Rare *(Green)* | Legendary *(Gold)* |
| :--- | :---: | :--- | :--- | :--- |
| **Beacon Field** | Common | `+35%` Revive Aura Radius | `+60%` Revive Aura Radius | `+100%` Revive Aura Radius |
| **Combat Medic** | Common | `+25%` Revive Speed & `1.5s` Invuln | `+45%` Revive Speed & `2.5s` Invuln | `+70%` Revive Speed & `4.0s` Invuln |
| **Squad Siphon** | Common | `20%` of your healing hits allies | `35%` of your healing hits allies | `50%` of your healing hits allies |
| **Tether Link** | **Rare+** | — | Laser beam between nearby allies (`18` DPS, `280px`) | Wider beam (`38` DPS, `420px`) + `30%` Slow |

---

## Pilot Profiles & Meta-Progression

Collect **Starlight Gems** (`+25` shared Profile XP per gem, banked safely on wave clear and run end) to rank up persistent Pilot Profiles from **Rank 1 to Rank 21**:

- Earn up to **20 Pilot Points** to allocate freely across 8 meta-upgrades (refundable anytime).
- Unlock **Draft Rerolls** automatically at **Rank 10** (`1` reroll/run) and **Rank 20** (`2` rerolls/run).
- Prefer a pure arcade challenge? Toggle **Meta Perks: OFF** in the lobby to disable bonuses and rerolls while continuing to bank Starlight XP.

| Pilot Perk | Max Ranks | Effect per Rank | Max Bonus |
| :--- | :---: | :--- | :--- |
| **Reinforced Hull** | 5 | `+4.0` Max HP | `+20.0` Max HP |
| **Thruster Tuning** | 4 | `+2.5%` Move Speed | `+10.0%` Move Speed |
| **Dash Capacitor** | 5 | `-0.03s` Dash Cooldown | `-0.15s` Dash Cooldown |
| **Tractor Coil** | 5 | `+5%` XP Magnet Radius | `+25%` XP Magnet Radius |
| **Ordnance Array** | 5 | `+2%` Weapon Damage | `+10%` Weapon Damage |
| **Field Triage** | 4 | `-0.10s` Revive Time & `+4px` Aura | `-0.40s` Revive Time & `+16px` Aura |
| **Draft Calibration** | 4 | `+1.5%` Rare & `+0.5%` Legendary weight | `+6%` Rare & `+2%` Legendary (`52/36/12`) |
| **Squad Headstart** | 4 | `+5` Starting XP *(Standard Mode)* | `+20` Starting XP |

---

## Controls

Up to **4 players** can play simultaneously—**1 Keyboard & Mouse** plus up to **4 Controllers** (Xbox, PlayStation, or any standard XInput/SDL gamepad). Each device controls only its own slot.

---

### Controller Controls (Xbox / PlayStation / Gamepad)

Fleet features full twin-stick gamepad support with a `0.2` analog deadzone, per-controller dual-motor haptic feedback (including a low-HP heartbeat pulse), and safe disconnect handling (unplugged controllers auto-lock during co-op upgrade drafts so the squad never soft-locks, and unlock automatically if reconnected before the countdown finishes).

#### Combat & Movement (Controller)

| Action | Button / Stick |
| :--- | :--- |
| **Join Squad (Lobby / Mid-Run)** | **A / Cross** |
| **Move Ship** | **Left Stick** or **D-Pad** |
| **Aim Weapon** | **Right Stick** *(automatically aims along movement direction when idle)* |
| **Fire / Attack** | **RB / R1** or **RT / R2** *(optional **Auto-Fire** in Settings)* |
| **Dash (with i-frames + afterburner)** | **B / Circle**, **LB / L1**, or **LT / L2** |

#### Upgrade Draft (Controller)

| Action | Button / Stick |
| :--- | :--- |
| **Browse Upgrade Cards** | **Left Stick**, **Right Stick**, or **D-Pad** (Up / Down) |
| **Lock In Selection** | **A / Cross** or **LB / L1** |
| **Unlock / Change Choice *(Co-Op)*** | **B / Circle** *(before countdown completes)* |
| **Reroll Cards *(Rank 10+ / 20+)*** | **X / Square** |

#### Squad Setup / Co-Op Lobby (Controller)

| Action | Button / Stick |
| :--- | :--- |
| **Join Empty Slot** | **A / Cross** |
| **Cycle Saved Profile / Guest** | **D-Pad Left / Right** or **Left Stick** |
| **Create New Profile (OSK)** | **Y / Triangle** |
| **Rename Assigned Profile (OSK)** | **X / Square** |
| **Open Pilot Perks** | **D-Pad Up** |
| **Toggle Meta Perks ON / OFF** | **Back / Select** |
| **Toggle Standard / Light Speed Mode** | **LB / L1** or **RB / R1** |
| **Cycle Difficulty (Easy / Normal / Hard)** | **LT / L2** (Previous) or **RT / R2** (Next) |
| **Toggle Ready / Launch Run** | **A / Cross** *(Ready)* • **Start / Menu** *(Launch)* |
| **Leave Slot** | **B / Circle** |

#### Menus, Pause, Pilot Perks & On-Screen Keyboard (Controller)

| Context | Action | Button / Stick |
| :--- | :--- | :--- |
| **Menus & Pause** | Navigate / Confirm / Back | **D-Pad / Left Stick** • **A / Cross** • **B / Circle** |
| **In-Game** | Pause / Resume *(view pilot stats & Settings)* | **Start / Menu** *(Pause)* • **B / Circle** *(Resume)* |
| **Game Over** | Restart Run | **Start / Menu** or **A / Cross** on **Restart Run** |
| **Pilot Perks Modal** | Select Perk / Add (+1) / Refund (-1) | **D-Pad / Left Stick** • **A / Cross** (+1) • **X / Square** (-1) |
| **Pilot Perks Modal** | Reset All Points / Close | **Y / Triangle** *(Reset)* • **B / Circle** or **Start** *(Close)* |
| **On-Screen Keyboard** | Navigate & Type | **D-Pad / Left Stick** + **A / Cross** |
| **On-Screen Keyboard** | Backspace / Space / Confirm / Cancel | **X** *(Backspace)* • **Y** *(Space)* • **Start** *(Done)* • **B** *(Cancel)* |

---

### Keyboard & Mouse Controls

Keyboard & Mouse uses responsive WASD movement with precise mouse-cursor aiming, full mouse click support across menus and upgrade cards, and direct physical keyboard typing when creating or renaming pilot profiles.

#### Combat & Movement (Keyboard & Mouse)

| Action | Key / Mouse Input |
| :--- | :--- |
| **Join Squad (Lobby / Mid-Run)** | `Space`, `Enter`, or `Numpad Enter` |
| **Move Ship** | `W` / `A` / `S` / `D` |
| **Aim Weapon** | **Mouse Cursor** |
| **Fire / Attack** | **Left Mouse Button** or `J` *(optional **Auto-Fire** in Settings)* |
| **Dash (with i-frames + afterburner)** | `Shift` or `Space` |

#### Upgrade Draft (Keyboard & Mouse)

| Action | Key / Mouse Input |
| :--- | :--- |
| **Browse Upgrade Cards** | `W` / `S`, `Up` / `Down`, or **Mouse Hover** |
| **Lock In Selection** | `Enter`, `Numpad Enter`, `Space`, `Shift`, or **Click Card** |
| **Unlock / Change Choice *(Co-Op)*** | `Esc`, `Backspace`, or move selection *(before countdown completes)* |
| **Reroll Cards *(Rank 10+ / 20+)*** | `R` or **Click Reroll** |

#### Squad Setup / Co-Op Lobby (Keyboard & Mouse)

| Action | Key / Mouse Input |
| :--- | :--- |
| **Join Empty Slot** | `Space`, `Enter`, or click **Join (KB/M)** |
| **Cycle Saved Profile / Guest** | `A` / `D`, `Left` / `Right`, or click `◀` / `▶` |
| **Create New Profile** | `N` or click **+ New** |
| **Rename Assigned Profile** | `E` or click **Rename** |
| **Open Pilot Perks** | `P` or click **PERKS** |
| **Toggle Meta Perks ON / OFF** | Click **Meta Perks** |
| **Toggle Standard / Light Speed Mode** | `L` or click **Mode** |
| **Cycle Difficulty (Easy / Normal / Hard)** | `V` or click **Difficulty** |
| **View Controls Overlay** | `H`, `F1`, or click **Controls (H)** |
| **Toggle Ready / Launch Run** | `Space`, `Enter`, or click **Ready / Launch** |
| **Leave Slot** | `Esc`, `Backspace`, or click **Leave** |

#### Menus, Pause, Pilot Perks & On-Screen Keyboard (Keyboard & Mouse)

| Context | Action | Key / Mouse Input |
| :--- | :--- | :--- |
| **Menus & Pause** | Navigate / Confirm / Back | Arrow Keys / Mouse • `Enter` / `Space` / Click • `Esc` |
| **In-Game** | Pause / Resume *(view pilot stats & Settings)* | `Esc` or `Tab` |
| **Game Over** | Restart Run | `R` or click **Restart Run** |
| **Pilot Perks Modal** | Select Perk / Add (+1) / Refund (-1) | `W` / `S` / Arrows • `A` / `D`, `-` / `+`, `Enter` / `Space` (+1), or Click |
| **Pilot Perks Modal** | Reset All Points / Close | `R` *(Reset)* • `Esc` / `Backspace` / Click **Close** |
| **On-Screen Keyboard** | Type / Backspace / Space / Confirm / Cancel | Physical keyboard typing (or Click) • `Backspace` • `Spacebar` • `Enter` *(Done)* • `Esc` *(Cancel)* |

---

## Development & Building from Source

- **Engine:** Godot `4.7.x` (Standard) using the **GL Compatibility** (`gl_compatibility`) renderer.
- **Version & Changelog Sync:**
  ```bash
  python tools/version.py show
  python tools/version.py check
  ```
- **Windows Release Export:**
  ```bash
  python tools/export.py
  ```
  Produces `dist/windows/Fleet v<version>.exe` and `dist/Fleet-v<version>-windows-x64.zip`.
- **Headless Automated Tests:** Run suites under `tests/` (`test_hud_redesign.gd`, `test_settings_overlay.gd`, `test_audit_regressions.gd`, `test_pause_player_stats.gd`) via Godot console with `--headless --path . --script res://tests/<suite>.gd`.
