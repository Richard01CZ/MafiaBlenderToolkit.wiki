# Material Flags

A material is **one 32-bit word**, and every bit of it has a job. The panel splits it
into boxes by subject rather than by bit, so nothing here needs hex - but the
**Raw Value** field under **Global Material Flags** shows the word if you want to read a
file's own value.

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
**[[Environment mapping|Materials#environment-mapping]]**.

## Which textures are used

| Flag | What it does |
|---|---|
| **Use Diffuse Texture** | Use the diffuse texture. Off leaves its name out of the file. |
| **Use Alpha Texture** | Blends the surface with what is behind it, as see-through as a second texture says. **Color Key**, **Alpha Additive** and **Alpha in Texture** each take that texture's place, and its name is then left out of the file. |
| **Use Environment Texture** | Use the environment texture. |

## Transparency

| Flag | What it does |
|---|---|
| **Color Key** | Treats the texture's key color as fully transparent. The key is the first entry of an 8-bit texture's palette - repaint that entry to change it. A texture with no palette keys on pixels with no blue instead. |
| **Alpha Additive** | Adds the texture to what is behind it, so black turns invisible. |
| **Seen Through** | Where the texture is see-through, enemies can look through a car, door or train, and a lamp's glow and baked light pass through any object. With it off, only the material's Opacity counts for them. It does not make a surface transparent, and the preview does not change with it. Called *Alpha Enable* up to 1.1.0. |
| **Alpha in Texture** | The diffuse texture carries its own transparency: the alpha channel of a 32-bit image, or the top bit of a 16-bit one. An 8-bit or 24-bit image has none to give. Works together with **Use Alpha Texture** or **Color Key**. Never used by the game. Called *Truecolor Texture* up to 1.1.0. |

## The surface

| Flag | What it does |
|---|---|
| **Double Sided** | Disables backface culling. It is also what makes a surface take projector paint from either side - see **[[Projectors]]**. |
| **Tint by Colors** | Tints the texture by the Diffuse and Ambient colors in the Material Colors box. With it off, a texture is drawn untinted. The game settles it for the whole mesh: one material with this on is enough, and the colors are the first material's. Emission is added either way. Never used by the game. Called *Vertex Colors* up to 1.1.0. |
| **Disable U Tiling** | Clamps texture addressing horizontally instead of repeating. |
| **Disable V Tiling** | Clamps texture addressing vertically instead of repeating. |

## How the texture is loaded

These say how the texture is read in. Two of them reach further, as their rows say:
**Diffuse MipMap** and **Loaded When Seen**.

| Flag | What it does |
|---|---|
| **Force Truecolor** | Always load at full color depth, skipping texture compression. |
| **No Compression** | Keep the texture uncompressed even where compression is switched on. |
| **Diffuse MipMap** | Build mipmaps for the diffuse texture. On a color-keyed material it also switches the material to alpha blending. |
| **Full Size** | Keeps this texture at full size when the game's Low Detail Textures option halves the others. Never used by the game. Called *No Presaved Texture* up to 1.1.0. |
| **Loaded When Seen** | The texture is loaded in the background when it is first drawn, and let go when the memory is needed. The faces using it then take the first detail level's vertices at every distance, so it suits only a mesh whose other levels share them. Does nothing without a texture. Never used by the game. Called *Texture Manager* up to 1.1.0. |

## Animation

| Flag | What it does |
|---|---|
| **Anim Diffuse** | Step the diffuse texture through numbered frames. The environment texture's own frames need it as well. |
| **Anim Alpha** | Step the alpha texture through its own frames. Does nothing without **Anim Diffuse**. |

How the frames are named, and the count and period that go with them, are in
**[[Animated textures|Materials#animated-textures]]**.

## Draws as

Underneath the boxes the panel says, in words, what the game will actually do with the
combination you have set - opaque, blended at some opacity, cut out by a color key,
added, and so on. It is worked out the way the engine works it out, and it is the
quickest way to tell whether the switches mean what you wanted.
