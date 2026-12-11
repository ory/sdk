
# FrontdeskReplaceOverrideBody


## Properties

Name | Type
------------ | -------------
`dry_run` | boolean
`end` | Date
`environment` | string
`feature` | string
`override_start` | Date
`reference` | string
`start` | Date
`value` | [FrontdeskOverrideValue](FrontdeskOverrideValue.md)

## Example

```typescript
import type { FrontdeskReplaceOverrideBody } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "dry_run": null,
  "end": null,
  "environment": null,
  "feature": null,
  "override_start": null,
  "reference": null,
  "start": null,
  "value": null,
} satisfies FrontdeskReplaceOverrideBody

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FrontdeskReplaceOverrideBody
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


