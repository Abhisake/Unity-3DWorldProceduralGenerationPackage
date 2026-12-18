# Pixel Forest World Generator

**A seeded, procedural 3D world generator for Unity, with a full designer toolkit.**

One seed gives you a 10 km continent with:

- a northern mountain range ending in an impassable wall;
- climate-driven biomes;
- rivers that flow downhill into the sea;
- connected forests;
- a capital city, villages and dozens of other points of interest;
- stone roads with bridges, and winding trails;
- foliage and a wildlife heatmap.

The same seed always gives the same world.

![Biome map with rivers, roads and trails](Documentation~/images/map_biomes.png)

| | |
|---|---|
| ![River through a boreal forest with a stone road](Documentation~/images/scene_forest_river.png) | ![Northern mountain wall](Documentation~/images/scene_north.png) |
| ![The capital city on its river](Documentation~/images/scene_capital.png) | ![Heightmap](Documentation~/images/map_height.png) |

*In-editor screenshots using the built-in placeholder art. Plug in your own prefabs for trees, rocks, buildings and bridges.*

---

## Features

**World**
- **10.24 × 10.24 km** world: 160 × 160 chunks of 64 m, elevation from −60 m to 450 m.
- **Continent shape**: uneven coastlines, and a northern mountain range ending in an **impassable wall** of 320 m+ ridges.
- **Climate**: temperature and moisture from altitude, latitude, a wetter east and a central rain shadow.
- **Hydrology**:
  - Every river flows downhill to the sea, with no pits or loops.
  - 10–14 rivers, mostly starting in the north, merging into larger rivers.
  - Carved channels, graded valley sides and freshwater banks.
- **15 biomes** from an editable rule table, plus cliffs. Any slope over 40° becomes unwalkable rock.
- **Forest connectivity**: separate forest patches are linked by winding wildlife corridors.

**Settlements and travel**
- **POIs placed in tiers**:
  - a capital city;
  - connected and isolated villages;
  - ruins, graveyards, dungeons, caves, bandit camps;
  - four kinds of wizards;
  - 40–70 hidden arcane sites.

  Each type has its own terrain, spacing and exclusion rules.
- **Stone roads**: the towns are linked by the shortest overall network plus 1–2 extra loops. Routes are pathfound over terrain cost, then graded to a maximum 12° side slope. **Bridges** cross rivers at right angles.
- **Trails** connect camps and remote villages to the road network, following streams where they can.

**Life**
- **Foliage scatter** in every chunk, evenly spaced, with seven rules: pines, oaks, dense canopy, moss, reeds, rocks…
- **Wildlife heatmap** that thins out near towns and roads.
- **NPC blind zones** around hidden sites: a component plus a static query you can call from your AI code.

**Designer tools**
- **World Generator window** with a live, zoomable 2D map: 9 layers (height, temperature, moisture, biomes, forests, rivers and roads, wildlife, blind zones, slope) and 9 overlays.
- **Fast iteration**: generation runs in 6 stages and only the stages you changed rerun. Auto-rebake on every edit, with half- and quarter-resolution previews.
- **Constraint validation console**: tells you *why* something failed. For example: *"Only placed 20/25 Cave — cliff-base constraint too strict in North-East region"*.
- **Manual pins**: right-click the map to force a POI to a spot, or lock an existing one in place.
- **Presets**: one-click snapshots, JSON export and import, and a **field-level diff** between any two presets.
- **Seed locks for each layer**: for example, reroll only the forests and keep your towns and roads.
- **Chunk streaming in Play mode**, plus a free-fly camera.

**Engineering**
- Fully deterministic: the same seed gives the same world bit for bit, on any machine and Unity version tested.
- Multithreaded plain C#, with no native plugins and no package dependencies.
- Generated scene content is never saved into the scene file; it rebuilds on load, which keeps scenes small.
- Works with the **Built-in pipeline and URP** (3D and 2D renderers). The **Input System is optional**.

---

## Requirements

| | |
|---|---|
| Unity | **6000.0 or newer**. Tested on 6000.3 and 6000.4. |
| Render pipeline | Built-in, or URP (Universal or 2D renderer) |
| Packages | None required. Uses the Input System if it's installed, otherwise the legacy Input Manager. |

---

## Installation

### Option A: Git URL (recommended)

1. In Unity, open **Window → Package Manager**.
2. Click **+** → **Install package from git URL…**
3. Paste:
   ```
   https://github.com/Abhisake/pixelforest-worldgen.git
   ```
   To lock a specific version, add a tag: `https://github.com/Abhisake/pixelforest-worldgen.git#v1.0.0`

Or add this line to `Packages/manifest.json` under `"dependencies"`:

```json
"com.pixelforest.worldgen": "https://github.com/Abhisake/pixelforest-worldgen.git#v1.0.0"
```

### Option B: Tarball

Download `com.pixelforest.worldgen-1.0.0.tgz` from the [Releases](https://github.com/Abhisake/pixelforest-worldgen/releases) page. Then use **Package Manager → + → Install package from tarball…**

### Option C: Editable copy

Clone the repository into your project's `Packages/` folder:

```
cd YourProject/Packages
git clone https://github.com/Abhisake/pixelforest-worldgen.git com.pixelforest.worldgen
```

---

## Quick start (2 minutes)

1. **Tools → World Gen → Create Procedural World Scene**

   This creates `Assets/WorldGen/` containing your editable config assets, a material and the scene `Assets/WorldGen/Scenes/ProcWorldGen.unity`. It also builds the area around the capital. The package itself is never modified.

2. **Window → Pixel Forest → World Generator** opens the designer window.
   - Click **Bake**. The map appears.
   - Change **Layer** to *Biomes* and turn on **Overlays → Rivers, Roads**.
   - **Right-click** the map and choose **Set scene focus here + build chunks** to build that area in the scene.

3. Press **Play** and fly around:

   | Input | Action |
   |---|---|
   | Hold right mouse button | Look |
   | WASD | Move |
   | E / Q | Up / down |
   | Shift | Move faster |
   | Mouse wheel | Change speed |

4. Tweak anything in the window's **Config** tab, such as river count, road width, POI counts or biome rules. With **Auto Rebake** on, the map updates as you edit.

---

## How it works

Generation runs as a pipeline of six cached stages. Changing a setting reruns only that stage and the stages after it:

```
0 Seeds & bounds ─► 1 Terrain ─► 2 Climate · Rivers · Biomes · Forests ─► 3 POIs
                                                                           │
            5 Foliage & Wildlife ◄─ 4 Roads · Bridges · Late POIs · Trails ◄┘
```

- The **macro world** is a 1280 × 1280 grid of 8 m cells holding height, slope, climate, biome, flags (water, cliff, road, POI…), distance fields, rivers, roads and the POI registry.
- **Chunks** are 64 × 64 m at 1 m resolution. They're generated on demand from the macro world, with matching edges between neighbours. Each chunk's scatter seed comes from its coordinates, so it looks the same however and whenever it's built.

**Performance** (measured on a desktop CPU):

| Bake | Time |
|---|---|
| Full resolution | about 3–5 s |
| Half resolution | about 0.8 s |
| Quarter resolution | about 0.3 s |
| Foliage-only change | well under 1 s |
| One chunk | a few ms; 49 chunks build in about 1 s |

---

## Configuration

Everything is driven by a `WorldGenProfile` asset that references six config assets in `Assets/WorldGen/Data/`:

| Asset | Controls |
|---|---|
| **WorldBoundsConfig** | Master seed, seed locks for each layer, world and chunk size, elevation range |
| **TerrainGeographyConfig** | Noise, height remap curve, coastline widths for each side, northern mountains and wall, cliff angle |
| **HydrologyClimateConfig** | Climate weights, river count, carving and valleys, the 15-row biome rule table, forest corridors |
| **POIMasterTable** | Every POI type: count, footprint, terrain rules, spacing, prefabs; arcane-site budget; estate plots; manual pins |
| **RoadNetworkConfig** | Pathfinding costs, extra loop roads, road width and grading, bridge prefabs, trail settings |
| **FoliageWildlifeConfig** | Scatter rules (biomes, density, spacing, scale, prefabs), wildlife falloff near towns and roads |

You can keep as many profiles as you like. Snapshot, export, import and diff them from the window's **Presets** tab.

**Using your own art:** fill `prefabList` (scatter rules), `prefabSet` (POI entries) and `bridgePrefabList` (roads). Anything left empty uses a simple placeholder shape.

---

## Using the world from code

You don't have to use the 3D chunks at all. A 2D or top-down game can read the same data:

```csharp
using PixelForest.WorldGen;

var gen = WorldGenerator.Shared(profile);
gen.Generate(profile, 1);                                  // cached stages are reused
MacroWorld w = gen.World;

float height    = w.Sample(w.Height, x, z);                // metres
bool  isWater   = w.SampleFlag(CellFlags.AnyWater, x, z) > 0.5f;
bool  walkable  = w.SampleFlag(CellFlags.NavUnwalkable, x, z) < 0.5f;
var   capital   = w.POIs.Find(p => p.Type == POIType.CapitalCity);

ChunkData chunk = ChunkGenerator.Generate(w, profile, cx, cz);  // 1 m heights, surfaces, scatter
bool hidden     = NPCBlindZone.IsBlocked(somePosition);         // keep NPCs away from arcane sites
```

Add a reference to the `PixelForest.WorldGen` assembly from your own assembly definition. World units are metres, with X/Z as the ground plane.

---

## Documentation

- **[Full manual](Documentation~/Manual.md)**: every window control, every config field, seeds and locks, pins, presets, the scene runner, prefabs and troubleshooting.
- **[Changelog](CHANGELOG.md)**

---

## Known limitations

- Visuals are **placeholders** (vertex-coloured shapes) until you assign prefabs.
- Terrain is a custom mesh, not a Unity `Terrain`. Chunks have **no colliders yet**; add `MeshCollider`s in your own code if you need physics.
- NPC blind zones are a component plus a static query, not NavMesh areas, so there's no AI Navigation dependency.
- A full-resolution bake takes a few seconds. Use the half- or quarter-resolution preview while iterating.
- Bit-for-bit determinism is tested on Windows x64 with Unity 6000.3 and 6000.4. Other platforms and CPUs should match, but haven't been verified.

---

## Contributing

Issues and pull requests are welcome. When reporting a generation problem, please include:

- the seed;
- an exported preset JSON (**Presets → Export…**);
- the messages from the window's validation console.

---

## License

[MIT](LICENSE.md) © 2026 AbhisakeGoyal
