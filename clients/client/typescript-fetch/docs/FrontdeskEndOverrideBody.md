
# FrontdeskEndOverrideBody


## Properties

Name | Type
------------ | -------------
`at` | Date
`dry_run` | boolean
`environment` | string
`feature` | string
`override_start` | Date
`reference` | string

## Example

```typescript
import type { FrontdeskEndOverrideBody } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "at": null,
  "dry_run": null,
  "environment": null,
  "feature": null,
  "override_start": null,
  "reference": null,
} satisfies FrontdeskEndOverrideBody

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FrontdeskEndOverrideBody
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


