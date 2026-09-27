# Animations and Movement

An animation is a `.5ds` beside the model, keyed **by frame name**: whatever the model has
that the animation names, it moves. It all lives in the **5DS Animation** sidebar tab.

## Making one

1. **New Animation** starts an action on the selected objects.
2. Put the scene on the game's rate with the tab's **25 fps** button — one frame every
   40 ms. Key at any rate you like and the export resamples, but keying at the game's
   rate means what you see is what plays.
3. Pose and key as you would anything in Blender. **Fit Scene Range** pulls the scene's
   start and end onto what is actually keyed.
4. **File ▸ Export ▸ 5DS Mafia Animation** — or tick **Write Its Animation** when
   exporting the model, and it is written beside it under the same name.

## What the export will tell you

| Message | What it means |
|---|---|
| **Eased keys** | The game plays straight lines between keys, so anything eased is resampled. The report says how many. |
| **Long turns** | A rotation of more than half a circle between two keys plays the short way round in game. **Fix Long Rotation Turns** splits them. |
| **The animated object count** | A model carries a number saying how many of its frames an animation drives. It follows what the scene has keyed on its own; pin it for a number of your own. |

## Event cues

Cues are what the game listens for while an animation plays — a footstep, a sound, a
script hook. They live on a **Dummy called `notify`**, which the character preset already
builds. Select it, stand on the frame you want, and add one from the tab. **Named
events** carry free text the game hands straight to whatever is listening.

> [!NOTE]
> An even number of cues on a frame makes the game read them one value out of step — the
> check says so.

## The movement track

A `.tck` beside the animation holds **where the actor travels** while it plays. In Blender
it is an empty marked as the movement track, with the model parented **under** it: key
the empty, and the travel is what you keyed.

The tab names which empty is carrying it. The export refuses plainly if the model is not
under it — the travel would never reach it.
