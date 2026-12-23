# Importing and Exporting

Four formats, each with an entry under **File ▸ Import** and **File ▸ Export**.

| Format | What it holds |
|---|---|
| `.4ds` | The model: every frame, its geometry, materials and hierarchy |
| `.5ds` | One animation for that model, keyed by frame name |
| `.tck` | The movement track beside an animation |
| `.6ds` | The coarse shadow mesh the engine casts from |

## The import dialog

| Option | What it does |
|---|---|
| **Collection Per Model** | Puts everything the file holds in a collection named after it, so two models in one scene stay apart. |
| **Load Its Animation** | Looks for a `.5ds` named like the model beside it and loads that too. |

## The export dialog

| Option | What it does |
|---|---|
| **Selected Objects Only** | Writes the selection instead of the scene. Every check and message then talks about those objects only. What a selected object needs has to be selected with it: a skinned mesh is refused without its armature, and a level of detail without its base. |
| **Fix Long Rotation Turns** | Splits a rotation of more than half a circle between two keys, which the game would otherwise play the short way round. |
| **Write Its Animation** | Writes a `.5ds` beside the model from the scene's own actions - with Selected Objects Only, from the selected ones. When nothing selected is animated, the dialog says *Nothing selected is animated.* and no `.5ds` is written. The export is then refused while **Animated Objects** under Model is above 0, because the game opens a `.5ds` of the model's name while loading it, and without one the load counts as failed. |
| **Write Its Track** | Writes the `.tck` holding where the actor travels while that animation plays, under the same name again. On by default, and available while the animation is being written and an empty in the scene carries movement. |

> [!NOTE]
> Two switches that used to sit here, **Fix >2 Joint Influences** and **Fix
> Non-Parent-Child Weights**, are gone as of 1.1.0. They did not only change what was
> written - they rewrote the object's vertex groups as the export ran, where it could not
> be seen and could not be undone. The export only checks now; weights are put right in
> the scene with **Fix Weights** in the **4DS Model** tab. A script passing
> `fix_multi_influences` or `fix_non_parent_child` to the export operator gets an error:
> drop the argument and call `bpy.ops.ls3d.fix_weights()` first. That cancels, changing
> nothing, while a selected mesh's Armature modifier does not say how the mesh is shared,
> or while weight sits in a vertex group that names no joint.

## The report

Every run writes a staged log to the system console (**Window ▸ Toggle System Console**)
and opens a summary when anything needs attention:

```
[MBT/4DS] Importing Tommy.4ds
[MBT/4DS] Version 29, 5 material(s), 24 frame(s)
--- Materials ---
  [Mat 01/05] TOMMY1.BMP; Use Diffuse Texture
--- Frames ---
  [Frame 01/24] 'base' Visual/Single Morph
[MBT/4DS] Import OK: Tommy.4ds
```

Lines are tagged `[MBT/4DS]`, `[MBT/5DS]`, `[MBT/TCK]`, `[MBT/6DS]`, so the add-on's
output can be picked out of a shared console. A material's line names its switches as the
material panel does, or says *no flags set*.

The summary lists the errors first, each message in a box of its own with its fix right
under it. The console prints the same, with `To fix:` under each message. See
**[[Checks and Messages]]**.

A file that is not what its menu reads - another format, a version the game does not
read, empty, or cut short - is refused by its own name, saying which it is.

> [!TIP]
> A model imported and exported again comes back byte for byte, the save date aside.
> Try it once on a file you care about: if it round-trips, everything it held survived
> the trip into Blender.

## Nothing is written until the whole file is built

The export assembles the entire file in memory and checks it before a single byte is
written, then writes to a temporary file and moves it into place. A failed export leaves
whatever was there untouched — no half file, no leftover.

With **Write Its Animation**, the animation and its track are built and checked before
the model is written, so a refusal in either leaves nothing behind. Only a `.5ds` that
cannot be written to disk leaves the model out there without it, and the summary then
reads *Export FAILED: … was written, its animation was not*.

## The other three formats

The dialogs for the other three are short, because the files are.

| | What it does |
|---|---|
| **Import 5DS** / **Export 5DS** | One animation for a model, keyed by frame name. The model has to be in the scene first - an animation on its own has nothing to key. |
| **Import TCK** / **Export TCK** | The movement track beside an animation. It hangs above the character's armature or the model's top object, so import the model first: with nothing in the scene for it to move, the import is refused. See **[[Animations and Movement]]**. |
| **Import 6DS** / **Export 6DS** | The shadow mesh. Pieces come in with **Shadow Piece** already on, each named after the frame it casts for. **Hang On Model Frames** parents each piece to that frame, which puts it where the game draws it; it needs the model open. Off, every piece stays at the origin, as the file holds it. See **[[Shadows]]**. |

A `.5ds`, a `.tck` and a `.6ds` all live **beside** the model rather than inside it, and
all three are matched to it **by frame name**. Export the model first, then these, into
the same folder.

