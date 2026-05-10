# Level 1 Implementation Guide (UE5)

This repository now contains a starter Unreal project scaffold and a production plan for **Level 1** of an FPS/RPG hybrid.

## Important note on scope source
The linked Google Doc title is visible, but full body content could not be extracted in this environment (Google Docs requires JS/auth for full rendering). This plan is therefore a practical Level 1 baseline for immediate Unreal implementation.

## Level 1: "The Breach District"

### Core player loop (15-25 min)
1. Spawn at safehouse.
2. Loot and brief dialogue with fixer NPC.
3. Push through alley combat lane.
4. Disable jammer objective.
5. Mini-boss encounter at checkpoint.
6. Extract to metro gate.

### Level zones
- **Zone A - Safehouse (Tutorial Hub)**
  - Weapon pickup, medkit tutorial, interaction prompt.
- **Zone B - Market Alleys (Combat Lane 1)**
  - Cover objects, two flank routes, enemy patrols.
- **Zone C - Substation (Objective Space)**
  - Hold-to-interact objective with wave defense.
- **Zone D - Checkpoint (Boss Space)**
  - Armored elite + 3 support enemies.
- **Zone E - Metro Exit (Extraction)**
  - Reward chest + mission complete trigger.

### UE5 blockout steps
1. Create map: `Content/Maps/Level1`.
2. Use BSP/Modeling mode to block each zone.
3. Add `PlayerStart` in Safehouse.
4. Add `NavMeshBoundsVolume` covering combat zones.
5. Add enemy spawn points (`TargetPoint` actors).
6. Add `BoxTrigger` actors for mission stage progression.
7. Create `BP_ObjectiveTerminal` with 5s interaction hold.
8. Create `BP_ExtractionTrigger` to end mission.

### Recommended Blueprint classes
- `BP_GameMode_Level1`: mission state machine.
- `BP_MissionManager`: objective updates/UI events.
- `BP_EnemySpawner`: wave and patrol spawn logic.
- `BP_LootCrate`: randomized loot table by rarity.
- `BP_CheckpointBoss`: elite AI with armor phase.

### Data tables to create
- `DT_EnemyWaves_Level1`
- `DT_Loot_Level1`
- `DT_ObjectiveRewards`

### Success criteria (vertical slice)
- Level is completable from spawn to extraction.
- 2+ combat encounters and 1 defend objective function correctly.
- Boss encounter has at least one distinct behavior phase.
- Mission rewards grant XP + currency.

## Next actions in Unreal Editor
- Open `.uproject` in UE5.
- Generate project files if prompted.
- Create `Level1.umap` under `Content/Maps`.
- Build the blockout using above zone plan.
