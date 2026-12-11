
# OAuth2LogoutRequest


## Properties

Name | Type
------------ | -------------
`challenge` | string
`client` | [OAuth2Client](OAuth2Client.md)
`expires_at` | Date
`request_url` | string
`requested_at` | Date
`rp_initiated` | boolean
`sid` | string
`subject` | string

## Example

```typescript
import type { OAuth2LogoutRequest } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "challenge": KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK,
  "client": null,
  "expires_at": 2026-12-08T10:45:30Z,
  "request_url": /oauth2/sessions/logout?id_token_hint=eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyYjZj…&post_logout_redirect_uri=https%3A%2F%2Fapp.example.com%2Flogout%2Fcallback&state=af0ifjsldkj,
  "requested_at": 2026-12-08T10:15:30Z,
  "rp_initiated": true,
  "sid": 3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f,
  "subject": d7ef54b1-ec15-46e6-bccb-524b82c035e6,
} satisfies OAuth2LogoutRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OAuth2LogoutRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


