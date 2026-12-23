# Occluders

An occluder is an invisible **closed volume** that hides whatever is behind it. The
engine tests what it is about to draw against the occluders in the sector and skips
anything fully behind one, so a building's walls can save the whole street behind them
from being drawn.

**Add ▸ 4DS ▸ Occluder** builds one.

## What it is

A bare hull: **vertices and triangles, nothing else**. An occluder carries no materials
and no UVs, so material settings on one never reach the file, and the export says so.
**Clear Material Slots**, in **4DS Material Properties**, takes them off. It is never
drawn.

The rule is the same as a sector's: it has to be **closed**. The export refuses one that
is not, and says how many open edges it found.

## Building one

1. **Add ▸ 4DS ▸ Occluder**, or set **Frame Type: Occluder** on a mesh you already have.
2. Keep it **simple and closed** - a box or a slab is the usual shape. Every triangle
   costs time on every frame it is tested against.
3. Keep it **inside** the thing it stands for. An occluder that pokes out through a wall
   hides what is on the other side of that wall, and things vanish that should not.
4. Press **Check 4DS Scene** before exporting - that is where an unclosed hull is caught.

## In the viewport

An occluder is drawn as a wireframe in its own color, so it can be seen through and
placed inside the geometry it belongs to. Nothing about it is drawn solid, because the
game never draws it either.

## A sector can be its own occluder

A sector carries an **Occluder** switch of its own, which uses the sector's shape to hide
what is behind it without a separate hull. See
**[[Sectors and Portals|Sectors-and-Portals#a-sectors-own-switches]]**.
