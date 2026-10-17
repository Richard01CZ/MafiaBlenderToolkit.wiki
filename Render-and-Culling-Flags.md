# Render and Culling Flags

Every frame carries a **culling** byte, and every visual frame carries two **render**
bytes on top of it. They are in **Properties ▸ Object ▸ 4DS Object Properties**, in the
**Rendering Flags**, **Visual Flags** and **Frame Flags** boxes.

Bits the engine keeps for itself are written back exactly as they came in, so a model
round-trips whether or not you understand every switch. Each box also has a **Raw Flags**
field showing the byte as hex, for reading a file's own value.

## Rendering flags

| Flag | What it does |
|---|---|
| **Flat Lighting** | Averages vertex lighting into one value across the whole object. |
| **No Mirror** | Leaves the object out of mirror reflections. |
| **Managed LOD** | Picks the detail level from texture residency instead of camera distance. Never used by the game. |
| **World Space Geometry** | Skips the frame transform, because the vertices are already in world space. Never used by the game. |

## Visual flags

| Flag | What it does |
|---|---|
| **Renderable Object** | Marks the visual as one of the engine's object family - everything but a mirror. Off leaves it out of mirror reflections and out of pre-built detail levels. The export sets it to match the type. |
| **Z-Bias** | Draws the object with its depth pulled toward the camera, so where its faces are coplanar with another surface it wins the depth test rather than fighting over the pixels. A fixed step, not a distance. |
| **Shadows on Diffuse** | The object receives dynamic shadows on solid faces. Off means it takes no shadow at all. |
| **Shadows on Alpha** | Shadows fall on see-through faces as well. Needs **Shadows on Diffuse**. Never used by the game. |
| **Projection on Diffuse** | The object receives projected textures - headlights, bullet holes, projected shadows - on solid faces. |
| **Projection on Alpha** | Projections land on see-through faces as well. Needs **Projection on Diffuse**. Never used by the game. |
| **No Fog** | Excludes the object from the sector's fog. |
| **Skip Two-Sided Collision** | Leaves the object out of collision queries tagged two-sided. The game never tags one, so this changes nothing. Never used by the game. |

> [!NOTE]
> **See-through faces** means any face group whose material is color-keyed, alpha
> blended, alpha tested, or carries an alpha below 1. Without the matching Alpha flag the
> clipper drops those groups, so railings and foliage take no shadow and no projection.

## Frame flags

| Flag | What it does |
|---|---|
| **Enable** | The object is drawn. Off also removes it from collision, lighting and sound, and hides its children. |
| **Position Locked** | The engine refuses to move the object at runtime. Never used by the game. |

The rest of the byte is the engine's own bookkeeping and is cleared or rebuilt on load -
whether the cached bounds, local matrix and world matrix are current, and whether the
stored rotation matches the matrix. They are kept exactly as found and setting them
changes nothing.

> [!IMPORTANT]
> **Enable** off is a common reason a part vanishes in game with no error at all, since
> it takes collision and sound with it. See **[[Troubleshooting]]**.

## Where else they come from

The same flags can be set by **user properties** - text the model carries, which the game
reads when it loads it. See **[[User Properties]]**.
