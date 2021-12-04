## Primitives

##### `number`
> Decodes a `number`

```ts
number.decode(42) => ✅ 42
number.decode("42") => 🟥 "Expected a number, got `"42"` instead"
```

##### `string`

> Decodes a `string`

##### `boolean`

> Decodes a `boolean`


##### `null_`

> Decodes the value `null`

```ts
number.decode(42) => ✅ 42
number.decode("42") => 🟥 "Expected a number, got `"42"` instead"
```


##### `undefined_`
> Decodes the value `undefined`

##### `never(string)`
> A decoder that never succeeds
```ts
never("invalid value").decode(42) // => 🟥 "invalid value"
```

##### `unknown`
> Leave the value as it is without making any assumptions about its type. Useful for dealing with types later
```ts
unknown.decode([1, 2, 3]) => ✅
```

##### `hardcoded(literal)`
> Decodes an exact value. Useful in combination with `oneOf` for creating enums.