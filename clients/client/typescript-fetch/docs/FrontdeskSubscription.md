
# FrontdeskSubscription


## Properties

Name | Type
------------ | -------------
`current_interval` | string
`current_plan` | string
`id` | string
`interval_changes_to` | string
`payed_until` | Date
`plan_changes_at` | Date
`plan_changes_to` | string
`status` | string

## Example

```typescript
import type { FrontdeskSubscription } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "current_interval": null,
  "current_plan": null,
  "id": null,
  "interval_changes_to": null,
  "payed_until": null,
  "plan_changes_at": null,
  "plan_changes_to": null,
  "status": null,
} satisfies FrontdeskSubscription

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FrontdeskSubscription
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


