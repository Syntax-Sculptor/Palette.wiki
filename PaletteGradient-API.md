# PaletteGradient

A gradient that determines how a particle's color and transparency change throughout its lifetime.

Gradients can be accessed through the [ColorOverLifetime](ColorOverLifetime-API) module using its `Gradient`, `GradientMin`, and `GradientMax` fields.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `AlphaKeys` | PaletteAlphaKey[] | `{{Time = 0, Alpha = 1}, {Time =  1, Alpha = 1}}` | An array of alpha keyframes that determines how the particle's transparency changes throughout its lifetime. Timestamps are normalized between 0 and 1, representing the beginning and end of a particle's lifetime. |
| `ColorKeys` | PaletteGradientKey[] |`{{Time = 0, Color = KColor.White}, {Time =  1, Color = KColor.White}}` | An array of color keyframes that determines how the particle's color changes throughout its lifetime. Timestamps are normalized between 0 and 1, representing the beginning and end of a particle's lifetime. |
| `Mode` | "Blend" \| "Fixed" | "Blend" | Determines how colors and transparency are interpolated between keyframes. When set to `"Blend"`, Palette smoothly interpolates between neighboring keyframes. When set to `"Fixed"`, Palette does not interpolate between keyframes. |

## Keyframes

> [!NOTE]
> Both `ColorKeys` and `AlphaKeys` contain keyframes with normalized timestamps ranging from `0` to `1`, representing the beginning and end of a particle's lifetime.

> [!WARNING]
> Keyframes must be sorted by their `Time` values, from earliest to latest. Otherwise, the particle may exhibit unexpected behavior.

### PaletteGradientKey

Only accessible inside the `ParticleEmitter.ColorOverLifetime.ColorKeys` array.

| Property | Type | Description |
|---|---|---|
| `Time` | number | The normalized timestamp of the keyframe, ranging from 0 to 1. |
| `Color` | KColor | The color of the particle at the specified timestamp. |

> [!NOTE]
> The alpha component of `Color` is ignored. Particle transparency is determined by `ParticleEmitter.ColorOverLifetime.AlphaKeys` .

### PaletteAlphaKey

Only accessible inside the `ParticleEmitter.ColorOverLifetime.AlphaKeys` array.

| Property | Type | Description |
|---|---|---|
| `Time` | number | The normalized timestamp of the keyframe, ranging from 0 to 1. |
| `Alpha` | number | The transparency at the specified timestamp. A value of 0 is fully transparent, while 1 is fully opaque. |
