# VelocityOverLifetime

A module belonging to a [ParticleEmitter](Particle-Emitter-API), which determines how particles move throughout their lifetime.

The module can be accessed through `ParticleEmitter.VelocityOverLifetime`.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `Enabled` | boolean | false | Determines whether the `VelocityOverLifetime` module is enabled. |
| `LinearVelocity` | [Vector](https://wofsauge.github.io/IsaacDocs/rep/Vector.html) | (0, 0) | Additional velocity applied to particles along the X and Y axes. |
| `OrbitalOffset` | [Vector](https://wofsauge.github.io/IsaacDocs/rep/Vector.html) | (0, 0) | Offsets the orbital center relative to the particle's spawn position. |
| `OrbitalVelocity` | number | 0 | The speed at which particles rotate around an orbital center. |
| `Radial` | number | 0 | Applies velocity toward or away from the orbital center. Positive values push particles outward, while negative values pull them in. |
| `Space` | "Local" \| "World" | "Local" | Determines whether velocity calculations use the Particle Emitter's local coordinate space or world coordinate space. |
| `SpeedModifier` | number | 1 | A multiplier applied to the particle's effective velocity, including its initial velocity and velocity from this module. |
