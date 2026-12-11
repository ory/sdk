
# IntrospectedOAuth2Token

The session data of an access or refresh token as specified by [IETF RFC 7662](https://tools.ietf.org/html/rfc7662).

## Properties

Name | Type
------------ | -------------
`active` | boolean
`aud` | Array&lt;string&gt;
`client_id` | string
`cnf` | [IntrospectedOAuth2TokenConfirmation](IntrospectedOAuth2TokenConfirmation.md)
`exp` | number
`ext` | { [key: string]: any; }
`iat` | number
`iss` | string
`nbf` | number
`obfuscated_subject` | string
`scope` | string
`sub` | string
`token_type` | string
`token_use` | string
`username` | string

## Example

```typescript
import type { IntrospectedOAuth2Token } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "active": true,
  "aud": ["https://api.example.com"],
  "client_id": f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
  "cnf": null,
  "exp": 1796728530,
  "ext": {"roles":["admin"]},
  "iat": 1796724930,
  "iss": https://{slug}.projects.oryapis.com,
  "nbf": 1796724930,
  "obfuscated_subject": 949e38e73218a12f9c6755fd37ccc5532c14a3f3e2874725ad3376efdccb1149,
  "scope": openid offline_access,
  "sub": d7ef54b1-ec15-46e6-bccb-524b82c035e6,
  "token_type": Bearer,
  "token_use": access_token,
  "username": jane.doe@example.com,
} satisfies IntrospectedOAuth2Token

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IntrospectedOAuth2Token
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


