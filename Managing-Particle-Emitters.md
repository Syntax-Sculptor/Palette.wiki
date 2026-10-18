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

    emitter = Palette:CreateParticleEmitter("gfx/particle.png", position)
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

https://github.com/user-attachments/assets/dddb67a8-3ae4-46c3-8b14-0364766006f8

To re-enable continuous particle emission, call `ParticleEmitter:Play()`.

You can use the `ParticleEmitter:IsEmitting()` method to check whether or not a Particle Emitter is continuously emitting particles.

```lua
local emitter = Palette:CreateParticleEmitter("gfx/particle.png")
print(emitter:IsEmitting()) -- True
emitter:Stop()
print(emitter:IsEmitting()) -- False
emitter:Play()
print(emitter:IsEmitting()) -- True
```

## Manually Emitting Particles

Sometimes, you might want to manually emit particles. For example, you might want a particle effect that plays when the player takes damage. With Palette, you can call `ParticleEmitter:Emit(count)` to emit a set amount of particles. This works even if continuous emission is disabled:

```lua
local mod = RegisterMod("Palette Test", 1)
local Palette = include("palette_scripts.palette")
local emitter

Palette:Init(mod)

mod:AddCallback(ModCallbacks.MC_POST_NEW_ROOM, function()
    local position = Game():GetRoom():GetCenterPos()

    emitter = Palette:CreateParticleEmitter("gfx/particle.png", position)
    emitter.StartSpeed = { Min = 6, Max = 12 }
    emitter.DirectionSpread = 25
    emitter.StartColor = { Min = KColor(0, 0.4, 0, 1), Max = KColor(0, 1, 0, 1) }
    emitter.StartSize = { Min = Vector(0.8, 0.8), Max = Vector(1, 1) }
    -- Prevents continuous emission. `ParticleEmitter:Emit` will still work.
    emitter:Stop()
end)

mod:AddCallback(ModCallbacks.MC_POST_ENTITY_TAKE_DMG, function(_, player)
    -- Move the Particle Emitter to the player who got hurt.
    -- Make sure the emitter exists and was not destroyed to prevent errors.
    if emitter and not emitter:IsDestroyed() then
        emitter.Position = player.Position
        emitter:Emit(10)
    end
end, EntityType.ENTITY_PLAYER)
```

https://github.com/user-attachments/assets/d58a2c39-787d-49aa-be47-6e98dab41917

> [!WARNING]
> Calling `ParticleEmitter:Emit()` on a destroyed emitter will cause an error. If an emitter might have been destroyed, check `ParticleEmitter:IsDestroyed()` before calling `Emit()`.

On top of manually emitting particles, you can also delete every particle that the Particle Emitter had emitted using `ParticleEmitter:Clear()`. This does not destroy the Particle Emitter nor does it stop emmission.

```lua
local emitter = Palette:CreateParticleEmitter("gfx/particle.png")
emitter:Emit(100) -- Emit 100 particles
emitter:Clear() -- ... And immediately destroy every single particle that belongs to the Particle Emitter.
```

To check whether the Particle Emitter is either continuously emitting particles or if at least one particle is still alive, you can use `ParticleEmitter:IsPlaying()`:

```lua
local emitter = Palette:CreateParticleEmitter("gfx/particle.png")
print(emitter:IsPlaying()) -- True
emitter:Stop()
print(emitter:IsPlaying()) -- True if any particles were spawned from continuous emission, otherwise false.
emitter:Clear()
print(emitter:IsPlaying()) -- False
emitter:Play(5)
print(emitter:IsPlaying()) -- True, assuming the five particles are alive.
```

## Destroying Particle Emitters

By default, Particle Emitters are destroyed when changing rooms/exiting the run, assuming `PersistAcrossRooms` is set to false. However, you can explicitly destroy a Particle Emitter, which clears its particles, permanently disables the emitter, and unregisters it from Palette.

```lua
local emitter = Palette:CreateParticleEmitter("gfx/particle.png")
emitter:Destroy()
print(emitter:IsDestroyed()) -- true
```