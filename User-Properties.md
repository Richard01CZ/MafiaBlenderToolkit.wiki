# User Properties

Every frame can carry a short piece of **text**, and so can every joint. The game reads
it when it loads the model, and some of the words in it set the very flags the panels
expose.

The field is **User Props**, in **Properties ▸ Object ▸ 4DS Object Properties**; a
joint's own is in the bone panel.

## How it is written

Plain words, **comma-separated**, up to **255 bytes**. A few take a number or a pair of
numbers in square brackets after the word. Case matters for some of them - `no_fog` is
lower case, `NO_MIRROR` upper - so copy the spelling exactly.

```
no_fog, z_bias
```

## What the add-on does with it

**Nothing.** The text is read from the file, shown in the panel, and written back exactly
as it came in. The add-on does not parse it, does not act on it, and does not check it -
so a misspelled word is kept as a misspelled word and the game ignores it, with no
warning from here.

> [!IMPORTANT]
> Several of these words set flags that are **also** switches in the panels - `z_bias`
> sets **Z-Bias**, `no_fog` sets **No Fog**, `no_shadow` clears **Shadows on Diffuse**.
> The game applies the text on load, so where the two disagree the text wins. If a flag
> will not stay the way you set it in game, look at the user properties as well:
> **[[Render and Culling Flags]]**.

## Which words exist

The full list - every word the game looks for, what it sets, which frame types it is read
on, and the forms that take a bracketed number - is **LS3D-4DS-User-Properties.html** in
the repository. It is a long reference and is not repeated here.
