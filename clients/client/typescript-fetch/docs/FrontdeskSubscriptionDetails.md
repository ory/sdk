
# FrontdeskSubscriptionDetails


## Properties

Name | Type
------------ | -------------
`effective` | [FrontdeskEffectiveFeatures](FrontdeskEffectiveFeatures.md)
`projects` | [Array&lt;FrontdeskProject&gt;](FrontdeskProject.md)
`subscription` | [FrontdeskSubscription](FrontdeskSubscription.md)
`workspaces` | [Array&lt;FrontdeskWorkspace&gt;](FrontdeskWorkspace.md)

## Example

```typescript
import type { FrontdeskSubscriptionDetails } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "effective": null,
  "projects": null,
  "subscription": null,
  "workspaces": null,
} satisfies FrontdeskSubscriptionDetails

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FrontdeskSubscriptionDetails
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


