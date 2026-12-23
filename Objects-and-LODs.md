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

The suffix is the whole rule — nothing else marks them — and it is exact: lower case, and
numbered from `_lod1` without a gap. A mesh named nearly right, `prop_LOD1` or a
`prop_lod3` with no `prop_lod2`, is written as a mesh of its own on top of its base, and
the export says what to rename it to. A mesh holds at most ten levels: itself and `_lod1`
to `_lod9`.

> [!NOTE]
> A LOD chain is **one frame** in the file carrying several meshes. Blender shows them as
> parent and children because that is the only way to hold several meshes in one place.

The game draws every level where its base is, so a level standing anywhere else is
brought over onto the base as it is written, so the game shows it where the viewport
does. Whatever hangs from a level hangs from its base. With **Selected Objects Only**,
select the base along with its levels: a level whose base is left out would go out as an
object of its own, and is refused.

## Switch distance

Each level, the mesh itself included, carries the distance it is **drawn up to**, in
**Properties ▸ Object ▸ 4DS Object Properties**. The game draws the first level whose
distance reaches as far as the camera is, so the mesh comes first with the shortest
distance — 10 m, say — each coarser LOD a larger one, and the last LOD 0, which means it is
drawn at any distance. A last level above 0 makes the model disappear beyond it. The export
warns about a level the game would never show.

| | What it is |
|---|---|
| **Switch Distance** | The distance in meters. This is the one to set. |
| **Raw Value (squared)** | The stored value, which is that distance *squared* - the game compares it against a squared camera distance and never takes a square root. Shown when **Show Raw Flag Values** is on in the add-on's preferences, so a file's own number can be read; the meters field is the one to edit. |


## Instances

Two objects sharing one Blender mesh are written as an **instance**: the first carries
the geometry, the second names it and carries nothing but its own transform. The object
panel says which it is, and which object it is an instance of.

Some frames cannot be instanced, and a mesh with LOD levels of its own is written in full
instead. So is an object whose modifiers, or materials linked to the object rather than to
the mesh, make it look unlike the others sharing its mesh: an instance repeats its source
exactly. A shared mesh that is empty is never an instance; each object using it is written
as a frame with no mesh. The panel says so when any of this happens, rather than doing it
silently.

## Faces whose corners meet

A face naming the same vertex twice covers no area, and Blender cannot hold one. The
import gives the repeated corner a copy of the vertex, and the export writes the copy as
the vertex it repeats, so such a face survives a round trip unchanged.
