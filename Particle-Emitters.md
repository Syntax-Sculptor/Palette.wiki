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
local emitter = Palette:CreateParticleEmitter("gfx/testimg.png", Vector(250, 250))
-- Redundant with `emitter:Stop()`. For illustrative purposes.
emitter.ParticleRate = 0
emitter.StartSpeed = 5
emitter.StartDirection = Vector(1, 0)
emitter.StartColor = KColor(0, 1, 0, 1)
-- Prevents the particle from being destroyed when entering a new room. It will be explained later.
emitter.PersistAcrossRooms = true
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

Keep in mind that `Emit()` respects the emitter's `MaxParticles` property. If the emitter has already reached its particle limit, no additional particles will be spawned.

### Checking Whether a Particle Emitter is Playing

To check whether a Particle Emitter is continuously emitting particles or if any particles are active, you can use `ParticleEmitter:IsPlaying()`:

```lua
local emitter = Palette:CreateParticleEmitter("gfx/testimg.png", Vector(250, 250))
print(emitter:IsPlaying()) -- true

emitter:Stop()
print(emitter:IsPlaying())  -- false

emitter:Emit(10)
print(emitter:IsPlaying())  -- true, as long as the newly spawned particles from the line above are still present.
```

### Clearing Particles

You can delete all of the particles that a Particle Emitter had spawned by calling `ParticleEmitter:Clear()`:

```lua
local emitter = Palette:CreateParticleEmitter("gfx/testimg.png", Vector(250, 250))
emitter.StartSpeed = 5
emitter.StartDirection = Vector(1, 0)
emitter.StartColor = KColor(0, 1, 0, 1)
emitter:Emit(100)

-- Deletes all of its particles, including the 100 it had just emitted.
emitter:Clear()
```

> [!NOTE]
> `Clear()` does not stop continuous emission, it only deletes the particles the emitter had spawned. If you want to prevent new particles from spawning, call `Stop()` as well.

### Deleting a Particle Emitter

You can delete a Particle Emitter by calling `Destroy`. Destroying a Particle Emitter will delete its current particles. You can also check to see if a Particle Emitter was destroyed by calling `IsDestroyed`:

```lua
local emitter = Palette:CreateParticleEmitter("gfx/testimg.png", Vector(250, 250))
emitter.StartSpeed = 5
emitter.StartDirection = Vector(1, 0)
emitter.StartColor = KColor(0, 1, 0, 1)
emitter:Emit(100)

-- Deletes all of its particles and prevents the emitter from ever creating new particles.
emitter:Destroy()
print(emitter:IsDestroyed()) -- true
```

> [!WARNING]
> Calling `ParticleEmitter:Emit` on a destroyed Particle emitter will result in an error.

By default, Particle Emitters are automatically destroyed when entering a new room or exiting a run. However, this behavior can be undesirable in situations where you want an emitter to persist between rooms. Fortunately, you can disable this behavior by setting `PersistAcrossRooms` to `true`:

```lua
local emitter = Palette:CreateParticleEmitter("gfx/testimg.png", Vector(250, 250))
emitter.PersistAcrossRooms = true
```

> [!NOTE]
> Persistent Particle Emitters retain their existing positions when transitioning between rooms. Although persistent emitters are preserved when exiting a run, rendering particle effects on the main menu is not currently supported.


