##### `Infer<T>`
> Utility type useful for extracting the return type of a Decoder

```ts
const decoder = object({
  x: number.required,
  y: string.optional,
})


type MyType = Infer<typeof decoder>

/*
Inferred as:

{
  x: number,
  y?: string | undefined  
}
*/
```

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
null_.decode(null) // => ✅ null
null_.decode(undefined) // => 🟥 "Expected null, got undefined instead"
```

##### `undefined_`
> Decodes the value `undefined`
```ts
undefined_.decode(undefined) // => ✅ undefined
undefined_decode(null) // => 🟥 "Expected undefined, got null instead"
```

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
> Decodes a object with known fields. See [required](Decoder-instance#decoderrequired), [optional](Decoder-instance#decoderoptional), and [value](Decoder-instance#decoderdefaultvalue) field types

```ts
const person = object({
  name: string.required,
  id: number.required,
})

person.decode({ name: "john doe", id: 11234 }) // => ✅
```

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
