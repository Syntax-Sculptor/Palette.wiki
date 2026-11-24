## Introduction

So far, all of our particles have somewhat predictable movement: they travel in straight lines or smooth curves. Fortunately, we can add some more randomness to that movement by using the `Noise` module.

The `Noise` module allows for particles to wobble, drift, and swirl in a natural way. Like other modules, you need to set `Enabled` to `true` to use it.

## Strength

The `Strength` field determines how strongly the noise pushes particles around. The higher you set the value, the further particles wobble away from their paths.

Here's an example of the `Strength` field in action:

```lua
local room = Game():GetRoom()
local spawnPos = room:GetCenterPos()
local emitter = Palette:CreateParticleEmitter("gfx/particle.png", spawnPos)
emitter.StartSpeed = 2
emitter.Noise.Enabled = true
emitter.Noise.Strength = 2
```

https://github.com/user-attachments/assets/783fd016-ca21-4fb5-8751-1a3de3fee2d8

## Frequency

The `Frequency` field determines how quickly the noise changes from one spot to the next. Giving it a low value allows particles to move in long curves. Giving it a high value makes the particles move in a tight and busy manner, so particles change direction quickly.

Here's an example of the `Frequency` field in action with a low frequency:

```lua
local room = Game():GetRoom()
local spawnPos = room:GetCenterPos()
local emitter = Palette:CreateParticleEmitter("gfx/particle.png", spawnPos)
emitter.StartSpeed = 2
emitter.Noise.Enabled = true
emitter.Noise.Strength = 2
emitter.Noise.Frequency = 0.025
```

https://github.com/user-attachments/assets/b889f34a-c1df-4af6-948f-39348a29a1a3

And here is an example when you change `Frequency` to `0.1`, which is quite high:

https://github.com/user-attachments/assets/3b68b471-688a-4ae0-875a-4d8e62bb9d0b

## Scroll Speed

You might have noticed in the examples so far, while the path looks random, each individual particle follows the same path. Fortunately, we can prevent this using the `ScrollSpeed` field.

`ScrollSpeed` causes the noise to slowly shift over time, so particles passing through the same spot get pushed differently. Usually, you should only be giving it small values such as `0.01`.

Here is an example of `ScrollSpeed` in action:

```lua
local room = Game():GetRoom()
local spawnPos = room:GetCenterPos()
local emitter = Palette:CreateParticleEmitter("gfx/particle.png", spawnPos)
emitter.StartSpeed = 2
emitter.Noise.Enabled = true
emitter.Noise.Strength = 2
emitter.Noise.ScrollSpeed = 0.02
```

https://github.com/user-attachments/assets/381d1f52-1b52-4aea-bc39-7111213e9303

## Position, Rotation and Scale

With the `Noise` module, we can change how the noise affects particles beyond their movement:

- `PositionAmount` (default `1`): How much the noise moves particles.
- `RotationAmount` (default `0`): How much the noise spins particles.
- `ScaleAmount` (default `0`): How much the noise changes the size of particles.

Below is an example of `PositionAmount` and `ScaleAmount` in action. We set `PositionAmount = 0` to prevent the noise from making the particles swirl, while `ScaleAmount = 0.8` causes the particles' sizes to flicker like twinkling stars:

```lua
local room = Game():GetRoom()
local spawnPos = room:GetCenterPos()
local emitter = Palette:CreateParticleEmitter("gfx/particle.png", spawnPos)
emitter.StartSpeed = { Min = 0.5, Max = 1.5 }
emitter.DirectionSpread = 180
emitter.StartScale = Vector(0.2, 0.2)
emitter.Noise.Enabled = true
emitter.Noise.PositionAmount = 0
emitter.Noise.ScaleAmount = 0.8
emitter.Noise.Frequency = 0.05
emitter.Noise.ScrollSpeed = 0.05
```

https://github.com/user-attachments/assets/d7984f6b-196d-4c41-8337-a2fca98f0e28

## Damping

The `Damping` field determines whether the noise's strength is tied to the `Frequency` field. By default, it is set to `false`. However, when set to `true`, a higher `Frequency` causes the noise to be proportionally weaker.

## Example: Flickering Fire

Remember the fire example back in [Animating Particles #2 - ColorOverLifetime](./Animating-Particles-%232-‐-ColorOverLifetime)? Thanks to the `Noise` module, we can further improve the effect. We'll apply it to the embers to give them some randomness. If you want, you can experiment with noise on the `flames` emitter as well:

```lua
local mod = RegisterMod("Palette Test", 1)
local Palette = include("palette_scripts.palette")

Palette:Init(mod)

mod:AddCallback(ModCallbacks.MC_POST_NEW_ROOM, function()
    local position = Game():GetRoom():GetCenterPos()

    local flames = Palette:CreateParticleEmitter("gfx/particle.png", position)
    flames.MaxParticles = 150
    flames.ParticleRate = 60
    flames.Lifetime = { Min = 20, Max = 35 }
    flames.StartSpeed = { Min = 1, Max = 2 }
    flames.DirectionSpread = 20
    flames.StartScale = {
        Min = Vector(0.3, 0.3),
        Max = Vector(0.6, 0.6)
    }
    flames.StartColor = {
        Min = KColor(0.9, 0.2, 0.0, 0.6),
        Max = KColor(1.0, 0.7, 0.1, 0.9)
    }

    flames.ScaleOverLifetime.Enabled = true
    flames.ScaleOverLifetime.Keys = {
        { Time = 0,   Value = Vector(0.9, 0.9) },
        { Time = 0.3, Value = Vector(1.3, 1.3) },
        { Time = 1,   Value = Vector(0, 0) }
    }

    flames.ColorOverLifetime.Enabled = true
    flames.ColorOverLifetime.Gradient = {
        AlphaKeys = {
            { Time = 0,    Value = 0 },
            { Time = 0.05, Value = 1 },
            { Time = 0.6,  Value = 1 },
            { Time = 1,    Value = 0 }
        },
        ColorKeys = {
            { Time = 0, Value = KColor(1, 1, 1, 1) },
            { Time = 1, Value = KColor(1, 0.6, 0.3, 1) }
        }
    }

    flames:Prewarm(150)

    local embers = Palette:CreateParticleEmitter("gfx/particle.png", position)
    embers.MaxParticles = 60
    embers.ParticleRate = 12
    embers.Lifetime = { Min = 60, Max = 120 }
    embers.StartSpeed = { Min = 0.5, Max = 1.5 }
    embers.DirectionSpread = 45
    embers.StartScale = {
        Min = Vector(0.05, 0.05),
        Max = Vector(0.15, 0.15)
    }
    embers.StartColor = {
        Min = KColor(1.0, 0.5, 0.1, 0.8),
        Max = KColor(1.0, 0.9, 0.4, 1.0)
    }

    embers.ColorOverLifetime.Enabled = true
    embers.ColorOverLifetime.Gradient = {
        AlphaKeys = {
            { Time = 0,    Value = 0 },
            { Time = 0.1,  Value = 1 },
            { Time = 0.5,  Value = 0.5 },
            { Time = 0.75, Value = 1 },
            { Time = 1,    Value = 0 }
        },
        ColorKeys = {
            { Time = 0, Value = KColor(1, 1, 1, 1) },
            { Time = 1, Value = KColor(1, 0.6, 0.3, 1) }
        }
    }

    embers.Noise.Enabled = true
    embers.Noise.Strength = 0.3
    embers.Noise.Frequency = 0.03
    embers.Noise.ScrollSpeed = 0.01

    embers:Prewarm(150)
end)
```

https://github.com/user-attachments/assets/29467bb0-3ec7-4b4e-b80f-8be0337fc365
