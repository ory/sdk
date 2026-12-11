
# OAuth2TokenExchange


## Properties

Name | Type
------------ | -------------
`access_token` | string
`c_nonce_draft_00` | string
`c_nonce_expires_in_draft_00` | number
`expires_in` | number
`id_token` | string
`refresh_token` | string
`scope` | string
`token_type` | string

## Example

```typescript
import type { OAuth2TokenExchange } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "access_token": ory_at_TEpSNAWpN6S3g…,
  "c_nonce_draft_00": ERoqgljmX4YpZm7RCHeXCwgdiunEx8fyyiJbLvq5_vIcnR2L0ojEiudYHgvdrQn-,
  "c_nonce_expires_in_draft_00": 3600,
  "expires_in": 3599,
  "id_token": eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyYjZj…,
  "refresh_token": ory_rt_CQt9COfvKvlcY…,
  "scope": openid offline_access,
  "token_type": bearer,
} satisfies OAuth2TokenExchange

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OAuth2TokenExchange
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


