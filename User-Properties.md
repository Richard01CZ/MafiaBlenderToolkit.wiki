# User Properties

Every frame can carry a short piece of **text**, and so can every joint. The game reads
some of these texts: which part of a car dents, which part of a door is glass, how wide a
skid mark is. The rest are left over from how the original models were made, and the game
never looks at them.

The field is **User Props**, in **Properties ▸ Object ▸ 4DS Object Properties**; a
joint's own is in the bone panel.

## How it is written

Up to **255 letters**, from the Central European Windows character set: Latin letters,
digits, common punctuation and Central European letters such as č or ř. Each text has a
form of its own - a plain word, something in square brackets, a code between semicolons -
and most have to be spelled exactly, upper and lower case included, so copy one from a
model that works.

```
[DEFORM BODY,I]
```

One field can hold several, separated by commas. A few, such as `RAIL_COLL`, count only
when they are the whole text.

## What the game reads

The ones you are most likely to want:

| Text | Where it goes | What it does |
|---|---|---|
| `[DEFORM BODY]`, `[DEFORM GLASS]`, `[DEFORM BUMPER]` and others | A car's meshes | Makes the mesh a damage zone: it dents, cracks or falls off. |
| `[15]` | The dummy a car's wheel hangs from | The width of that wheel's skid mark, in centimeters. |
| `glass` | Part of a door | The part shatters when it is shot or hit. |
| `;M50N17I6;` | A piece of breakable scenery | The piece's mass, material and sound. |
| `RAIL_DOOR1_L`, `RAIL_COLL` and others | Frames of a tram or a metro train | Its doors, seats, boarding points and collision. |
| A number | The `muzzle` dummy of a weapon | Which effect is the muzzle flash. |

## Words that match a flag

Many of the game's own models carry these beside a flag of the same meaning:

| Word | Flag it goes with |
|---|---|
| `no_fog` | **No Fog** on |
| `z_bias` | **Z-Bias** on |
| `no_shadow` | **Shadows on Diffuse** off |
| `no_proj` | **Projection on Diffuse** off |
| `AV_LIGHT` | **Flat Lighting** on |
| `NO_MIRROR` | **No Mirror** on |

**They do nothing in game.** The game goes by the flag alone, so typing the word sets
nothing and deleting it changes nothing. The two do not always agree, either: the game's
breakable paintings say `z_bias` and have **Z-Bias** off. Set the flag instead - see
**[[Render and Culling Flags]]**.

The same goes for words that name a kind of frame, such as `SECT` or `MRPH`. The frame
type and visual type in the panel are what counts.

## What the add-on does with it

**Nothing.** The text is read from the file, shown in the panel, and written back exactly
as it came in. The add-on does not act on it and does not check the spelling - so a
misspelled word is kept as a misspelled word and the game ignores it, with no warning
from here. Only the length and the letters are checked: the export refuses a text over
255 letters rather than cutting it, and one with letters the file cannot store rather
than writing them as question marks. The panel shows the count once a text is too long.

## Which words exist

The full list - every text found in the game's models, which frames it goes on, what the
game does with it, and which ones it never looks at - is **LS3D-4DS-User-Properties.html**
in the repository. It is a long reference and is not repeated here.
