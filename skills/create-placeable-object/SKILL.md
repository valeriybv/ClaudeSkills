---
name: create-placeable-object
description: Use when adding a new placeable/buildable object (furniture, decor, station, appliance) to School Simulator v4 from isometric sprites — creating its prefab, ObjectData config and build-palette button — or when a placed object's footprint/rotation/orientation does not match its sprite. Keywords: ObjectData, prefab, spriteSelector, footprint, objectArea, usageSlots, Sit slot, NPC interaction, palette button, Object5, buildable furniture, placeable.
---

# Create a Placeable Object (School Simulator v4)

## Overview
A buildable object = a **prefab** (furniture template) + an **ObjectData** ScriptableObject (footprint + slots config) + a **palette button** that activates the BuilderTool. Build the prefab+asset with a **code generator** (mirror `DeskPrefabGenerator`), not by hand. **Interactive** objects (chairs, tables, toilets) fill `usageSlots` so NPCs can use them (see **Usage slots**); pure-decor objects leave them empty. A chair/table without a slot is a bug — decide deliberately, don't default to empty.

**REQUIRED BACKGROUND:** read `docs/claude/school/building-service.md` and `docs/claude/engine/interactions.md` first (project rule: read module docs before working).

## Canonical example — clone & adapt these
`Desk2x1` is the reference implementation:
- Generator: `Assets/Scripts/SchoolSimulator/Core/BUILDING SERVICE/Editor/DeskPrefabGenerator.cs`
- Integrity test: `Assets/Scripts/Headless/Tests/DeskPrefabIntegrityTests.cs`
- Button: `Core/UI SERVICE/Buttons/Desk.cs` + `ButtonListeners/DeskBuilderListener.cs` + `OnDeskClick` in `ButtonController.cs` / `IButtonController`

`ChairDecor` is the reference for a **slotted, 1×1** object (one `Sit` slot):
- Generator: `Assets/Scripts/SchoolSimulator/Core/BUILDING SERVICE/Editor/ChairDecorPrefabGenerator.cs`
- Test: `Assets/Scripts/Headless/Tests/ChairDecorPrefabIntegrityTests.cs`

## Recipe
1. Put 4 rotation sprites in `Assets/Art/Furniture/<Name>/<name>_iso_{000,090,180,270}.png`.
2. Copy `DeskPrefabGenerator.cs` → `<Name>PrefabGenerator.cs`; change the path consts + `[MenuItem]` title. It imports sprites, builds root + ObjectView, wires `spriteSelector` via `SerializedObject`, creates the ObjectData asset, saves the prefab, sets the mutual reference.
3. In Unity: run the `[MenuItem]`. Then run the EditMode integrity test → green.
4. Palette button: clone `Desk.cs` + listener + `On<Name>Click` (interface + impl). Then manually clone the Chair/Desk button GameObject in `Assets/Scenes/SchoolMain.unity` and set its `go` field = your prefab.

## Prefab anatomy — mirror Object5 (furniture), NOT Wall
**Root** (`<Name>`, layer 0): `ObjectModel` (`objectData` → asset), `ObjectPlaceController`, optional empty `Tilemap` (vestigial; harmless).
**Child `ObjectView`** (localPosition y≈0.25): `SpriteRenderer` (sortingLayerID `-1163304905`, order 0, spriteSortPoint Pivot, drawMode Simple), `PolygonCollider2D` (auto-fits from sprite), `ObjectViewModel`, `StateContext`, `SortingOrder`, `OverLapColliderComponent` (capital L), `ValidateObjectPlacement`. **Slotted objects ALSO need `HighlightAccessSlots` — on the ROOT, not this child** (the Desk/Object5 template omits it — see Usage slots).
Wire `spriteSelector` (private field) via `SerializedObject`, property path `spriteSelector.Sprites`, items `viewAngle` / `defaultSprite` / `tempSprite`.

## ObjectData values
| Field | Value |
|---|---|
| `objectType` (private → SerializedObject) | `Assets/Objects/Resources/Catalogue/Furniture.asset` |
| `objectArea` size | footprint, e.g. `(2,1,1)` — see orientation gotcha |
| `prefab` | the saved prefab root |
| `isOverlapped` | `false` |
| `isGameplayObject` | `true` — mirror Object5/Desk. ⚠ "Decor" governs only `usageSlots`; do NOT set this `false` by inferring from the word "decorative". |
| `usageSlots` | interactive → fill it (see **Usage slots** below); pure decor → empty |
Asset path: `Assets/Objects/Resources/Interior/Furniture/<Name>.asset` → `Resources.Load` key `Interior/Furniture/<Name>`. Prefab → `Assets/Resources/Prefabs/<Name>.prefab` → key `Prefabs/<Name>`.

## Usage slots (interactive objects)
A slot lets NPCs use the object (sit/eat/toilet). Mirror `Chair.asset`: a 1×1 chair = one `Sit` slot. `usageSlots` is a private `[SerializeField] UsageSlotConfig[]` on `ObjectData` — wire it in the generator via `SerializedObject` (needs `using Engine.Interactions.Public.DTO;` for `UsageType`). See `ChairDecorPrefabGenerator`:

```csharp
var slots = dataSo.FindProperty("usageSlots");
slots.arraySize = 1;
var slot = slots.GetArrayElementAtIndex(0);
slot.FindPropertyRelative("type").enumValueIndex = (int)UsageType.Sit;       // Sit / Eat / Toilet
slot.FindPropertyRelative("conflictGroup").intValue = 0;                      // >0 = mutually-exclusive group
var cells  = slot.FindPropertyRelative("localCells");        cells.arraySize  = 1;
cells.GetArrayElementAtIndex(0).vector2IntValue  = new Vector2Int(0, 0);      // cell the agent occupies
var access = slot.FindPropertyRelative("localAccessCells");  access.arraySize = 1;
access.GetArrayElementAtIndex(0).vector2IntValue = new Vector2Int(0, -1);     // where it stands to approach
var facings = slot.FindPropertyRelative("localAccessFacings"); facings.arraySize = 1;
facings.GetArrayElementAtIndex(0).intValue = 0;                               // 0=Up,1=Right,2=Down,3=Left
```

`UsageSlotConfig` fields (`School.BuildingService.Data`): `type`, `conflictGroup`, `localCells`, `localAccessCells`, `localAccessFacings`.
- **`localAccessCells` MUST differ from `localCells`** — else the NPC walks onto the object instead of standing beside it to use it.
- Multi-seat object = N slots (one per seat), each with its own `localCells` + `localAccessCells`; share a positive `conflictGroup` only if seats can't be used simultaneously.
- Conversion config→Engine lives in `EngineAdapter.UsageSlotsBatchSpecBuilder` (`conflictMask = group>0 ? 1<<group : 0`; access from `localAccessCells`, footprint from `localCells`).

**Slot highlighting (slotted objects only):** the slot/access-cell highlight shown while placing is drawn by a `HighlightAccessSlots` MonoBehaviour on the `ObjectView` child — **the Desk/Object5 template does NOT have it**, so a chair cloned from Desk gets no highlight even with slots configured. `ObjectBuildingService.Create` does `GetComponentInChildren<HighlightAccessSlots>()` and silently skips highlighting if it's absent. Add the component **on the ROOT** and assign both marker fields to `Assets/Resources/Prefabs/Effects/ObjectInteractionSlot_0.prefab`:
```csharp
var highlight = root.AddComponent<HighlightAccessSlots>(); // ROOT, not ObjectView — see note below
var marker = AssetDatabase.LoadAssetAtPath<GameObject>("Assets/Resources/Prefabs/Effects/ObjectInteractionSlot_0.prefab");
var hso = new SerializedObject(highlight);
hso.FindProperty("slotMarkerPrefab").objectReferenceValue = marker;
hso.FindProperty("accessMarkerPrefab").objectReferenceValue = marker;
hso.ApplyModifiedPropertiesWithoutUndo();
```
**Host on the ROOT, not the `ObjectView` child.** Markers are instantiated as children of the host and positioned via `localPosition = CellToWorld(cell)`, so they inherit the host's transform. `ObjectView` carries the sprite offset (`localPosition.y≈0.25`), which would shift every marker off the correct tile. The root has zero local offset (the working Chair's host node is likewise offset-free).

## Gotchas (these bite — learned the hard way)
- **Orientation / footprint axis — THE big one.** "Angle 0" is arbitrary: it is whichever sprite you map to `viewAngle 0`. Convention: **angle 0 = object's long side along grid X → `objectArea (N,1,1)`**. Choose the **X-aligned** sprite for angle 0. Do **NOT** transpose `objectArea` to `(1,N)` to compensate for an arbitrarily-named sprite. Runtime check: the red placement-footprint highlight must run **along** the long side, not across it. If it's perpendicular, your angle-0 sprite is Y-aligned — shift the sprite→angle mapping by 1 (an `AngleSpriteOffset` const), keep `objectArea (N,1,1)`. Verify rotation cycles through all 4 angles correctly; flip the offset (1↔3) if a facing is 180° off.
- **PPU = 256**, pivot ≈ `(0.5, 0.334)` custom, Point filter, uncompressed. Tune the pivot visually so the object sits on its tile. (Don't guess 100.)
- **Use the generator**, not hand-duplication — hand-wiring `spriteSelector`, the collider and the mutual prefab↔asset reference is error-prone.
- **No installer edit needed.** `<Name>BuilderToolListener` (`: MonoBehaviour, IButtonListener_old`) is auto-collected by `UIInstaller` via `FindObjectsOfType<MonoBehaviour>().OfType<IButtonListener_old>()`. The listener just has to be a live component in the scene.
- **Furniture template = Object5, not Wall.** Wall carries `Rigidbody2D`, `WallSegment`, a trigger collider and `ValidateWallPlacement` — don't copy those.
- **Tests live in `BV_Headless.Simulation.Tests`** (EditMode; `Resources.Load` + `SerializedObject` work there). Project mandates a test per feature — an integrity test asserting footprint, required components, 4 sprite angles, and slots (empty for decor, or the configured Sit/Eat slot with its access cell + facing).
- **Unity-gated steps.** The `[MenuItem]` generator and the tests run **inside the Unity Editor** (a human runs them); they cannot be executed headless from outside the editor. Write the code, hand off the menu/test run.

## Common mistakes (from baseline without this skill)
| Mistake | Fix |
|---|---|
| Map `*_000.png` → angle 0 blindly, then transpose footprint to `(1,N)` | Pick the X-aligned sprite for angle 0; keep `objectArea (N,1,1)` |
| `PPU = 100` | `256` |
| "Do it all by hand in the Editor" | Clone `DeskPrefabGenerator` |
| Add an explicit installer bind for the listener | Auto-collected — no bind |
| "No tests for this in the project" | Integrity test in `BV_Headless.Simulation.Tests` |
| `isGameplayObject = false` | `true` (mirror Object5/Desk) |
| Model on Wall.prefab | Model on Object5 (furniture) |
| Leave a chair/table with empty `usageSlots` | Interactive objects need a slot — mirror Chair's `Sit` slot (see Usage slots) |
| Slotted object cloned from Desk → slot highlight never appears | Add `HighlightAccessSlots` + marker prefab (Desk template omits it) |
| `HighlightAccessSlots` on the `ObjectView` child → markers render offset from the object | Host it on the ROOT — ObjectView's sprite y-offset shifts the markers |
