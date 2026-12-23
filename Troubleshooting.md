# Troubleshooting

## Everything imported gray

The **Texture Folder** is not set, or does not point at the game's `maps` directory. See
**[[Installation and Setup]]**. The import says so when no texture folder is
configured, or when the folder set does not exist.

## A part of my car is missing in game, with no error

Almost always the **frame type**. The game looks a name up as a Dummy *or* as a Visual,
and a lookup for one never finds the other. Check the part's **Frame Type** in the object
panel against `LS3D-4DS-Dummy-Names.html`, and check the spelling — `DWHL` and `DWHR` are
upper case.

## Something I hid in Blender shows up in game

Hiding an object in Blender does not hide it in game. The export writes it all the same,
and warns, naming it. Delete it or take it out of the scene - or, to have it start
switched off in game, turn **Enable** off under **Frame Flags** in the object panel.

An object in a collection excluded from the view layer is refused rather than written:
Blender stops working out what such a collection holds. Tick its checkbox in the Outliner.

## My character's limbs bend but the body stays put

The mesh is not called **`base`**, or the armature is not standing at hip height. See
**[[Armatures and Skinning]]** — press **Set Default Mesh Origin**.

## The export says a model holds one skinned mesh

Eyes, a hat or a second body are set to **Single Mesh** or **Single Morph** as well, and
only the body should be. A part that moves with one joint is an **Object**, or a
**Morph** to keep its shape keys, hung on that joint with **Ctrl+P ▸ Bone** - tick
**Keep Transform** if it already hung from something, or it jumps. A part that bends with
the body is joined into it with **Ctrl+J**. Two characters go to two files: select one
character's mesh and armature, and export with **Selected Objects Only**.

## My mesh is parented to the armature, and the export says it has no Armature modifier

Parenting does not bind a mesh to its joints; the **Armature** modifier does, and Blender
does not bend the mesh without it. Add one (**Properties ▸ Modifiers ▸ Add Modifier ▸
Deform ▸ Armature**) and set its Object to the armature. On an imported character, set
its **Vertex Group** to `base` and turn **Invert** on: that group holds what each vertex
keeps with the body itself.

## Weighting my character drags the mesh out of shape

The skeleton was fitted by moving its joints in **Pose Mode**, so it is still *resting*
where it started - and Blender moves a weighted vertex by the step between the two. Press
**Set Rest From Pose** in the **4DS Model** tab before weighting. See
**[[Armatures and Skinning]]**.

## The export refuses my weights and the suggested fix does not clear them

Select the mesh and press **Fix Weights**. Blender's own Limit Total and Normalize All
can report that they finished and leave every vertex exactly as it was, which is why the
button exists. The two auto-fix switches that used to sit in the export dialog are gone -
the export only checks now.

**Fix Weights** itself refuses, and changes none of the selected meshes, while the
Armature modifier does not say how the mesh is shared, or while weight sits in a vertex
group that names no joint. A joint takes only the vertex group of its own exact name, so
paint on `hand_L`, or on a 3ds Max Biped's `Bip01 L Hand`, is not written. The message
names the group, and the joint it most likely belongs on: rename it, merge it in, or
delete it, then press **Fix Weights** again.

## A part lands somewhere else in game than in Blender

Read the export's warnings. An object placed by a constraint, one turned inside a parent
scaled unevenly, and a visual hung on the body mesh rather than on a joint each go into
the file in another place, or move another way, than the viewport shows, and each is said
with its fix.

## Two objects flicker into each other in game

Two switched-on copies with the same faces in the same place are both drawn. The export
warns about such a pair. Delete or move one, or turn **Enable** off on the one that should
start hidden, unless a mission script switches one of them off.

## A model exported with an earlier version will not import

The import says one of its face groups names a material the file does not have. An
earlier version of this add-on wrote a mesh with more than 65,535 triangles of one
material this way, and the file is broken. Export it again from its `.blend`: this
version refuses such a mesh and says how many triangles it has, so reduce it first - a
Decimate modifier, or a copy of the material on part of the faces.

## The import says the file is not a model, or is cut short

The message says what the file is. One of another kind goes in through its own entry
under **File ▸ Import**. A model of another game's version cannot be read: this add-on
reads Mafia's, version 29. A file cut short or damaged needs an undamaged copy, or an
export again from its `.blend`.

## Importing a movement track says there is nothing to move

A track hangs above a character's armature or a model's top object. Import the
character's `.4ds` (and its `.5ds`) first, then the `.tck`.

## My projector lights through a wall, or paints the outside of a mesh

It should not, and does not: a surface is painted only while it faces the projector. Two
things make it look as though it does. A receiver whose material is **two-sided** is
painted from either side, which is the game's own rule. And an object **sized by a
negative number** has every face on it turned around, so it takes paint on what looks
like its back - flipping the normals will not move that, because the size is what turned
them. See **[[Projectors]]**.

## My projector's picture comes out stretched

The volume's scale *is* the size of the projection, so a picture whose proportions it
does not share is squeezed to fit. Press **Fit Size To Texture** in the projector's panel
and pick which of the material's images the shape should follow.


## The export refuses and I do not understand why

Press **Check 4DS Scene** and read the whole report in the system console. Every refusal
is listed in **[[Checks and Messages]]** with what to do about it.

## The panels are not there

- The add-on is not enabled, or a Blender upgrade left it behind in the old configuration
  folder. Install it again.
- The **4DS Morph** tab says what is missing when the selected object is not a morph.

## An animation plays the wrong way round

A rotation of more than half a circle between two keys plays the short way in game. Tick
**Fix Long Rotation Turns** when exporting.

## My light does nothing in game

A light lights the sectors that **list it**, and that list lives in the mission's
`scene2.bin`, not in the model — so a light exported in a model never comes on by itself.
**[[Switching it on in game|Lights#switching-it-on-in-game]]** has both halves of what has
to agree, and the light panel says the same under **Switching It On in scene2.bin**.

The two that catch people: **Enable** off in the object's Culling flags, which also takes
the object out of collision and sound; and an **Animated Objects** count above zero with
no `.5ds` beside the model, which fails the whole model load and takes every `scene2.bin`
entry for it down too.

## Nothing here matches

Import a model the game ships that does the thing you are trying to do, and look at how
it is built. That reference is always right.
