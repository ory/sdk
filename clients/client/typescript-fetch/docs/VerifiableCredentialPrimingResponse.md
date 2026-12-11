
# VerifiableCredentialPrimingResponse


## Properties

Name | Type
------------ | -------------
`c_nonce` | string
`c_nonce_expires_in` | number
`error` | string
`error_debug` | string
`error_description` | string
`error_hint` | string
`format` | string
`status_code` | number

## Example

```typescript
import type { VerifiableCredentialPrimingResponse } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "c_nonce": ERoqgljmX4YpZm7RCHeXCwgdiunEx8fyyiJbLvq5_vIcnR2L0ojEiudYHgvdrQn-,
  "c_nonce_expires_in": 3600,
  "error": missing_proof,
  "error_debug": null,
  "error_description": Could not issue a verifiable credential because the proof is missing in the request.,
  "error_hint": null,
  "format": jwt_vc,
  "status_code": null,
} satisfies VerifiableCredentialPrimingResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as VerifiableCredentialPrimingResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


