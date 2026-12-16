
# FrontdeskCreateOverridesBody


## Properties

Name | Type
------------ | -------------
`dry_run` | boolean
`overrides` | [Array&lt;FrontdeskOverrideInput&gt;](FrontdeskOverrideInput.md)
`reference` | string
`start` | Date

## Example

```typescript
import type { FrontdeskCreateOverridesBody } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "dry_run": null,
  "overrides": null,
  "reference": null,
  "start": null,
} satisfies FrontdeskCreateOverridesBody

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FrontdeskCreateOverridesBody
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


