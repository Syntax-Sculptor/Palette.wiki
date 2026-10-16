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

> [!NOTE]
> If you plan on changing the colors of your particles, it's recommended to use a white particle texture. Since particle colors are multiplied with the texture's existing colors, using a white texture ensures prevents the particles from looking weird.

By default, Particle Emitters are destroyed when leaving the run or changing rooms. However, this can be prevented by setting the `PersistAcrossRooms` field to true:

```lua
local emitter = Palette:CreateParticleEmitter("gfx/sparkles.png")
emitter.PersistAcrossRooms = true
```

Just like most entities, you can store a reference to the Particle Emitter outside of a callback. However, as Particle Emitters can be destroyed at any point, you should call `ParticleEmitter:IsDestroyed` before interacting with it:

```lua
local mod = RegisterMod("Palette Test", 1)
local Palette = include("palette_scripts.palette")

Palette:Init(mod)

local position = Vector(100, 100)
local emitter = Palette:CreateParticleEmitter("gfx/sparkles.png", position)

-- A function you call later...
local function emitSparks()
   if not emitter:IsDestroyed() then
     -- Spawns ten particles if the emitter hasn't been destroyed.
     -- Calling this function on a destroyed emitter would cause an error
     emitter:Emit(10)
   end
end
```

## Adding Visual Flair

By default, creating a Particle Emitter and doing nothing with it will result in quite a boring result. However, Palette exposes plenty of fields for Particle Emitters, allowing you to easily customize how the particles look. As a quick demonstration, let's have the Particle Emitter emit fast-moving green particles with randomized directions. There are some fields that allow you to do this:

- `StartSpeed` (number): The initial speed of spawned particles.
- `StartColor` (KColor): The initial color of spawned particles.
- `DirectionSpread` (number): How spread out particles are spawned relative to their initial direction
- `StartSize` (Vector): The image's scale. The dimensions of the loaded image are multiplied by this.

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


...However, it looks predictable. Each particle has the exact same size, color, and speed. Fortunately, this is no problem with Palette. 

Palette makes it extremely easy for you to implement randomness! Many fields support either a fixed value or a range of values. To use a range, simply provide a table with this structure:

```lua
{
  Min = ...,
  Max = ...
}
```

Palette will randomly select a value between `Min` and `Max` whenever a particle spawns. For colors and vectors, the values are interpolated between the two endpoints.

From the above snippet, we can edit the code to give it a randomized size, color, and speed like this:

```lua
local mod = RegisterMod("Palette Test", 1)
local Palette = include("palette_scripts.palette")

Palette:Init(mod)

mod:AddCallback(ModCallbacks.MC_POST_NEW_ROOM, function()
    local position = Game():GetRoom():GetCenterPos()

    local emitter = Palette:CreateParticleEmitter("gfx/sparkles.png", position)
    -- When a particle spawns, its speed is set to a number between 6 and 12.
    emitter.StartSpeed = { Min = 6, Max = 12 }
    emitter.DirectionSpread = 25
    -- The chosen color can range between a dark green and a light green.
    emitter.StartColor = { Min = KColor(0, 0.4, 0, 1), Max = KColor(0, 1, 0, 1) }
    -- The chosen size varies between (0.8, 0.8) and (1, 1). 
    emitter.StartSize = { Min = Vector(0.8, 0.8), Max = Vector(1, 1) }
end)
```

Each particle receives its own randomized starting properties when spawned. These values remain fixed throughout its lifetime unless modified by other systems, which will be explained in later sections.

## Playing and Stopping Particle Emitters

By default, Particle Emitters continuously emit particles while active, with the `ParticleRate` field determining how many particles are spawned each second.

Palette allows you to easily toggle continuous emission using the `ParticleEmitter:Play()` and `ParticleEmitter:Stop()` methods. Below is an example where the emitter stops continuously emitting particles after 5 seconds without destroying it. Keep in mind that calling `Stop` does **not** delete every particle on the screen.

```lua
local mod = RegisterMod("Palette Test", 1)
local Palette = include("palette_scripts.palette")

-- Equivalent to 5 seconds
-- Once this reaches 0, the Particle Emitter stops emitting particles.
local countdown = 30 * 5
local emitter

Palette:Init(mod)

mod:AddCallback(ModCallbacks.MC_POST_NEW_ROOM, function()
    -- Reset the countdown when entering a new room and creating a new Particle Emitter.
    countdown = 30 * 5

    local position = Game():GetRoom():GetCenterPos()

    emitter = Palette:CreateParticleEmitter("gfx/sparkles.png", position)
    emitter.StartSpeed = { Min = 6, Max = 12 }
    emitter.DirectionSpread = 25
    emitter.StartColor = { Min = KColor(0, 0.4, 0, 1), Max = KColor(0, 1, 0, 1) }
    emitter.StartSize = { Min = Vector(0.8, 0.8), Max = Vector(1, 1) }
end)

mod:AddCallback(ModCallbacks.MC_POST_UPDATE, function()
    countdown = countdown - 1

    -- Make sure an emitter was created and is not destroyed.
    if countdown == 0 and emitter and not emitter:IsDestroyed() then
        emitter:Stop()
    end
end)
```

To re-enable continuous particle emission, call `ParticleEmitter:Play()`.

You can use the `PartticleEmitter:IsEmitting()` method to check whether or not a Particle Emitter is continuously emitting particles.

```lua
local emitter = Palette:CreateParticleEmitter("gfx/sparkles.png")
print(emitter:IsEmitting()) -- True
emitter:Stop()
print(emitter:IsEmitting()) -- False
emitter:Play()
print(emitter:IsEmitting()) -- True
```

## Manually Emitting Particles

Sometimes, you might want to manually emit particles. For example, you might want a particle effect that plays when the player takes damage. With Palette, you can call `ParticleEmitter:Emit(count)` to emit a set amount of particles. This works even if continuous emission is disabled:

You can use `emitter:IsPlaying` to determine whether either one particl

```lua
local mod = RegisterMod("Palette Test", 1)
local Palette = include("palette_scripts.palette")
local emitter

Palette:Init(mod)

mod:AddCallback(ModCallbacks.MC_POST_NEW_ROOM, function()
    local position = Game():GetRoom():GetCenterPos()

    emitter = Palette:CreateParticleEmitter("gfx/sparkles.png", position)
    emitter.StartSpeed = { Min = 6, Max = 12 }
    emitter.DirectionSpread = 25
    emitter.StartColor = { Min = KColor(0, 0.4, 0, 1), Max = KColor(0, 1, 0, 1) }
    emitter.StartSize = { Min = Vector(0.8, 0.8), Max = Vector(1, 1) }
    -- Prevents continuous emission. `ParticleEmitter:Emit` will still work.
    emitter:Stop()
end)

mod:AddCallback(ModCallbacks.MC_POST_ENTITY_TAKE_DMG, function(_, player)
    -- Temporarily move the Particle Emitter to the player who got hurt.
    -- Make sure the emitter exists and was not destroyed to prevent errors.
    if emitter and not emitter:IsDestroyed() then
        emitter.Position = player.Position
        emitter:Emit(10)
    end
end, EntityType.ENTITY_PLAYER)
```

> [!WARNING]
> If you have a reference to the Particle Emitter outside of a function body or if it's possible for it to be destroyed in the same function it was defined in, always check if the emitter was destroyed before calling `Emit`.
> The `Emit` method will error if the Particle Emitter was destroyed.

On top of manually emitting particles, you can also delete every particle that the Particle Emitter had emitted using `ParticleEmitter:Clear()`. This does not destroy the Particle Emitter.

```lua
local emitter = Palette:CreateParticleEmitter("gfx/sparkles.png")
emitter:Emit(100) -- Emit 100 particles
emitter:Clear() -- ... And immediately destroy every single particle that belongs to the Particle Emitter.
```

To check whether the Particle Emitter is either continuously emitting particles or if at least one particle is still alive, you can use `ParticleEmitter:IsPlaying()`:

```lua
local emitter = Palette:CreateParticleEmitter("gfx/sparkles.png")
print(emitter:IsPlaying()) -- True

emitter:Stop()
emitter:Clear()

print(emitter:IsPlaying()) -- False

emitter:Emit(5)
print(emitter:IsPlaying()) -- True, assuming the five particles are alive.
```