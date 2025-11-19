# UNITY IMPLEMENTATION: Development Guidelines

## Overview
This document provides Unity-specific implementation guidelines for TACTICAL STRIKE, including recommended packages, code architecture, and best practices for FPS development in Unity.

**Unity Version:** 2022.3 LTS (Long Term Support)  
**Rendering Pipeline:** Universal Render Pipeline (URP)  
**Scripting:** C# (.NET Standard 2.1)  

---

## Unity Project Setup

### Required Unity Packages

**Core Packages:**
```
com.unity.render-pipelines.universal (URP) - v14.0+
com.unity.netcode.gameobjects - v1.5+
com.unity.cinemachine - v2.9+
com.unity.inputsystem - v1.6+
com.unity.postprocessing - v3.2+
com.unity.textmeshpro - v3.0+
```

**Optional Packages:**
```
com.unity.ai.navigation (NavMesh) - v1.1+
com.unity.multiplayer.tools - v1.1+
com.unity.services.analytics - v4.4+
com.unity.services.authentication - v2.6+
com.unity.addressables - v1.21+
```

### Project Settings

**Quality Settings:**
- Target: 60 FPS minimum
- VSync: Off (use frame rate limiter)
- Shadow Quality: High (with distance culling)
- Texture Quality: Full Res
- Anti-Aliasing: MSAA 2x or TAA

**Physics Settings:**
- Fixed Timestep: 0.01667 (60Hz)
- Default Solver Iterations: 6
- Collision Detection: Continuous Dynamic (for bullets)
- Layer Collision Matrix: Optimized

**Input System:**
- Active Input Handling: Input System Package (new)
- Disable legacy input
- Create Action Maps for controls

---

## Project Architecture

### Folder Structure

```
Assets/
├── Art/
│   ├── Characters/
│   │   ├── Operators/
│   │   └── Enemies/
│   ├── Weapons/
│   │   ├── Models/
│   │   ├── Textures/
│   │   └── Animations/
│   ├── Environments/
│   │   ├── Maps/
│   │   └── Props/
│   └── UI/
│       ├── HUD/
│       └── Menus/
├── Audio/
│   ├── SFX/
│   │   ├── Weapons/
│   │   ├── Footsteps/
│   │   └── UI/
│   ├── Music/
│   └── VO/
├── Prefabs/
│   ├── Characters/
│   ├── Weapons/
│   ├── Projectiles/
│   ├── Effects/
│   └── UI/
├── Scenes/
│   ├── MainMenu/
│   ├── Maps/
│   │   ├── MP_Downtown.unity
│   │   ├── MP_Industrial.unity
│   │   └── ...
│   └── Testing/
├── Scripts/
│   ├── Core/
│   │   ├── GameManager.cs
│   │   ├── MatchManager.cs
│   │   └── ScoreManager.cs
│   ├── Player/
│   │   ├── PlayerController.cs
│   │   ├── PlayerHealth.cs
│   │   ├── PlayerInput.cs
│   │   └── PlayerAnimator.cs
│   ├── Weapons/
│   │   ├── WeaponBase.cs
│   │   ├── WeaponController.cs
│   │   ├── RecoilController.cs
│   │   └── BulletBehavior.cs
│   ├── Operators/
│   │   ├── OperatorBase.cs
│   │   ├── OperatorAbility.cs
│   │   └── Individual Operators/
│   ├── Networking/
│   │   └── (See MULTIPLAYER_ARCHITECTURE.md)
│   ├── UI/
│   │   ├── HUDManager.cs
│   │   ├── MenuSystem.cs
│   │   └── LoadoutUI.cs
│   ├── GameModes/
│   │   ├── GameModeBase.cs
│   │   ├── TDM.cs
│   │   ├── Domination.cs
│   │   └── ...
│   └── Utilities/
│       ├── ObjectPool.cs
│       ├── AudioManager.cs
│       └── Helpers.cs
└── Settings/
    ├── InputActions.inputactions
    ├── URPRenderer.asset
    └── QualitySettings.asset
```

---

## Core Systems Implementation

### 1. First-Person Controller

**PlayerController.cs** (Example Structure)
```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerController : MonoBehaviour
{
    [Header("Movement")]
    [SerializeField] private float walkSpeed = 5f;
    [SerializeField] private float sprintSpeed = 7f;
    [SerializeField] private float crouchSpeed = 3f;
    [SerializeField] private float jumpForce = 5f;
    
    [Header("Look")]
    [SerializeField] private float mouseSensitivity = 2f;
    [SerializeField] private float maxLookAngle = 90f;
    
    [Header("References")]
    [SerializeField] private Camera playerCamera;
    [SerializeField] private CharacterController characterController;
    
    private Vector2 moveInput;
    private Vector2 lookInput;
    private float verticalRotation;
    private Vector3 velocity;
    private bool isGrounded;
    private bool isSprinting;
    private bool isCrouching;
    
    private void Update()
    {
        HandleMovement();
        HandleLook();
        ApplyGravity();
    }
    
    private void HandleMovement()
    {
        isGrounded = characterController.isGrounded;
        
        float currentSpeed = isSprinting ? sprintSpeed : 
                           isCrouching ? crouchSpeed : walkSpeed;
        
        Vector3 moveDirection = transform.right * moveInput.x + 
                               transform.forward * moveInput.y;
        
        characterController.Move(moveDirection * currentSpeed * Time.deltaTime);
    }
    
    private void HandleLook()
    {
        // Horizontal rotation (Y-axis)
        transform.Rotate(Vector3.up * lookInput.x * mouseSensitivity);
        
        // Vertical rotation (X-axis) - clamped
        verticalRotation -= lookInput.y * mouseSensitivity;
        verticalRotation = Mathf.Clamp(verticalRotation, -maxLookAngle, maxLookAngle);
        playerCamera.transform.localRotation = Quaternion.Euler(verticalRotation, 0, 0);
    }
    
    private void ApplyGravity()
    {
        if (isGrounded && velocity.y < 0)
            velocity.y = -2f;
        
        velocity.y += Physics.gravity.y * Time.deltaTime;
        characterController.Move(velocity * Time.deltaTime);
    }
    
    // Input System Callbacks
    public void OnMove(InputAction.CallbackContext context)
    {
        moveInput = context.ReadValue<Vector2>();
    }
    
    public void OnLook(InputAction.CallbackContext context)
    {
        lookInput = context.ReadValue<Vector2>();
    }
    
    public void OnJump(InputAction.CallbackContext context)
    {
        if (context.performed && isGrounded)
            velocity.y = jumpForce;
    }
    
    public void OnSprint(InputAction.CallbackContext context)
    {
        isSprinting = context.performed;
    }
}
```

---

### 2. Weapon System

**WeaponBase.cs** (Example Structure)
```csharp
using UnityEngine;

[CreateAssetMenu(fileName = "New Weapon", menuName = "Weapons/Weapon Data")]
public class WeaponData : ScriptableObject
{
    [Header("Weapon Info")]
    public string weaponName;
    public WeaponType weaponType;
    
    [Header("Damage")]
    public int baseDamage = 30;
    public float headshotMultiplier = 1.4f;
    public AnimationCurve damageDropoff; // Damage over distance
    
    [Header("Firing")]
    public FireMode fireMode;
    public float fireRate = 600f; // RPM
    public int magazineSize = 30;
    public float reloadTime = 2.4f;
    
    [Header("Recoil")]
    public float verticalRecoil = 1f;
    public float horizontalRecoil = 0.5f;
    public float recoilRecoverySpeed = 5f;
    
    [Header("Accuracy")]
    public float aimAccuracy = 0.02f; // Spread when ADS
    public float hipAccuracy = 0.1f; // Spread when hipfire
    public float movementAccuracyPenalty = 0.05f;
}

public enum WeaponType { AssaultRifle, SMG, LMG, TacticalRifle, Sniper, Shotgun }
public enum FireMode { SemiAuto, FullAuto, Burst }

public class WeaponController : MonoBehaviour
{
    [SerializeField] private WeaponData weaponData;
    [SerializeField] private Transform muzzlePoint;
    [SerializeField] private ParticleSystem muzzleFlash;
    [SerializeField] private AudioSource audioSource;
    
    private int currentAmmo;
    private float nextFireTime;
    private bool isReloading;
    private bool isAiming;
    
    private void Start()
    {
        currentAmmo = weaponData.magazineSize;
    }
    
    public void Fire()
    {
        if (Time.time < nextFireTime || isReloading || currentAmmo <= 0)
            return;
        
        // Calculate fire rate delay
        float fireInterval = 60f / weaponData.fireRate;
        nextFireTime = Time.time + fireInterval;
        
        // Reduce ammo
        currentAmmo--;
        
        // Perform raycast
        PerformHitscan();
        
        // Visual/Audio feedback
        muzzleFlash.Play();
        audioSource.PlayOneShot(GetRandomFireSound());
        
        // Apply recoil
        ApplyRecoil();
        
        if (currentAmmo <= 0)
            Reload();
    }
    
    private void PerformHitscan()
    {
        // Calculate spread based on stance
        float currentSpread = isAiming ? weaponData.aimAccuracy : weaponData.hipAccuracy;
        
        // Add random spread
        Vector3 spread = new Vector3(
            Random.Range(-currentSpread, currentSpread),
            Random.Range(-currentSpread, currentSpread),
            0
        );
        
        Vector3 direction = muzzlePoint.forward + muzzlePoint.TransformDirection(spread);
        
        // Perform raycast
        if (Physics.Raycast(muzzlePoint.position, direction, out RaycastHit hit, 1000f))
        {
            // Check if hit player
            if (hit.collider.TryGetComponent<PlayerHealth>(out var health))
            {
                // Calculate damage based on distance
                float distance = Vector3.Distance(muzzlePoint.position, hit.point);
                int damage = Mathf.RoundToInt(weaponData.baseDamage * 
                                            weaponData.damageDropoff.Evaluate(distance));
                
                // Apply headshot multiplier if applicable
                if (hit.collider.CompareTag("Head"))
                    damage = Mathf.RoundToInt(damage * weaponData.headshotMultiplier);
                
                // Deal damage (server-side in multiplayer)
                health.TakeDamage(damage);
            }
            
            // Spawn bullet impact effect
            SpawnImpactEffect(hit.point, hit.normal);
        }
    }
    
    private void ApplyRecoil()
    {
        // Implement recoil system
        // This would interact with camera/weapon sway
    }
    
    public void Reload()
    {
        if (isReloading) return;
        
        StartCoroutine(ReloadCoroutine());
    }
    
    private System.Collections.IEnumerator ReloadCoroutine()
    {
        isReloading = true;
        
        // Play reload animation
        // Play reload sound
        
        yield return new WaitForSeconds(weaponData.reloadTime);
        
        currentAmmo = weaponData.magazineSize;
        isReloading = false;
    }
    
    private AudioClip GetRandomFireSound()
    {
        // Return random fire sound variant
        return null;
    }
    
    private void SpawnImpactEffect(Vector3 position, Vector3 normal)
    {
        // Spawn bullet impact particle effect
    }
}
```

---

### 3. Operator System

**OperatorBase.cs** (Example Structure)
```csharp
using UnityEngine;

[CreateAssetMenu(fileName = "New Operator", menuName = "Operators/Operator Data")]
public class OperatorData : ScriptableObject
{
    public string operatorName;
    public OperatorRole role;
    public GameObject operatorPrefab;
    
    [Header("Abilities")]
    public AbilityData passiveAbility;
    public AbilityData activeAbility;
    public AbilityData ultimateAbility;
    
    [Header("Stats")]
    public float healthModifier = 1f;
    public float speedModifier = 1f;
}

public enum OperatorRole { Assault, Recon, Support, Defense }

public abstract class AbilityBase : MonoBehaviour
{
    [SerializeField] protected OperatorData operatorData;
    [SerializeField] protected float cooldown;
    protected float lastUsedTime;
    
    public bool IsReady => Time.time >= lastUsedTime + cooldown;
    
    public abstract void Activate();
    
    protected void StartCooldown()
    {
        lastUsedTime = Time.time;
    }
}

// Example: Striker's Flashbang Volley
public class FlashbangVolley : AbilityBase
{
    [SerializeField] private GameObject flashbangPrefab;
    [SerializeField] private int flashbangCount = 3;
    [SerializeField] private float throwInterval = 0.3f;
    
    public override void Activate()
    {
        if (!IsReady) return;
        
        StartCoroutine(ThrowFlashbangs());
        StartCooldown();
    }
    
    private System.Collections.IEnumerator ThrowFlashbangs()
    {
        for (int i = 0; i < flashbangCount; i++)
        {
            // Calculate throw angle variation
            Vector3 throwDirection = transform.forward;
            throwDirection = Quaternion.Euler(0, -15 + (i * 15), 0) * throwDirection;
            
            // Instantiate flashbang
            GameObject flashbang = Instantiate(flashbangPrefab, 
                                             transform.position + transform.forward, 
                                             Quaternion.identity);
            
            // Apply velocity
            if (flashbang.TryGetComponent<Rigidbody>(out var rb))
                rb.velocity = throwDirection * 15f + Vector3.up * 5f;
            
            yield return new WaitForSeconds(throwInterval);
        }
    }
}
```

---

### 4. Game Mode System

**GameModeBase.cs** (Example Structure)
```csharp
using UnityEngine;
using System.Collections.Generic;

public abstract class GameModeBase : MonoBehaviour
{
    [Header("Match Settings")]
    [SerializeField] protected float matchDuration = 600f; // 10 minutes
    [SerializeField] protected int scoreLimit = 75;
    
    protected float matchTimer;
    protected bool matchActive;
    protected Dictionary<int, int> teamScores = new Dictionary<int, int>();
    
    public virtual void StartMatch()
    {
        matchActive = true;
        matchTimer = matchDuration;
        InitializeTeamScores();
        SpawnPlayers();
    }
    
    public virtual void EndMatch()
    {
        matchActive = false;
        DetermineWinner();
        ShowEndScreen();
    }
    
    protected virtual void Update()
    {
        if (!matchActive) return;
        
        matchTimer -= Time.deltaTime;
        
        if (matchTimer <= 0 || CheckWinCondition())
            EndMatch();
    }
    
    public abstract void OnPlayerElimination(int killerTeam, int victimTeam);
    public abstract void OnObjectiveCapture(int team, string objectiveID);
    protected abstract bool CheckWinCondition();
    protected abstract void InitializeTeamScores();
    protected abstract void DetermineWinner();
    protected abstract void SpawnPlayers();
    protected abstract void ShowEndScreen();
}

// Example: Team Deathmatch
public class TeamDeathmatch : GameModeBase
{
    public override void OnPlayerElimination(int killerTeam, int victimTeam)
    {
        if (teamScores.ContainsKey(killerTeam))
            teamScores[killerTeam]++;
        
        // Update scoreboard UI
    }
    
    public override void OnObjectiveCapture(int team, string objectiveID)
    {
        // Not used in TDM
    }
    
    protected override bool CheckWinCondition()
    {
        foreach (var score in teamScores.Values)
        {
            if (score >= scoreLimit)
                return true;
        }
        return false;
    }
    
    protected override void InitializeTeamScores()
    {
        teamScores[0] = 0; // Team Red
        teamScores[1] = 0; // Team Blue
    }
    
    protected override void DetermineWinner()
    {
        // Find team with highest score
        int winningTeam = 0;
        int highestScore = 0;
        
        foreach (var kvp in teamScores)
        {
            if (kvp.Value > highestScore)
            {
                highestScore = kvp.Value;
                winningTeam = kvp.Key;
            }
        }
        
        Debug.Log($"Team {winningTeam} wins with {highestScore} eliminations!");
    }
    
    protected override void SpawnPlayers()
    {
        // Implement spawn logic
    }
    
    protected override void ShowEndScreen()
    {
        // Show match results UI
    }
}
```

---

## Performance Optimization

### Object Pooling

```csharp
public class ObjectPool : MonoBehaviour
{
    [System.Serializable]
    public class Pool
    {
        public string tag;
        public GameObject prefab;
        public int size;
    }
    
    public List<Pool> pools;
    private Dictionary<string, Queue<GameObject>> poolDictionary;
    
    private void Start()
    {
        poolDictionary = new Dictionary<string, Queue<GameObject>>();
        
        foreach (Pool pool in pools)
        {
            Queue<GameObject> objectPool = new Queue<GameObject>();
            
            for (int i = 0; i < pool.size; i++)
            {
                GameObject obj = Instantiate(pool.prefab);
                obj.SetActive(false);
                objectPool.Enqueue(obj);
            }
            
            poolDictionary.Add(pool.tag, objectPool);
        }
    }
    
    public GameObject SpawnFromPool(string tag, Vector3 position, Quaternion rotation)
    {
        if (!poolDictionary.ContainsKey(tag))
            return null;
        
        GameObject objectToSpawn = poolDictionary[tag].Dequeue();
        
        objectToSpawn.SetActive(true);
        objectToSpawn.transform.position = position;
        objectToSpawn.transform.rotation = rotation;
        
        poolDictionary[tag].Enqueue(objectToSpawn);
        
        return objectToSpawn;
    }
}
```

---

### Level of Detail (LOD)

```csharp
// Setup LOD Groups for character models
public void SetupLODs(GameObject characterModel)
{
    LODGroup lodGroup = characterModel.AddComponent<LODGroup>();
    
    LOD[] lods = new LOD[3];
    
    // High quality (0-50m)
    Renderer[] highRenderers = GetRenderersForLOD(characterModel, 0);
    lods[0] = new LOD(0.5f, highRenderers);
    
    // Medium quality (50-100m)
    Renderer[] mediumRenderers = GetRenderersForLOD(characterModel, 1);
    lods[1] = new LOD(0.25f, mediumRenderers);
    
    // Low quality (100m+)
    Renderer[] lowRenderers = GetRenderersForLOD(characterModel, 2);
    lods[2] = new LOD(0.01f, lowRenderers);
    
    lodGroup.SetLODs(lods);
    lodGroup.RecalculateBounds();
}
```

---

## Testing & Debugging

### Debug Tools

```csharp
public class DebugManager : MonoBehaviour
{
    [SerializeField] private bool showFPS = true;
    [SerializeField] private bool showNetworkStats = true;
    [SerializeField] private bool godMode = false;
    
    private void OnGUI()
    {
        if (showFPS)
            DisplayFPS();
        
        if (showNetworkStats)
            DisplayNetworkStats();
    }
    
    private void DisplayFPS()
    {
        float fps = 1f / Time.deltaTime;
        GUI.Label(new Rect(10, 10, 200, 20), $"FPS: {fps:F1}");
    }
    
    private void DisplayNetworkStats()
    {
        // Display ping, packet loss, etc.
    }
}
```

---

## Build Configuration

### Build Settings

**Development Build:**
- Enable Script Debugging
- Enable Development Build
- Autoconnect Profiler
- Deep Profiling Support

**Release Build:**
- Disable Development Build
- Code Stripping: High
- Managed Stripping Level: High
- IL2CPP (faster runtime)
- Compression: LZ4 (faster loading)

---

**Document Version:** 1.0  
**Last Updated:** November 19, 2025
