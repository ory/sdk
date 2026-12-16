
# FrontdeskOverrideInput


## Properties

Name | Type
------------ | -------------
`end` | Date
`environment` | string
`feature` | string
`value` | [FrontdeskOverrideValue](FrontdeskOverrideValue.md)

## Example

```typescript
import type { FrontdeskOverrideInput } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "end": null,
  "environment": null,
  "feature": null,
  "value": null,
} satisfies FrontdeskOverrideInput

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FrontdeskOverrideInput
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


