
# FrontdeskEffectiveFeatures


## Properties

Name | Type
------------ | -------------
`dev` | [{ [key: string]: FrontdeskEffectiveFeature; }](FrontdeskEffectiveFeature.md)
`prod` | [{ [key: string]: FrontdeskEffectiveFeature; }](FrontdeskEffectiveFeature.md)
`shared` | [{ [key: string]: FrontdeskEffectiveFeature; }](FrontdeskEffectiveFeature.md)
`stage` | [{ [key: string]: FrontdeskEffectiveFeature; }](FrontdeskEffectiveFeature.md)

## Example

```typescript
import type { FrontdeskEffectiveFeatures } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "dev": null,
  "prod": null,
  "shared": null,
  "stage": null,
} satisfies FrontdeskEffectiveFeatures

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FrontdeskEffectiveFeatures
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


