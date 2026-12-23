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
digits change - they are the counter, so the name you set is frame 00, and two digits
means 100 frames is the ceiling.

| | What it does |
|---|---|
| **Frames**, **Frame Time**, **Loop Back To** | How many frames, how long each is held, and which frame it returns to. A loop-back of -1 picks a frame at random each interval. |
| **Info** | Shows exactly how the frame files have to be named, worked out from the name you have set. |
| **Fix Frame Files** | Renames the files on disk into the form the game reads. |
| **Fix Texture File** | Offered where one file of the sequence is written in a way the game misreads. |
| **Pause** | Stops the preview cycling in Blender. It changes nothing that is written. |

The panel says which files it expects and how many of them it found.


The environment texture has the same three settings again - **Env Frames**,
**Env Frame Time**, **Env Loop Back To** - on a channel of its own. **Anim Diffuse**
switches both channels on, and **Anim Alpha** steps the alpha texture along with the
diffuse one; see **[[Material Flags]]**.

> [!NOTE]
> A model holds **file names**, not textures. Anything you use has to exist in the game's
> `maps` folder under that name, and the export warns about any that do not - and about an
> image packed into the `.blend` or never saved, two different images of one name, and one
> changed since the game saved a converted copy of it in the `maps` folder. The game loads
> that copy as long as the size is the same, so delete it and the game makes a new one.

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
choice. The three **Planar** modes project from world position, so the picture stays put as
the object moves - except on a plain Object, which works its place out once, when it is
first drawn, and carries the picture with it from then on. The sixth, **Dummy Frame**, is
unlike all of them.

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

Every bit of the material word is listed in **[[Material Flags]]**, grouped by subject.
Bits the engine keeps to itself are written back exactly as they came in.

## The preview and your own nodes

The preview in Blender is a node setup the add-on builds for the material. A material
that had nodes of its own keeps them: they are set aside in a frame labeled *Set aside:
this material's own nodes*, below the preview, and the preview's output is the one drawn.
Only Blender's starting pair, a Principled BSDF and a Material Output, is thrown away.

The export reads the 4DS boxes alone. A material that shows an image only through
Blender's own nodes, with its 4DS Diffuse Texture empty, is drawn untextured in game, and
the export says so: pick the image as **Diffuse Texture** in the 4DS Material Properties
panel, saved as a BMP or TGA first if it is another kind.

## Making and clearing materials

| | What it does |
|---|---|
| **New 4DS Material** | Makes a material already set up the way the game reads one. It is the **+** beside any material picker in the 4DS panels, including a projector's and a flare element's, which have no material slot of their own. |
| **Clear Material Slots** | Empties an object's material slots. In the right-click menu of the material list. |

