# Java Plugin Plan (Tamework + Cats)

This page lays out a comprehensive plan for a Java plugin to extend **Alec's Tamework!** so it can be reused by **Alec's Cats** and other mods. The focus is on features that cannot be done with JSON alone.

## Build Target (fill in once confirmed)
- **Server build:** TBD (record exact build string from your installed server JAR/logs)
- **API compatibility:** TBD (confirm Hytale server API snapshot used by that build)

## Goals
- Persist an **owner** on first tame; only the owner can issue commands.
- Ensure data **survives server reloads**.
- Capture and restore **NPC attachment IDs** via a spawner item.
- Add a **pet whistle** item to command multiple pets at once.
- Replace "wild vs tamed" split with a **single NPC role** + a `tamed` flag.
- Enable **trading** by detaching owner on capture and reassigning on spawn.

## Non-Goals (for v1)
- Complex UI changes or client-side mods.
- Advanced attachment editing UI (only snapshot + restore).
- Cross-server pet transfers.

## Architecture Overview
- **Plugin module** in Tamework: registers events, systems, item handlers.
- **Custom ECS components** for owner, tamed state, and mode.
- **Item metadata** for spawner payload (owner + attachments + tame flag).
- **World-thread execution** for entity mutation (via `world.execute(...)`).

## Data Model

### Entity Components
These are attached to the NPC entity and serialized via custom codecs for persistence.

1. **TameworkTamedComponent**
   - `boolean tamed`
   - `UUID ownerUuid` (nullable; becomes set on first tame or on spawn from spawner)
   - `String ownerName` (optional for debugging)
   - `long tamedAtEpochMs` (optional; useful for analytics/filters)

2. **TameworkPetModeComponent**
   - `enum mode` (Follow, Stay, Defend, Passive, Aggressive; exact list TBD)
   - `boolean whistleLock` (optional; for selective whistle responses)

3. **TameworkCommandPermissionsComponent** (optional)
   - `Set<UUID> allowedPlayers` (for future sharing; v1 may be owner-only)

### Item Data Schema (Spawner Payload)
Stored on the spawner item as custom data.

- `Tamework.OwnerUuid` (UUID or string)
- `Tamework.Tamed` (boolean)
- `Tamework.Attachments` (array of attachment IDs)
- `Tamework.PetMode` (string enum value)
- `Tamework.PetType` (optional; NPC key to spawn)

> **Note:** The exact API for item custom data must be confirmed in your target server build.

## Core Systems

### 1) Owner Assignment + Tamed Flag
**Trigger:** First time a pet is created from a spawner or otherwise explicitly tamed.

**Logic:**
- On tame: set `tamed = true`, `ownerUuid = player.uuid`.
- Add `TameworkTamedComponent` and `TameworkPetModeComponent` if missing.
- Block non-owner commands by validating owner in command handlers.

**Supports:** single-role design (wild vs tamed handled in one role via `tamed` flag).

### 2) Persistence Across Reloads
**Plan:** Use custom ECS components with codecs so the engine serializes the data.

**Fallback:** If entity components fail to persist in the target build, maintain a
`UUID -> Owner/Mode` registry stored in a plugin data file and reload on boot.

### 3) Spawner Capture + Attachments
**Capture flow:**
- Player uses spawner item on an NPC.
- Plugin captures NPC attachments and stores IDs in item payload.
- Plugin optionally clears owner (to enable trading).

**Spawn flow:**
- Player uses spawner item to create NPC.
- Plugin spawns NPC, applies attachments, and sets owner to player (if configured).

**Notes:**
- Attachment IDs/params format must be confirmed.
- Consider preserving order if attachments are layered.

### 4) Pet Whistle Item
**Use cases:**
- Command all pets with their "MasterTarget" TargetSlot currently targetting the wielding player.
- Toggle modes (Follow/Stay/Defend/etc.) with multiple inputs (e.g., sneak/alt).
- "Attack aimed target" if the player is aiming at a valid entity.

**Execution:**
- Find nearby pets that:
  - have `tamed = true`
  - `ownerUuid == player.uuid`
  - "MasterTarget" is locked to player or within an interaction radius
- Apply a batch command (switch mode, attack, follow, etc.).

### 5) Trading Flow (Owner Reset)
**Goal:** Allow trading by capturing pets into spawner items without owner binding.

**Config options:**
- `CaptureClearsOwner` (true/false)
- `SpawnAssignsOwner` (true/false)

**Default (recommended):**
- Capture clears owner.
- Spawn sets owner to the player who uses the spawner.

## Event Hooks (to confirm)
We need to confirm the exact events in the target build, but candidates are:
- **Item use on entity** (for capture)
- **Item use in world** (for spawn)
- **NPC loaded** (ensure components exist)
- **Server boot/reload** (initialize registries)

If native events are missing, we can hook packet handlers as a fallback.

## JSON Integration / Config
To keep this mod reusable, the plugin should read per-item config from JSON:

**Example configuration (conceptual):**
```json
{
  "Tamework": {
    "Spawner": true,
    "CaptureClearsOwner": true,
    "SpawnAssignsOwner": true,
    "Whistle": false,
    "WhistleRadius": 64
  }
}
```

**Implementation idea:**
- Add a server-side asset category (or custom config JSON file) and load it on boot.
- For each item definition that opts in, register handlers in the plugin.

## Edge Cases / Risks
- **NPC without attachments:** Should still capture cleanly.
- **Owner offline:** Commands should still validate owner UUID.
- **Chunk unload:** Ensure components persist; fallback registry if needed.
- **Migration:** Convert older tamed entities into new component format.
- **Multiple mods:** Avoid component key collisions with a `Tamework` prefix.

## Implementation Phases
1. **Foundation**
   - Create plugin module.
   - Add ECS components with codecs.
   - Add basic event hooks and logging.
2. **Owner + Tamed**
   - First-tame assignment and gating.
   - Single-role tamed flag checks.
3. **Spawner Payload**
   - Capture → store payload.
   - Spawn → read payload + apply.
4. **Whistle**
   - Item handler + mode cycling.
   - Batch command execution.
5. **Trade + Polishing**
   - Configurable owner transfer rules.
   - Migrate old entities.
   - Add debug commands/logging.

## Open Questions
- Exact **server build** and API snapshot (needed to confirm event names + codecs).
- The authoritative **attachment format** in your build.
- Preferred **input mapping** for whistle modes (sneak vs alt-click vs wheel).
- Whether **tamed flag** should be stored on NPC only, or mirrored in spawner items.

