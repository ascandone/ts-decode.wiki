## Decode

##### `decoder.decode(value)`
> TODO

##### `decoder.decodeString(str)`
> TODO

##### `decoder.decodeUnsafeThrow(value)`
> TODO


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
> Represents a mandatory field in a object. Used with the [`object(specs)`](#objectspecs) decoder
```ts
object({ x: string.required })
  .decode({ x: "x" }) // =>  ✅ { x: "x" }

object({ x: string.required })
  .decode({ x: 42 }) // =>  🟥
  
object({ x: string.required })
  .decode({ }) // =>  🟥
```

##### `decoder.optional`
> Represents an optional field in a object. Used with the [`object(specs)`](#objectspecs) decoder

```ts
object({ x: string.optional })
  .decode({ x: "x" }) // =>  ✅ { x: "x" }

object({ x: string.optional })
  .decode({ x: 42 }) // =>  🟥
  
object({ x: string.optional })
  .decode({ }) // =>  ✅ { }
```

##### `decoder.default(value)`
> Represents an required field in a object, but instead of failing when field is not present, the given value is used. Used with the [`object(specs)`](#objectspecs) decoder

```ts
object({ x: string.default("NONE") })
  .decode({ x: "x" }) // =>  ✅ { x: "x" }

object({ x: string.default("NONE") })
  .decode({ x: 42 }) // =>  🟥
  
object({ x: string.default("NONE") })
  .decode({ }) // =>  ✅ { x: "NONE" }
```
