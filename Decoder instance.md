##### `Decoder<T>`
> A type representing a decoder returning a type `Result<T>`. Note `T` is the output type, not necessarily the input type

```ts
number // : Decoder<number>
number.map(num => (num + 10).toString()) // Decoder<string>
```

## Decode

##### `decoder.decode(value)`
> Run the decode through the given value (of unknown type) and produce a [`Result<T>`](Decoders#objectspecs)

##### `decoder.decodeString(str)`
> Like [`decoder.decode()`](#decoderdecodevalue), but applies `JSON.parse()` before


```ts
number.decodeString("42") // => ✅ 42
number.decodeString(`"42"`) // => 🟥 "Expected a number, got \"42\" instead"

```

##### `decoder.decodeUnsafeThrow(value)`
> Like [`decoder.decode()`](#decoderdecode), but instead of returning a `Result`, directly returns the decoded value, or throws an error on failure

> ⚠️ throwing errors defeats the whole purpose of type soundness. [`decoder.decode()`](#decoderdecode) is generally preferable.


## Transform

##### `decoder.map(f)`

> Maps the decoded value (when present)

```ts
const f = n => n.toString() + "!"

number.map(f).decode(42) // => ✅ "42!"
number.map(f).decode("str") // => 🟥 "Expected a number, got `\"str\"` instead"
```

##### `decoder.andThen(f)`

> Applies the given function to the decoded value (when present), and returns the result decoder. Sometimes known as `>>=`/`bind`.

```ts
const stringToInt = (str: string): Result<number> => {
  const parsed = Number.parseInt(str)
  if (Number.isNaN(parsed)) {
    return fail(`Cannot parse "${str}" as int`)
  } else {
    return success(parsed)
  }
}

string.andThen(stringToInt).decode(42) // => 🟥 "Expected a string, got `42` instead"
string.andThen(stringToInt).decode("42") // => ✅ 42
string.andThen(stringToInt).decode("abc") // => 🟥 "Cannot parse \"abc\" as int"
```

## `object()` fields

##### `decoder.required`
> Represents a mandatory field in a object. Used with the [`object(specs)`](Decoders#objectspecs) decoder
```ts
//  Decoder<{ x: string }>
const decoder = object({ x: string.required })
decoder.decode({ x: "str" }) // =>  ✅ { x: "str" }
decoder.decode({ x: 42 }) // =>  🟥
decoder.decode({ }) // =>  🟥
decoder.decode({ x: undefined }) // =>  🟥
decoder.decode({ x: null }) // =>  🟥
```

##### `decoder.optional`
> Represents an optional field in a object. Used with the [`object(specs)`](Decoders#objectspecs) decoder

```ts
//  Decoder<{ x?: string | undefined }>
const decoder = object({ x: string.optional })
decoder.decode({ x: "str" }) // =>  ✅ { x: "str" }
decoder.decode({ x: 42 }) // =>  🟥
decoder.decode({ }) // =>  ✅ { }
decoder.decode({ x: undefined }) // =>  🟥
decoder.decode({ x: null }) // =>  🟥
```

##### `decoder.default(value)`
> Represents an required field in a object, but instead of failing when field is not present, the given value is used. Used with the [`object(specs)`](Decoders#objectspecs) decoder

```ts
const decoder = object({ x: string.default("NONE") })
decoder.decode({ x: "str" }) // =>  ✅ { x: "str" }
decoder.decode({ x: 42 }) // =>  🟥
decoder.decode({ }) // =>  ✅ { x: "NONE" }
decoder.decode({ x: undefined }) // =>  🟥
decoder.decode({ x: null }) // =>  🟥
```
