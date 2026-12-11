
# FrontdeskSearchHit


## Properties

Name | Type
------------ | -------------
`kind` | string
`plan` | string
`status` | string
`subscription_id` | string
`workspace_id` | string
`workspace_name` | string

## Example

```typescript
import type { FrontdeskSearchHit } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "kind": null,
  "plan": null,
  "status": null,
  "subscription_id": null,
  "workspace_id": null,
  "workspace_name": null,
} satisfies FrontdeskSearchHit

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FrontdeskSearchHit
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


