## Controlling Particle Emitters

Particle Emitters expose several methods for managing their state, such as setting whether particles are being continuously emitted, manually spawning out particles, clearing all of its particles, and destroying the emitter.

### Enabling and Disabling Continuous Emission

By default, Particle Emitters continuously spawn particles according to `ParticleRate`, which determines how many particles are emitted per second (30 game frames).

```lua
-- Ten particle spawns are being distributed across 30 frames.
local emitter = Palette:CreateParticleEmitter("gfx/testimg.png", Vector(250, 250))
emitter.ParticleRate = 10
```

However, this behavior can be disabled by calling `ParticleEmitter:Stop()`:

```lua
local emitter = Palette:CreateParticleEmitter("gfx/testimg.png", Vector(250, 250))
emitter.ParticleRate = 10

-- Uh oh, it can no longer continuously spawn particles.
emitter:Stop()
```

Stopping continuous particle emission **does not** delete its existing particles. Additionally, particles can still be spawned using `ParticleEmitter:Emit` (which is covered later on this page).

To enable continuous emission, you can call `ParticleEmitter:Play()`:

```lua
local emitter = Palette:CreateParticleEmitter("gfx/testimg.png", Vector(250, 250))
emitter.ParticleRate = 10

-- Disable continuous emission
emitter:Stop()

-- Enable continuous emission again
emitter:Play()
```

You can check whether continuous emission is enabled by using the `IsEmitting` method:

```lua
local emitter = Palette:CreateParticleEmitter("gfx/testimg.png", Vector(250, 250))
emitter.ParticleRate = 10
print(emitter:IsEmitting()) -- true

emitter:Stop()
print(emitter:IsEmitting())  -- false

emitter:Play()
print(emitter:IsEmitting())  -- true
```

> [!NOTE]
> `IsEmitting()` only checks whether continuous emission is enabled. It does not indicate whether particles are currently being spawned. For example, it can return true even when `ParticleRate` is set to 0.

### Manually Emitting Particles

It's possible to emit a set amount of particles regardless of whether a Particle Emitter is continuously emitting particles or not by using `ParticleEmitter:Emit`. Below is an example where ten particles are spawned whenever a player presses the drop trinket key, even with the emitter not continuously emitting particles:

```lua

local TestMod = RegisterMod("Palette Test Mod", 1)
local Palette = include("palette_scripts.palette")

Palette:Init(TestMod)

local emitter = Palette:CreateParticleEmitter("gfx/testimg.png", Vector(250, 250))
-- Redundant with `emitter:Stop()`. For illustrative purposes.
emitter.ParticleRate = 0
emitter.StartSpeed = 5
emitter.StartDirection = Vector(1, 0)
emitter.StartColor = KColor(0, 1, 0, 1)
emitter.MaxParticles = 1000
emitter:Stop()

---@param player EntityPlayer
TestMod:AddCallback(ModCallbacks.MC_POST_PLAYER_UPDATE, function(_, player)
    if Input.IsActionTriggered(ButtonAction.ACTION_DROP, player.ControllerIndex) then
        -- 10 particles are spawned in one go. Note how it still emits particles after setting
        -- `ParticleRate` to 0 and calling `Stop()`.
        emitter:Emit(10)
    end
end)
```