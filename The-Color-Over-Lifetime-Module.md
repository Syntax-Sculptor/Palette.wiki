## Introduction

So far, we've demonstrated the ability to have our particles use a fixed color or a random color. However, we can go much further with how colors work by using the `ColorOverLifetime` module.

`ColorOverLifetime` allows particles to change colors throughout their lifetime. By default, that behavior is disabled and spawned particles simply have their color set to the emitter's `StartColor` field. Fortunately, enabling it is straightforward:

```lua
local emitter = Palette:CreateParticleEmitter("gfx/sparkles.png", position)
emitter.ColorOverLifetime.Enabled = true
```

When you enable it, nothing will happen on its own. However, we can now have particle colors change over time by using **Color Gradients**.

## Creating your First Gradient

Color Gradients is a table that defines how a particle's color and transparency changes throughout its lifetime. The gradient can be accessed by accessing `ParticleEmitter.ColorOverLifetime.Gradient`. By default, a Particle Emitter's gradient is:

```lua
{
    Mode = "Blend",
    ColorKeys = {
        { Time = 0, Color = KColor.White },
        { Time = 1, Color = KColor.White },
    },
    AlphaKeys = {
        { Time = 0, Alpha = 1},
        { Time = 1, Alpha = 1 }
    },
}
```

At a glance, the table looks extremely complex! However, what each field means is relatively straightforward.

### Mode

`Mode` determines the particle's color blending behavior. It can be set to either "Blend" or "Fixed". This will be explained more later.

### ColorKeys

`ColorKeys` is an array of **color keyframes** that determines how a particle's color changes throughout its lifetime. Each keyframe is a table containing two fields:

- `Time` (number): Specifies when the keyframe occurs during the particle's lifetime, ranging from 0 (when the particle spawns) to 1 (when the particle expires).
- `Color` (KColor): Specifies the color of the particle at that point in its lifetime.

For example, let's say you want a particle to start red, turn yellow halfway through their lifetime, and finally turn blue. You could do this:

```lua
emitter.ColorOverLifetime.Gradient.ColorKeys = {
    { Time = 0, Color = KColor(1, 0, 0, 1) },
    { Time = 0.5, Color = KColor(1, 1, 0, 1) },
    { Time = 1, Color = KColor(0, 0, 1, 1) }
}
```

> [!WARNING] Order the Keyframes by Time
> You need to order the keyframes by their `Time` values, from earliest to latest. Otherwise, the particles may not work as intended.

> [!WARNING] Alpha is Ignored
> The Alpha component for the list of KColors is ignored. To change the particle's transparency over their lifetime, use `AlphaKeys`.

To help better visualize `ColorKeys`, here is an illustration of what the above snippet corresponds to:

![](assets/docs/GradientVisual.png)

### AlphaKeys

`AlphaKeys` works identically to `ColorKeys`. Instead of making the particle change color, it changes their transparency. For example, lets say you wanted the particle to remain fully opaque, but once the particle reached 80% of its lifetime, you want it to fade away. You could do this:

```lua
emitter.ColorOverLifetime.Gradient.AlphaKeys = {
    { Time = 0, Alpha = 1 },
    { Time = 0.8, Alpha = 1 },
    { Time = 1, Alpha = 0 }
}
```

The above snippet would correspond to this:

![](assets/docs/AlphaGradientVisual.png)

> [!NOTE] Color Over Lifetime Multiplies its Gradient by `StartColor`
> Color Over Lifetime multiplies the gradient's color and transparency by the particle's `StartColor`. If you want the gradient's colors to appear exactly as specified, set the Particle Emitter's `StartColor` to `KColor.White`.

## Gradient Modes

To be written later

## Randomized Gradients

To be written later