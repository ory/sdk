
# RejectOAuth2Request


## Properties

Name | Type
------------ | -------------
`error` | string
`error_debug` | string
`error_description` | string
`error_hint` | string
`status_code` | number

## Example

```typescript
import type { RejectOAuth2Request } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "error": access_denied,
  "error_debug": The user clicked the "Deny" button on the consent screen,
  "error_description": The resource owner denied the request,
  "error_hint": The user declined to grant the requested permissions,
  "status_code": 403,
} satisfies RejectOAuth2Request

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RejectOAuth2Request
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


