# Animations and Movement

An animation is a `.5ds` beside the model, keyed **by frame name**: whatever the model has
that the animation names, it moves. It all lives in the **5DS Animation** sidebar tab.

## Making one

1. **New Animation** starts an action on the selected objects.
2. Put the scene on the game's rate with the tab's **25 fps** button — one frame every
   40 ms. **This is not optional**: see below.
3. Pose and key as you would anything in Blender. **Fit Scene Range** pulls the scene's
   start and end onto what is actually keyed.
4. **File ▸ Export ▸ 5DS Mafia Animation** — or tick **Write Its Animation** when
   exporting the model, and it is written beside it under the same name. Leave
   **Write Its Track** on and the `.tck` holding the travel goes beside it too.

> [!IMPORTANT]
> **Twenty-five frames a second, and nothing else.** An animation numbers its keys in
> frames and carries no rate of its own: the game spaces them 40 ms apart and there is
> nowhere in the file to say otherwise. So a scene keyed at 24 or
> 30 means one thing in Blender and another in game, and it is **refused** rather than
> written at the wrong speed — by the animation export, the movement export, Check 5DS
> Animation, and a model exported with Write Its Animation. The **25 fps** button is the
> one-press fix, and it leaves your keys on the frames they are on.

## What the export will tell you

| Message | What it means |
|---|---|
| **Eased keys** | The game walks straight from one key to the next and the format keeps no easing, so anything eased plays as a straight line there. The keys are written on the frames you put them on — **nothing is resampled** — and the report says how many are eased. Set them to **Linear** to see in Blender what the game will play. |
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

The buttons, in the **5DS Animation** tab:

| | What it does |
|---|---|
| **Add Event Cue**, **Remove Event Cue** | Put a cue on the current frame, or take the selected one off. |
| **Move Event Cue** | Move a cue to another frame. |
| **Jump To Cue** | Put the playhead on the selected cue's frame. |
| **Add Named Event**, **Remove Named Event** | The free-text kind, handed straight to whatever is listening. |

## The movement track

A `.tck` beside the animation holds **where the actor travels** while it plays. In Blender
it is an empty marked as the movement track, with the model parented **under** it: key
the empty, and the travel is what you keyed.

The tab names which empty is carrying it. The export refuses plainly if the model is not
under it — the travel would never reach it.

## The rest of the 5DS Animation tab

An animation is a Blender action, so the tab is mostly about which action is the one being
written.

| | What it does |
|---|---|
| **Make Active** | Puts that action on the object, so it is the one the viewport plays and the one the export writes. |
| **Every Action** | Lists every action in the file rather than only the ones belonging to this model. |
| **Unload Animation** | Takes the loaded animation off the model and leaves the model alone. |
| **Delete Animation** | Removes the action itself. |
| **Fit Scene Range To Keys** | Sets the scene's start and end to the first and last key, so the timeline covers exactly the animation. |
| **Set Scene To 25 fps** | The one-press fix for the rate rule above. It leaves your keys on the frames they are on. |
| **Animated Objects** / **Follow The Scene** | The count the model claims. **Follow The Scene** keeps it matched to what is actually keyed; **Count Set By Hand** holds whatever you typed. The count matters: a model claiming animated objects with no `.5ds` beside it fails to load outright, and every `scene2.bin` entry for it fails with it. |

### Key flags

Each track carries flags saying which kinds of key it holds - movement, rotation, scale.

| | What it does |
|---|---|
| **Automatic Key Flags** | Works them out from the keys the track actually has. |
| **Key Flags** | Set them by hand instead. This can claim a kind of key the track has not got, or leave keyed movement out of the file, so it is off by default. |

### Movement track

| | What it does |
|---|---|
| **Use As Movement Track** | Marks an empty as the one carrying the travel. One per scene, because a `.tck` holds a single track. |
| **Show Track's Movement** | Whether the travel moves the model in the viewport. Off holds it in place, which is easier to animate against; nothing is moved and it comes straight back. |
| **Movement Sampled Every**, **Sample Every** | Milliseconds between one movement sample and the next. The game's own tracks use 20, some 10 or 40. |
| **Hands Over From** | Where this animation leaves the actor for the next one to take over. |
| **Picked Up At** | Where this animation wants the actor to be when it takes over. |

