# Other Frame Types

Everything the Add ▸ 4DS menu builds that has a page of its own elsewhere is linked from
**[[Home]]**. These are the rest.

## Occluders

A closed, invisible volume that hides what is behind it. Its own page:
**[[Occluders]]**.


## Billboards

A quad that turns to face the camera: freely, or around one axis. The Add menu builds the
upright kind, turning around the vertical axis, which is the usual one.

**Rotation Mode** picks whether it turns on every axis or around one fixed axis, and
**Rotation Axis** is that axis - X, Y or Z - used by the single-axis mode.

A billboard is also the only visual type that can use the material's **Dummy Frame**
environment mapping, which pins a reflection across a dummy's own box and lets the
billboard's turning decide which part of it shows. It needs a Dummy-type **sibling**
under the billboard's own parent - **[[Materials#dummy-frame-mapping|Dummy Frame
mapping]]** has the whole of it, step by step.

## Mirrors

A surface that reflects, carrying:

- an **authored bound** the game culls it by, which it trusts rather than measuring the
  mesh, and
- a **view box** saying what the mirror is allowed to reflect — four numbers on the
  mirror, dragged face by face in the viewport or sized with **Fit View Box**.

The panel says which way the surface points: **facing**, **back** or **tilted**. A mirror
facing the wrong way reflects from behind.

**What It Reflects**, in the **Mirrors** box of the **4DS Model** tab, outlines what the
mirror would reflect in game. The game's own two tests are made, in its own order: an
object whose bound sphere is further off than the mirror's reach and its own together
cannot touch the view box, and whatever survives that is tested corner by corner against
the box on every axis. What they catch is outlined in the view box's own color, fainter,
since there can be a roomful.

The same box carries **View Box In Front** and **Solid**, which draw the view box over
the model and fill its faces.

A mesh switched to **Mirror** through the Visual Type dropdown is now given a view box it
can use. It used to get the property defaults, which are three axes of no length: not
drawn at all, all six handles on top of one another at the object's origin, and nothing
that could be dragged to open it up again.

The mirror's own numbers sit beside the boxes:

| | What it is |
|---|---|
| **Color** | The tint the reflection is drawn through. |
| **Active Range** | How far away the mirror still reflects. |
| **Center**, **X Axis**, **Y Axis**, **Z Axis** | The view box, as a middle point and three axes, each reaching from the middle to one face. Editable by hand here, or dragged by the six handles in the viewport, or fitted with **Fit View Box**. A handle moves its own face alone; **Ctrl** steps it by the viewport grid's step and **Shift** moves it a tenth as far. |

The panel also says which way the surface points - **facing**, **back** or **tilted** -
and warns when the view box sits behind the mirror surface, where it would reflect
nothing.

## Lens flares

A stack of textured quads drawn along a line from a light. In Blender it is an empty drawn
as a **Sphere**, and that shape is what makes it a flare.

**One element** is a lamp: it is drawn at the object's own position, growing and fading
with distance. **Two or more** make a directional flare - the object's position is then
read as a *direction*, and the elements are spread along the line running from the middle
of the screen out towards it.

The elements are a list in **Properties ▸ Object ▸ 4DS Object Properties**:

| | What it does |
|---|---|
| **Add Flare Element**, **Remove Flare Element** | Add to or take from the list. |
| **Move Flare Element** | Reorder it - the order is the order they are written. |
| **Axis Offset** | Where the element sits along the flare's line. |
| **Element Material** | Shows the selected element's material settings inline, so a flare can be built without leaving the panel. |

Each element **needs a material**: the export refuses a flare with an element that has
none, and one with no elements at all — which is what a light becomes when its
**Display As** is set to Sphere, and the message says so. A flare holds at most 255
elements. **New 4DS Material** beside the picker makes one set up the way the game reads
it.

**Add ▸ 4DS ▸ Sun Flare (preset)** builds the one the game's daytime skies carry,
materials and all.


## Projectors

A volume that paints a texture onto whatever falls inside it — a headlight, a lamp pool,
a tire track. Its own page: **[[Projectors]]**.

## Lights

The game's own light, with a falloff band and cone angles a Blender light cannot hold, so
it is an empty with a panel of its own. A light in a model does nothing until the
mission's `scene2.bin` names it. Its own page: **[[Lights]]**.

## Cameras

A camera position, and nothing else: a frame the game can put the view at. In Blender it
is a plain-axes empty with **Frame Type: Camera**, and only where it stands is written.
Blender's own camera objects are left out of the model.

## Emitors

A particle emitter. The mesh **is the particle** it spawns, copied once per particle —
not the shape of the emitter. How fast, how many, how big and what color are not in the
format: the game sets them in code, and only an emitor placed in a mission's own scene
spawns anything at all.
