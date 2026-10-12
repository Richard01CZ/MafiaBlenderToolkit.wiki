# Materials

A material is one 32-bit flag word, some colors, an opacity and up to three textures. The
panel is in **Properties ▸ Material ▸ 4DS Material Properties**.

## The three boxes

| Box | What it is |
|---|---|
| **Diffuse** | The texture the surface is painted with. **Use Diffuse Texture** must be on for it to be read at all. |
| **Alpha** | A second texture holding transparency, switched on with **Use Alpha Texture**. |
| **Environment** | A reflection texture, blended over the diffuse by the environment ratio. |

## Draws as

The panel says, in words, what the game will do with the combination you have set:
opaque, blended at some opacity, cut out by a color key, added, and so on. It is worked
out the way the engine works it out, so it is the quickest way to see whether the
switches mean what you wanted.

## Color keys

A color-keyed material cuts away every pixel of one color — the game's usual way of
making a fence, a sign or a railing. Switch on **Color Key** and the add-on reads the key
color out of the texture's own palette when it is a paletted BMP, which is what the
game's textures are. The preview in Blender cuts exactly what the game cuts.

## Animated textures

A material can play a sequence: `FIRE00.BMP`, `FIRE01.BMP` and on. Only the last two
digits change, and the count and period live on the material. The panel says which files
it expects and how many it found, and offers **Fix Texture File** where one of them is
written in a way the game misreads.

> [!NOTE]
> A model holds **file names**, not textures. Anything you use has to exist in the game's
> `maps` folder under that name, and the export warns about any that do not.

## Environment mapping

The third texture box is a reflection: a picture laid over the diffuse one, with its own
switch, its own blend and its own way of working out where on the picture each part of
the surface lands.

| Setting | What it is |
|---|---|
| **Use Environment Texture** | The box's own switch. Nothing in the box is written without it. |
| **Env Blend Type** | How the reflection is mixed into the surface below. |
| **Env Mapping Mode** | How the coordinates are worked out - see below. |
| **Env Intensity** | How much is mixed in, 0 to 1. **Only Blend by Amount reads it**; Blend by Alpha uses the surface's own transparency, and Multiply, Multiply Twice and Add have nowhere to put it. It is kept and written whichever blend is set, so a file's own value comes back unchanged. |
| **Env Tiling** | How many times the reflection repeats across the surface. |

**The blends**: *None* (wrong with the texture on - the game has no blend for it and
draws the reflection however the surface before it was left, so it can change from frame
to frame), *Blend by Amount*, *Blend by Alpha*, *Multiply*, *Multiply Twice*, *Add*.

**The mapping modes**: the two **Reflect** modes follow the camera and are what chrome
and glass use - *Reflect XY*, with Z as the pole, is the upright sphere map and the usual
choice. The three **Planar** modes project from world position and stay put as the object
moves. The sixth, **Dummy Frame**, is unlike all of them.

## Dummy Frame mapping

The other five modes work out the reflection from the camera or from where the surface
stands in the world. Dummy Frame instead measures **where the surface stands inside a
dummy's own box**, and uses that as the place on the picture. Because a billboard is
turned to face the camera every frame, its corners sweep through that box as you move
around it - so the part of the picture it shows changes with the viewing angle. That is
what the mode is for.

> [!IMPORTANT]
> **Billboards only.** The billboard is the only visual type that hands the game a
> reference dummy. An ordinary mesh, a morph and a skinned mesh all hand it nothing, and
> with nothing to measure against the game writes no coordinates at all - it does not
> fall back to another mode. Setting Dummy Frame on anything but a billboard is wasted.

### Exactly where the picture goes

The picture is pinned across **one unit of the dummy's own local space**:

- it starts at the **dummy's origin** - that corner of the picture, not its middle;
- **one unit along the dummy's local +Y** is the width of the picture;
- **one unit up the dummy's local +Z** is its height, with the bottom of the picture at
  the origin;
- anywhere outside that square **clamps** to the edge, so a corner that leaves it smears
  the border pixel rather than repeating.

Two things follow that catch people out. The dummy's **scale is what sizes the square**,
so scaling the dummy scales the mapping. And the dummy's **box numbers are not read** -
only its transform is - so the extents shown in the dummy's own panel make no difference
here.

### Building one, step by step

1. **Make a parent frame** to hold both pieces. Any frame can be one. The billboard and
   the dummy have to be **siblings** under it - the game looks nowhere else.
2. **Add the billboard**: `Add ▸ 4DS ▸ Billboard`, parented to that frame. Set its
   **Rotation Mode** - all axes, or around one. See **[[Other Frame Types]]**.
3. **Add the dummy**: `Add ▸ 4DS ▸ Dummy`, parented to the **same** frame. Make it the
   only dummy there; see the note below if it cannot be.
4. **Place and scale the dummy** so the square from its origin, one unit along its local
   +Y and one unit up its local +Z, covers where the billboard's corners sweep as the
   camera moves around it.
5. **On the material the billboard's mesh uses**: switch on **Use Environment Texture**,
   set **Env Mapping Mode** to **Dummy Frame**, choose an **Env Blend Type** the game can
   draw - anything but None - and set the **Environment Texture** image. With Blend by
   Amount, set **Env Intensity** as well.
6. **Export and look in game.** This one cannot be judged in Blender; see below.

> [!NOTE]
> **With more than one dummy under that parent**, the game takes the **last one written**,
> not the first. It walks the parent's list of children, and children are pushed onto the
> front of that list as the file loads, so the list runs backwards. Written order is your
> scene's own object order, so the most recently added dummy wins. Easier not to rely on
> it: keep one dummy under that parent.

### What you will see

**In Blender, not the real thing.** The preview stands this mode in as a flat projection,
because nothing in Blender turns a billboard to face the view and there is no dummy
projection in the preview path. Treat the Blender look as a placeholder and judge it in
game.

**In game**, the billboard shows a window into the environment texture that moves with
the viewing angle, holding at the edge of the picture once a corner leaves the dummy's
square.

> [!TIP]
> No material the game ships uses this mode, so there is no original to copy. If it draws
> nothing, check the three things in order: the visual type really is Billboard, there
> really is a Dummy-type sibling under the same parent, and the blend is not None.


## Flags

Every bit of the flag word is listed in **LS3D-4DS-Flag-Usage.html** in the repository,
with how many of the game's own models actually set it. Bits the engine keeps to itself
are written back exactly as they came in.
