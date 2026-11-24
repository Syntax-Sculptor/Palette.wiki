# Palette

## Methods

### Palette:Init(mod)

Initializes Palette and registers multiple callbacks to handle the management of Particle Emitters.

This method should only be called once in your `main.lua`. Subsequent calls will result in an error.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `mod` | [ModReference](https://wofsauge.github.io/IsaacDocs/rep/ModReference.html) | |

**Returns:** nil

**Example**

```lua
local MyMod = RegisterMod("Palette Test", 1)
local Palette = include("palette_scripts.palette")
MyMod.Palette = Palette

Palette:Init(MyMod)
```

---

### Palette:CreateParticleEmitter(texturePath, position)

Creates and returns a new Particle Emitter.

The provided `texturePath` must be a 32-bit PNG file. If an invalid `texturePath` is provided, an error will be thrown.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `texturePath` | string | The path to the particle's texture. All particles emitted will use it. |
| `position` | [Vector](https://wofsauge.github.io/IsaacDocs/rep/Vector.html) (optional) | The Particle Emitter's position. Default: `(0, 0)` |

**Returns:** [ParticleEmitter](Particle-Emitter-API)
