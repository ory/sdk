
# FeatureOverrideRecord

FeatureOverrideRecord is a stored feature override row. An empty ProjectEnvironment means the override is shared by all environments.

## Properties

Name | Type
------------ | -------------
`additional_price` | number
`additional_price_unit` | string
`boolean_usage` | boolean
`feature` | string
`included_usage` | number
`project_environment` | string
`string_usage` | string
`subscription_id` | string
`valid_period_end` | Date
`valid_period_start` | Date

## Example

```typescript
import type { FeatureOverrideRecord } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "additional_price": null,
  "additional_price_unit": null,
  "boolean_usage": null,
  "feature": null,
  "included_usage": null,
  "project_environment": null,
  "string_usage": null,
  "subscription_id": null,
  "valid_period_end": null,
  "valid_period_start": null,
} satisfies FeatureOverrideRecord

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FeatureOverrideRecord
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


