
# TrustedOAuth2JwtGrantIssuer

OAuth2 JWT Bearer Grant Type Issuer Trust Relationship

## Properties

Name | Type
------------ | -------------
`allow_any_subject` | boolean
`created_at` | Date
`expires_at` | Date
`id` | string
`issuer` | string
`public_key` | [TrustedOAuth2JwtGrantJsonWebKey](TrustedOAuth2JwtGrantJsonWebKey.md)
`scope` | Array&lt;string&gt;
`subject` | string

## Example

```typescript
import type { TrustedOAuth2JwtGrantIssuer } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "allow_any_subject": false,
  "created_at": 2026-12-08T10:15:30Z,
  "expires_at": 2027-12-08T10:15:30Z,
  "id": c7e2a9d4-5b1f-4e8a-a3c6-9d0b2f4e6a81,
  "issuer": https://jwt-idp.example.com,
  "public_key": null,
  "scope": ["read","write"],
  "subject": jane.doe@example.com,
} satisfies TrustedOAuth2JwtGrantIssuer

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TrustedOAuth2JwtGrantIssuer
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


