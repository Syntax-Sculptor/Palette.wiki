## Adding Visual Flair

By default, creating a Particle Emitter and doing nothing with it will result in quite a boring result. However, Palette exposes countless fields for Particle Emitters, allowing you to easily customize how the particles look. As a quick demonstration, let's have the Particle Emitter emit green particles that move fast and has a random spread. We can also make them slightly smaller. There are some fields that allow you to do this:

- `StartSpeed` (number): The initial speed of spawned particles.
- `StartColor` (KColor): The initial color of spawned particles.
- `DirectionSpread` (number): How spread out particles are spawned relative to its initial direction
- `StartSize` (Vector): The image's scale. The dimensions of the loaded image is multiplied by this.

```lua
local mod = RegisterMod("Palette Test", 1)
local Palette = include("palette_scripts.palette")

Palette:Init(mod)

mod:AddCallback(ModCallbacks.MC_POST_NEW_ROOM, function()
    local position = Game():GetRoom():GetCenterPos()

    local emitter = Palette:CreateParticleEmitter("gfx/sparkles.png", position)
    emitter.StartSpeed = 10
    emitter.DirectionSpread = 25
    emitter.StartColor = KColor(0, 1, 0, 1)
    emitter.StartSize = Vector(0.95, 0.95)
end)
```

It's already looking much more interesting!

However, it can still be quite predictable looking. Each individual particle has the exact same size, color, and speed. However, this is no problem with Palette. Palette makes it extremely easy for you to either set a fixed value for a field or have a range of vaules to randomly choose from. Instead of providing a fixed value, many fields allow you to instead provide a table with this structure:

```lua
{
  Min = ...,
  Max = ...
}
```

From the above snippet, we can edit the code to give it a randomized size, color, and speed like this:

```lua
local mod = RegisterMod("Palette Test", 1)
local Palette = include("palette_scripts.palette")

Palette:Init(mod)

mod:AddCallback(ModCallbacks.MC_POST_NEW_ROOM, function()
    local position = Game():GetRoom():GetCenterPos()

    local emitter = Palette:CreateParticleEmitter("gfx/sparkles.png", position)
    emitter.StartSpeed = { Min = 6, Max = 12 } -- When a particle spawns, its speed is set to a number between 6 - 12.
    emitter.DirectionSpread = 25
    emitter.StartColor = { Min = KColor(0, 0.4, 0, 1), Max = KColor(0, 1, 0, 1) } -- The chosen color can range between a dark green and a light green.
    emitter.StartSize = { Min = Vector(0.8, 0.8), Max = Vector(1, 1) } -- The chosen size varies between (0.8, 0.8) and (1, 1).
end)
```