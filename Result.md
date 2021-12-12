
##### `Result<T>`
> A type representing a 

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

##### `Reason`
> A type representing the reason of a decoder failure

```ts
type Reason =
  | { type: "FAIL"; reason: string }
  | { type: "ONE_OF"; reasons: Reason[] }
  | { type: "ARRAY"; index: number; reason: Reason }
  | { type: "MISSING_FIELD"; field: string }
  | { type: "FIELD_TYPE"; field: string; reason: Reason };
```

## Convert to string

##### `reasonToXmlString`
> Convert to a xml-like string


##### `reasonToJsonString`
> Convert to a xml-like string

