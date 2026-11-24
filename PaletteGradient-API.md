# PaletteGradient

A gradient that determines how a particle's color and transparency change throughout its lifetime.

Gradients can be accessed through the [ColorOverLifetime](ColorOverLifetime-API) module using its `Gradient`, `GradientMin`, and `GradientMax` fields, as well as the [ColorBySpeed](ColorBySpeed-API) module's `Gradient` field.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `AlphaKeys` | [Keyframe](Keyframe-API)\<number>[] | `{{Time = 0, Value = 1}, {Time = 1, Value = 1}}` | An array of alpha keyframes that determines how the particle's transparency changes throughout its lifetime. Timestamps are normalized between 0 and 1, representing the beginning and end of a particle's lifetime. |
| `ColorKeys` | [Keyframe](Keyframe-API)\<KColor>[] | `{{Time = 0, Value = KColor.White}, {Time = 1, Value = KColor.White}}` | An array of color keyframes that determines how the particle's color changes throughout its lifetime. Timestamps are normalized between 0 and 1, representing the beginning and end of a particle's lifetime. |

## Keyframes

> [!NOTE]
> Both `ColorKeys` and `AlphaKeys` contain keyframes with normalized timestamps ranging from `0` to `1`, representing the beginning and end of a particle's lifetime.

> [!WARNING]
> Keyframes must be sorted by their `Time` values, from earliest to latest. Otherwise, the particle may exhibit unexpected behavior.

> [!NOTE]
> The alpha component of a `ColorKeys` keyframe's [KColor](https://wofsauge.github.io/IsaacDocs/rep/KColor.html) is ignored. Particle transparency is determined by `AlphaKeys`.
