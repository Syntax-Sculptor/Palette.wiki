## Initializing Palette

If you haven't already, make sure you have the latest version of [Palette](https://github.com/Syntax-Sculptor/Palette/releases/latest/download/palette.lua) downloaded and saved somewhere inside your mod's folder.

Once you have Palette downloaded, you can initialize its systems by loading the script using `include` and calling its `Init` method:

```lua
local TestMod = RegisterMod("Palette Test Mod", 1)
local Palette = include("test-mod-scripts.palette") -- Change the directory based on where you saved Palette.

Palette:Init(TestMod)
```

From there, Palette will register the callbacks needed to manage the particles.

> [!WARNING]
> It's a good idea to put `palette.lua` inside of a folder with a unique name relating to your mod in order to prevent potential conflicts in the case two mods use different versions of Palette. For example, if your mod is named "More Penny Trinkets", you could name the folder "more-penny-trinkets-scripts". Renaming `palette.lua` to something unique works too.

## Creating Your First Particle Emitter

Once you initialized Palette, creating your first particle emitter is straightforward. It can be done using the `Palette:CreateParticleEmitter` function, which takes in two arguments:
- `texturePath` (string): The path to the particle's image relative to the mod's "resources" folder. The image must be a 32-bit PNG.
- `position` (Vector | Vector3, optional): The position of the Particle Emitter, in world coordinates.

Below is an example that creates a Particle Emitter in the center of the room whenever you enter one:

```lua
local mod = RegisterMod("Palette Test", 1)
local Palette = include("palette_scripts.palette")

Palette:Init(mod)

mod:AddCallback(ModCallbacks.MC_POST_NEW_ROOM, function()
    local position = Game():GetRoom():GetCenterPos()

    -- You may need to change the path based on what you named the image and where it's at!
    local emitter = Palette:CreateParticleEmitter("gfx/sparkles.png", position)
end)
```

And done! You created your first Particle Emitter, which constantly emits particles into the air. It's quite boring looking most likely, but don't worry, we'll cover how to mess with Particle Emitters shortly.

By default, Particle Emitters are destroyed when leaving the run or changing rooms. However, this can be prevented by setting the `PersistAcrossRooms` field to true:

```lua
local mod = RegisterMod("Palette Test", 1)
local Palette = include("palette_scripts.palette")

Palette:Init(mod)

mod:AddCallback(ModCallbacks.MC_POST_NEW_ROOM, function()
    local position = Game():GetRoom():GetCenterPos()
    local emitter = Palette:CreateParticleEmitter("gfx/sparkles.png", position)
    emitter.PersistAcrossRooms = true
end)
```

You can store a reference to the Particle Emitter outside of a callback. However, as Particle Emitters can be destroyed at any point, you should call `ParticleEmitter:IsDestroyed` before interacting with it:

```lua
local mod = RegisterMod("Palette Test", 1)
local Palette = include("palette_scripts.palette")

Palette:Init(mod)
local position = Game():GetRoom():GetCenterPos()
local emitter = Palette:CreateParticleEmitter("gfx/sparkles.png", position)

-- Some point later...
if not emitter:IsDestroyed() then
  -- Spawns ten particles if the emitter hasn't been destroyed.
  -- Calling this function on a destroyed emitter would cause an error
  emitter:Emit(10)
end
```
