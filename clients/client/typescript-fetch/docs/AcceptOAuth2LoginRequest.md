
# AcceptOAuth2LoginRequest


## Properties

Name | Type
------------ | -------------
`acr` | string
`amr` | Array&lt;string&gt;
`context` | object
`extend_session_lifespan` | boolean
`force_subject_identifier` | string
`identity_provider_session_id` | string
`remember` | boolean
`remember_for` | number
`subject` | string

## Example

```typescript
import type { AcceptOAuth2LoginRequest } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "acr": aal2,
  "amr": ["password","totp"],
  "context": null,
  "extend_session_lifespan": false,
  "force_subject_identifier": 949e38e73218a12f9c6755fd37ccc5532c14a3f3e2874725ad3376efdccb1149,
  "identity_provider_session_id": a1d5b2c7-3e8f-4a90-b6c1-d2e3f4a5b6c7,
  "remember": true,
  "remember_for": 86400,
  "subject": d7ef54b1-ec15-46e6-bccb-524b82c035e6,
} satisfies AcceptOAuth2LoginRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AcceptOAuth2LoginRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


