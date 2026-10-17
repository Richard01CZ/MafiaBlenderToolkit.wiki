# Objects and LODs

## A plain mesh

Set **Frame Type: Visual** and **Visual Type: Object**. That is the whole of it — a mesh
with materials, sitting where you put it.

## The flags on every object

A mesh carries three bytes of switches - what it receives, what it is left out of, and
whether it is drawn at all. They have a page of their own:
**[[Render and Culling Flags]]**.

The ones worth knowing before anything else: **Enable**, which takes the object out of
drawing *and* collision *and* sound when it is off, and the **Shadows** and
**Projection** pairs, which decide whether headlights and shadows land on it.


## Levels of detail

A LOD is a **child of the mesh, named after it** with `_lod1`, `_lod2` and so on:


```
prop
 ├── prop_lod1
 └── prop_lod2
```

The suffix is the whole rule — nothing else marks them. Each LOD carries the distance it
takes over at, in meters, in its own object panel; the first one is the mesh itself, at
zero.

> [!NOTE]
> A LOD chain is **one frame** in the file carrying several meshes. Blender shows them as
> parent and children because that is the only way to hold several meshes in one place.

## Switch distance

Each LOD carries the distance at which the game swaps to it, in
**Properties ▸ Object ▸ 4DS Object Properties**:

| | What it is |
|---|---|
| **Switch Distance** | The distance in meters. This is the one to set. |
| **LOD Distance (squared)** | The raw stored value, which is that distance *squared* - the game compares it against a squared camera distance and never takes a square root. Shown so a file's own number can be read; the meters field is the one to edit. |


## Instances

Two objects sharing one Blender mesh are written as an **instance**: the first carries
the geometry, the second names it and carries nothing but its own transform. The object
panel says which it is, and which object it is an instance of.

Some frames cannot be instanced, and a mesh with LOD levels of its own is written in full
instead. The panel says so when that happens, rather than doing it silently.

## Faces whose corners meet

A face naming the same vertex twice covers no area, and Blender cannot hold one. The
import gives the repeated corner a copy of the vertex, and the export writes the copy as
the vertex it repeats, so such a face survives a round trip unchanged.
