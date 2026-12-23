# Installation and Setup

## Installing

1. Download `mafia-toolkit-1.2.0.zip` from
   [Releases](https://github.com/Richard01CZ/MafiaBlenderToolkit/releases).
2. In Blender: **Edit ▸ Preferences ▸ Add-ons ▸ Install from Disk**, pick the zip.
3. Switch it on.

It needs **Blender 5.2 or newer**.

## The one setting to fill in

**Texture Folder** has to point at the game's `maps` directory — the folder holding
`TOMMY1.BMP` and its neighbors. A model names its textures by file name and nothing
else, so without this every import comes in gray and says:

> No texture folder configured; textures will not be loaded.

A folder set to a path that is not there comes in gray too, and says:

> The texture folder set in the add-on's preferences does not exist, so textures will not be loaded.

Nothing else is affected: the model, its materials and every flag are read either way.
The export uses the folder as well, to check that every texture the model names is
there for the game to load.

> [!NOTE]
> A new Blender version starts a fresh configuration folder, so neither the add-on nor
> this setting carries across. Install again and set the folder again.

## The two switches under it

| Switch | What it does |
|---|---|
| **Show Raw Flag Values** | Puts a field above each panel of switches holding its whole value in hexadecimal; type into it and the switches follow. Useful when comparing against a model the game ships. |
| **Show Engine-Reserved Flags** | Reveals bits the engine keeps to itself. They are written back exactly as they came in either way — this only decides whether you see them. |

## Installing from a command prompt

Nothing but Blender is needed. Unpack the zip anywhere and run the `mbt.bat` inside it:

```bat
mbt --install --textures "D:\Hry\Mafia Editovani\maps"
```

That installs it into the newest Blender it finds, switches it on, keeps the texture
folder and saves the preferences. See **[[Command Line]]**.
