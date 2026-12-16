
# FrontdeskChangeResult


## Properties

Name | Type
------------ | -------------
`created` | [Array&lt;FeatureOverrideRecord&gt;](FeatureOverrideRecord.md)
`dry_run` | boolean
`effective_after` | [FrontdeskEffectiveFeatures](FrontdeskEffectiveFeatures.md)
`effective_before` | [FrontdeskEffectiveFeatures](FrontdeskEffectiveFeatures.md)
`ended` | [Array&lt;FeatureOverrideRecord&gt;](FeatureOverrideRecord.md)
`warnings` | Array&lt;string&gt;

## Example

```typescript
import type { FrontdeskChangeResult } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "created": null,
  "dry_run": null,
  "effective_after": null,
  "effective_before": null,
  "ended": null,
  "warnings": null,
} satisfies FrontdeskChangeResult

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FrontdeskChangeResult
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


