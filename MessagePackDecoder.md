# MessagePackDecoder

An object that decodes instances of a data type from MessagePack objects.

``` swift
final public class MessagePackDecoder
```

## Inheritance

`TopLevelDecoder`

## Nested Type Aliases

### `Input`

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

``` swift
public typealias Input = Data
```

</dd>
</dl>

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `userInfo`

A dictionary you use to customize the decoding process
by providing contextual information.

``` swift
var userInfo: [CodingUserInfoKey : Any] = [:]
```

### `nonMatchingFloatDecodingStrategy`

The strategy used by a decoder when it encounters format mismatches for floating point values.

``` swift
var nonMatchingFloatDecodingStrategy: NonMatchingFloatDecodingStrategy = .strict
```

## Methods

### `decode(_:from:)`

Returns a value of the type you specify,
decoded from a MessagePack object.

``` swift
public func decode<T>(_ type: T.Type, from data: Data) throws -> T where T: Decodable
```

#### Parameters

  - type: The type of the value to decode from the supplied MessagePack object.
  - data: The MessagePack object to decode.

#### Throws

`DecodingError.dataCorrupted(_:​)` if the data is not valid MessagePack.
