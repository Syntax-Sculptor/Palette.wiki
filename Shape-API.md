# Shape

A module belonging to a [ParticleEmitter](Particle-Emitter-API).

The module can be accessed through `ParticleEmitter.Shape`.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `Arc` | number | 360 |  |
| `Closed` | boolean | false |  |
| `CurveResolution` | number | 67 |  |
| `DirectionMode` | "Default" \| "Radial" | "Default" |  |
| `EmitFrom` | "Area" \| "Edge" | "Area" |  |
| `InnerRadiusRatio` | number | 0.5 |  |
| `Length` | number | 120 |  |
| `Points` | [Vector](https://wofsauge.github.io/IsaacDocs/rep/Vector.html)[] | `{{Vector(-50, 0), Vector(0, -50), Vector(50, 0)}}` |  |
| `Radius` | number | 40 |  |
| `RadiusThickness` | number | 1 |  |
| `Scale` | [Vector](https://wofsauge.github.io/IsaacDocs/rep/Vector.html) | (1, 1) |  |
| `Sides` | integer | 3 |  |
| `Size` | [Vector](https://wofsauge.github.io/IsaacDocs/rep/Vector.html) | (1, 1) |  |
| `Type` | [ShapeType](#shape-types) | "Point" |  |
| `Vertices` | [Vector](https://wofsauge.github.io/IsaacDocs/rep/Vector.html)[] | `{{Vector(-50, 30), Vector(50, 30), Vector(0, -60)}}` |  |

## Shape Types

`Type` accepts the following values:

- `"Point"`
- `"Circle"`
- `"Rectangle"`
- `"Triangle"`
- `"Line"`
- `"Polygon"`
- `"Capsule"`
- `"Bezier"`
- `"Polyline"`
- `"Star"`
