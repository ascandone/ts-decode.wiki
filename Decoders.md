## Primitives

##### `number`
> Decodes a `number`

```ts
number.decode(42) // => ✅ 42
number.decode("42") // => 🟥 "Expected a number, got `\"42\"` instead"
```

##### `string`

> Decodes a `string`

##### `boolean`

> Decodes a `boolean`


##### `null_`

> Decodes the value `null`

```ts
number.decode(42) // => ✅ 42
number.decode("42") // => 🟥 "Expected a number, got `\"42\"` instead"
```


##### `undefined_`
> Decodes the value `undefined`

##### `never(string)`
> A decoder that never succeeds
```ts
never("invalid value").decode(42) // => 🟥 "invalid value"
```

##### `of(value)`
> A decode that always succeeds yielding the given value.
```ts
of(42).decode("ignored value") // => ✅ 42
```

##### `unknown`
> Leave the value as it is without making any assumptions about its type. Useful for dealing with types later
```ts
unknown.decode([1, 2, 3]) // => ✅ [1, 2, 3]
```

##### `hardcoded(literal)`
> Decodes an exact value. Useful in combination with `oneOf` for creating enums.


## Higher order decoders

##### `array(decoder)`
> Decodes an array using the given decoder
```ts
array(number).decode([1, 2, 3]) // => ✅ [1, 2, 3]
array(number).decode([1, null, 3]) // => 🟥
```

##### `object(specs)`
> Decodes a object with certain fields


##### `dict(decoder)`
> Given a `Decoder<T>`, decodes a object as a `string -> T` map. Useful when keys are not statically known
```ts
dict(number).decode({ x: 0, y: 1 }) // => ✅ { x: 0, y: 1 }
dict(number).decode({ x: 0, y: "str" }) // => 🟥
```

##### `lazy(decoderSupplier)`
> Wraps a decode into a thunk. Useful for creating decoders for recursive data structures
```ts
type Tree = {
  label: string;
  children: Tree[];
};

const treeDecoder: Decoder<Tree> = object({
  label: string.required,
  children: lazy(() => array(treeDecoder)).required,
});

```

## `Decoder<T>` instance

##### `decoder.decode(value)`
> TODO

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

##### `decoder.required`
> Represents a mandatory field in a object. Used with the [`object(specs)`](#objectspecs) decoder


##### `decoder.optional`
> Represents an optional field in a object. Used with the [`object(specs)`](#objectspecs) decoder


##### `decoder.default(value)`
> Represents an required field in a object, but instead of failing when field is not present, the given value is used. Used with the [`object(specs)`](#objectspecs) decoder


## Types

##### `Infer<T>`

##### `Decoder<T>`