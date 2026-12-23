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
| **Managed LOD** | Picks the detail level by distance as usual, then moves to one whose texture is already loaded. Only the texture changes with it: the first level's shape is drawn at every distance. Never used by the game. |
| **World Space Geometry** | Skips the frame transform, because the vertices are already in world space. Never used by the game. |

## Visual flags

| Flag | What it does |
|---|---|
| **Renderable Object** | Marks the visual as one of the object family - every type but a mirror and a projector. Off leaves it out of mirror reflections and out of pre-built detail levels. The export sets it to match the type. |
| **Z-Bias** | Draws the object with its depth pulled toward the camera, so where its faces are coplanar with another surface it wins the depth test rather than fighting over the pixels. A fixed step, not a distance. |
| **Shadows on Diffuse** | The object receives dynamic shadows on solid faces. Off means it takes no shadow at all. |
| **Shadows on Alpha** | Shadows fall on see-through faces as well. Needs **Shadows on Diffuse**. Never used by the game. |
| **Projection on Diffuse** | The object receives what projectors paint - headlights, bullet holes, blood, tire marks - on solid faces. Shadows have their own two flags above. |
| **Projection on Alpha** | Projections land on see-through faces as well. Needs **Projection on Diffuse**. Never used by the game. |
| **No Fog** | Excludes the object from the sector's fog. |
| **Optional to Hit** | Leaves the object out of collision tests that skip optional objects. The game makes no such test, so this changes nothing. Never used by the game. Called *Skip Two-Sided Collision* up to 1.1.0. |

> [!NOTE]
> **See-through faces** means any face group whose material is color-keyed, alpha
> blended, alpha tested, or carries an alpha below 1. Without the matching Alpha flag the
> clipper drops those groups, so railings and foliage take no shadow and no projection.

## Frame flags

| Flag | What it does |
|---|---|
| **Enable** | The object is drawn. Off also removes it from collision, lighting and sound, and hides its children. Hiding an object in Blender does not do this: the export writes a hidden object all the same, and warns. |
| **Position Locked** | The engine refuses to move the object at runtime. Never used by the game. |

The rest of the byte is the engine's own bookkeeping and is cleared or rebuilt on load -
whether the cached bounds, local matrix and world matrix are current, and whether the
stored rotation matches the matrix. They are kept exactly as found and setting them
changes nothing.

> [!IMPORTANT]
> **Enable** off is a common reason a part vanishes in game with no error at all, since
> it takes collision and sound with it. See **[[Troubleshooting]]**.

## Words that look like flags

Many of the game's models also carry a word such as `no_fog` or `z_bias` in their **user
properties**. It does not set the flag: the game goes by the flags here alone. See
**[[User Properties]]**.
