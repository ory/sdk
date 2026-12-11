
# FrontdeskEffectiveFeature


## Properties

Name | Type
------------ | -------------
`additional_price` | number
`additional_price_unit` | string
`boolean_usage` | boolean
`included_usage` | number
`source` | string
`string_usage` | string

## Example

```typescript
import type { FrontdeskEffectiveFeature } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "additional_price": null,
  "additional_price_unit": null,
  "boolean_usage": null,
  "included_usage": null,
  "source": null,
  "string_usage": null,
} satisfies FrontdeskEffectiveFeature

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FrontdeskEffectiveFeature
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


