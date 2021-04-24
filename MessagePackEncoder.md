# MessagePackEncoder

An object that encodes instances of a data type as MessagePack objects.

``` swift
final public class MessagePackEncoder
```

## Inheritance

`TopLevelEncoder`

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

A dictionary you use to customize the encoding process
by providing contextual information.

``` swift
var userInfo: [CodingUserInfoKey : Any] = [:]
```

## Methods

### `encode(_:)`

Returns a MessagePack-encoded representation of the value you supply.

``` swift
public func encode<T>(_ value: T) throws -> Data where T: Encodable
```

#### Parameters

  - value: The value to encode as MessagePack.

#### Throws

`EncodingError.invalidValue(_:​_:​)` if the value can't be encoded as a MessagePack object.
