# Sectors and Portals

## Sectors

A sector is a **room**: a closed mesh with its normals facing **inward**, which the engine
tests points against to know where you are. **Add ▸ 4DS ▸ Sector** builds one.

The export refuses a sector that:

- does not enclose a volume,
- is not closed (it names how many open edges there are), or
- has outward-facing normals.

## Portals

A portal is the **opening between two sectors**: a flat outline of at most **eight
corners**, parented to its sector and named after it with `_portal1`, `_portal2` and so
on. **Add ▸ 4DS ▸ Portal** builds one on the selected sector.

The eight-corner limit is real — the outline is stored in a fixed slot of eight, so a
ninth does not fit.

## Their own switches

Sectors and portals carry a panel of their own. Two bits belong to the engine and are
refused on export if you set them: the **Parsing** and **Prepared** bits, which the game
sets at load time for its own bookkeeping.

> [!TIP]
> A mission scene is the best reference: import one, and look at how its sectors and
> portals are arranged.
