# Keyframe

A generic class used by modules that store a property's value at various timestamps.

## Properties

| Property | Type | Description |
|---|---|---|
| `Time` | number | Varies | The normalized timestamp of the keyframe between 0 (particle spawn) and 1 (particle expiration). |
| `Value` | Varies | The value associated with the keyframe. Its type depends on the module using it. |
