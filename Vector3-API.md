# Vector3

A three-dimensional vector used by Palette to represent the 3D space. While Isaac is a 2D game, Palette allows for particles to give the illusion that it's in a 3D environment.

## Constructor

### Palette.Vector3(x, y, z)

Constructs and returns a new `Vector3` object.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `x` | number (optional) | The X coordinate. Default: 0 |
| `y` | number (optional) | The Y coordinate. Default: 0 |
| `z` | number (optional) | The Z coordinate. Default: 0 |

**Returns:** Vector3

**Example**

```lua
local position = Palette.Vector3(100, 200, 30)
```

> [!WARNING]
> Must be called using a `.` instead of a `:`.

## Properties

| Property | Type | Description |
|---|---|---|
| `X` | number | The X component of the vector. |
| `Y` | number | The Y component of the vector. |
| `Z` | number | The Z component of the vector. |

## Methods

### Vector3:Copy()

Creates and returns a copy of the vector.

**Returns:** Vector3

### Vector3:Cross(other)

Returns the cross product of two vectors.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `other` | Vector3 | The other vector. |

**Returns:** Vector3

### Vector3:Distance(other)

Returns the distance between the vector and another `Vector3`.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `other` | Vector3 | The other vector. |

**Returns:** number

### Vector3:DistanceSquared(other)

Returns the squared distance between the vector and another `Vector3`.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `other` | Vector3 | The other vector. |

**Returns:** number

### Vector3:Dot(other)

Returns the dot product of two vectors.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `other` | Vector3 | The other vector. |

**Returns:** number

### Vector3:Length()

Returns the magnitude of the vector.

**Returns:** number

### Vector3:LengthSquared()

Returns the squared magnitude of the vector.

**Returns:** number

### Vector3:Lerp(other, t)

Linearly interpolates between the vector and another `Vector3`.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `other` | Vector3 | The vector to interpolate toward. |
| `t` | number | The interpolation factor. |

**Returns:** Vector3

### Vector3:Normalize()

Normalizes the vector to have a magnitude of 1, modifying the original vector in place. If you do not wish to modify the vector in place, use `Vector3:Normalized()` instead.

**Returns:** Vector3

### Vector3:Normalized()

Returns a copy of the vector that is normalized to have a magnitude of 1.

**Returns:** Vector3

### Vector3:Resize(length)

Changes the magnitude of the vector to the specified length while preserving its direction, modifying the original vector in place. If you do not wish to modify the vector in place, use `Vector3:Resized(length)` instead.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `length` | number | The new magnitude of the vector. |

**Returns:** Vector3

### Vector3:Resized(length)

Creates a copy of the vector with its magnitude changed to the specified length while preserving its direction.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `length` | number | The magnitude of the returned vector. |

**Returns:** Vector3


### Vector3:RotateX(angle)

Rotates the vector in place along the X-axis, modifying the vector in-place. If you do not wish to modify the vector in place, use `Vector3:RotatedX(angle)` instead.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `angle` | number | How much to rotate the vector, in degrees. |

**Returns:** Vector3

### Vector3:RotatedX(angle)

Returns a copy of the vector rotated along the X-axis.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `angle` | number | How much to rotate the vector, in degrees. |

**Returns:** Vector3

### Vector3:RotateY(angle)

Rotates the vector in place along the Y-axis, modifying the vector in-place. If you do not wish to modify the vector in place, use `Vector3:RotatedY(angle)` instead.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `angle` | number | How much to rotate the vector, in degrees. |

**Returns:** Vector3

### Vector3:RotatedY(angle)

Returns a copy of the vector rotated along the Y-axis.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `angle` | number | How much to rotate the vector, in degrees. |

**Returns:** Vector3

### Vector3:RotateZ(angle)

Rotates the vector in place along the Z-axis, modifying the vector in-place. If you do not wish to modify the vector in place, use `Vector3:RotatedZ(angle)` instead.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `angle` | number | How much to rotate the vector, in degrees. |

**Returns:** Vector3

### Vector3:RotatedZ(angle)

Returns a copy of the vector rotated along the Z-axis.

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| `angle` | number | How much to rotate the vector, in degrees. |

**Returns:** Vector3

### Vector3:ToVector()

Converts the `Vector3` object into a `Vector`, discarding the Z component.

**Returns:** Vector

## Operators

`Vector3` supports several arithmetic operators.

| Operator | Description |
|---|---|
| `a + b` | Adds two vectors. |
| `a - b` | Subtracts two vectors. |
| `a * b` | Multiplies two vectors. |
| `a * number` | Multiplies each component by a number. |
| `a / b` | Divides two vectors. Errors if any component in `b` is 0. |
| `a / number` | Divides each component by a number. Errors when dividing by 0. |
| `-a` | Negates the vector. |
| `a == b` | Returns whether the two vectors have same components. |
