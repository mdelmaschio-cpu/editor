# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
bun install          # Install all dependencies
bun dev              # Build packages + start all watchers + Next.js at http://localhost:3000
bun build            # Production build of all packages via Turbo
bun check            # Biome lint + format check (run before committing)
bun check:fix        # Auto-fix lint and format issues
bun check-types      # TypeScript type checking across all packages
bun kill             # Kill any process on port 3002
```

Always run `bun dev` from the **root directory** so package watchers for `core`, `viewer`, and `editor` are active — edits to those packages won't hot-reload in the editor app otherwise.

There is **no test suite**. Correctness is validated via `bun check-types` and `bun check`.

## Architecture Overview

This is a Turborepo monorepo (Bun 1.3.0) for a 3D building editor built with React Three Fiber and WebGPU. Four tiers with strict import discipline:

```
packages/core/     → packages/viewer/     → packages/editor/     → apps/editor/
(no UI, no Three)    (rendering only)       (full editor logic)     (Next.js shell)
```

**`@pascal-app/core`** — Node schemas (Zod), Zustand stores, geometry systems (no Three.js), spatial grid, typed event bus. Published to npm.

**`@pascal-app/viewer`** — React Three Fiber canvas, renderers for each node type, viewer-specific systems, post-processing. Published to npm. Must never import from `packages/editor` or `apps/editor`.

**`@pascal-app/editor`** — The full editor React component (`<Editor />`), all tools, the `useEditor` store, editor-specific systems and selection manager. Published to npm. Must never import from `apps/editor`.

**`apps/editor`** — Thin Next.js app that mounts `<Editor />` from `@pascal-app/editor`. Contains only routing, fonts, and minimal app-level config.

### Zustand Stores

| Store | Package | State |
|-------|---------|-------|
| `useScene` | `@pascal-app/core` | All nodes, dirty set, CRUD, collections. Persisted to IndexedDB. Undo/redo via Zundo. |
| `useViewer` | `@pascal-app/viewer` | Selection path, camera mode, level/wall display modes, theme, unit, display toggles. |
| `useEditor` | `@pascal-app/editor` | Active tool, phase, mode, structure layer, view mode, UI state. Persisted to localStorage. |
| `useInteractive` | `@pascal-app/core` | Runtime control values for interactive items (toggles, sliders, animations). |
| `useLiveTransforms` | `@pascal-app/core` | Active animation/interpolation transforms for items. |

Outside React (callbacks, systems), use `.getState()`: `useScene.getState().nodes[id]`.

### Node System

Every entity in the scene is a **node** — a Zod-validated object extending `BaseNode`:

```ts
{ id, type, parentId, visible, name?, metadata }
```

Node hierarchy:

```
Site
└── Building
    └── Level
        ├── Wall → Door, Window
        ├── Fence
        ├── Slab
        ├── Ceiling → Item (lights)
        ├── Roof → RoofSegment
        ├── Stair → StairSegment
        ├── Zone
        ├── Scan (3D reference model)
        ├── Guide (2D reference image overlay)
        └── Item (furniture/fixtures)
```

Nodes live in a **flat dictionary** (`Record<id, AnyNode>`), not a nested tree. Always create nodes with `.parse()` — never construct plain objects manually:

```ts
const wall = WallNode.parse({ start: [0, 0], end: [5, 0] })
useScene.getState().createNode(wall, levelId)
```

Adding a new node type: define schema in `packages/core/src/schema/nodes/`, add to the `AnyNode` union in `types.ts`, then add a renderer in `packages/viewer/src/components/renderers/`.

### Renderer → System Data Flow

1. **Renderer** (in `packages/viewer`) creates a placeholder mesh, calls `useRegistry(node.id, type, ref)` to register in the scene registry, and spreads `useNodeEvents(node, type)` onto the mesh for pointer events.
2. **`createNode`/`updateNode`** marks the node dirty in `useScene.dirtyNodes`.
3. **System** (a `return null` React component using `useFrame`) detects dirty nodes, looks up the mesh via `sceneRegistry.nodes.get(id)`, updates geometry, clears the dirty flag.

Core systems (`packages/core/src/systems/`) contain pure geometry logic — no Three.js imports. Viewer systems (`packages/viewer/src/systems/`) can access `sceneRegistry` and Three.js objects but must not contain domain logic. Editor systems (`packages/editor/src/components/systems/`) handle editor-specific rendering logic (zone labels, edit handles, etc.).

### Systems Reference

**Core Systems** — pure geometry, no Three.js:

| System | File |
|--------|------|
| `WallSystem` | `packages/core/src/systems/wall/wall-system.ts` |
| `FenceSystem` | `packages/core/src/systems/fence/fence-system.ts` |
| `DoorSystem` | `packages/core/src/systems/door/door-system.ts` |
| `WindowSystem` | `packages/core/src/systems/window/window-system.ts` |
| `SlabSystem` | `packages/core/src/systems/slab/slab-system.ts` |
| `CeilingSystem` | `packages/core/src/systems/ceiling/ceiling-system.ts` |
| `RoofSystem` | `packages/core/src/systems/roof/roof-system.ts` |
| `StairSystem` | `packages/core/src/systems/stair/stair-system.ts` |
| `ItemSystem` | `packages/core/src/systems/item/item-system.ts` |

**Viewer Systems** — access `sceneRegistry` and Three.js, no domain logic:

| System | Purpose |
|--------|---------|
| `LevelSystem` | stacked/exploded/solo/manual level display modes |
| `WallCutout` | wall visibility based on wall mode (up/cutaway/down) |
| `ZoneSystem` | zone fill rendering (separate post-processing pass) |
| `GuideSystem` | toggles guide visibility via `useViewer.showGuides` |
| `ScanSystem` | toggles scan visibility via `useViewer.showScans` |
| `ItemLightSystem` | light effects from interactive items |
| `InteractiveSystem` | handles item animation/control interactivity |
| `ExportSystem` | GLB/STL/OBJ export wired through `useViewer.exportScene` |

**Editor Systems** — editor-specific UI/rendering:

| System | Purpose |
|--------|---------|
| `CeilingSystem` | edit handles for ceiling boundaries |
| `RoofEditSystem` | roof editing UI handles |
| `StairEditSystem` | stair editing UI handles |
| `ZoneLabelEditorSystem` | zone label editing in 3D |
| `ZoneSystem` (editor) | editor-specific zone rendering |

### Event Bus

Global typed `mitt` instance. Renderers **only emit** (via `useNodeEvents`); tools and selection managers **only listen**.

Event format: `<nodeType>:<suffix>` — e.g. `wall:click`, `item:enter`, `grid:pointerdown`.

**Event suffixes** (8): `click`, `move`, `enter`, `leave`, `pointerdown`, `pointerup`, `context-menu`, `double-click`

**Node event types**: `grid`, `wall`, `fence`, `item`, `site`, `building`, `level`, `zone`, `slab`, `ceiling`, `roof`, `roof-segment`, `stair`, `stair-segment`, `window`, `door`

**Special events** (non-node):

```ts
'camera-controls:view'               // { nodeId }
'camera-controls:focus'              // { nodeId }
'camera-controls:capture'            // { nodeId }
'camera-controls:top-view'           // undefined
'camera-controls:orbit-cw'           // undefined
'camera-controls:orbit-ccw'          // undefined
'camera-controls:generate-thumbnail' // { projectId }
'tool:cancel'                        // undefined
'preset:generate-thumbnail'          // { presetId, nodeId }
'preset:thumbnail-updated'           // { presetId, thumbnailUrl }
'thumbnail:before-capture'           // undefined
'thumbnail:after-capture'            // undefined
```

**GridEvent** carries both world-space `position` and building-local `localPosition`. Always use `localPosition` for placing anything inside a building.

```ts
useEffect(() => {
  const handler = (e: WallEvent) => { ... }
  emitter.on('wall:click', handler)
  return () => emitter.off('wall:click', handler)  // always clean up with same ref
}, [])
```

### Scene Registry

Global mutable map: node ID → `THREE.Object3D`. Registered synchronously (`useLayoutEffect`) by renderers. Used for O(1) lookups by systems and selection managers — never traverse the scene graph.

```ts
const obj = sceneRegistry.nodes.get(nodeId)
for (const id of sceneRegistry.byType.wall) { ... }  // Set<string> per type
```

Core systems must not use the registry — they work with plain node data only.

### Selection System (Two Layers)

**Viewer `SelectionManager`** (`packages/viewer/src/components/viewer/selection-manager.tsx`) — hierarchical: Building → Level → Zone → Elements. Stores selection path in `useViewer`.

**Editor `SelectionManager`** (`packages/editor/src/components/editor/selection-manager.tsx`) — phase- and tool-aware, replaces the viewer's default by being injected as a child of `<Viewer>`. Do not add phase/tool logic to the viewer's manager.

`useViewer` is the single source of truth for selection. The `selection` object has `{ buildingId, levelId, zoneId, selectedIds }`. Outliner arrays (`outliner.selectedObjects`) are mutated in-place for performance — do not assign new arrays.

`setSelection` enforces hierarchy: setting `buildingId` clears `levelId`, `zoneId`, and `selectedIds` unless those are also provided in the same call.

### Viewer Isolation

The viewer must never import from `packages/editor` or `apps/editor`. Editor-specific behaviour is injected as children or props:

```tsx
<Viewer theme="light" onSelect={...}>
  <ToolManager />          {/* editor-only, injected as child */}
  <SelectionManager />
  <ZoneSystem />
</Viewer>
```

Before adding code to `packages/viewer`, ask: does this make sense in a read-only embed? If not, keep it in `packages/editor`.

### Tools

Tools live in `packages/editor/src/components/tools/`. Each is a React component activated by `ToolManager` based on `useEditor` state. Tools mutate `useScene` directly — no Three.js API calls. Preview/ghost geometry lives in the tool component, not the scene store. Clean up transient nodes on unmount.

**Build tools** (phase → tool):

| Phase | Tool name | Component |
|-------|-----------|-----------|
| `site` | `property-line` | `SiteBoundaryEditor` |
| `structure` | `wall` | `WallTool` |
| `structure` | `fence` | `FenceTool` |
| `structure` | `slab` | `SlabTool` |
| `structure` | `ceiling` | `CeilingTool` |
| `structure` | `roof` | `RoofTool` |
| `structure` | `stair` | `StairTool` |
| `structure` | `door` | `DoorTool` |
| `structure` | `window` | `WindowTool` |
| `structure` | `item` | `ItemTool` |
| `structure` | `zone` | `ZoneTool` |
| `furnish` | `item` | `ItemTool` |

**Edit-mode tools** (activated from `movingNode` in `useEditor`):

| Component | Purpose |
|-----------|---------|
| `MoveDoorTool` | Repositions a door along its wall |
| `MoveWindowTool` | Repositions a window along its wall |
| `MoveFenceTool` | Moves a fence segment |
| `MoveRoofTool` | Moves a roof or roof segment |
| `MoveTool` | Moves items (furniture/fixtures) |
| `MoveBuildingTool` | Moves/rotates an entire building |

**Boundary/hole editors** (activated from `useEditor.editingHole` or selection):

| Component | Purpose |
|-----------|---------|
| `SlabBoundaryEditor` | Edits slab polygon vertices |
| `SlabHoleEditor` | Edits a hole in a slab |
| `CeilingBoundaryEditor` | Edits ceiling polygon vertices |
| `CeilingHoleEditor` | Edits a hole in a ceiling |
| `ZoneBoundaryEditor` | Edits zone polygon vertices |

**Shared primitives**: `BoxSelectTool` (marquee multi-select), `CursorSphere`, `PolygonEditor` (shared boundary editing UI).

### useEditor State

Full state in `packages/editor/src/store/use-editor.tsx`:

- `phase`: `'site' | 'structure' | 'furnish'`
- `mode`: `'select' | 'edit' | 'delete' | 'build'`
- `tool`: active tool name (`Tool | null`)
- `structureLayer`: `'zones' | 'elements'`
- `catalogCategory`: `'furniture' | 'appliance' | 'bathroom' | 'kitchen' | 'outdoor' | 'window' | 'door' | null`
- `selectedItem`: the `AssetInput` currently selected from the catalog (`null` when not building)
- `movingNode`: node currently being repositioned (Item, Window, Door, Fence, Roof, RoofSegment, Stair, StairSegment, Building, or `null`)
- `selectedReferenceId`: ID of a selected scan/guide reference
- `spaces`: `Record<string, Space>` — space detection results for cutaway mode
- `editingHole`: `{ nodeId: string; holeIndex: number } | null` — generic hole editing for slabs/ceilings
- `viewMode`: `'3d' | '2d' | 'split'`
- `splitOrientation`: `'horizontal' | 'vertical'`
- `isFloorplanOpen`: boolean (derived: `viewMode !== '3d'`)
- `isFloorplanHovered`: boolean — input state for 2D panel
- `floorplanSelectionTool`: `'click' | 'marquee'`
- `floorplanPaneRatio`: number (0.15–0.85, default 0.5)
- `isFirstPersonMode`: boolean — street-view walkthrough
- `isPreviewMode`: boolean — viewer-like read-only experience inside the editor
- `allowUndergroundCamera`: boolean — dev flag to inspect underside geometry
- `activeSidebarPanel`: string — active sidebar panel ID

Persisted to localStorage (`'pascal-editor-ui-preferences'`): phase, mode, tool, structureLayer, catalogCategory, viewMode, activeSidebarPanel, floorplanPaneRatio, splitOrientation, floorplanSelectionTool.

### useViewer State

Full state in `packages/viewer/src/store/use-viewer.ts`:

- `selection`: `{ buildingId, levelId, zoneId, selectedIds }`
- `previewSelectedIds`: IDs highlighted in preview (cleared on selection change)
- `hoveredId`: currently hovered node ID
- `hoverHighlightMode`: `'default' | 'delete'` — changes hover highlight color
- `cameraMode`: `'perspective' | 'orthographic'`
- `levelMode`: `'stacked' | 'exploded' | 'solo' | 'manual'`
- `wallMode`: `'up' | 'cutaway' | 'down'`
- `theme`: `'light' | 'dark'`
- `unit`: `'metric' | 'imperial'`
- `showScans`, `showGuides`, `showGrid`: display toggles (per-project preferences stored in `projectPreferences`)
- `projectId`: current project ID (set to load per-project preferences)
- `projectPreferences`: `Record<id, { showScans?, showGuides?, showGrid? }>` — persisted per-project display prefs
- `outliner`: `{ selectedObjects: Object3D[], hoveredObjects: Object3D[] }` — mutated in-place
- `walkthroughMode`: boolean
- `cameraDragging`: boolean — input state
- `debugColors`: boolean — dev flag for debug color rendering
- `exportScene`: `((format?: 'glb' | 'stl' | 'obj') => Promise<void>) | null` — wired up by ExportSystem

Persisted to localStorage (`'viewer-preferences'`): cameraMode, theme, unit, levelMode, wallMode, projectPreferences.

`readOnly` lives on `useScene` (not `useViewer`): when `true`, all create/update/delete operations are no-ops.

### Three.js Layers

| Constant | Value | Usage |
|----------|-------|-------|
| `SCENE_LAYER` | 0 | All regular scene geometry (default) |
| `EDITOR_LAYER` | 1 | Grid, tool previews, cursor meshes — hidden from thumbnail camera |
| `ZONE_LAYER` | 2 | Zone fills — rendered in a separate post-processing pass |

Never hardcode layer numbers. `SCENE_LAYER`/`ZONE_LAYER` are exported from `@pascal-app/viewer`; `EDITOR_LAYER` is in `packages/editor/src/lib/constants.ts`.

### Spatial Queries

Three separate spatial grids track item placement to detect conflicts:

- **Floor grid** — AABB with rotation, 0.5m cell size, keyed by level ID
- **Wall grid** — parametric position along wall (t: 0–1) and vertical range; supports `'wall'` (blocks both sides) and `'wall-side'` (blocks one side) attachment types
- **Ceiling grid** — similar to floor grid, keyed by ceiling parent ID

Before committing a placed item, validate with `useSpatialQuery()`:

```ts
const { canPlaceOnFloor, canPlaceOnWall, canPlaceOnCeiling } = useSpatialQuery()
const { valid, adjustedY } = canPlaceOnWall(levelId, wallId, x, y, dims, 'wall', undefined, [item.id])
```

Always pass `[item.id]` in `ignoreIds` for draft items already in the scene. Use `adjustedY` from `canPlaceOnWall` — not the raw cursor Y.

The `spatialGridManager` singleton is exported from `@pascal-app/core` and initialized via `initSpatialGridSync()` in the Editor component.

### Space Detection

Detects enclosed spaces (rooms) bounded by walls for the cutaway display mode. Results are stored in `useEditor.spaces`:

```ts
import { detectSpacesForLevel, initSpaceDetectionSync } from '@pascal-app/core'

// Initialize the sync listener (called once in Editor)
initSpaceDetectionSync(useScene, useEditor)

// Or compute for one level directly
const spaces = detectSpacesForLevel(levelId, nodes)
```

Each `Space` includes the polygon boundary and which walls form it.

### Undo/Redo

`useScene` uses Zundo middleware for temporal state. To clear history (e.g., when loading a new project):

```ts
import { clearSceneHistory } from '@pascal-app/core'
clearSceneHistory()
```

### Scene Graph Utilities

```ts
import { cloneLevelSubtree, cloneSceneGraph, forkSceneGraph } from '@pascal-app/core'
```

- `cloneLevelSubtree(levelId, nodes)` — deep-clones a level and all its children with new IDs
- `cloneSceneGraph(nodes)` — clones the entire scene graph
- `forkSceneGraph(nodes)` — forks the scene graph for preview/comparison

The `SceneGraph` type describes the serialized form.

### Interactive Items

Items can declare **controls** and **effects** in their asset definition:

**Controls** (3 types):
- `toggle` — boolean, optional default
- `slider` — numeric with min/max/step/unit and displayMode (`slider | stepper | dial`)
- `temperature` — numeric with min/max/unit (C or F)

**Effects** (2 types):
- `animation` — references animation clips (on/off/loop)
- `light` — creates a point light with color, intensityRange, distance, offset

Runtime control state lives in `useInteractive`:

```ts
import { useInteractive } from '@pascal-app/core'
useInteractive.getState().initItem(itemId, interactive)
useInteractive.getState().setControlValue(itemId, index, value)
useInteractive.getState().removeItem(itemId)
```

### Asset Storage

```ts
import { loadAssetUrl, saveAsset } from '@pascal-app/core'
```

Used to store and retrieve asset model/image URLs (scans, guides, item models).

### Material System

`packages/core/src/schema/material.ts` defines a `MaterialSchema` with standard presets (white, brick, concrete, wood, glass, metal, plaster, tile, marble, custom) and properties:

```ts
{ color, roughness, metalness, opacity, transparent, side: 'front' | 'back' | 'double', texture?: { url, repeat?, scale? } }
```

`baseMaterial` and `glassMaterial` are exported from `@pascal-app/core` as Three.js material factories.

## Key Files

| Path | Purpose |
|------|---------|
| `packages/core/src/schema/nodes/` | Zod node type definitions |
| `packages/core/src/schema/types.ts` | `AnyNode` union type |
| `packages/core/src/schema/material.ts` | Material schema and presets |
| `packages/core/src/store/use-scene.ts` | Main scene store (undo/redo, persistence, CRUD) |
| `packages/core/src/store/use-interactive.ts` | Runtime interactive item state |
| `packages/core/src/store/use-live-transforms.ts` | Animation/interpolation transforms |
| `packages/core/src/events/bus.ts` | Global event emitter (mitt) |
| `packages/core/src/hooks/scene-registry/` | Registry hook + global map |
| `packages/core/src/hooks/spatial-grid/` | Floor, wall, ceiling spatial grids |
| `packages/core/src/lib/space-detection.ts` | Enclosed space detection for cutaway mode |
| `packages/core/src/lib/asset-storage.ts` | Asset URL load/save |
| `packages/core/src/systems/` | Geometry/logic systems (no Three.js) |
| `packages/core/src/utils/clone-scene-graph.ts` | Scene graph clone/fork utilities |
| `packages/viewer/src/components/renderers/` | One renderer per node type |
| `packages/viewer/src/components/viewer/index.tsx` | Viewer mount order (systems after renderers) |
| `packages/viewer/src/components/viewer/selection-manager.tsx` | Viewer-level selection |
| `packages/viewer/src/store/use-viewer.ts` | Viewer state |
| `packages/viewer/src/systems/` | Viewer systems (level, zone, guide, scan, export, etc.) |
| `packages/editor/src/index.tsx` | Editor package public exports |
| `packages/editor/src/components/editor/index.tsx` | Main `<Editor />` component |
| `packages/editor/src/components/editor/selection-manager.tsx` | Editor-aware selection |
| `packages/editor/src/components/tools/` | All editor tools |
| `packages/editor/src/components/tools/tool-manager.tsx` | Tool activation by phase+mode |
| `packages/editor/src/components/systems/` | Editor-specific systems (zone labels, roof/stair edit) |
| `packages/editor/src/store/use-editor.tsx` | Editor state |
| `packages/editor/src/lib/constants.ts` | `EDITOR_LAYER` and other editor constants |
| `apps/editor/app/page.tsx` | Thin Next.js shell — mounts `<Editor />` |
