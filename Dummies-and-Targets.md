# Dummies and Targets

## Dummies

A dummy is a **named box** — a mount point for a wheel or a weapon, a spawn marker, a
script anchor. In Blender it is a cube empty with **Frame Type: Dummy**. The box is its
**Min** and **Max**, under **Dummy** in the object panel; the empty's own **Size** is never
written, and the export warns when the cube Blender draws is not the box.

The add-on outlines the box in the viewport (blue, red once selected), with a dot at its
middle and — when the box does not sit on its empty — a dashed line joining the two.

## Sizing a dummy

A selected dummy's box has a handle on each face and a bar on each of its twelve edges; a
bar moves the two faces that meet there. On a box that is small on screen the bars are left
out, so zoom in for them. What a drag changes is the **Handles** choice, in the dummy's
panel and in the **Dummy Boxes** box of the **4DS Model** tab:

| | What dragging a handle does |
|---|---|
| **Scale** | Scales the dummy. The opposite side stays where it is and the dummy stays in the middle of its box, which is how the game's own dummies are shaped. Whatever hangs from it is scaled with it. |
| **Box Only** | Changes the box alone. The dummy stays where it is, so its box can stand off to one side of it. |
| **Move** | Moves the whole dummy, its size unchanged. With snapping, it moves until the side you dragged meets what you point at. |

The handles snap the way the header's snap menu is set, to whatever it would bring Move
to and to the corners, edges and faces of other dummies' boxes as well, and snapping by
increment steps as Move does in that view. **Ctrl** turns snapping on or off while
dragging, **Shift** moves a tenth as far, and **Esc** puts the dummy back. The viewport's
header shows the size, or the move, and what the handle has landed on.

The game takes a dummy's own position for the middle of its box in several places. When
the box stands off to one side, the panel says so and offers **Center on Box**, which moves
each selected dummy to the middle of its box and leaves the box, and whatever hangs from
the dummy, where they are. A dummy with an animation is left as it is, since the animation
would put it back.

## The names the game looks for

Most of a vehicle is dummies with particular names, and the game looks each one up by
**name and frame type together**. `LS3D-4DS-Dummy-Names.html` in the repository lists
every one, the type it has to be, where it has to sit, and what happens when it is wrong.

Two are searched in one place only: `BALLAST*` beneath `BODY`, and `WINDOW*` beneath its
own door.

## Targets

A target is a plain-axes empty holding a **list of links to other frames by name**. The
game uses them for aiming: the frames in the list are turned to face the target.

The list is in **Properties ▸ Object ▸ 4DS Object Properties**:

| | What it does |
|---|---|
| **Add Target**, **Add Target Link** | Type a frame name and add it to the list. Use `armature:bone` to link to a bone. A target links to at most 255 frames. |
| **Remove Target Link** | Take the selected link out. |
| **Aim At This Target** | Whether the links do anything. Off still writes them, but stops them steering - useful while an animation turns those objects itself. |
| **Flags** | What the target does to the frames it links: look at it, follow its rotation, its position, its scale. |

A link whose destination is not being exported is dropped with a warning naming it and
saying why — a joint renamed, an object or armature gone or not selected, or a link to
something that is not a frame of its own — rather than silently writing a dangling
reference.

Blender shows each link with a Track To the add-on makes on the frame it steers. The game
does the same for a model it only places, but switches a character's `targetN` and
`targetE` off when it sets the character up, so a character's neck stays as it rests. A
Track To made by hand toward a target is not a link: in game nothing turns, and the export
says so.

> [!NOTE]
> **Ignore Target Frames**, in the **5DS Animation** tab, calls every target off at
> once. A target's aiming beats whatever an animation says, so it has to be possible to
> switch the lot off while animating. It changes nothing that is written.

