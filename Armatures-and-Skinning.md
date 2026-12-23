# Armatures and Skinning

> [!IMPORTANT]
> Two things decide whether a character works at all: its mesh has to be called
> **`base`**, and its armature has to stand at **hip height**, held in the armature's
> **Delta Transform**. The game's animations move the body through the frame of that name
> and only turn the joints. Get either wrong and the limbs bend while the body stays
> standing through a crouch or a roll, or the whole character floats.

## 1. The skeleton

**Add ▸ 4DS ▸ Character Skeleton (preset)** builds Tommy's: eighteen joints in the order
the game numbers them, standing at the default mesh origin, with the character's usual
extra frames — `notify` for animation cues, `gun1`, `gun2`, `blnd` and `targetN`.

**Add ▸ 4DS ▸ Joint** adds a single joint at the 3D cursor, on a new armature or the one
you have.

## 2. The mesh

A character is one armature and one body mesh. Name the mesh `base`. Set **Visual Type:
Single Mesh** — or **Single Morph** if it has shape keys. Give it an **Armature** modifier
whose Object is the armature: the modifier is what binds the mesh to the joints, and a
mesh parented to the armature without one is refused. Parenting it as well does no harm,
but it changes nothing in the file. Its own origin can be anywhere.

The armature's own Location, Rotation and Scale stay cleared. Where it stands, at hip
height, is its **Delta Transform**, and that is the place the file gives the body. An
armature moved as an object is refused, and the message says by how much. An armature
parented to its own body mesh is refused too.

If the armature is not standing where it should, press **Set Default Mesh Origin** in the
**4DS Model** tab. It works the place out from the character's own skeleton — a little
above the point midway between its `l_thigh` and `r_thigh` joints — so a character of
another size stands at its own hip height, not Tommy's. It also puts right an armature
moved as an object: its own Location, Rotation and Scale are cleared, and nothing moves
on screen.

With **Selected Objects Only**, select the armature along with the mesh. Left out, its
joints would be too, and the export refuses rather than write a skin that bends nowhere.

## 3. Weights, or influence boxes

The game plays vertex weights under two rules: **at most two joints per vertex**, and
those two have to be **a joint and its own parent**. On top of those, every vertex's
weights have to **total 1.0**. The export refuses a mesh that breaks any of them, once for
each rule, with how many vertices and one of them for an example; the console lists every
one. **Fix Weights** puts all three right.

Two ways to get there:

- **Paint them yourself**, one vertex group per joint. Painted weights are exported
  exactly as they are.
- **Let the boxes make them.** Every joint carries an *influence box* — a box across the
  limb saying which vertices it moves. A joint with no painted weights is written the
  weights its box makes. This is how the game's own models were built.

A joint takes the vertex group of **its own exact name** and nothing else. Weight left in a
group that names no joint — a joint renamed since, or a 3ds Max Biped's `Bip01 L Forearm` —
is not written, and the export names the group and, where it can tell, the joint it belongs
on. Keep the game's own joint names, too: the game looks a person's `back1`, `back3`,
`neck` and the `l_` and `r_` thigh, shin, foot, arm, elbow and hand up by name, and a
person missing one can crash the game when it is shot at. The export warns about it.

## Working with the boxes

| Tool | What it does |
|---|---|
| The handles, in Pose Mode | Six gray ones on the box's faces resize it, three arrows slide it, three rings turn it. Each kind keeps its own distance on screen, so a small box is still easy to hit. **Ctrl** steps a face or an arrow by the viewport grid's step and a ring by 5 degrees; **Shift** moves any of them a tenth as far. Either key counts held down before grabbing, too. |
| **Set Rest From Pose** | Makes the pose the skeleton. Fit a skeleton by moving its joints in Pose Mode and it is still *resting* where it started - and Blender moves a weighted vertex by the step between the two, so weighting the mesh would drag it about by exactly as far as each joint was moved. Press this before weighting. Constraints are left muted while it runs, so a Track To or an IK cannot be baked into the rest pose. |
| **Fix Weights** | Puts all three weight rules right, on the selected meshes, in the one order that works: a vertex is cut to its two strongest influences, an unrelated pair is cut to the stronger of the two, and then every vertex's weights are settled to total 1.0. Doing it in any other order undoes itself. It says what it changed, and pressing it again on a clean mesh says there is nothing to put right. It asks every selected mesh before it changes any, and refuses, changing nothing, while the Armature modifier does not say how the mesh is shared, or while weight sits in a vertex group that names no joint - the message says whether to rename that group, merge it into its joint's, or delete it. |
| **Resize**, **Move**, **Turn** (4DS Model tab) | Three switches under **Handles**, each on its own, so you can have the arrows without the rings. All three start on. |
| **Fit Influence Box** | Builds one the way the game's own sit: on the joint, aimed at the joint below it, reaching a fifth of the way there, as wide as the mesh around it. |
| **Add Influence Box**, **Remove Influence Box** | Give the selected joint a box, or take its box away. A joint with neither a box nor painted weights is refused on export. |
| **Add Missing Influence Boxes** | Gives every joint of the armature that has no box the default one, in a single press. |
| **Make Weights From Boxes** | Paints what the export would make, so you can see it and change it. Pressing it changes nothing about what gets written. |
| **Clear All Weights** | Empties the groups and leaves their order alone, so the joints keep their numbering. |
| **Influence Boxes**, **In Front**, **Solid**, **Joint Size**, **Skeleton** | Viewport switches only - none of them change what is written. See **[[Viewport and Overlays]]**. |

> [!IMPORTANT]
> **The handles on a selected joint belong to its influence box, not to the joint.** They
> appear on the joint you picked, which is the natural reading and the wrong one. Move the
> joint itself with Blender's own shortcuts - **G**, **R**, **S**.

## 4. Eyes, hats and the face

A part that moves with one joint — eyes, a hat, glasses — is a separate mesh of Visual Type
**Object**, or **Morph** to keep its shape keys, hung on that joint: select the part, then
the armature, pick the joint in Pose Mode (`neck` carries the head) and press **Ctrl+P ▸
Bone**. A part that already hangs from something — anything that came in with a model
does — jumps by its old parent's place unless you tick **Keep Transform** in the Adjust
Last Operation panel. A part that bends with the body is joined into `base` with
**Ctrl+J**.

The neck is drawn turned toward `targetN` by its target link, but the game switches a
character's targets off when it sets the character up, so the joint is written as it
rests. A part on such a joint goes into the file where it sits against the body as
Blender draws it: with a head Blender bends along with the turned joint, as painted weights
do, the two come out resting together; with a head Blender leaves unbent, as influence
boxes alone do, the part goes in where you see it.

While a skinned mesh is read for the file, every bone constraint is held off, so a
turned neck is never baked into the vertices.

Hung on `base` or on the armature itself, a part follows no joint: it moves with the body
as a whole, and by its own animation if it has one, but never turns with the head.

Speech moves the face through the morph groups of `base`: three groups, each a basis and
four targets, as every character the game ships has them. The export warns about morph
groups on `base` laid out any other way.

## The limits

- **64 joints** below a skinned mesh. The game gathers no more. Its own characters use 25
  at most.
- **One skinned mesh per model.** A scene holding two characters is written one character
  to a file: select one character's mesh and armature, and export with **Selected Objects
  Only**.
- A vertex the mesh keeps for itself holds its share in the vertex group the Armature
  modifier's **Vertex Group** field names, with **Invert** on — `base`, on an imported
  character. With no such vertex, leave the field empty.
- An armature with **no skinned mesh** is a skeleton of joints alone, hung straight from
  what the armature hangs from, so it has to stand exactly there. One standing off it is
  refused.
