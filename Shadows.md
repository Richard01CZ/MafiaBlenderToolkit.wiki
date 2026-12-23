# Shadows

A `.6ds` is the coarse mesh the engine casts shadows from: one piece per frame of the
model, carrying **geometry and nothing else** — no materials, no UVs.

## The Shadow Piece switch

A shadow piece is an **ordinary mesh** that you set aside as one. On any mesh that is not
one yet, the object panel offers a button at the top: **Use As Shadow Piece**.

Press it and the panel changes - every other 4DS setting disappears and all that is left
is a **Shadow Piece** box with the switch in it. That is deliberate, not a fault: a
shadow piece is not a frame of the model, so a frame type, a visual type and the flags
that go with them would mean nothing on it. Press the switch again to turn it back into
an ordinary mesh and get the rest of the panel back.

With it on, the mesh:

- is written into the `.6ds` beside the model and **never into the `.4ds` itself**, so it
  cannot be drawn twice;
- is matched to a frame of the model **by name**, exactly, case and all - that is how the
  engine knows what the piece is the shadow of. The game casts from the first piece of a
  name only, so the export warns about two pieces written under one name;
- carries **geometry only**. Materials, UVs and flags on it are ignored, because a `.6ds`
  has nowhere to keep them. The mesh is read as the viewport shows it, modifiers and all,
  and a face with more than three corners is cut into triangles.

> [!TIP]
> Give the piece the **same name as the frame it casts for**. With that model already in
> the scene the name is taken, so Blender adds `.001` - which is fine. The suffix is
> stripped when the piece is matched up, so `wheel.001` still belongs to `wheel`.

## Where a piece is written

A piece **hung on the frame it casts for** is written where it stands on that frame, so it
casts where the viewport shows it. Hang it keeping its place: select the piece, then the
object, and press **Ctrl+P ▸ Object (Keep Transform)**; for a joint, select the armature
instead, pick the joint in Pose Mode, press **Ctrl+P ▸ Bone** and tick **Keep Transform**.
Two things come out otherwise than Blender shows them. A piece on a joint with a **Joint
Scale** is cast a little off where it stands. A piece on a joint a constraint turns, such
as a neck aimed at `targetN`, is cast as the joint rests, as the game has it: over a body
on influence boxes alone, that turns it away from the body by the whole turn.

Any other piece is written by its own location, rotation and scale, which the game takes
as relative to its frame, and the export says how far from where it stands that makes it
cast. A piece for a skinned body is measured from the body's armature, which is where the
body's frame stands, so hang it on the armature.


## Making one

1. Model a coarse version of the shape - a few flat planes or a box is the usual thing.
   It is never drawn, so detail buys nothing.
2. Name it after the frame it belongs to, and hang it on that frame keeping its place, as
   above.
3. Turn on **Shadow Piece** in its object panel.
4. **File ▸ Export ▸ 6DS Mafia Shadow**.

A `.6ds` is a separate file living beside the model, not something inside it. Exporting
the model does not write one.

> [!NOTE]
> The **Shadow** frame type inside a `.4ds` is a different thing - a frame with no
> payload of its own. The shadow *mesh* is the `.6ds`.

## Bringing one in

**File ▸ Import ▸ 6DS Mafia Shadow** reads a `.6ds` and brings its pieces in as meshes
with the switch already on, each named after the frame it casts for. Importing the model
first and the shadow second puts the two side by side.

**Hang On Model Frames**, in the import dialog, parents each piece to the frame of the
model whose name it carries, which puts it where the game casts it; import the model
first. Off, every piece lands at the scene origin, which is literally what the file holds,
and the import says so when a piece's frame stands somewhere else in the scene. Either way,
a piece left as it came in is written back out with the file's own numbers.

