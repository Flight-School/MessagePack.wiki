# MessagePackDecoder.NonMatchingFloatDecodingStrategy

The strategies for decoding floating point values when their format doesn't match.

``` swift
public enum NonMatchingFloatDecodingStrategy
```

## Enumeration Cases

### `strict`

Throws a DecodingError.typeMismatch

``` swift
case strict
```

### `cast`

Performs a cast

``` swift
case cast
```
