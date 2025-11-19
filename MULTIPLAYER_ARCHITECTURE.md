# MULTIPLAYER ARCHITECTURE: Networking & Systems Design

## Overview
TACTICAL STRIKE uses a client-server architecture with dedicated servers for optimal gameplay experience, anti-cheat capabilities, and fair gameplay. This document outlines the technical architecture for multiplayer functionality.

**Architecture Type:** Client-Server (Authoritative Server)  
**Networking Solution:** Unity Netcode for GameObjects + Custom Layer  
**Target Tick Rate:** 60Hz  
**Max CCU Target:** 100,000+ concurrent users  

---

## Network Architecture

### Client-Server Model

**Server Authority:**
- All gameplay logic runs on server
- Server validates all client actions
- Server is source of truth
- Prevents client-side cheating

**Client Responsibilities:**
- Input capture and transmission
- Prediction and interpolation
- Rendering and audio
- UI and HUD
- Local effects

**Server Responsibilities:**
- Player state management
- Physics simulation
- Hit detection
- Game state synchronization
- Anti-cheat validation
- Scorestreak activation
- AI enemies (Survival mode)

---

## Network Topology

### Dedicated Server Infrastructure

**Server Regions:**
- North America East
- North America West
- Europe West
- Europe East
- Asia Pacific
- South America
- Middle East
- Auto-select based on latency

**Server Specifications:**
- CPU: 8+ cores recommended
- RAM: 16GB minimum
- Network: 1Gbps
- OS: Linux (Ubuntu Server)

**Matchmaking Servers:**
- Separate from game servers
- Handle player queues
- Skill-based matching
- Party formation
- Region selection

**Authentication Servers:**
- Player login/registration
- Session management
- Anti-cheat integration
- Account data

---

## Core Networking Systems

### 1. Player Connection Flow

**Connection Sequence:**
```
1. Client launches game
2. Authenticate with auth server
3. Request matchmaking
4. Matchmaker assigns to game server
5. Client connects to dedicated server
6. Server validates authentication token
7. Client loads map
8. Client sends "ready" signal
9. Server spawns player
10. Game begins
```

**Disconnection Handling:**
- Timeout: 10 seconds
- Reconnect window: 60 seconds
- Rejoin match if disconnected
- AI takeover in competitive modes (optional)

---

### 2. State Synchronization

**Network Variables:**
- Player position/rotation
- Player health/armor
- Weapon state (ammo, attachments)
- Operator ability cooldowns
- Objective states
- Scorestreak availability

**Synchronization Methods:**

**High Frequency (60Hz):**
- Player transforms
- Velocity vectors
- Animation states

**Medium Frequency (20Hz):**
- Health/armor values
- Ammo counts
- Ability cooldowns

**Low Frequency (5Hz):**
- Scorestreak counts
- Scoreboard updates
- Team stats

**Event-Based:**
- Eliminations
- Objective captures
- Scorestreak activations
- Ability usage

---

### 3. Client-Side Prediction

**Prediction System:**
- Predict own movement locally
- Predict own shooting/actions
- Server validates and corrects
- Reconciliation when mismatch

**Benefits:**
- Instant feedback (responsive controls)
- Smooth gameplay even with latency
- Reduced perceived lag

**Reconciliation:**
```csharp
// Simplified prediction reconciliation
if (serverPosition != predictedPosition)
{
    float distance = Vector3.Distance(serverPosition, predictedPosition);
    
    if (distance > TELEPORT_THRESHOLD)
        transform.position = serverPosition; // Snap
    else
        transform.position = Vector3.Lerp(predictedPosition, serverPosition, CORRECTION_SPEED);
}
```

---

### 4. Lag Compensation

**Server-Side Rewind:**
- Server stores player positions historically
- When client shoots, server rewinds to client's view
- Hit detection uses rewound positions
- Validates hit at client's timestamp

**Implementation:**
```
Client shoots at T=100ms (their time)
Server receives at T=150ms (50ms latency)
Server rewinds world state to T=100ms
Performs hit detection
Applies damage if valid
```

**Benefits:**
- Shooters favored (good for responsiveness)
- Compensates for latency
- Fair hit registration

**Trade-offs:**
- Can result in "shot around corner"
- Requires careful tuning
- Anti-cheat must validate

---

### 5. Interpolation

**Other Player Movement:**
- Smooth between received updates
- Buffer incoming positions
- Interpolate between buffered states
- Slightly delayed but smooth

**Interpolation Delay:**
- Standard: 2 network updates (33ms @ 60Hz)
- Provides buffer for jitter
- Smooth visual experience

---

## Game Mode Specific Architecture

### Multiplayer (6v6, 5v5)

**Server Simulation:**
- 12-player physics simulation
- Hit detection for all players
- Scorestreak AI (UAV, helicopters, etc.)
- Objective logic
- Spawn system

**Network Load:**
- ~30KB/s per player (upload)
- ~15KB/s per player (download)
- Total: ~360KB/s up, ~180KB/s down (12 players)

---

### Battle Royale (100 players)

**Scalability Challenges:**
- 100 simultaneous connections
- Large map streaming
- Loot synchronization
- Vehicle physics

**Optimization Strategies:**

**Area-of-Interest (AOI):**
- Only sync nearby players
- Distance-based priority
- Culling distant entities
- Load balancing

**Network Relevancy:**
```
Within 50m: Full sync (60Hz)
50-100m: Reduced sync (20Hz)
100-200m: Minimal sync (5Hz)
200m+: No sync (not visible)
```

**Spatial Partitioning:**
- Divide map into grid cells
- Players only receive updates from nearby cells
- Dynamic cell size based on player density

---

### Survival (4 players co-op)

**Host-Server Hybrid:**
- One player acts as host
- Host has server authority
- Other 3 clients connect to host
- Alternative: Dedicated server for ranked

**AI Synchronization:**
- Host controls all AI
- AI state synced to clients
- Clients predict AI movement
- Host corrections applied

**Network Load:**
- Lower than competitive (4 players)
- Higher AI traffic
- Manageable for peer-to-peer

---

## Security & Anti-Cheat

### Server-Side Validation

**Validate All Actions:**
- Movement speed checks
- Teleport detection
- Fire rate validation
- Damage calculation
- Ammo consumption
- Ability cooldown enforcement

**Example Validation:**
```csharp
// Server-side fire rate validation
public bool ValidateShot(Player player, Weapon weapon)
{
    float timeSinceLastShot = Time.time - player.LastShotTime;
    float minFireInterval = 60f / weapon.FireRate;
    
    if (timeSinceLastShot < minFireInterval * 0.9f) // 10% tolerance
    {
        LogSuspiciousActivity(player, "Fire rate too high");
        return false;
    }
    
    return true;
}
```

### Anti-Cheat Integration

**Client-Side Detection:**
- Memory scanning protection
- Process monitoring
- Integrity checks
- Heuristic analysis

**Server-Side Detection:**
- Statistical analysis (impossible stats)
- Behavioral patterns (aimbot detection)
- Movement analysis (teleport, speed hacks)
- Consistency checks

**Third-Party Integration:**
- Easy Anti-Cheat or BattlEye
- Kernel-level protection
- Regular signature updates
- Ban enforcement

---

## Matchmaking System

### Skill-Based Matchmaking (SBMM)

**Skill Rating:**
- Win rate
- KDA ratio
- Score per minute
- Objective play
- Recent performance (weighted)

**Matchmaking Algorithm:**
```
1. Determine player skill rating (MMR)
2. Find players within MMR range (±150 MMR initially)
3. Expand search range every 10 seconds
4. Prioritize connection quality
5. Balance teams by total MMR
6. Consider party sizes
7. Create match when 12 players found
8. Assign server based on average location
```

**Team Balancing:**
- Distribute skill evenly
- Account for party play
- Role diversity (if applicable)
- Fair matches (45-55% win rate target)

---

### Ranked Matchmaking

**Stricter Rules:**
- Narrow MMR range (±50)
- Longer queue times acceptable
- Region-locked (no cross-region)
- Solo/Duo/Squad queues separate
- Leaver penalties enforced

---

### Quick Play Matchmaking

**Relaxed Rules:**
- Wider MMR range (±300)
- Fast queue times priority
- Join-in-progress allowed
- Cross-region if needed
- Casual experience

---

## Performance Optimization

### Network Optimization

**Compression:**
- Quantize floating-point values
- Delta compression (send only changes)
- Bit packing for booleans
- String table for common messages

**Bandwidth Reduction:**
```csharp
// Example: Quantize position to reduce precision
public Vector3 QuantizePosition(Vector3 position, float precision = 0.01f)
{
    return new Vector3(
        Mathf.Round(position.x / precision) * precision,
        Mathf.Round(position.y / precision) * precision,
        Mathf.Round(position.z / precision) * precision
    );
}
```

**Update Prioritization:**
- High priority: Local player, nearby enemies
- Medium priority: Distant visible players
- Low priority: Out of view players

---

### Server Optimization

**Multithreading:**
- Physics on separate thread
- Network I/O on separate thread
- AI pathfinding threaded
- Main gameplay on main thread

**Object Pooling:**
- Bullet pooling
- Effect pooling
- Network message pooling
- Reduce garbage collection

**Spatial Partitioning:**
- Quadtree or octree for player positions
- Fast proximity queries
- Collision detection optimization

---

## Data Persistence

### Player Data Storage

**Cloud Save:**
- Player profile
- Loadout configurations
- Progression data
- Cosmetics owned
- Statistics

**Database:**
- SQL or NoSQL (MongoDB)
- Fast read/write
- Redundancy and backups
- Encryption at rest

**Sync Frequency:**
- After every match
- On major progression events
- Periodic auto-save (every 5 min)

---

### Match Statistics

**Recorded Data:**
- Kill/death/assist per match
- Damage dealt/taken
- Accuracy stats
- Objective interactions
- Time played
- Scorestreaks used

**Storage:**
- Recent matches: Full detail
- Historical: Aggregated stats
- Replay data: Optional (high storage cost)

---

## Scalability Considerations

### Horizontal Scaling

**Game Servers:**
- Spin up instances based on demand
- Auto-scaling rules
- Containerization (Docker/Kubernetes)
- Load balancing

**Matchmaking:**
- Distributed matchmaking queues
- Regional queues
- Queue sharding

**Databases:**
- Sharding by player ID
- Read replicas
- Caching layer (Redis)

---

### Monitoring & Analytics

**Real-Time Monitoring:**
- Server health metrics
- Player count per region
- Average queue times
- Match completion rates
- Server tick rate performance

**Dashboards:**
- Grafana or similar
- Alert systems
- Performance graphs
- Player behavior analytics

---

## Unity Implementation Overview

### Networking Frameworks

**Primary: Unity Netcode for GameObjects**
- Official Unity solution
- Good performance
- Built-in features
- Good documentation

**Alternative: Mirror Networking**
- Open source
- Mature and stable
- Large community
- Easier to customize

**Custom Layer:**
- Wrapper around chosen framework
- Game-specific optimizations
- Anti-cheat hooks
- Custom serialization

---

### Project Structure

```
Assets/
├── Scripts/
│   ├── Networking/
│   │   ├── Core/
│   │   │   ├── NetworkManager.cs
│   │   │   ├── ServerManager.cs
│   │   │   └── ClientManager.cs
│   │   ├── Player/
│   │   │   ├── PlayerNetworkController.cs
│   │   │   ├── PlayerStateSync.cs
│   │   │   └── PlayerInput.cs
│   │   ├── Weapons/
│   │   │   ├── WeaponNetworkSync.cs
│   │   │   └── HitDetection.cs
│   │   ├── Objectives/
│   │   │   └── ObjectiveNetworkSync.cs
│   │   └── AntiCheat/
│   │       ├── ServerValidator.cs
│   │       └── CheatDetection.cs
│   ├── Gameplay/
│   ├── UI/
│   └── Utilities/
└── Prefabs/
    └── Network/
        ├── NetworkPlayer.prefab
        ├── NetworkWeapon.prefab
        └── NetworkObjective.prefab
```

---

## Testing Strategy

### Network Testing

**Simulated Conditions:**
- Latency simulation (0-200ms)
- Packet loss simulation (0-5%)
- Jitter simulation
- Bandwidth throttling

**Test Scenarios:**
- High player count stress test
- Worst-case latency scenarios
- Mass disconnect/reconnect
- Region transitions

---

### Load Testing

**Metrics:**
- Max concurrent players per server
- Matchmaking queue performance
- Database query performance
- Server tick rate stability

**Tools:**
- Unity Performance Testing Extension
- Custom bot clients
- Load testing frameworks

---

**Document Version:** 1.0  
**Last Updated:** November 19, 2025
