# TACTICAL STRIKE - Development Curriculum

## Overview
This curriculum provides a structured learning and implementation roadmap for building **TACTICAL STRIKE** in Unity. The plan assumes a solo developer or small team with intermediate programming knowledge and takes you from Unity fundamentals through to a complete multiplayer FPS MVP.

**Total Timeline:** 14 months (aligned with MVP roadmap in GAME_DESIGN.md)  
**Target Engine:** Unity 2022.3 LTS with Universal Render Pipeline (URP)  
**Target Platform:** PC (Windows/Mac/Linux)  
**Daily Commitment:** 3-4 hours/day (adjustable based on experience)

---

## Prerequisites

### Required Skills (Before Starting)
- **C# Programming Basics:**
  - Variables, data types, operators
  - Object-oriented programming (classes, inheritance, interfaces)
  - Collections (List, Dictionary, Array)
  - Basic understanding of events/delegates

- **Software:**
  - Unity Hub installed
  - Unity 2022.3 LTS installed
  - Visual Studio or Rider (C# IDE)
  - Git & GitHub Desktop (version control)

### Recommended But Not Required
- 3D math basics (vectors, quaternions)
- Game development concepts (game loop, delta time)
- Basic Blender/3D modeling (for custom assets)

---

## Phase 1: Unity Fundamentals & Single-Player Prototype
**Duration:** Months 1-3  
**Goal:** Master Unity basics and build a fully functional single-player FPS prototype

### Month 1: Unity Essentials

#### Week 1-2: Unity Editor & C# Workflow
**Learning Objectives:**
- Navigate Unity interface (Scene, Game, Inspector, Hierarchy, Project)
- Understand GameObjects and Components architecture
- Master Transform system (position, rotation, scale)
- Learn script lifecycle (Awake, Start, Update, FixedUpdate)
- Set up version control with Git

**Practical Tasks:**
- Complete Unity FPS Microgame tutorial
- Create simple movement script from scratch
- Build a basic obstacle course level
- Set up Git repository for project

**Resources:**
- Unity Learn: "Essentials" pathway (free)
- YouTube: Brackeys "How to make a Video Game" series
- Unity Docs: MonoBehaviour lifecycle

#### Week 3-4: First-Person Controller Foundation
**Learning Objectives:**
- Implement WASD movement using CharacterController
- Add mouse look with Cinemachine
- Implement jumping and gravity
- Handle player input with new Input System
- Basic physics and collision detection

**Practical Tasks:**
- Build FPS controller from scratch (no assets)
- Add sprint, crouch, and slide mechanics
- Implement headbob and camera effects
- Test on simple greybox map

**Resources:**
- Unity Learn: FPS Starter Assets package
- YouTube: Dave / GameDev - "Complete FPS Controller"
- Unity Input System documentation

### Month 2: Weapon Systems & Combat

#### Week 5-6: Shooting Mechanics
**Learning Objectives:**
- Implement raycast-based hitscan weapons
- Create weapon switching system
- Add recoil, weapon sway, and ADS (Aim Down Sights)
- Particle effects for muzzle flash and bullet impacts
- Audio integration (gunshots, reloads)

**Practical Tasks:**
- Build modular weapon system (ScriptableObject-based)
- Implement all 4 weapon categories from WEAPONS.md:
  - Assault Rifle (M4A1)
  - SMG (MP5)
  - Tactical Rifle (M16)
  - Sniper (L96A1)
- Create weapon attachment system (5 slots)
- Add weapon animations (idle, shoot, reload)

**Reference:** BALANCE_PARAMETERS.md for exact weapon stats

**Resources:**
- YouTube: Brackeys "How to make a Gun in Unity"
- Unity Asset Store: Free weapon models for prototyping
- YouTube: "Making a Weapon System in Unity" (ScriptableObjects)

#### Week 7-8: Health & Damage System
**Learning Objectives:**
- Build health system with manual healing (no regen)
- Implement damage application from weapons
- Create hit markers and damage feedback
- Add death and respawn mechanics
- Build UI for health display and ammo counter

**Practical Tasks:**
- Implement 150 HP health system (per BALANCE_PARAMETERS.md)
- Create manual heal mechanic (25 HP per use, 2-second animation)
- Add visual damage feedback (screen effects, hit indicators)
- Build basic HUD (health, ammo, crosshair)
- Test TTK (time-to-kill) against target dummies

**Resources:**
- Unity Learn: UI Toolkit basics
- YouTube: Code Monkey "Health System in Unity"

### Month 3: Core Gameplay Polish

#### Week 9-10: Movement Refinement
**Learning Objectives:**
- Fine-tune movement speeds per BALANCE_PARAMETERS.md
- Implement slide and sprint mechanics
- Add footstep audio system
- Create movement state machine
- Optimize character controller physics

**Practical Tasks:**
- Set exact movement speeds:
  - Base: 5.5 m/s
  - Sprint: 7.5 m/s
  - Crouch: 3.0 m/s
  - Slide: 8.5 m/s (2s duration)
- Add stamina system for sprinting
- Implement slide cooldown (8 seconds)
- Polish camera shake and movement feel

**Reference:** BALANCE_PARAMETERS.md - Movement section

#### Week 11-12: AI Enemies for Testing
**Learning Objectives:**
- Implement basic AI using NavMesh
- Create enemy state machine (patrol, chase, attack)
- Add enemy health and death
- Build simple wave-based test mode

**Practical Tasks:**
- Create AI bots to test weapon balance
- Implement basic pathfinding
- Build test arena with spawn points
- Test all weapons against AI targets
- Validate TTK and weapon balance

**Checkpoint:** You now have a polished single-player FPS prototype!

---

## Phase 2: Operator Abilities System
**Duration:** Months 4-5  
**Goal:** Implement the unique operator ability system that defines TACTICAL STRIKE

### Month 4: Ability Framework

#### Week 13-14: Core Ability System Architecture
**Learning Objectives:**
- Design modular ability system using ScriptableObjects
- Implement cooldown management
- Create ability state machine (ready, active, cooldown)
- Build UI for ability indicators

**Practical Tasks:**
- Create base Ability class (abstract)
- Implement cooldown timer system
- Build ability UI (cooldowns, charges, icons)
- Create Operator selection system
- Implement passive ability framework

**Resources:**
- YouTube: "Ability System in Unity" (Game Dev Guide)
- Unity Docs: ScriptableObjects deep dive

#### Week 15-16: Implement MVP Operators
**Learning Objectives:**
- Build 5 MVP operators from OPERATORS.md
- Implement passive, active, and ultimate abilities
- Add visual/audio feedback for all abilities
- Test ability balance and counterplay

**Practical Tasks:**
Implement operators in order:

1. **STRIKER (Assault)**
   - Passive: Combat Rush (+8% speed toward enemies, 3s duration)
   - Active: Flashbang Volley (3 flashbangs, 40s cooldown)
   - Ultimate: Assault Overdrive (+35% fire rate, +20% speed, 10s, 200s cooldown)

2. **PHANTOM (Recon)**
   - Passive: Ghost Step (40% quieter footsteps)
   - Active: Recon Drone (12s duration, 50 HP, 50s cooldown)
   - Ultimate: Active Camo (8s, 60-80% invisible, 220s cooldown)

3. **GUARDIAN (Defense)**
   - Passive: Fortified (15% less explosive damage, -8% speed)
   - Active: Razor Wire (35% slow, 4 dmg/s, 35s cooldown)
   - Ultimate: Riot Shield Wall (3 panels, 400 HP each, 15s, 170s cooldown)

4. **MEDIC (Support)**
   - Passive: Triage (40% faster revive, 20 HP/s self-heal)
   - Active: Med Kit (15 HP/s, 4m radius, 8s, 30s cooldown)
   - Ultimate: Combat Stim (40 HP + buffs, 8m radius, 12s, 200s cooldown)

5. **ENGINEER (Support)**
   - Passive: Scavenger (+20% ammo from kills)
   - Active: Ammo Crate (3 uses, 45s cooldown)
   - Ultimate: Trophy System (destroys projectiles, 7m, 25s, 140s cooldown)

**Reference:** OPERATORS.md and BALANCE_PARAMETERS.md

### Month 5: Ability Polish & VFX

#### Week 17-18: Visual Effects
**Learning Objectives:**
- Create particle effects for all abilities
- Implement screen effects (camo shimmer, overdrive)
- Add ability activation animations
- Build sound design for abilities

**Practical Tasks:**
- Design unique VFX for each ultimate
- Add screen overlays (Striker overdrive, Phantom camo)
- Create deployable prefabs (razor wire, med kit, shield wall)
- Polish audio cues for counterplay
- Test ability balance in combat scenarios

#### Week 19-20: Ability Testing & Balance
**Learning Objectives:**
- Test all operator abilities against AI
- Validate cooldown timings and effectiveness
- Identify and fix overpowered combinations
- Ensure counterplay exists for each ability

**Practical Tasks:**
- Playtest each operator extensively
- Adjust numbers based on feel (reference BALANCE_PARAMETERS.md)
- Test operator synergies (Medic + Guardian)
- Document any balance changes
- Prepare for multiplayer conversion

**Checkpoint:** All 5 MVP operators fully functional in single-player!

---

## Phase 3: Multiplayer Foundation
**Duration:** Months 6-8  
**Goal:** Convert single-player prototype to server-authoritative multiplayer

### Month 6: Networking Setup

#### Week 21-22: Choose & Integrate Networking Solution
**Learning Objectives:**
- Understand client-server vs P2P architecture
- Learn Netcode for GameObjects (Unity's official solution)
- Set up NetworkManager and test environment
- Understand server authority vs client authority

**Recommended Solution:** Unity Netcode for GameObjects
- Pros: Official Unity support, URP compatible, free
- Cons: Learning curve, newer than alternatives
- Alternative: Mirror (open-source, more mature community)

**Practical Tasks:**
- Install Netcode for GameObjects package
- Set up NetworkManager in scene
- Create test scene with 2 player spawning
- Implement basic network transform sync
- Test with Editor + Standalone build (2 instances)

**Resources:**
- Unity Learn: "Get Started with Netcode for GameObjects"
- Unity Docs: Netcode for GameObjects documentation
- GitHub: Unity Netcode samples

#### Week 23-24: Player Spawning & Network Identity
**Learning Objectives:**
- Convert player prefab to NetworkObject
- Implement proper player spawning
- Handle local player vs remote player distinction
- Sync player transforms across network

**Practical Tasks:**
- Add NetworkObject to player prefab
- Implement spawn point system
- Disable remote player camera/input
- Add NetworkTransform for position sync
- Add player name tags above characters
- Test with 4-6 clients simultaneously

### Month 7: Networked Combat

#### Week 25-26: Networked Shooting
**Learning Objectives:**
- Implement server-authoritative shooting
- Handle client-side prediction for responsiveness
- Sync weapon state (ammo, current weapon)
- Implement lag compensation

**Practical Tasks:**
- Convert shooting to ServerRpc pattern:
  1. Client sends shoot request (ServerRpc)
  2. Server validates and applies damage
  3. Server broadcasts hit effects (ClientRpc)
- Implement client-side prediction for instant feedback
- Sync ammo and reload states
- Test with simulated lag (50-200ms)

**Critical:** Reference MULTIPLAYER_ARCHITECTURE.md for server authority rules

#### Week 27-28: Networked Health & Death
**Learning Objectives:**
- Sync health across all clients
- Implement server-authoritative damage
- Handle death and respawn over network
- Create kill feed and scoreboard

**Practical Tasks:**
- Convert health to NetworkVariable
- Implement server-side damage validation
- Add death animation sync
- Build respawn system with 5-second delay
- Create kill feed UI (who killed whom)
- Build scoreboard with K/D/A stats

### Month 8: Networked Abilities

#### Week 29-30: Operator Abilities Over Network
**Learning Objectives:**
- Sync operator selection across clients
- Implement networked ability activation
- Handle cooldowns server-side (prevent cheating)
- Sync deployables (med kits, razor wire, etc.)

**Practical Tasks:**
- Convert all operator abilities to network-compatible:
  - Passive abilities (sync state)
  - Active abilities (ServerRpc + ClientRpc)
  - Ultimate abilities (server validation)
- Sync cooldowns server-side
- Network all deployable objects (NetworkObject)
- Test abilities with multiple clients
- Validate no cheating possible (client can't fake cooldowns)

#### Week 31-32: Multiplayer Polish
**Learning Objectives:**
- Optimize bandwidth usage
- Implement interpolation for smooth movement
- Add connection quality indicators
- Handle disconnections gracefully

**Practical Tasks:**
- Optimize network tick rate (20-30 Hz)
- Add lerping for smooth remote player movement
- Implement reconnection handling
- Add ping display in UI
- Test on LAN and Internet connections
- Profile network usage

**Checkpoint:** Full multiplayer combat with all operators working!

---

## Phase 4: Game Modes & Maps
**Duration:** Months 9-11  
**Goal:** Implement all 5 multiplayer game modes and 4 maps

### Month 9: Core Game Modes

#### Week 33-34: Team Deathmatch & Domination
**Learning Objectives:**
- Build game mode manager system
- Implement round-based gameplay
- Create team assignment and balancing
- Build match flow (pregame, active, postgame)

**Practical Tasks:**

**Team Deathmatch:**
- 6v6, first to 75 kills wins
- 10-minute time limit
- Implement team score tracking
- Add kill streak announcements

**Domination:**
- 6v6, capture and hold 3 zones (A, B, C)
- 200 points to win
- Implement zone capture mechanics
- Add capture progress UI
- Zone capture: 10s alone, 5s with 2+ players

**Reference:** MULTIPLAYER_MODES.md for exact rules

#### Week 35-36: Hardpoint & Search and Destroy
**Learning Objectives:**
- Implement rotating objective system
- Create single-life round mechanics
- Build bomb plant/defuse system
- Handle round transitions

**Practical Tasks:**

**Hardpoint:**
- 6v6, rotating capture zone every 60 seconds
- 250 points to win
- Create 5 hardpoint locations per map
- Implement contested zone logic (no points while enemies present)

**Search and Destroy:**
- 6v6, best of 11 rounds (first to 6 wins)
- Single-life elimination
- Build bomb plant mechanic (7.5s)
- Implement bomb defuse (7.5s)
- Add buy phase for weapons (future enhancement)

### Month 10: Advanced Game Mode & Map Creation

#### Week 37-38: Control Mode
**Learning Objectives:**
- Implement multi-zone capture
- Create round-based territory control
- Build lockout/overtime mechanics

**Practical Tasks:**
- 6v6, best of 5 rounds
- Capture 2 of 3 zones to win round
- Zone capture: 8 seconds
- Add overtime logic (triggered at 2-2 score)
- Implement defender advantage on draws

**Reference:** MULTIPLAYER_MODES.md - Control section

#### Week 39-40: Map Design & Greyboxing
**Learning Objectives:**
- Learn level design principles (3-lane structure)
- Use ProBuilder for greyboxing
- Implement spawn logic and flow
- Test map balance

**Practical Tasks:**
Greybox all 4 MVP maps from MAPS.md:

1. **URBAN DISTRICT** (Medium, Mixed)
   - Size: 120m x 100m
   - 3-lane structure
   - 12 spawn points per team
   - Test all 5 game modes

2. **FACILITY ALPHA** (Medium, CQC)
   - Industrial interior/exterior
   - Vertical gameplay (2-3 floors)
   - Tight corridors + open courtyard

3. **DESERT OUTPOST** (Large, Long-range)
   - 140m x 120m
   - Focus on sniper sightlines
   - Cover variety

4. **ARCTIC BASE** (Small, Fast-paced)
   - 90m x 80m
   - Designed for TDM and Hardpoint
   - Quick rotation

**Resources:**
- Unity ProBuilder (free asset)
- YouTube: "Level Design for FPS Games"
- Reference: MAPS.md for detailed layouts

### Month 11: Map Polish & Playtesting

#### Week 41-42: Map Art & Atmosphere
**Learning Objectives:**
- Apply textures and materials
- Implement URP lighting
- Add environmental details
- Optimize draw calls and performance

**Practical Tasks:**
- Replace greybox with modular assets
- Set up baked lighting (Unity Lightmapper)
- Add props and details (crates, barrels, vehicles)
- Implement post-processing (color grading, bloom)
- Optimize for 60 FPS on target hardware
- Add ambient audio (wind, machines, etc.)

**Target Performance:** 60 FPS @ 1080p on mid-range PC

#### Week 43-44: Balance & Playtesting
**Learning Objectives:**
- Playtest all maps with all game modes
- Identify spawn camping issues
- Balance map control points
- Gather feedback and iterate

**Practical Tasks:**
- Host internal playtests (recruit friends/community)
- Record and analyze gameplay
- Fix spawn traps and exploits
- Adjust objective placements based on data
- Document changes in version control

**Checkpoint:** All 5 game modes and 4 maps playable and balanced!

---

## Phase 5: Progression & UI Systems
**Duration:** Month 12  
**Goal:** Implement player progression, unlocks, and polished UI

### Month 12: Progression & Polish

#### Week 45-46: Player Progression System
**Learning Objectives:**
- Build XP and leveling system
- Create unlock progression
- Implement challenges and daily/weekly quests
- Design prestige system

**Practical Tasks:**
- Implement 50-level progression:
  - Match XP: 1000 per win, 500 per loss
  - Per-kill XP: 100
  - Objective XP: varies by mode
- Create unlock system:
  - Operators unlock at levels 1, 5, 10, 15, 20
  - Weapons unlock at staggered levels
  - Attachments unlock via weapon XP
- Build challenge system (daily/weekly)
- Implement prestige (reset to level 1, keep unlocks)

**Reference:** PROGRESSION.md

#### Week 47-48: UI/UX Design
**Learning Objectives:**
- Design main menu and navigation
- Create loadout customization screen
- Build end-of-match summary
- Polish HUD for all game modes

**Practical Tasks:**
- Main menu (Play, Loadout, Operators, Progression, Settings)
- Operator selection screen (pre-match)
- Weapon loadout creator (5 attachment slots)
- In-game HUD per mode (objective markers, timers, scores)
- End-of-match screen (stats, XP breakdown, MVP)
- Settings menu (graphics, audio, controls)
- Implement UI animations and transitions

**Resources:**
- Unity UI Toolkit
- Figma (free UI design tool)
- Reference: Modern FPS UI/UX standards

---

## Phase 6: Ranked & Matchmaking
**Duration:** Month 13  
**Goal:** Implement competitive ranked mode and matchmaking

### Month 13: Competitive Systems

#### Week 49-50: Ranked Mode
**Learning Objectives:**
- Understand skill rating systems (Elo, TrueSkill)
- Implement ranked divisions
- Create competitive ruleset variations
- Build rank progression UI

**Practical Tasks:**
- Implement ranked divisions:
  - Bronze, Silver, Gold, Platinum, Diamond, Master
  - 5 tiers per division
  - SR (Skill Rating) range: 0-5000
- Create competitive ruleset:
  - 5v5 instead of 6v6
  - Best of 7 rounds for S&D and Control
  - Stricter leaver penalties
- Build rank progression UI
- Add seasonal rank reset system

**Reference:** PROGRESSION.md - Ranked section

#### Week 51-52: Matchmaking & Lobbies
**Learning Objectives:**
- Implement skill-based matchmaking (SBMM)
- Create lobby system
- Handle party/squad gameplay
- Build anti-cheat foundations

**Practical Tasks:**
- Implement matchmaking queue:
  - Search for players within ±200 SR
  - Expand search range after 30 seconds
  - Prefer low-ping connections
- Create pre-match lobby (60s warmup)
- Add vote-to-kick system
- Implement basic server-side validation (speed hacks, etc.)
- Build reporting system UI

**Optional:** Integrate Unity Gaming Services (Relay, Lobby, Matchmaker)

**Resources:**
- Unity Docs: Matchmaking services
- Reference: MULTIPLAYER_ARCHITECTURE.md

---

## Phase 7: Final Polish & Launch Prep
**Duration:** Month 14  
**Goal:** Bug fixing, optimization, and launch preparation

### Month 14: Launch Ready

#### Week 53-54: Optimization & Bug Fixing
**Learning Objectives:**
- Use Unity Profiler for performance analysis
- Optimize draw calls and batching
- Fix critical bugs
- Stress test servers

**Practical Tasks:**
- Profile and optimize all maps (target 60 FPS)
- Implement object pooling for bullets/particles
- Fix all critical bugs from testing
- Stress test with 12+ players
- Test all operators and weapons for exploits
- Optimize network bandwidth usage

**Tools:**
- Unity Profiler (CPU, GPU, Memory)
- Unity Frame Debugger
- Network Profiler

#### Week 55-56: Final Testing & Launch
**Learning Objectives:**
- Conduct closed beta testing
- Gather and incorporate feedback
- Build final release version
- Prepare marketing materials

**Practical Tasks:**
- Closed beta with 50-100 players
- Fix critical feedback issues
- Build standalone PC executable
- Create gameplay trailer
- Write patch notes and documentation
- Set up Steam page (or itch.io)
- LAUNCH MVP!

**Post-Launch:**
- Monitor player feedback
- Fix critical bugs (hotfix patches)
- Plan Version 2.0 (Battle Royale) - see BATTLE_ROYALE.md
- Plan Version 3.0 (Survival Mode) - see SURVIVAL_MODE.md

---

## Skill Progression Summary

### By End of Phase 1 (Month 3):
- Unity fundamentals
- C# scripting
- FPS controller implementation
- Weapon systems
- Basic AI
- UI creation

### By End of Phase 3 (Month 8):
- Networking fundamentals
- Client-server architecture
- Multiplayer synchronization
- Server authority
- Lag compensation
- Ability systems

### By End of Phase 5 (Month 12):
- Level design
- Game mode implementation
- Player progression systems
- Advanced UI/UX
- Performance optimization

### By End of Phase 7 (Month 14):
- Full game development pipeline
- Matchmaking systems
- Anti-cheat basics
- Playtesting & iteration
- Launch procedures

---

## Essential Learning Resources

### Official Unity Resources (Free)
- **Unity Learn Pathways** - Structured courses
- **Unity Manual** - Complete documentation
- **Unity Scripting API** - C# reference

### Recommended Paid Courses
- **Udemy:** "Complete C# Unity Game Developer 3D" ($15-20 on sale)
- **Udemy:** "Unity Multiplayer FPS" ($15-20 on sale)
- **GameDev.tv:** Unity courses (high quality)

### YouTube Channels (Free)
- **Brackeys** - Classic Unity tutorials (archived)
- **Code Monkey** - Advanced systems and patterns
- **Dave / GameDev** - FPS-specific tutorials
- **Jason Weimann** - Unity best practices
- **Infallible Code** - Intermediate/advanced topics

### Communities
- **Unity Forum** - Official support
- **r/Unity3D** - Reddit community
- **Unity Discord** - Real-time help
- **Stack Overflow** - Specific questions

### Assets (For Prototyping)
- **Unity Asset Store** - Free and paid assets
- **Mixamo** - Free character animations
- **Freesound.org** - Free sound effects
- **OpenGameArt.org** - Free game art

---

## Weekly Schedule Template

**Recommended 20 hours/week:**
- **Monday-Thursday:** 3 hours/day learning + coding (12 hours)
- **Friday:** 2 hours reading documentation
- **Saturday:** 4 hours building features
- **Sunday:** 2 hours testing + bug fixing

**Can be adjusted based on your availability!**

---

## Progress Tracking

### Recommended Tools
- **Git/GitHub** - Version control (mandatory)
- **Trello/Notion** - Task management
- **Google Sheets** - Bug tracking
- **OBS Studio** - Record progress videos

### Milestones & Checkpoints
- **Month 3:** Single-player prototype complete
- **Month 5:** All operators functional
- **Month 8:** Multiplayer working with all operators
- **Month 11:** All game modes and maps complete
- **Month 12:** Full progression and UI
- **Month 14:** MVP launch!

---

## Tips for Success

✅ **Start small, iterate often** - Build one feature at a time  
✅ **Commit to Git daily** - Never lose progress  
✅ **Playtest constantly** - Test every change  
✅ **Follow the design docs** - Reference BALANCE_PARAMETERS.md religiously  
✅ **Join communities** - Ask for help when stuck  
✅ **Take breaks** - Avoid burnout  
✅ **Document everything** - Future you will thank you  
✅ **Ship it!** - Done is better than perfect  

---

## Next Steps

1. **Install Unity 2022.3 LTS** with URP template
2. **Set up Git repository** for version control
3. **Start Week 1** - Unity FPS Microgame
4. **Create project structure** following UNITY_IMPLEMENTATION.md
5. **Begin building!**

Good luck building TACTICAL STRIKE! Remember: the best way to learn is by doing. Start with the fundamentals and build up systematically. You've got this! 🎮🚀
