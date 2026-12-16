# fluxPrimeCrowds

**Version:** `0.3.2` (Experimental) | **Engine:** Unreal Engine `5.6` | **Type:** Code-Only Domain Plugin (`CanContainContent: false`)

`fluxPrimeCrowds` is the crowd simulation domain add-on for the **[fluxPrime](https://github.com/<your-github-username>/fluxPrime)** framework. Built on `fluxPrime`'s tag-addressed Structure-of-Arrays (SoA) storage, Vertex Animation Textures (VAT), and instanced static mesh rendering, it provides complete runtime systems for large-scale enemy/crowd AI—including pooled spawning, threat-based target selection, macro-registered state machines, melee and batched Niagara projectile abilities, animation-driven notifies, swap-and-pop compaction, and multiplayer snapshot replication.

> **Sample Project:** Because `fluxPrimeCrowds` is strictly code-only (`CanContainContent: false`), example 3D meshes, baked VAT textures, configured Data Assets, and playable test levels are maintained separately in **[FluxPrimeImp](https://github.com/<your-github-username>/FluxPrimeImp)**.

---

## Architecture & Module Dependencies

`fluxPrimeCrowds` compiles as a standalone runtime plugin layered cleanly on top of the core `fluxPrime` plugin without depending on `fluxPrimeEditor`:

```text
Host Game Module
   ├──▶ fluxPrimeCrowds (Runtime: Crowd Manager, Spawner, Targeting, States, Abilities, Notifies)
   │       └──▶ fluxPrime (Core Runtime: SoA Store, Navigation, Boids, VAT Animation, Render, Net)
   └──▶ fluxPrime
```

### Plugin Prerequisites
* **Core Plugin:** `fluxPrime` (must be installed and enabled in `Plugins/fluxPrime/`)
* **Built-in UE 5.6 Plugins:** `AnimToTexture`, `Niagara`, `StructUtils`

---

## Key Features & Shipped Systems

### Runtime Host & Subsystems
* **`AFluxPrimeCrowdsController` & `UFluxPrimeCrowdsManager`:** Validates archetype catalogs, asynchronously streams `UStaticMesh` and `UFluxPrimeAnimationData` assets, creates one `NoCollision` `UInstancedStaticMeshComponent` (6 custom data floats) per archetype, and executes authored modules each tick.
* **`UFluxPrimeCrowdsWorldSubsystem`:** Gameplay entry point for dispatching typed `FInstancedStruct` commands (`FFluxPrimeCrowdsSpawnPayload`, `FFluxPrimeCrowdsShootRayPayload`, `FFluxPrimeCrowdsUpdatePriorityActionPayload`) and reading per-player kill statistics (`GetPlayerKillsData`).
* **`UFluxPrimeCrowdsTargetManager`:** Player-side component that replicates priority/threat updates (`UpdatePriorityTarget`) to the server via reliable RPCs.

### Modular Simulation Pipeline
* **Modules (`Public/Modules/`):**
  * `FFluxPrimeCrowdsDataModule` — Allocates per-archetype SoA columns and pre-pools ISMC instances.
  * `FFluxPrimeCrowdsSystemsModule` — Filters systems by network authority (`Server` / `Client`), binds ISMC presentation relocators for compaction, and validates `EFluxPrimeOrderClass` execution order.
  * `FFluxPrimeCrowdsSpawnerModule` — O(1) pool activation (`SpawnCrowd` / `SpawnNetCrowd`) with deterministic row-reuse resets so recycled agents never inherit stale velocity, damage, or interpolation state.
* **Targeting (`FFluxPrimeCrowdsTargetSystem`):** Cadence-throttled target evaluation combining target priority, attacker load penalties, stickiness, `MaxAttackersPerTarget` capping (with fallback selection), and deterministic per-agent circle offsets.
* **State Machine (`FFluxPrimeCrowdsStateMachineSystem` & `FFluxPrimeCrowdsStateTransition`):**
  * *Built-in States:* `FFluxPrimeCrowdsIdleState`, `FFluxPrimeCrowdsWalkState`, `FFluxPrimeCrowdsAbilityState`, `FFluxPrimeCrowdsDeadState`.
  * *Built-in Transitions:* `FFluxPrimeCrowdsDistanceTransition`, `FFluxPrimeCrowdsDeadTransition`.
* **Animation Notifies (`FFluxPrimeCrowdsAnimationNotifySystem`):** Frame-accurate VAT notify dispatch supporting `FFluxPrimeCrowdsNotifyAbility`, `FFluxPrimeCrowdsNotifyDead`, `FFluxPrimeCrowdsNotifySpawnSFX`, and `FFluxPrimeCrowdsNotifySpawnVFX`.
* **Abilities (`FFluxPrimeCrowdsAbilitySystem`):** Supports sphere-sweep melee attacks (`FFluxPrimeCrowdsMeleeAbility`) and batched Niagara Data Channel projectiles (`FFluxPrimeCrowdsProjectileAbility` + `UFluxPrimeCrowdsProjectileBatchSubsystem`).
* **Multiplayer & Compaction:** `FFluxPrimeCrowdsSnapshotSystem` broadcasts cadence- and LOD-culled state snapshots, while `FFluxPrimeCrowdsCompactSystem` performs swap-and-pop pool compaction alongside ISMC custom-data relocation.

---

## Installation

### 1. Add as Git Submodules
From the root of your Unreal Engine 5.6 C++ project, install both `fluxPrime` and `fluxPrimeCrowds` under `Plugins/`:

```bash
git submodule add [https://github.com/](https://github.com/)<your-github-username>/fluxPrime.git Plugins/fluxPrime
git submodule add [https://github.com/](https://github.com/)<your-github-username>/fluxPrimeCrowds.git Plugins/fluxPrimeCrowds
git submodule update --init --recursive
```

### 2. Enable Plugins in `.uproject`
Ensure `fluxPrime`, `fluxPrimeCrowds`, and their required engine plugins are enabled in your `<ProjectName>.uproject`:

```json
"Plugins": [
	{ "Name": "fluxPrime", "Enabled": true },
	{ "Name": "fluxPrimeCrowds", "Enabled": true },
	{ "Name": "AnimToTexture", "Enabled": true },
	{ "Name": "Niagara", "Enabled": true },
	{ "Name": "StructUtils", "Enabled": true }
]
```

### 3. Add Module Dependencies in `.Build.cs`
In your game module's `<ProjectName>.Build.cs`, add `"fluxPrime"` and `"fluxPrimeCrowds"`:

```csharp
PublicDependencyModuleNames.AddRange(new string[]
{
	"Core",
	"CoreUObject",
	"Engine",
	"GameplayTags",
	"StructUtils",
	"Niagara",
	"fluxPrime",
	"fluxPrimeCrowds"
});
```

Regenerate project files and compile your `Editor` target.

---

## Quick Start

1. **Author Configuration Data Assets** (via Content Browser or the **fluxPrime Workbench** in Unreal Editor):
   * **`UFluxPrimeDataStoreConfiguration`:** Define the tag-to-struct SoA columns required by your systems (`Location`, `Rotation`, `Velocity`, `Health`, `State`, `TargetId`, etc.).
   * **`UFluxPrimeModuleConfiguration`:** Add `FFluxPrimeCrowdsDataModule`, `FFluxPrimeCrowdsSystemsModule`, and `FFluxPrimeCrowdsSpawnerModule`.
   * **`UFluxPrimeSystemsConfiguration`:** Add and order your simulation fragments (`Navigation`, `Boids`, `Health`, `StateMachine`, `Target`, `Movement`, `Animation`, `Notify`, `Ability`, `Snapshot`, `Compact`, `Interpolation`, `Render`).
   * **`UFluxPrimeStateConfiguration` & `UFluxPrimeCrowdsIdentity`:** Define state/transition graphs per archetype and assign a baked `StaticMesh`, `UFluxPrimeAnimationData` (VAT), health, speed, damage, and pool size.
   * **`UFluxPrimeEntityCatalogConfiguration`:** Register your `UFluxPrimeCrowdsIdentity` assets.
2. **Place Controller in Level:**
   * Add an `AFluxPrimeCrowdsController` (or a Blueprint subclass) to your level and assign your `ModuleConfiguration`, `SystemsConfiguration`, `EntityCatalogConfiguration`, and optional `DebugConfiguration` on its `CrowdsManager` component.
   * Ensure a valid `NavMeshBoundsVolume` covers the playable area if using `FFluxPrimeNavigationSystem`.
3. **Spawn Crowds at Runtime:**
   * On the server/authority, retrieve `UFluxPrimeCrowdsWorldSubsystem` and call `RequestAction` with an `FInstancedStruct` wrapping `FFluxPrimeCrowdsSpawnPayload` (specifying target archetype `FName`, spawn count, and bounding box).

---

## Extending in C++

### Custom Crowd States & Transitions
Register custom states and transitions into `fluxPrime`'s domain-scoped state machine registry so they appear automatically in the editor State Graph and execute with zero per-entity virtual overhead:

```cpp
// MyCustomCrowdStates.h
#include "Framework/Systems/StateMachine/FluxPrimeBaseState.h"
#include "Framework/Systems/StateMachine/FluxPrimeStateMachineRegistry.h"
#include "MyCustomCrowdStates.generated.h"

USTRUCT()
struct FMyCustomEnrageState : public FFluxPrimeBaseState
{
	GENERATED_BODY()

	UPROPERTY(EditAnywhere, Category = "Crowd")
	float SpeedMultiplier = 1.5f;

	void ExecuteState(const FFluxPrimeStateExecutionContext& Context) const;
};

FLUXPRIME_REGISTER_STATE(Crowds, FMyCustomEnrageState);
```

### Custom Abilities & Animation Notifies
* **Abilities:** Derive a `USTRUCT()` from `FFluxPrimeBaseAbility` and assign it to your `UFluxPrimeCrowdsIdentity::AbilityIdentity` and `FFluxPrimeCrowdsAbilitySystem`.
* **Notifies:** Derive a `USTRUCT()` from `FFluxPrimeNotifyBase`, bind it to a `GameplayTag` matching a notify track in `UFluxPrimeAnimationData`, and add it to `FFluxPrimeCrowdsAnimationNotifySystem`.

---

## Debugging & Console Commands

When a `UFluxPrimeDebugConfiguration` asset is assigned to `AFluxPrimeCrowdsController` (non-Shipping builds), use the following console commands at runtime:

| Command | Description |
| :--- | :--- |
| `Flux.Debug.Crowds 1` / `0` | Toggle the read-only debug observer pass on or off (`Flux.Debug.Enable` also supported). |
| `Flux.Debug.List` | Print all registered debug observers and their indices to the output log. |
| `Flux.Debug.Set <index> <0\|1>` | Enable or disable an individual debug observer at runtime. |

---

## Current Scope & Constraints

* **Experimental Status (`0.3.1`):** Public APIs and configuration layouts are actively evolving toward `1.0`.
* **Hard Numeric Limits:**
  * Maximum **128** archetypes per manager (`int8` archetype indexing).
  * Maximum **32,767** pooled entities per archetype (`int16::Max`).
  * Maximum **128** unique registered states globally (`FluxPrimeMaxGlobalStateCount`).
* **Asset Migration Compatibility:** Class and struct redirects from the pre-split monolithic `fluxPrime` module are maintained in `Config/DefaultfluxPrimeCrowds.ini` so existing `.uasset` configurations load without data loss.