# BALANCE PARAMETERS: Detailed Tuning Data

## Overview
This document provides concrete numerical values for all gameplay systems to enable precise balancing and iteration during development.

**Last Updated:** November 19, 2025  
**Balance Version:** 1.0 (MVP)  

---

## Core Combat Parameters

### Time-to-Kill (TTK) Targets

**Target TTK at Optimal Range:**
- Headshots only: 0.15-0.25s
- Mixed (head/body): 0.25-0.40s
- Body shots only: 0.40-0.60s
- Leg shots only: 0.50-0.75s

**Weapon Category TTK Ranges:**
| Weapon Type | Min TTK | Max TTK | Optimal Range |
|-------------|---------|---------|---------------|
| SMG | 0.25s | 0.50s | 0-15m |
| Assault Rifle | 0.30s | 0.55s | 15-35m |
| LMG | 0.35s | 0.60s | 20-50m |
| Tactical Rifle | 0.20s | 0.45s | 25-50m |
| Sniper Rifle | 0.00s | 0.30s | 30m+ |
| Shotgun | 0.00s | 0.40s | 0-10m |

---

## Health & Damage System

### Player Health
- Base Health: **100 HP**
- Armor/Shield: **0 HP** (multiplayer) OR **50 HP** (battle royale)
- Regeneration: **Manual healing only** (no passive regen)

### Healing Items (Battle Royale Only)
- Med Kit: Heals 50 HP over 5 seconds
- First Aid: Heals 25 HP instantly
- Shield Cell: Restores 25 armor over 3 seconds

### Damage Multipliers
- **Headshot:** 1.4x damage
- **Upper Chest:** 1.0x damage
- **Lower Chest:** 1.0x damage
- **Stomach:** 0.95x damage
- **Arms:** 0.9x damage
- **Legs:** 0.85x damage

---

## Weapon Balance Parameters

### Assault Rifles (MVP Set)

**AR-47 (Balanced)**
- Damage: 30
- Fire Rate: 650 RPM (0.092s per shot)
- Magazine: 30
- Reload: 2.4s
- ADS Time: 0.25s
- Sprint-Out Time: 0.3s
- Move Speed: 95% (of base 5.5 m/s)
- TTK (body shots): 0.368s (4 shots)
- Recoil Pattern: Vertical +3°/shot, Horizontal ±0.5° random

**M4 Carbine (Low Recoil)**
- Damage: 28
- Fire Rate: 750 RPM (0.08s per shot)
- Magazine: 30
- Reload: 2.2s
- ADS Time: 0.23s
- Sprint-Out Time: 0.28s
- Move Speed: 96%
- TTK (body shots): 0.32s (5 shots)
- Recoil Pattern: Vertical +2°/shot, Horizontal ±0.3° random

**SCAR-H (Heavy Hitter)**
- Damage: 35
- Fire Rate: 550 RPM (0.109s per shot)
- Magazine: 20
- Reload: 2.8s
- ADS Time: 0.28s
- Sprint-Out Time: 0.35s
- Move Speed: 93%
- TTK (body shots): 0.327s (4 shots)
- Recoil Pattern: Vertical +4°/shot, Horizontal ±1° random

### Submachine Guns (MVP Set)

**MP5 Classic**
- Damage: 25
- Fire Rate: 800 RPM (0.075s per shot)
- Magazine: 30
- Reload: 2.0s
- ADS Time: 0.20s
- Sprint-Out Time: 0.25s
- Move Speed: 100%
- TTK (body shots): 0.30s (5 shots)
- Damage Dropoff: Full damage 0-12m, 20HP at 25m+

**Vector K10**
- Damage: 22
- Fire Rate: 1100 RPM (0.055s per shot)
- Magazine: 25
- Reload: 2.1s
- ADS Time: 0.19s
- Sprint-Out Time: 0.23s
- Move Speed: 102%
- TTK (body shots): 0.22s (5 shots)
- Damage Dropoff: Full damage 0-8m, 18HP at 20m+

---

## Operator Ability Balance (MVP - 5 Operators)

### STRIKER (Assault)

**Passive - Combat Rush:**
- Movement speed bonus: +8% (was +10%, reduced)
- Activation: Sprint toward enemy within 30m
- Duration: 3 seconds after stopping sprint (was 4s, reduced)
- Cooldown: None (passive)

**Active - Flashbang Volley:**
- Flashbangs thrown: 3
- Blind duration: 2.5 seconds (was 3s, reduced)
- Throw interval: 0.3s
- Range: 20m
- Cooldown: 40 seconds (was 35s, increased)
- Can be destroyed mid-air: Yes (20 HP each)

**Ultimate - Assault Overdrive:**
- Fire rate bonus: +35% (was +50%, heavily reduced)
- Movement speed bonus: +20% (was +30%, reduced)
- Flinch reduction: -30% (was reduced flinch, now specified)
- Duration: 10 seconds (was 12s, reduced)
- Cooldown: 200 seconds (was 180s, increased)
- Audio warning radius: 30m

---

### PHANTOM (Recon)

**Passive - Ghost Step:**
- Footstep volume: -40% (was -50%, reduced)
- Radar immunity: Only when stationary
- Movement penalty: -5% speed when passive active

**Active - Recon Drone:**
- Drone health: 50 HP (was 100 HP, reduced)
- Mark duration: 4 seconds (was 5s, reduced)
- Drone duration: 12 seconds (was 15s, reduced)
- Cooldown: 50 seconds (was 45s, increased)
- Control range: 50m
- Movement speed: 10 m/s
- Destroyed: Yes (projectiles, bullets)

**Ultimate - Active Camo:**
- Visibility: Shimmer effect (60% invisible moving, 80% stationary)
- Movement penalty: -30% speed (was -20%, increased)
- Duration: 8 seconds (was 10s, reduced)
- Cooldown: 220 seconds (was 200s, increased)
- Breaks on: Shooting, taking damage, sprinting
- Delay before activation: 1 second

---

### GUARDIAN (Defense)

**Passive - Fortified:**
- Explosive damage reduction: -15% (was -20%, reduced)
- Flashbang immunity: Reduced to 50% effect (not full immunity)
- Movement speed penalty: -8% (was -5%, increased)

**Active - Razor Wire:**
- Slow effect: -35% movement (was -40%, reduced)
- Damage: 4 HP/second (was 5 HP/s, reduced)
- Health: 150 HP (was 200 HP, reduced)
- Max active: 2
- Cooldown: 35 seconds (was 30s, increased)
- Duration: Until destroyed

**Ultimate - Riot Shield Wall:**
- Panel count: 3
- Health per panel: 400 HP (was 500 HP, reduced)
- Duration: 15 seconds (was 20s, reduced)
- Cooldown: 170 seconds (was 150s, increased)
- Width: 2m per panel (6m total)
- Teammate bullets: Can shoot through
- Can be flanked: Yes
- Destructible: Yes (explosives do 2x damage)

---

### MEDIC (Support)

**Passive - Triage:**
- Revive speed: +40% (was +50%, reduced)
- Revived HP bonus: +40 HP temporary (was +50 HP, reduced)
- Bonus duration: 10 seconds
- Self-heal delay: 8 seconds out of combat (was 10s, reduced)
- Heal rate: 20 HP/s when active

**Active - Med Kit:**
- Heal rate: 15 HP/second (was 20 HP/s, reduced)
- Radius: 4m (was 5m, reduced)
- Duration: 8 seconds
- Cooldown: 30 seconds (was 25s, increased)
- Health: 75 HP (was 100 HP, reduced)
- Destroyable: Yes
- Affects: Teammates only

**Ultimate - Combat Stim:**
- Instant heal: 40 HP (was 50 HP, reduced)
- Damage resistance: +20% (was +25%, reduced)
- Movement speed: +12% (was +15%, reduced)
- Health regen: 8 HP/second (was 10 HP/s, reduced)
- Duration: 12 seconds (was 15s, reduced)
- Cooldown: 200 seconds (was 180s, increased)
- Radius: 8m (was 10m, reduced)
- Line of sight: Required

---

### ENGINEER (Support)

**Passive - Scavenger:**
- Bonus ammo pickup: +20% (was +25%, reduced)
- Equipment usage speed: +25%
- Extra tactical: +1 grenade slot

**Active - Ammo Crate:**
- Resupply time: 4 seconds (was 3s, increased)
- Uses: 3
- Health: 120 HP (was 150 HP, reduced)
- Cooldown: 45 seconds (was 40s, increased)
- Duration: 60 seconds
- Gives: Full ammo + 1 grenade

**Ultimate - Trophy System:**
- Intercepts: 3 projectiles
- Health: 150 HP (was 200 HP, reduced)
- Radius: 7m (was 8m, reduced)
- Duration: 25 seconds (was 30s, reduced)
- Cooldown: 140 seconds (was 120s, increased)
- Destroyable: Yes
- Reaction time: 0.2s

---

## Scorestreak Balance

### Cost Structure
- **UAV:** 400 points (4 kills + assists)
- **Counter-UAV:** 500 points (5 kills)
- **Care Package:** 500 points (random reward)
- **Hellstorm Missile:** 650 points (6-7 kills)
- **Lightning Strike:** 750 points (7-8 kills)
- **Attack Helicopter:** 950 points (9-10 kills)
- **Gunship:** 1500 points (15 kills)

### Point Values
- Kill: 100
- Assist (>50 damage): 50
- Assist (<50 damage): 25
- Objective capture: 200
- Objective defense kill: 150
- Flag capture (CTF): 300
- Headshot bonus: +25
- Killstreak shutdown: +100

### Scorestreak HP & Counters
| Streakname | HP | Launcher Shots | Duration |
|---------|------|----------------|----------|
| UAV | 200 | 1 shot | 30s |
| Counter-UAV | 200 | 1 shot | 30s |
| Hellstorm | N/A | Can't destroy | Instant |
| Lightning Strike | N/A | Can't destroy | Instant |
| Attack Heli | 800 | 2 shots | 60s or 8 kills |
| Gunship | 1500 | 3 shots | 60s or controlled |

---

## Movement & Mobility

### Base Movement Speeds
- **Walk:** 5.5 m/s
- **Sprint:** 7.0 m/s
- **Tactical Sprint:** 8.0 m/s (3s duration, 5s cooldown)
- **Crouch:** 3.0 m/s
- **Prone:** 1.5 m/s
- **Slide:** 8.5 m/s (1.2s duration)
- **Jump:** 2.5 m vertical

### ADS Movement Speed Multipliers
- SMG: 90% of base
- AR: 80% of base
- LMG: 60% of base
- TR: 70% of base
- Sniper: 50% of base

---

## Map Dimensions (MVP Maps)

### Small Map (Military Outpost)
- Dimensions: 60m x 60m
- Lane width: 15-20m
- Average engagement: 10-20m
- TDM spawn distance: 30m minimum

### Medium Maps (Downtown, Coastal Town, Industrial)
- Dimensions: 100m x 100m
- Lane width: 20-30m
- Average engagement: 15-30m
- Domination flag spacing: 40m

---

## Progression Tuning

### XP Requirements
- Level 1-10: 1000 XP per level
- Level 11-20: 1500 XP per level
- Level 21-30: 2000 XP per level
- Level 31-40: 2500 XP per level
- Level 41-50: 3000 XP per level
- **Total to Level 50:** 95,000 XP

### Average Match XP Gains
- TDM win (10 min): 2000-3000 XP
- Domination win (10 min): 2500-3500 XP
- S&D win (6 min): 1500-2500 XP
- Loss penalty: -30% XP

### Estimated Time to Max Level
- Casual play (1hr/day): 30-40 days
- Moderate play (2hr/day): 15-20 days
- Hardcore play (4hr/day): 8-10 days

---

## Network Performance Targets

### Server Tick Rate
- Competitive: 60 Hz
- Casual: 60 Hz
- Battle Royale (future): 30 Hz

### Bandwidth per Player
- Upload: 25-30 KB/s
- Download: 15-20 KB/s

### Latency Thresholds
- Excellent: <30ms
- Good: 30-50ms
- Fair: 50-80ms
- Poor: 80-120ms
- Unplayable: >120ms

### Lag Compensation
- Max rewind: 200ms
- Favor shooter up to 100ms latency
- Hit validation window: ±50ms

---

## Balance Testing Metrics

### Target Win Rates
- Overall team balance: 48-52% per team
- Operator pick rate: 15-25% per operator (5 operators = 20% avg)
- Weapon usage: No weapon >30% pick rate in class

### Red Flags
- Operator win rate: >60% or <40%
- Weapon TTK outlier: >20% faster than category average
- Ability spam: Ability used >4 times per match
- Scorestreak spam: Same streak >3 times per match

---

**Document Version:** 1.0  
**Last Updated:** November 19, 2025
