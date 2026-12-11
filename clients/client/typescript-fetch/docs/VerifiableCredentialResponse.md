
# VerifiableCredentialResponse


## Properties

Name | Type
------------ | -------------
`credential_draft_00` | string
`format` | string

## Example

```typescript
import type { VerifiableCredentialResponse } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "credential_draft_00": eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyYjZj…,
  "format": jwt_vc_json,
} satisfies VerifiableCredentialResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as VerifiableCredentialResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


