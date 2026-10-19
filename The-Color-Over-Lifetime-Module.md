## Introduction

So far, we've learned how to animate a particle's angular velocity using the `RotationOverLifetime` module and a particle's size using the `SizeOverLifetime` module. On this page, we're going to learn how to have particles change color over their lifetime. It's quite similar to our lifetime modules, though there are some differences.

## ColorOverLifetime

Similarly to our previous modules, you can access and enable `ColorOverLifetime` like so:

```lua
local emitter = Palette:CreateParticleEmitter("gfx/particle.png")
emitter.ColorOverLifetime.Enabled = true
```

Unlike the modules we've learned so far, `ColorOverLifetime` needs to independently to animate two different things: Color and transparency. Because of this, `Keys`, `KeysMin`, and `KeysMax` **does not** exist for `ColorOverLifetime`. Instead, they're replaced by these fields:

- `Gradient`
- `GradientMin`
- `GradientMax`

All three of these fields hold a `Gradient` object, which is simply stores two different tables of keyframes:

- `ColorKeys`: A list of `KColor` keyframes that controls the particle's color over its lifetime. The `Alpha` field is ignored.
- `AlphaKeys`: A list of number keyframes that controls the particle's transparency over its lifetime.

In Lua, the structure of a Gradient object is like this:

```lua
-- You should already know how keyframes work from the previous page. If not, reread it.
{
    AlphaKeys = {
        { Time = 0, Value = 1 },
        { Time = 1, Value = 1 },
    },
    ColorKeys = {
        { Time = 0, Value = KColor(1, 1, 1, 1) },
        { Time = 1, Value = KColor(1, 1, 1, 1) }
    }
}
```

With that explained, below is a snippet that causes particles to quickly fade in when appearing, before quickly fading out at the very end. On top of it, the color gradually shifts from red to orange throughout their lifetime.

```lua
-- In MC_POST_NEW_ROOM
local position = Game():GetRoom():GetCenterPos()

local emitter = Palette:CreateParticleEmitter("gfx/testimg.png", position)
emitter.ColorOverLifetime.Enabled = true
emitter.DirectionSpread = 30

emitter.ColorOverLifetime.Gradient = {
    AlphaKeys = {
        -- The particle starts invisible, before fully becoming visible 10% in its lifetime.
        { Time = 0,    Value = 0 },
        { Time = 0.1,  Value = 1 },

        -- The particle remains fully visible until it reaches 90% of its lifetime.
        { Time = 0.90, Value = 1 },

        -- The partical spends the last 10% of its lifetime fading away.
        { Time = 1,    Value = 0 }
    },
    ColorKeys = {
        -- Particle starts red and gradually becomes orange throughout its lifetime.
        { Time = 0, Value = KColor(1, 0, 0, 1) },
        { Time = 1, Value = KColor(0.929, 0.439, 0.0784, 1) }
    }
}
```

https://github.com/user-attachments/assets/0f58476a-dbb1-4668-b08e-ee982b9012bf

> [!NOTE]
> Similar to how `SizeOverLifetime` works, evaluated colors are multiplied by the Particle Emitter's `StartColor` field.

And that should be it! The behavior of `ColorOverLifetime.Mode` ("Blend" or "Fixed") and `ColorOverLifetime.CurveMode`.