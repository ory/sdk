
# OAuth2ClientTokenLifespans

Lifespans of different token types issued for this OAuth 2.0 Client. A lifespan that is `null` uses the server-wide lifespan of that token type.

## Properties

Name | Type
------------ | -------------
`authorization_code_grant_access_token_lifespan` | string
`authorization_code_grant_id_token_lifespan` | string
`authorization_code_grant_refresh_token_lifespan` | string
`client_credentials_grant_access_token_lifespan` | string
`device_authorization_grant_access_token_lifespan` | string
`device_authorization_grant_id_token_lifespan` | string
`device_authorization_grant_refresh_token_lifespan` | string
`implicit_grant_access_token_lifespan` | string
`implicit_grant_id_token_lifespan` | string
`jwt_bearer_grant_access_token_lifespan` | string
`refresh_token_grant_access_token_lifespan` | string
`refresh_token_grant_id_token_lifespan` | string
`refresh_token_grant_refresh_token_lifespan` | string

## Example

```typescript
import type { OAuth2ClientTokenLifespans } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "authorization_code_grant_access_token_lifespan": 1h0m0s,
  "authorization_code_grant_id_token_lifespan": 1h0m0s,
  "authorization_code_grant_refresh_token_lifespan": 1h0m0s,
  "client_credentials_grant_access_token_lifespan": 1h0m0s,
  "device_authorization_grant_access_token_lifespan": 1h0m0s,
  "device_authorization_grant_id_token_lifespan": 1h0m0s,
  "device_authorization_grant_refresh_token_lifespan": 1h0m0s,
  "implicit_grant_access_token_lifespan": 1h0m0s,
  "implicit_grant_id_token_lifespan": 1h0m0s,
  "jwt_bearer_grant_access_token_lifespan": 1h0m0s,
  "refresh_token_grant_access_token_lifespan": 1h0m0s,
  "refresh_token_grant_id_token_lifespan": 1h0m0s,
  "refresh_token_grant_refresh_token_lifespan": 1h0m0s,
} satisfies OAuth2ClientTokenLifespans

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OAuth2ClientTokenLifespans
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


