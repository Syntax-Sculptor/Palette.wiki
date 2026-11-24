# ColorOverLifetime

A module belonging to a [ParticleEmitter](Particle-Emitter-API), which handles how particles change color and transparency throughout their lifetime.

The module can be accessed through `ParticleEmitter.ColorOverLifetime`.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `CurveMode` | "Single" \| "TwoCurves" | "Single" | Determines whether particles use a single gradient or a randomized gradient between two gradients. |
| `Enabled` | boolean | false | Determines whether the `ColorOverLifetime` module is enabled. |
| `Gradient` | [PaletteGradient](PaletteGradient-API) | White gradient | The gradient used to determine the particle's color throughout its lifetime when `CurveMode` is set to `"Single"`. |
| `GradientMax` | [PaletteGradient](PaletteGradient-API) | White gradient | The maximum gradient used when `CurveMode` is set to `"TwoCurves"`. |
| `GradientMin` | [PaletteGradient](PaletteGradient-API) | White gradient | The minimum gradient used when `CurveMode` is set to `"TwoCurves"`. |
| `Mode` | "Blend" \| "Fixed" | "Blend" | Determines how colors and transparency are interpolated between keyframes. When set to `"Blend"`, Palette smoothly interpolates between neighboring keyframes. When set to `"Fixed"`, Palette does not interpolate between keyframes. |

> [!NOTE]
> The color and transparency determined by the `ColorOverLifetime` module are multiplied by the particle's `StartColor`. To prevent `StartColor` from affecting the resulting gradient, set it to `KColor.White`.
