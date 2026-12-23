# Sectors and Portals

## Sectors

A sector is a **room**: a closed mesh with its normals facing **inward**, which the engine
tests points against to know where you are. **Add ▸ 4DS ▸ Sector** builds one.

Picking **Frame Type: Sector** on a closed, convex mesh turns its faces inward, since
Blender builds every mesh with them facing out. Pick another frame type in the same
session and they are turned back outward, and the status bar says so - unless another
object still uses that mesh as a sector.

The export refuses a sector that:

- does not enclose a volume,
- is not closed (it names how many open edges there are), or
- has outward-facing normals.

A sector, like a portal, carries no materials: the export leaves them out and says so,
and **Clear Material Slots** in **4DS Material Properties** takes them off.

## Portals

A portal is the **opening between two sectors**: a flat outline of at most **eight
corners**, parented to its sector and named after it with `_portal1`, `_portal2` and so
on. **Add ▸ 4DS ▸ Portal** builds one on the selected sector.

The eight-corner limit is real — the outline is stored in a fixed slot of eight, so a
ninth does not fit. A sector holds at most 255 portals.

A portal keeps **Frame Type: Sector**: its name and the sector it hangs from are what
make it a portal. One named as a portal but set to another frame type is written as that
type, and its sector gets no portal; the export warns about it. A Sector-typed mesh of
fewer than four faces under a sector without the `_portal` name is refused, and the
message gives the name it needs.

## A portal's own settings

Besides the outline itself, a portal carries four numbers and a few switches in
**Properties ▸ Object ▸ 4DS Object Properties**:

| | What it is |
|---|---|
| **View Distance** | How far the game keeps looking through this opening, in meters. The file stores the *square* of it, which the panel also shows as **Raw Value (squared)** when raw flag values are switched on. |
| **Second Range** | The portal's other stored range. |
| **Enable** | The opening can be seen through. Off seals it like a solid wall and the sector beyond is not drawn. Enabling one side enables the matching portal on the other. |
| **Far Cull** | Past the View Distance, stop looking through this opening at all. Without it the sector behind is still drawn, as barely visible. |
| **Imported Plane Normal**, **Imported Plane Distance** | The plane the file carried, kept for reference. The export recomputes the plane from the outline itself, so reshaping the portal is enough - these are not what gets written, and the panel says so. |

## A sector's own switches

| | What it does |
|---|---|
| **Occluder** | Use the sector's own shape to hide what is behind it, without a separate hull. See **[[Occluders]]**. |
| **Skip Nested Objects When Barely Visible** | Cuts the sector's contents back while it is only glimpsed through a small opening. Never used by the game. |
| **Echo Settings Pending** | Says the sector's echo settings have not been applied yet. |
| **Group Mask** | The sector's second flag word, kept as found. |

Two bits belong to the engine and are **refused on export** if you set them: **Parsing**
and **Prepared**, which the game sets at load time for its own bookkeeping. The rest of
the word is the engine's own state - what has been visited, what is fading, which of its
own four sectors this is - and is written back exactly as it came in.

A portal carries engine state of its own in the same way. Two are worth knowing about
because the export warns when they are saved on: **Occluded**, which the game only clears
while an occluder pass runs, so a portal saved with it on can stay blocked in a sector
that has no occluders; and **Divides Sector**, which makes the game report a fault that
is not there.


## Seeing them in Blender

A sector is drawn as a wireframe in **cyan** and a portal in **purple**, and the
**Sectors** box in the **4DS Model** tab carries a pair of switches for each:

| | What it does |
|---|---|
| **Solid** | Shows the faces rather than the wires. A sector is filled by its own display; a portal is drawn filled by the overlay, which is what lets it keep its place in the depth of the scene. |
| **In Front** | Draws them over whatever stands in front of them, so a room can be seen from outside the building. |

Their colors are shown by setting the viewport to color objects **by object**, which is
what a sector's cyan and a portal's purple live on - a viewport colors by material until
it is told otherwise, so filling either of them asks for that once.

A portal lies flat in a wall of the sector it belongs to, so the two surfaces are in the
same place and would fight over every pixel. A filled portal is brought a hair toward
whoever is looking - not into the room, because it has to win that wall from either side
of it - and it is drawn both ways round, since a portal has no front: in the file it is a
ring of points and the plane they lie in, with no faces at all, and the game walks the
same portal from either side.

What a sector shows follows the scene as it changes. Whether a sector-typed mesh counts
as a portal comes from its name and the sector it hangs off, and both can change at any
moment, so parenting one under a sector or renaming it is picked up straight away, and so
is opening a file saved before these switches existed.


> [!TIP]
> A mission scene is the best reference: import one, and look at how its sectors and
> portals are arranged.
