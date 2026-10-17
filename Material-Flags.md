# Material Flags

A material is **one 32-bit word**, and every bit of it has a job. The panel splits it
into boxes by subject rather than by bit, so nothing here needs hex - but the
**Raw Flags** field shows the word if you want to read a file's own value.

Bits are written back exactly as they came in, so a material round-trips whether or not
you set every switch yourself.

## The three packed fields

Three settings are small numbers inside the word rather than single bits - which is why
they are dropdowns and a slider, not checkboxes.

| Field | What it is |
|---|---|
| **Env Tiling** | How many times the environment texture repeats across the surface. |
| **Env Blend Type** | How the reflection is mixed into the surface. |
| **Env Mapping Mode** | How the reflection's coordinates are worked out. |

All three, and the **Env Intensity** slider beside them, are covered in
**[[Materials#environment-mapping|Environment mapping]]**.

## Which textures are used

| Flag | What it does |
|---|---|
| **Use Diffuse Texture** | Use the diffuse texture. Off leaves its name out of the file. |
| **Use Alpha Texture** | Use a separate texture for transparency. Needs **Alpha Enable**. |
| **Use Environment Texture** | Use the environment texture. |

## Transparency

| Flag | What it does |
|---|---|
| **Color Key** | Treats the texture's key color as fully transparent. The key is the first entry of an 8-bit texture's palette - repaint that entry to change it. A texture with no palette keys on pixels with no blue instead. |
| **Alpha Additive** | Adds the texture to what is behind it, so black turns invisible. |
| **Alpha Enable** | Keeps the texture's pixels in memory after loading. It does not make a surface transparent, and the preview does not change with it. |
| **Truecolor Texture** | Loads the texture at full color depth instead of through a palette. Never used by the game. |

## The surface

| Flag | What it does |
|---|---|
| **Double Sided** | Disables backface culling. It is also what makes a surface take projector paint from either side - see **[[Projectors]]**. |
| **Tint By Material Color** | Multiplies the surface by the material's own ambient, diffuse and emission colors. With it off, a textured material ignores those colors and the texture is drawn untinted. Never used by the game. |
| **Disable U Tiling** | Clamps texture addressing horizontally instead of repeating. |
| **Disable V Tiling** | Clamps texture addressing vertically instead of repeating. |

## How the texture is loaded

These four change nothing about how the surface is drawn - only how its texture is read
in.

| Flag | What it does |
|---|---|
| **Force Truecolor** | Always load at full color depth, skipping texture compression. |
| **No Compression** | Keep the texture uncompressed even where compression is switched on. |
| **Diffuse MipMap** | Build mipmaps for the diffuse texture. On a color-keyed material it also switches the material to alpha blending. |
| **No Presaved Texture** | Read the original texture file instead of the pre-converted cache. Never used by the game. |
| **Texture Manager** | Load through the engine's texture manager. Never used by the game. |

## Animation

| Flag | What it does |
|---|---|
| **Anim Diffuse** | Step the diffuse texture through numbered frames. |
| **Anim Alpha** | Step the alpha texture through its own frames. Does nothing without **Anim Diffuse**. |

How the frames are named, and the count and period that go with them, are in
**[[Materials#animated-textures|Animated textures]]**.

## Draws as

Underneath the boxes the panel says, in words, what the game will actually do with the
combination you have set - opaque, blended at some opacity, cut out by a color key,
added, and so on. It is worked out the way the engine works it out, and it is the
quickest way to tell whether the switches mean what you wanted.
