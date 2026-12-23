# Checks and Messages

**Check 4DS Scene**, at the top of the **4DS Model** sidebar tab, runs every check the
export runs and writes nothing. Press it before a long export, and after anything you are
not sure about.

**Errors stop the export and nothing is written.** **Warnings** let it through and say
what changed. A message's fix sits right under it: the summary lists the errors first,
each message in a box of its own, and a fix already given reads *To fix: the same as
above.* The console prints `To fix:` under each message.

## The refusals

### Characters and weights

| What it says | What to do |
|---|---|
| **A model holds one skinned mesh**, and N are set to Single Mesh or Single Morph | The body is the one skinned mesh. A part that moves with one joint - eyes, a hat, glasses - is an **Object**, or a **Morph** to keep its shape keys, hung on that joint: select the part, then the armature, pick the joint in Pose Mode (`neck` for the head) and press **Ctrl+P ▸ Bone**. If the part already hung from something, tick **Keep Transform** in the Adjust Last Operation panel, or it moves. A part that bends with the body is joined into it with **Ctrl+J**. Two armatures are two characters: export each to a file of its own with **Selected Objects Only**. See **[[Armatures and Skinning]]**. |
| Mesh is set to Single Mesh and parented to the armature, **but has no Armature modifier** | The modifier is what binds a mesh to its joints; parenting does not. Add one (**Properties ▸ Modifiers ▸ Add Modifier ▸ Deform ▸ Armature**) and set its Object to the armature. If a vertex group holds what each vertex keeps with the body itself - `base` on an imported character - set the modifier's **Vertex Group** to it and turn **Invert** on. A modifier with no Object, a Vertex Group field naming a group the mesh does not have or a joint's own group, and a level of detail bound to another armature than its base are each refused in their own words. |
| Mesh is set to Single Mesh **but is not bound to an armature** | Give it an Armature modifier pointing at the character's armature, or make it an **Object** - a **Morph**, if it has shape keys. |
| Mesh is a Single Mesh bound to an armature that **is not selected** | With **Selected Objects Only**, select the armature as well: without its joints no part of the mesh would bend in game. |
| Vertices have **more than 2 joint influences**, are weighted to **two influences that are not a direct parent-child pair**, or have **joint weights whose total is not 1.0** | The three rules the game plays weights under, each said once per mesh with one vertex as an example; the console lists every vertex. Select the mesh and press **Fix Weights** in the **4DS Model** tab, which puts all three right in the order that works. Blender's own Limit Total and Normalize All do not always clear them - they can report that they finished and leave every vertex exactly as it was. |
| Vertices have **part of their weight in the vertex group** G, which **names no joint** | A joint takes the vertex group of its own exact name and nothing else, so that weight is not written. Rename the group after its joint, merge it into the joint's group (the message says how), or delete it and press **Fix Weights**. Fix Weights refuses while weight sits in such a group, or while the Armature modifier does not say how the mesh is shared, and then changes none of the selected meshes. |
| Armature **has been moved as an object** | A character's place in its model is the armature's Delta Transform; its own location, rotation and scale are left for the game's animations. Clear the move if it was a mistake (**Object ▸ Clear ▸ Location, Rotation and Scale**). To keep it where it is, press **Set Default Mesh Origin**: the move goes into the Delta Transform and nothing moves on screen. |
| Armature **is parented to** the mesh it bends | The body's frame is where the armature stands, so the armature cannot hang from it. Select the armature and press **Alt+P ▸ Clear and Keep Transformation**. |
| Armature **has no skinned mesh**, and stands off what its joints hang from | A skeleton on its own stands for no frame, so the offset would be lost. Select it and use **Object ▸ Apply ▸ All Transforms** (after **Apply ▸ Parent Inverse**, when it hangs from something). For a character's skeleton, give it its body instead: named `base`, Single Mesh or Single Morph, with an Armature modifier pointing at the armature. A mesh with such a modifier but a rigid visual type is refused for the same reason: set it to **Single Mesh**. |
| Joint **has no influence box and no weights** | Paint weights for it, or give it a box and press **Fit Influence Box**. |
| **Single Mesh has shape keys** | Shape keys are morph targets: set the Visual Type to **Morph** or **Single Morph**. |

### Morphs

| What it says | What to do |
|---|---|
| Morph group: its basis or a target **names the shape key** K, which the mesh **does not have** | A shape key renamed in the Shape Keys list drops out of its group this way. In the **4DS Morph** tab, point the target at one of the mesh's shape keys again, or remove it from the group. |
| A level of detail **has none of the shape keys its morph groups use**, while one after it has them | Give it the same shape keys under the same names, or take them off the levels after it, so that only the first levels change shape. |

### Names and text

| What it says | What to do |
|---|---|
| A name, user props or texture name **is N letters long, and the format holds 255** | Shorten it. A texture's name is its file's: rename the image file, then pick it again in the material. |
| A name, user props or texture name **has letters a model file cannot store** | Text is stored in the Central European Windows character set, so other letters would be written as question marks, and the game finds frames and textures by name. Use Latin letters, digits and common punctuation; Central European letters such as č or ř are fine. |

### What the scene holds

| What it says | What to do |
|---|---|
| Object is in a collection **which is excluded from the view layer** | Blender stops working out what an excluded collection holds, so it would be written as Blender last worked it out. Tick the collection's checkbox in the Outliner, or take what it holds out of the scene. |
| Object is **disabled in viewports**, or in a collection that is, and has modifiers | Blender does not apply its modifiers, so it would be written without them. Turn **Show In Viewports** back on (Object properties ▸ Visibility); for a collection, right-click it in the Outliner and pick **Visibility ▸ Enable in Viewports**, or click its monitor icon. |
| Mesh **is named as level N of** a base that **is not selected**, or **is not in this scene** | It would go out as an object of its own. Select the base as well, link it into the scene, or rename the level. |

### Counts the format holds

| What it says | What to do |
|---|---|
| Mesh **needs N vertices in the file, and a mesh can hold at most 65,534** | The message says how many are the mesh's own and how many its flat-shaded faces, sharp edges and UV seams add, since each splits a vertex in the file. Shade it smooth, clear the sharp edges it does not need, join UV islands - or reduce it with a Decimate modifier, or split it. |
| Mesh has N triangles of one material, **and a mesh can hold at most 65,535 triangles of one material** | A four-sided face counts as two. Reduce it, for instance with a Decimate modifier, or give part of its faces a copy of the material. |
| More than **255** materials in one mesh, lens flare elements, target links, portals in one sector, morph groups, or targets in a group; more than **65,535** materials or frames in a model; more than **10** levels of detail | Each is named with what holds too many. Split it, or cut it down. |
| **A value of N does not fit a B-bit field of the format** | Nothing was written. The export should have named what it comes from, so report it with the scene. |

### Frame types

| What it says | What to do |
|---|---|
| Sector **does not enclose a volume** / **is not a closed mesh** / **has outward-facing normals** | A sector is a room: close the holes it names, and flip the normals inward. A sector of a few faces is told whether it looks like a portal: a portal's name ends in `_portal` and a number, and **Add ▸ 4DS ▸ Portal** names it for you. |
| Occluder **is not a closed mesh** | Same reason — it is a volume, not a surface. |
| Empty **is drawn as a Sphere, which makes it a lens flare**, with no elements; or lens flare **element(s) N have no material** | A flare draws its elements, and each one draws a material. Add them under **Lens Flare** in the 4DS Object Properties panel - or, if it is meant to be a light, set its Display As back. |
| Projector **has no material** | The format keeps a material number, and zero is not one. Point it at one. |
| Mirror **has a view box with no width** (or height, or depth) | Give the flat axis a length, or press **Fit View Box**. |
| Empty **has a frame type its shape no longer offers** | It was set while the empty was drawn as Plain Axes. Pick its frame type again in the 4DS Object Properties panel, or set Display As back to Plain Axes. |

### Animation and movement

| What it says | What to do |
|---|---|
| **The scene runs at N frames per second** | The game plays every animation at 25 — one frame every 40 ms — and an animation carries no rate of its own, so keys written from another clock would land somewhere else in time. Press **Set Scene To 25 fps** in the 5DS Animation tab; your keys stay on the frames they are on. Refused by the animation export, the movement export, Check 5DS Animation, and a model exported with **Write Its Animation** — that one before a byte of the model is written. |
| **Nothing among the selected objects is animated**, and the model says it has animated objects | With **Selected Objects Only** and **Write Its Animation**: select the animated objects as well. If what is selected is meant to stand still, turn off Write Its Animation and set **Animated Objects** to 0 under Model. |
| Track **has an event cue of** N, and a cue holds a whole number from 0 to 65,535 | Remove the cue in the Events panel and add the event it should be. |
| **There is nothing in the scene for the movement track to move** | A track hangs above a character's armature or a model's top object. Import the character's `.4ds` (and its `.5ds`) first, then the `.tck`. |
| A **movement track of version N** | The game reads version 4 only: use one of the tracks in the game's `anims` folder. |

**Check 5DS Animation** checks the movement track as well: the model has to hang under the
track's empty, and the track has to be one that exports.

### Reading a file

| What it says | What to do |
|---|---|
| **Is not a 4DS model: it starts the way** a 5DS animation (or a 6DS shadow) **does** | Import it from its own entry under **File ▸ Import**, or pick the right file. |
| **Is a 4DS model of version N**, another game's | This add-on reads Mafia's, version 29. Use the model made for Mafia. |
| **Is empty**, or **ends before it should** | The file is cut short or damaged. Use an undamaged copy, or export it again from its `.blend`. |
| Mesh: **one of its face groups names material N, and the file has only M** | An earlier version of this add-on wrote a mesh with more than 65,535 triangles of one material this way. Export it again from its `.blend`: this version refuses such a mesh rather than write it. |

## Warnings worth reading

- **Textures the game will not find**: one the `maps` folder does not hold, one packed
  into the `.blend` or never saved, one shown only through Blender's own nodes while the
  material's 4DS Diffuse Texture is empty, two different images of one name, and one
  changed since the game saved a converted copy of it in the `maps` folder - delete that
  copy and the game makes a new one. With no texture folder set, the ones that could not
  be checked are said together.
- **A hidden object** is written all the same: hiding it in Blender does not hide it in
  game. Delete it, or turn **Enable** off under **Frame Flags** to have it start switched
  off.
- **What a model has no place for** is left out: curves and text (**Object ▸ Convert ▸
  Mesh**), Blender's own lights (named in the console; **Add ▸ 4DS ▸ Light** adds one the
  game uses), loose vertices and edges (**Delete Loose**), every UV map but the active one,
  a modifier on for renders only, shape keys on a visual type that holds none, and on a
  morph the shape keys no morph group holds (add each to a group in the **4DS Morph**
  tab). A collection instance is written as its empty alone (**Object ▸ Apply ▸ Make
  Instances Real**). Faces past the last material slot go out with no material, and a
  texture on a mesh with no UV map shows one plain color.
- **A place the file cannot hold**: an object placed by a constraint is written where its
  own transform puts it (apply the constraint from the arrow menu in its header); one
  turned inside an unevenly scaled parent stands off at its corners, since a frame holds no
  skew; a Track To that no target links does not turn in game; a visual hung on the body
  mesh follows no joint. A dummy Blender draws at another size than its box is said too:
  the box is what the game uses.
- **Names the game looks frames up by**: two frames of one name, a joint and an object
  sharing one (rename the object), and a name still ending in Blender's `.001`.
- **Two copies in one place**: two switched-on objects with the same faces in the same
  place, drawn differently, are both drawn in game, one into the other. Turn **Enable** off
  on the one that should start hidden, or move or delete one - unless a mission script
  switches one of them off.
- **Levels of detail**: a mesh named like a level but not taken as one - LOD names are
  lower case, numbered from `_lod1` with no gap - goes out as a mesh of its own, drawn on
  top of its base. A level is drawn up to its distance, so each should reach further than
  the one before, and only on the last does 0 mean any distance. See **[[Objects and LODs]]**.
- **Characters**: a character mesh not called `base`. A person missing a joint the game
  looks up by name - `back1`, `back3`, `neck`, and the `l_` and `r_` thigh, shin, foot,
  arm, elbow and hand - which can crash the game when it is shot at; **Add ▸ 4DS ▸
  Character Skeleton (preset)** has them all. A speaking face that is not three morph
  groups of a basis and four targets each. A joint posed with a scale, which a pose does
  not hold: clear it with **Alt+S** in Pose Mode and set **Joint Scale** instead. A joint
  with no box, written the default one. A mesh that binds no vertex to a joint, and so
  never bends. Paint on groups named like a 3ds Max Biped's bones and none on the joints'
  own: the joints are weighted from their influence boxes instead, as **Make Weights From
  Boxes** shows. An armature whose body is not selected, or not in the scene, goes out as
  a skeleton alone.
- **Animation**: two keys on one frame - the game moves toward the first and jumps to the
  second, so keep one, and put the key a jump starts from on the frame before. Keys between
  whole frames go out at a whole frame (**Key ▸ Snap ▸ Selection to Nearest Frame** in the
  Graph Editor). A scaled movement track: in game the character keeps its own size.
- **Shadows**: a piece not hung on the frame it casts for, a piece named after nothing in
  the scene, and two pieces of one name, of which only the first casts. See
  **[[Shadows]]**.
- An object **sized by a negative number**, which turns every face on it around. It
  is written as it stands, and the warning is there because what a projector paints
  on it, and which side of it the game draws, both follow those turned-around faces.

On import:

- A body that hangs from a frame its armature cannot follow, and joints that hang from a
  frame that is not a joint. An export would write them differently, and the message says
  how to hang them so it does not.
- Shadow pieces at the scene origin, away from what they cast for: import the shadow again
  with **Hang On Model Frames** ticked.

> [!TIP]
> The dialog shows the first dozen entries. **Window ▸ Toggle System Console** has every
> one, in order, with the frame or material each belongs to.
